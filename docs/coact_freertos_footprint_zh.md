# coact FreeRTOS 固件与 RAM 占用实测

coact 不引入堆、异常、RTTI 或隐藏的运行时，但它不是零成本。以本仓库的默认配置运行一个 AO，Flash 增加约 8.8 KiB，静态 RAM 增加约 9.3 KiB；把 `Config` 容量调小并启用 LTO 后，分别降到约 7.9 KiB 和 6.3 KiB。成本有界、可配置，是否可接受取决于目标 MCU 的 Flash/RAM 预算，不能用"不会增大固件"来表述。

本文记录测量方法、逐项构成、与 C 实现的估算对比，以及已落地和尚未落地的优化。coact 的数字来自 `test/renode/footprint.sh` 实测；C 的数字是估算，两者不要混引。

## 1. 测量方法

截至 2026-11-03，测量条件是 Cortex-M4 + FreeRTOS、`-Os`、零堆。`test/renode/footprint.sh` 用同一套 FreeRTOS V11.1.0 内核、Cortex-M3 端口、启动代码、链接脚本和编译选项构建三个 Cortex-M4 镜像：

| 镜像 | 内容 |
|---|---|
| `baseline` | 调度器 + 1 个静态任务 + 1 个计数信号量 + UART 输出，不含 coact 头文件 |
| `coact` | 相同启动任务和 UART；1 个 AO/HSM、默认 `DefaultConfig`、1 个 Dispatcher、8 块事件池 |
| `coact_small` | 同上，容量改为 High 8 / Normal 16 / Low 32，其余不变 |

编译选项：`-Os -ffunction-sections -fdata-sections`，链接使用 `--gc-sections`；`FreeRTOSConfig.h` 中 `configSUPPORT_DYNAMIC_ALLOCATION=0`、`configTOTAL_HEAP_SIZE=0`。因此表中数字不包含任何堆。

## 2. 实测结果（字节）

| 镜像 | text | data | bss | 合计 |
|---|---:|---:|---:|---:|
| baseline | 6624 | 8 | 3128 | 9760 |
| coact（默认） | 15620 | 12 | 12608 | 28240 |
| coact_small | 14868 | 12 | 9568 | 24448 |

| 相对 baseline | text | data | bss |
|---|---:|---:|---:|
| coact（默认） | +8996 | +4 | +9480 |
| coact_small | +8244 | +4 | +6440 |

换算成增量：默认配置 +8.8 KiB Flash / +9.3 KiB RAM（Staging 4.4 KiB、Dispatcher 栈 4 KiB 是大头）；小配置 + LTO 为 +7.9 KiB / +6.3 KiB，是当前最优的可运行组合。

## 3. 默认配置的 RAM 构成

| 项 | 字节 | 说明 |
|---|---:|---|
| Dispatcher 栈 | 4096 | `DefaultConfig::kDispatcherStackBytes`，可由板级 Config 覆盖 |
| Dispatcher TCB / 信号量 / ContextSlot | 316 | `g_res` 中 4096 字节之外的部分 |
| Staging 队列与 Runtime | 4416 | High 32 + Normal 64 + Low 128 个 12 字节槽位 |
| EventPool 存储 | 288 | 8 块 × 32 字节，调用方提供 |
| PAL 实例 | 80 | `FreeRtos` 对象本身 |
| AO 对象 | 48 | 一个 AO 实例，HSM 表独立存放在只读区 |

合计约 9.0 KiB，与 `bss` 增量一致。`coact_small` 把 Staging 与 Runtime 降到 1376 字节，其余固定成本不变，RAM 增量为 6.3 KiB。注意小配置同时降低了队列容量和 `kMaxAo`，3040 B 的差值不是队列槽位单独贡献的。AO 缩减的 8 B 被下一个对象前的链接对齐填充抵消，没有减少镜像的 `.bss`。

## 4. 栈水位

Renode 运行结果：

| 镜像 | 任务 | 历史最小剩余 | 栈容量 | 估计最大使用 |
|---|---|---:|---:|---:|
| baseline | boot | 478 字 | 512 字 | 34 字（136 B） |
| coact | boot | 478 字 | 512 字 | 34 字（136 B） |
| coact | dispatcher | 978 字 | 1024 字 | 46 字（184 B） |

读这张表要先弄清单位：`uxTaskGetStackHighWaterMark()` 返回以字为单位的历史最小剩余栈空间，本目标每字 4 B。Dispatcher 剩余 3912 B，不是只剩 184 B。早期文档把它误读为已用空间，由此得出的"栈接近下限"和建议预留 5–6 KiB 都没有依据，已更正。

填充扫描不是精确的最坏栈分析，夹具也没有覆盖完整产品动作链。因此保留 4096 B，不根据浅调用链的水位缩栈；产品定容需结合静态栈分析、深层 HSM、抢占和故障路径。

## 5. 对外表述

可以说：

- coact 的 Flash/RAM 成本有界且可配置：默认约 +8.8 KiB Flash、+9.3 KiB RAM，小配置约 +7.9 KiB / +6.3 KiB。
- 没有堆、异常、RTTI、动态注册表或隐藏线程；线程、队列、事件池都是静态对象。
- 关闭准入策略时 `NoAdmission` 编译为空，快照环默认 0 槽，不占诊断存储。

不应说：

- "使用 coact 不会导致固件增大"。它会增加约 8–9 KiB 代码和 6–10 KiB RAM。
- "资源消耗可以忽略"。Dispatcher 栈和 Staging 是主要成本，必须按产品预算配置。
- "和 C 一样大"。C 的数字目前是估算，见第 7 节。

## 6. 复现

```bash
test/renode/footprint.sh
```

脚本输出三张镜像的 `arm-none-eabi-size`、最大 `.bss` 符号，并在 Renode 中运行 `baseline` 与两个 coact 镜像，打印栈高水位。

## 7. 如果改用 C 实现（预估，非实测）

等价功能的 C 实现大约增加 5–7 KiB Flash，RAM 与 coact 基本同量级（6–10 KiB）。语言不是主要成本来源；要显著缩小体积，应当削减功能或容量。

| 档位 | 内容 | 预估 Flash 增量 | 预估 RAM 增量 |
|---|---|---:|---:|
| 等价 C 实现 | 单 Dispatcher、事件池、优先级队列、HSM 表、PAL 封装 | +5–7 KiB | +6–10 KiB |
| 极简 C 实现 | 1 个任务 + 1 个环形队列 + `switch` 状态机，无 AO 注册表/熔断器/监控 | +2–3.5 KiB | +4–5 KiB |

### 7.1 与 C 方案的差额（预估）

| 对比对象 | coact 多出的 Flash | coact 多出的 RAM | 说明 |
|---|---:|---:|---|
| 等价功能 C | +1–2 KiB（小配置 + LTO）；默认约 +2–3 KiB | 0–1 KiB | C 版同样保留队列、栈和监控时，差额主要来自通用装配和故障路径 |
| 极简 C | +4–6 KiB | +2–4 KiB | 极简 C 没有 AO 注册表、熔断、准入和同等监控，属于功能差异 |

早期讨论中的"约 +1 KiB Flash、+0.5–1 KiB RAM"取的是等价 C 的乐观下沿。按现有区间，Flash 应表述为 +1–2 KiB，RAM 不应给出单点值：若 C 版完整实现监控和熔断，其 RAM 可能接近 coact，也可能因实现方式不同而更高或更低。coact 的最优组合已落在等价 C 估算区间的上沿；相对极简 C 的差额则主要是功能差异，不能归因于语言。

估算依据：

- coact 此前实测 Flash 增量为 9004 B。等价 C 版可省去模板实例化、通用装配和少量重复内联，预计省 30–40%，即落在 5–7 KiB。
- RAM 的主要项是 Dispatcher 栈（4 KiB）和 Staging/Runtime（默认约 4.3 KiB），C 版同样需要这些数据结构，预计只省 5–10%。
- coact 已使用 `-fno-exceptions -fno-rtti`，热路径没有虚函数，也没有堆；9 KiB 主要是实际逻辑，不是 C++ 语言开销。
- C 版的代价是失去 `static_assert`、RAII 回滚、强类型句柄和编译期容量检查，事件所有权与句柄配对只能靠约定和人工检查。

要把估算变成结论，需用同一工具链和链接脚本构建一个 C 参考镜像（可按"极简 C 实现"档位写），复用 `test/renode/footprint.sh` 的同一套内核、启动代码和编译选项，再按最终 ELF 的 `.data + .bss` 核算。上表不应作为实测证据引用。

## 8. 优化当前 C++17 实现

已经落地的三项优化（LTO、Config 裁剪、32 位 Staging 时间戳）把增量从 +8.8 KiB Flash / +9.3 KiB RAM 降到 **+7.9 KiB Flash / +6.3 KiB RAM**。其余代码级优化仍是估算，没有计入这个结果。

### 8.1 此前优化的实测记录

以下是成员布局调整前的历史记录；当前镜像及布局变化见第 2、9 节。

`COACT_FOOTPRINT_LTO=1 test/renode/footprint.sh` 给 C++ 翻译单元加 `-flto`，内核 C 文件保持非 LTO，避免 freestanding 链接丢掉 `memset`。

| 镜像 | text | data | bss | 相对 baseline text |
|---|---:|---:|---:|---:|
| coact（默认，LTO） | 15016 | 12 | 12608 | +8392 |
| coact_small（LTO） | 14760 | 12 | 9568 | +8136 |

| 措施 | 实测 Flash | 实测 RAM | 风险 |
|---|---:|---:|---|
| Staging 时间戳 64 位降到 32 位 | −60 B | −896 B | 低，1 ms 老化精度不变 |
| Config 容量降到 High 8 / Normal 16 / Low 32 | −752 B | −3040 B | 低 |
| LTO | −612 B（默认）/ −116 B（小配置） | 0 | 低 |
| 三项叠加 | **−928 B** | **−3936 B** | 低 |

优化后仍通过 Renode 运行：baseline、coact、coact_small 都打印 `PASS`，当时记录的 Dispatcher 栈高水位为 976/1024 字，含义为剩余 3904 B，不是已使用 3904 B。

### 8.2 尚未实施的估算

| 措施 | 预估 Flash | 预估 RAM | 风险 |
|---|---:|---:|---|
| 去掉未使用的 Monitor / Breaker 计数 | −0.3–0.8 KiB | −0.1–0.3 KiB | 低，需要配置开关 |
| 静态 AO 入口替代虚表分派 | −0.2–0.4 KiB | 0 | 中，需改装配方式 |
| 消除剩余的 64 位除法 | −0.2–0.5 KiB | 0 | 中，需改时间域并验证回绕 |

依据与限制：

- 反汇编中仍有 `__udivmoddi4`（720 B），但至少一部分来自夹具的 64 位十进制输出（`put_u64`），不是 coact 运行时代码；只有产品镜像去掉全部 64 位除法后才可能拿到这部分收益，当前未实测。
- RAM 的主要分配项是 Dispatcher 栈（4 KiB）和 Staging。栈水位表示剩余空间，不能把当前分配量当成最小需求；继续压缩前仍须覆盖具体动作链和故障路径。
- `COACT_ENABLE_LTO=ON` 已加入 CMake，供产品构建复用同一优化；默认关闭，避免拖慢测试构建。

即使全部落地，C++17 版仍会保留静态断言、RAII 回滚、强类型句柄等收益；与 C 的体积差距会缩小到约 0.5–2 KiB，而不是数量级差异。

### 8.3 模板实例化与通用装配还能省多少

- 单 Config、单 PAL 的产品镜像里，模板只实例化一次；跨翻译单元的重复已由 LTO 合并（默认配置实测 −620 B）。单 TU 固件没有可再合并的重复实例。
- 多 TU 产品可用 `extern template` / 显式实例化收敛重复实例，预估 −0.2–0.6 KiB；这是一项构建结构调整，当前单 TU 镜像无法验证收益。
- 冷路径 `noinline` 需要逐函数判断。实测 `-fno-inline-functions-called-once` 反而让 coact 增加 244 B，不能作为通用开关。
- `-fipa-icf` 与现有 `-Os` + LTO 的结果完全相同，说明相同代码折叠已经启用。
- 去掉未使用的 Monitor/Breaker 是剩下的主要代码项：预估 −0.3–0.8 KiB Flash，RAM 收益随 `kMaxAo` 增大。

C++17 本身并不贵：`constexpr` 表直接进 `.rodata`、无启动初始化；`enum class` 可指定 `uint8_t`；`std::array`、`Span`、`string_view` 只是指针加长度；`static_assert`、`if constexpr` 零运行时；32 位 `std::atomic` 映射到 LDREX/STREX。真正昂贵的是异常、RTTI、`iostream`、`shared_ptr`、`std::function` 和热路径虚函数，这些在 coact 中都已禁用或避开。

## 9. 保持容量与同步语义的布局优化

这一轮只重排 `Hsm` 和 `Ao` 的私有成员：HSM 把两个表指针相邻放置，AO 把字节状态相邻放置，避免在 `PendingCounter` 前后重复填充。不使用 `packed`，不改变字段类型、原子操作、内存序、队列容量、事件池容量、监控内容或栈大小。HSM 已通过指针引用共享只读表，无须增加新的共享机制。

### 9.1 本轮对照结果

使用 `arm-none-eabi-g++ 10.3.1`、Cortex-M4、`-Os`、同一 FreeRTOS 和链接脚本，修改前后重新构建并在 Renode 中运行：

| 项目 | 修改前 | 修改后 | 变化 |
|---|---:|---:|---:|
| HSM 实例 | 20 B | 16 B | −4 B |
| 夹具 AO 实例（含 HSM） | 56 B | 48 B | −8 B |
| 默认镜像 text | 15628 B | 15620 B | −8 B |
| 小配置镜像 text | 14876 B | 14868 B | −8 B |
| 默认镜像 data / bss | 12 / 12608 B | 12 / 12608 B | 不变 |
| 小配置镜像 data / bss | 12 / 9568 B | 12 / 9568 B | 不变 |

AO 的 8 B 缩减已经包含 HSM 的 4 B，不能相加。夹具中 AO 后的 Runtime 要求 32 B 对齐，AO 缩减后该间隙由 8 B 增至 16 B，抵消了对象缩减。因此本轮只能声称降低了对象存储需求，不能声称当前整镜像 RAM 已下降。多个 AO 连续存放时可以累计对象收益，产品仍须按最终 ELF 核算。

本轮 LTO 镜像的 text 分别为 15004 B、14748 B，data / bss 与非 LTO 相同。

### 9.2 安全性与性能核验

- host：60/60 项通过，包含新增的 AO 初始化、pending、lease 和未处理事件计数隔离回归。
- ASan/UBSan：HSM 与静态生命周期两项测试通过。
- Renode：准入 231/231、FreeRTOS PAL 32/32、故障路径 8/8；footprint 的基线、默认和小配置在普通及 LTO 构建下均打印 `PASS`。
- 目标端编译期约束固定本夹具的 HSM 为 16 B、AO 为 48 B；host 同时检查 HSM 布局上限。
- 独立 ARM 对照探针中，HSM dispatch 静态指令数保持 55，AO 直接分派保持 43，转换执行保持 172；这些函数的编译器静态栈用量分别保持 40 B、16 B、40 B。footprint 中 Dispatcher 历史最小剩余栈保持 978 字。

静态指令数不是执行周期或产品 WCET，栈用量也是各函数的局部值，不能当成调用链总量。当前证据未发现功能、安全机制或分派开销退化；未测量真实硅片的最坏时延，不能据此承诺所有产品场景的性能相同。

私有布局改变不保证二进制 ABI 兼容。集成时须重新编译所有使用相关头文件的模块，不得混用新旧对象文件；不改变公开的状态表聚合初始化顺序。
