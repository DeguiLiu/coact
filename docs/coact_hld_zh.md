# coact 概要设计

coact 是一个跑在单核 MCU 上的 C++17 事件框架：任务和中断把事件提交进来，由唯一一条派发线程按固定规则交给各个活动对象（Active Object，AO）处理，AO 的行为用层次状态机（HSM）描述。本文给出总体架构、事件生命周期、执行与并发模型、可靠性设计和监督链，回答"系统由什么组成、为什么这样设计"。公开签名与所有权细则见 [interface_contract.md](interface_contract.md)，平台移植细节见 [design_freertos_pal_zh.md](design_freertos_pal_zh.md)，完整业务示例见 [example_isp_pipeline_design_zh.md](example_isp_pipeline_design_zh.md)。

基线：0.8.1（master，2026-12）。

## 1. 定位与硬约束

框架服务的对象是 RAM 以 KB 计、没有 MMU、靠看门狗兜底的单核控制板。这类系统上，事件框架自身不能成为新的故障源，所以设计从一组硬约束出发，而不是从功能清单出发：

| 约束 | 落法 | 验证手段 |
|---|---|---|
| 无堆分配 | 存储全部由调用方静态提供，池与队列在原始字节上 placement-new | 链接审计（`elf_audit.sh`）、map 文件无 malloc 引用 |
| 无异常、无 RTTI | 编译选项禁用；错误用返回值（`Expected<V, E>`）传递 | 编译门禁 |
| 热路径无虚函数 | 钩子用静态函数表，算法差异用模板与 `if constexpr` 收敛 | 代码约定 + 评审；唯一 vtable 在 `AoBase`，只服务注册与统一寻址 |
| 容量编译期定死 | `Config` 常量表 + `static_assert`，运行期不扩容 | 84 处 `static_assert`（include/，按文本行统计） |
| 执行时间有界 | RTC 预算、批处理上限、直发深度上限、有界等待 | 预算超时计数 + 熔断 |
| host 可测 | 平台能力收敛为 PAL 模板参数，host 与板子跑同一套核心 | Linux 上 39 个测试翻译单元 |

明确不做的：不是通用 RTOS，不做动态模块加载，不做分布式消息总线；SMP 后端仅用于 host 模拟，产品目标是单核。

## 2. 总体架构

依赖方向自上而下，上层只依赖下层的公开契约；平台差异在编译期由模板参数解析，没有运行期平台分支。

| 层 | 组件 | 职责 |
|---|---|---|
| 应用 | AO + HSM | 业务状态机；同一时刻只允许一条执行路径推进 |
| 装配 | `Runtime<Config, PalT, Profile, AdmissionT>` | 三阶段生命周期（bind → initialize → start），组装下列全部组件 |
| 执行 | Coordinator / Dispatcher | 统一提交入口与唯一派发线程 |
| 构件 | Staging / EventPool / BreakerBank / Monitor / Admission | 暂存、事件存储、降级、观测、准入 |
| 平台 | PAL（Posix / RtThread / FreeRtos / Windows） | 线程、信号、临界区、时钟的薄封装 |

组件职责与关键决策：

| 组件 | 职责 | 关键决策 |
|---|---|---|
| `DispatchCoordinator` | 所有事件的唯一入口：绑定检查、过载闸、策略评估、直发判定、入队 | 提交返回结果码（`SubmitDisposition`），调用方立即知道事件去向 |
| `Dispatcher` | 单线程批循环：出队、抢 AO 执行租约、跑 HSM、批量回收 | 全系统只有一条派发线程，AO 间天然串行，无需业务加锁 |
| `Staging` | High / Normal / Low 三个定容分区 | 优先级分区 + Low 老化，防止低优先级饿死；可选预约车道保住关键事件容量 |
| `EventPool` | 固定块事件池，alloc/gc O(1) | 块地址终生不变，指针才能跨中断/任务/派发线程传递 |
| `AoRegistry` | 定容注册表，TargetId 1 基直接索引 | 编译期定容数组，运行期只存非拥有指针 |
| `BreakerBank` | 每 AO 一份五态降级状态机 | 降级按 AO 隔离，慢模块不拖垮整机 |
| `Monitor` | per-AO 与全局计数器、分区水位 | 只读观测面，BSP 监督器经水位接口取数，不暴露队列 |
| `Admission` | 提交间隔、单 AO 积压上限等准入规则 | 默认 `NoAdmission` 零开销；规则编译期声明 |

装配全部走模板：`Config` 给预算，`PalT` 给平台，`Profile` 给并发语义（单核 irq-mask 或 host SMP CAS），`AdmissionT` 给准入策略。换平台、换策略都只动模板实参，核心一行不改。

## 3. 事件生命周期

一个事件从构造到回收只经过一条所有权链，payload 全程零复制：

```mermaid
flowchart LR
    P["生产者<br/>任务或 ISR"]:::user --> A["alloc()<br/>池中构造一次"]:::user --> C["Coordinator<br/>submit()"]:::user
    C --> D{"直发条件?"}:::dec
    D -- 满足 --> X["生产者栈上执行"]:::ok --> G["event_gc<br/>引用归零回收"]:::gc
    D -- 不满足 --> S["Staging<br/>只存 12B 句柄"]:::stage --> T["Dispatcher<br/>批处理出队"]:::user --> H["AO 租约 + HSM"]:::ok --> G
    classDef user fill:#E8F1FB,stroke:#3B82C4,color:#17324D
    classDef dec fill:#FFF4E0,stroke:#D99A2B,color:#5A3B00
    classDef ok fill:#EAF7EE,stroke:#2E9E5B,color:#14532D
    classDef stage fill:#FDE8E8,stroke:#C0392B,color:#5A1A14
    classDef gc fill:#FEF3C7,stroke:#D97706,color:#78350F
```

提交管线按固定顺序裁决：C1 目标已绑定 → 获取 submission lease（失败即 `RejectedState`）→ M6 过载闸（熔断降级时丢非关键事件）→ M4 策略评估（间隔/积压/限流）→ M1 直发判定 → 入队（满则 `RejectedFull`）。每一步的拒绝都有独立结果码，事件被拒时立即回收，不存在"复制一份再处理"的分支。

直发（direct dispatch）让事件跳过队列，在提交方调用栈上就地执行，五个条件缺一不可：

1. 调用来自任务而非 ISR；
2. 目标 AO 声明了直投资格（`Traits::direct_eligible`）；
3. 该 AO 的熔断器放行（L1 起收回直发权）；
4. 直发嵌套深度未超 `kMaxDirectDepth`（每层直发在调用栈上加一帧，深度上限就是栈深上限）；
5. 目标 AO 空闲（执行租约处于 `Idle`）。

任一不满足或竞争失败，自动回落队列路径，语义不变。

所有权规则：`submit_*` 接管事件的分配引用，返回后调用方不得再访问事件。多播时所有目标共享同一 `Event*`，`ref_ctr` 计数，最后一个减到零的消费者把块还给池。队列槽位 `StagingSlot` 在 32 位目标上只有 12 字节（目标、预约标记、指针、时间戳），帧数据从不进队列。

## 4. 执行与并发模型

**单派发线程 + 执行租约。** AO 的互斥不靠业务加锁，靠执行租约：`Idle -> RunningDispatcher / RunningDirect` 的 CAS 保证同一 AO 任一时刻只被一条执行路径推进。直发与排队派发共用这份租约，状态名区分供监控识别。HSM 在一次租约内同步跑到稳定（run-to-completion），事件处理间隙不存在可被观察的半改状态——这个保证限定在单 AO 单步内，跨 AO 的事务一致性要由业务用事件链自己构造。

**上下文纪律。** ISR 只做 `try_submit_from_isr`（单核临界区保护环境），不做直发、不阻塞；任务路径可直发；派发线程是唯一长跑 handler 的地方。跨线程共享字段全部是 lock-free 原子（`static_assert` 钉死），单写者纪律：每个字段只有一个写线程，读者用 relaxed load 取快照。

**唯一真阻塞点。** 派发线程只在所有分区为空且无 deferred 槽时进入 `wait_dispatcher(0)` 无限等待。该分支与"队列空"双向等价，阻塞是合法状态；其余等待全部有界（`kBatchTimeoutMs`）。这是监督设计的前提：可判定的阻塞不需要活性监控，需要监控的是"有活不干"。

## 5. 可靠性：有界、可检测、可恢复

可靠性设计按三条原则组织：先把资源和时间圈进编译期或运行期的界（有界），再让越界可被观测（可检测），最后为每类故障定义分级恢复动作（可恢复）。三者是递进关系：没有界就没有判据，没有检测就谈不上恢复，没有恢复动作的检测只是日志。

### 5.1 有界

| 维度 | 机制 | 默认值（DefaultConfig） |
|---|---|---|
| AO 数量 | `kMaxAo`，注册表定容 | 16 |
| 队列容量 | High / Normal / Low 分区 | 32 / 64 / 128 |
| 关键事件容量 | 预约车道（从既有分区划出，不叠加） | 0（按需开启） |
| 单批处理量 | `kBatchSizeMax` | 8 |
| 批间等待 | `kBatchTimeoutMs` | 5 ms |
| Low 老化 | `kLowMaxWaitMs`，到期强制参与批选 | 100 ms |
| 单次执行预算 | `Traits::kRtcBudgetNs`，超时计入熔断 | 1 ms |
| 直发嵌套 | `kMaxDirectDepth`，超限走队列 | 4 |
| 派发线程栈 | `kDispatcherStackBytes` | 4096 B |
| 停机排空 | `kShutdownDrainTimeoutMs`，0 为等待在途提交结束 | 0 |
| 提交准入 | 单 AO 积压上限、最小提交间隔 | 默认关闭（NoAdmission） |

两处如实说明：`kMaxStateDepth` 与 `kDirectBudgetNs` 是板级 Config 契约中的声明值，当前分别由 `Hsm` 模板实参与 `Traits::kRtcBudgetNs` 实际消费，框架不直接读取。

### 5.2 可检测

观测面分两层，全部是计数器与水位，不做运行期日志裁决：

- **per-AO**（`Monitor::ao()`）：直发/派发累计时长、两类预算超时次数、按原因分类的拒绝数、租约竞争次数、pending 当前值与高水位。HSM 未匹配的事件递增 `unhandled_events()`，不静默消失。
- **全局**（`Monitor::global()`）：三分区水位百分比、高水位/满次数、overflow、各类丢弃计数、看门狗心跳计数。BSP 监督器只经 `partition_watermark()` 取水位，拿不到队列本身。

检测的裁决器是每 AO 一份的 `Breaker`（五态：Normal / BrokenL1 / BrokenL2 / Safe / Recovering），输入全部来自上面的计数：

| 输入 | 阈值 | 动作 |
|---|---|---|
| 直发预算超时 | 连续 3 次 | → L1，收回该 AO 直发权 |
| 派发 RTC 超时 | 连续 3 次 | → L2，隔离慢 AO |
| 分区水位 | 连续 3 次采样 > 80% | → L2 |
| 队列 overflow | 1 次 | → L2 |
| 关键预约车道耗尽 / 看门狗事件 | 1 次 | → Safe |

非 AO 线程（驱动 worker 等）不在 Monitor 覆盖内，由心跳槽表补位，见第 6 节。

### 5.3 可恢复

恢复是分级的，每级都有明确的进入条件与退出条件，不允许"一次成功就复位"：

| 故障 | 检测 | 恢复动作 | 退出条件 |
|---|---|---|---|
| 瞬时过载 | 水位 / overflow | L2 丢非关键输入；关键事件走预约车道继续 | 冷却期满 + 水位持续 < 50% + 探测成功 + 连续 3 个健康窗口 |
| 慢 AO | RTC 超时连击 | L1 收回直发权（回落队列）；L2 隔离 | 同上，恢复按 AO 独立进行 |
| 安全降级 | 看门狗 / 车道耗尽 | Safe 只收安全事件 | 外部安全确认（`on_external_safe_restore`）→ Recovering，再走健康窗口 |
| 直发竞争 | 租约 CAS 失败 | 回落队列路径 | 无需恢复，语义不变 |
| 停机在途事件 | drain 计数 | 无派发排空，每事件恰好一次 pending 递减与一次引用释放 | 排空完成；超时（若配置 > 0）升级 fatal |
| 监督者自身停摆 | 喂狗停止 | 硬件看门狗复位 | 见第 6 节 |

恢复路径里最重要的决策是**受控恢复**：Recovering 态需要冷却期（`kCooldownCycles`，默认 100 个派发周期）走完、水位连续 3 次采样低于 50%、窗口内无 overflow/超时/看门狗事件、一次受控探测成功、再累计 3 个健康窗口才回 Normal。探测失败立即回 L2。这防止抖振：过载源没消失时反复恢复只会放大故障。

### 5.4 边界

框架提供的是机制，不是板级安全决策：安全状态的定义、喂狗条件、复位策略、哪些事件算"关键"，都由板级声明。框架不宣称通过任何功能安全认证，认证所需的 HARA、故障注入与覆盖率见 [coact-safety-hardening-design.md](coact-safety-hardening-design.md)。

## 6. 监督链：心跳与看门狗

心跳机制按同样三条原则设计。先明确一个不可绕过的事实：软件无法自证线程仍在被调度——监督代码自己停了，就没人报告监督者停了。所以监督必须分层，最后一层落在独立硬件上。

| 层 | 判什么 | 机制 | 有界 | 可检测 | 可恢复 |
|---|---|---|---|---|---|
| 逻辑 | 非法状态迁移 | HSM 转移表编译期固化，非法迁移不可表达 | 转移表定长 | 未匹配事件计数 | 不需要：非法迁移不存在 |
| 时序 | 有活不干 / 执行超预算 | AO 侧预算 + 熔断；非 AO 线程心跳槽表 | 等待有界、阈值由周期推导 | 每槽超时判定，上升沿上报 | 降级（Safe）+ 实体恢复 |
| 物理 | 监督者自身停摆 | 独立硬件看门狗（IWDG） | 喂狗间隔上限即复位窗口 | 独立时钟计数 | 复位，最后兜底 |

心跳的时序层由两个编译期骨架承载（实现见 [design_isp_pipeline_heartbeat_zh.md](design_isp_pipeline_heartbeat_zh.md)）：

- **BeatLoop**：受监控线程的每轮迭代先打点再进循环体，打点固定在阻塞调用之前，一次阻塞最多延迟一轮心跳；等待有界化（`kBeatWaitMs`），心跳间隔上界等于等待上界。超时阈值由实体自己的周期推导（等待型 50 倍余量，产帧型 3 倍帧周期），不用统一常量。
- **ScanLoop**：监督者的等待循环每轮扫描槽表，超时按上升沿回调上报，避免持续故障刷屏。

三条原则落到监督链上的完整设计：

```mermaid
%%{init: {'theme':'base','flowchart':{'nodeSpacing':20,'rankSpacing':30}}}%%
flowchart LR
    A0["实体层<br/>worker 循环"]:::row --> A1["BeatLoop<br/>每轮打点"]:::user --> A2["有界等待"]:::user --> A3["打点先于阻塞"]:::user

    B0["监督层<br/>主线程等待循环"]:::row --> B1["ScanLoop<br/>每轮扫描槽表"]:::user --> B2{"本轮无超时?"}:::dec
    B2 -- 是 --> B3["喂硬件看门狗"]:::user
    B2 -- 否 --> B4["上报 + 降级<br/>broadcast_watchdog"]:::warn

    C0["硬件层<br/>独立看门狗"]:::row --> C1["喂狗间隔超限<br/>含监督者停摆"]:::dec --> C2["超时复位"]:::warn

    classDef row fill:#F3F4F6,stroke:#9AA4B2,color:#17324D
    classDef user fill:#E8F1FB,stroke:#3B82C4,color:#17324D
    classDef dec fill:#FFF4E0,stroke:#D99A2B,color:#5A3B00
    classDef warn fill:#FDE8E8,stroke:#C0392B,color:#5A1A14
```

恢复语义分三级，逐级兜底：

1. **实体恢复**：线程恢复推进后打点刷新，扫描自动清除超时标记，实体回到正常判定，无需人工干预。
2. **系统降级**：超时回调接入 `BreakerBank::broadcast_watchdog()`，全部 AO 进入 Safe，只收安全事件；恢复走 5.3 节的受控恢复，不由心跳单方面解除。
3. **最终兜底**：喂狗只由"监督者本轮完成扫描且无超时"驱动。监督者自己停摆时喂狗随之停止，IWDG 在复位窗口内复位整机。这一层不依赖任何软件正确性。

当前实现状态如实区分：isp_pipeline 示例已实现打点、扫描、上升沿上报与实体恢复（第 1 级）；降级接线与喂狗接线（第 2、3 级）是板级集成项，接线设计见心跳详细设计的设计原则节，示例 host 模拟中未接线。未接线前，监督者停摆没有任何兜底，这是已知缺口而非可接受边界。

## 7. 内存模型

全部存储静态或由调用方提供，运行期零分配：

| 对象 | 布局 | 说明 |
|---|---|---|
| 事件头 `Event` | 4 B（signal / pool_id / ref_ctr） | payload 用 `EventBlockLayout` 组合进同一池块 |
| 队列槽 `StagingSlot` | 12 B（32 位目标） | 预约标记藏在目标 id 的对齐填充里，不占额外字长 |
| 池空闲链 | 32 位带标签头（16 位索引 + 16 位 ABA tag） | 单核 irq-mask，host SMP 用 CAS |
| 注册表 | `std::array<AoBase*, kMaxAo>` | 非拥有指针，永不 delete |
| 熔断状态 | 单 32 位打包字 | relaxed CAS 线性化全部状态转移 |
| 日志记录 `LogRecord` | 24 B 定长 | 编码日志，见 [coact_compact_logging_zh.md](coact_compact_logging_zh.md) |

Flash / RAM 实测数据与裁剪措施见 [coact_freertos_footprint_zh.md](coact_freertos_footprint_zh.md)。

## 8. 平台适配

核心实际消费的 PAL 入口约 12 个（线程生命周期、等待/唤醒、临界区、时钟、上下文识别），完整契约面见 [interface_contract.md](interface_contract.md) 第 3 节。

| 后端 | 场景 | 队列后端 | Profile |
|---|---|---|---|
| `pal::Posix` | Linux host 测试 | BoundedMpscQueue（SMP） | HostSmpProfile（CAS + 批量回收） |
| `pal::RtThread` | RT-Thread 单核产品 | SingleCoreCriticalRing | RttSingleCoreProfile（irq-mask + 立即回收） |
| `pal::FreeRtos` | FreeRTOS 单核产品（Cortex-M3/M4/M7） | SingleCoreCriticalRing | RttSingleCoreProfile |
| `pal::Windows` | Windows host 测试 | BoundedMpscQueue | HostSmpProfile |

移植新平台 = 新增一个 PAL 类型并过契约测试，核心不动。FreeRTOS 的完整映射、编译门禁与 Renode 实测见 [design_freertos_pal_zh.md](design_freertos_pal_zh.md)。timer 与 RT-Thread 日志后端是独立可选件，不在核心移植面内；coro 协作层基于 ucontext，仅 host 可用。

## 9. 验证策略

| 层 | 手段 | 覆盖 |
|---|---|---|
| host 单测 | Linux 上 39 个测试翻译单元（ctest） | AO / HSM / 准入 / 熔断 / 池生命周期 / PAL 契约 / 派发延迟 |
| 编译期负例 | 负向编译门禁（`= delete`、`static_assert`） | 误用接口在编译期失败，负例本身进 CI |
| 仿真内核 | Renode + 真实 FreeRTOS 内核 | 真实中断进 ISR、调度器行为、IWDG 复位、MemManage 处置 |
| 链接审计 | `elf_audit.sh`、map 文件 | 零堆、无 64 位原子库调用 |
| 示例回归 | isp_pipeline 示例断言体系 | 业务链路 + 故障注入场景端到端 |

## 10. 文档地图

| 想知道 | 读 |
|---|---|
| 公开签名、所有权、不变量 | [interface_contract.md](interface_contract.md) |
| 编码约定与禁用设施 | [cpp_coding_conventions_zh.md](cpp_coding_conventions_zh.md) |
| 心跳详细设计与接线 | [design_isp_pipeline_heartbeat_zh.md](design_isp_pipeline_heartbeat_zh.md) |
| 心跳为什么必要（推导） | [blogs/14-heartbeat-necessity.md](blogs/14-heartbeat-necessity.md) |
| FreeRTOS 移植 | [design_freertos_pal_zh.md](design_freertos_pal_zh.md) |
| 安全加固与残余风险 | [coact-safety-hardening-design.md](coact-safety-hardening-design.md) |
| 体积与 RAM 实测 | [coact_freertos_footprint_zh.md](coact_freertos_footprint_zh.md) |
| 完整业务示例 | [example_isp_pipeline_design_zh.md](example_isp_pipeline_design_zh.md) |
| 值不值得用 | [coact_value_assessment_zh.md](coact_value_assessment_zh.md) |
