# coact 文档导读

coact 是一个跑在单核 MCU 上的 C++17 事件框架：任务和中断把事件提交进来，由唯一一条派发线程按固定规则交给各个功能模块处理，模块的行为用层次状态机描述。目标平台是 RT-Thread 和 FreeRTOS，同一套头文件也能在 Linux / Windows 主机上编译运行，用于测试。

如果只想先把代码跑起来，仓库根目录的 [README_zh.md](../README_zh.md) 有快速开始命令和最小示例，不需要先读完这里的任何一篇。

## 阅读路径

按你的目的选一条路走，不必按文件名顺序读。

**第一次接触，想知道这是什么、为什么用：**

1. [../README_zh.md](../README_zh.md)：项目全貌和快速开始。
2. [coact_hld_zh.md](coact_hld_zh.md)：概要设计，总体架构、事件生命周期与可靠性设计。
3. [blogs/16-why-use-coact.md](blogs/16-why-use-coact.md)：它解决什么问题，代价是什么。
4. [why_cpp17_embedded_zh.md](why_cpp17_embedded_zh.md)：MCU 上为什么敢用 C++17。
5. [example_isp_pipeline_design_zh.md](example_isp_pipeline_design_zh.md)：一个完整示例怎么组织业务、怎么处理故障。

**评估要不要在项目里采用：**

1. [coact_value_assessment_zh.md](coact_value_assessment_zh.md)：价值、成本、适用与不适用。
2. [coact_freertos_footprint_zh.md](coact_freertos_footprint_zh.md)：Flash / RAM 实测记录。
3. [cpp17_necessity_zh.md](cpp17_necessity_zh.md)：与等价 C 实现逐条对比。
4. [coact-safety-hardening-design.md](coact-safety-hardening-design.md)：安全加固的设计与边界。

**准备写代码或移植平台：**

1. [coact_hld_zh.md](coact_hld_zh.md)：概要设计，先建立架构全貌。
2. [interface_contract.md](interface_contract.md)：模块边界、公开签名、所有权规则。
3. [cpp_coding_conventions_zh.md](cpp_coding_conventions_zh.md)：编码约定与禁用设施。
4. [design_freertos_pal_zh.md](design_freertos_pal_zh.md)：FreeRTOS 平台层设计。
5. [design_nand_shared_access_zh.md](design_nand_shared_access_zh.md)：多模块共享 NAND 的访问设计。

## 术语速查

文档里反复出现的几个词，先在这里混个脸熟，详细定义见 [cpp17_necessity_zh.md](cpp17_necessity_zh.md) 的术语表。

| 术语 | 一句话解释 |
|---|---|
| AO（主动对象） | 一个带自己状态机的功能模块，同一时刻只允许一条执行路径推进它 |
| HSM（层次状态机） | 状态可以有父子关系，子状态处理不了的事件交给父状态 |
| Coordinator（协调器） | 统一提交入口：检查准入、选分区、返回结果码 |
| Dispatcher（派发线程） | 唯一的调度线程，从队列取事件并驱动 AO |
| Staging（暂存区） | High / Normal / Low 三个定容队列，容量编译期定死 |
| Admission（准入） | 事件被接受前的检查，比如最小提交间隔、单 AO 积压上限 |
| Breaker（熔断） | 过载时逐级降级、满足条件后受控恢复的状态机，每个 AO 一份 |
| PAL（平台抽象层） | 线程、临界区、时钟等 OS 能力的薄封装，换平台只换这一层 |
| 直发 | 任务提交的事件不排队，在提交方调用栈里直接处理完 |
| 执行租约 | AO 的独占执行权，直发和排队派发共用，保证模块不被并发推进 |

## 全部文档

| 文档 | 内容 |
|---|---|
| [why_cpp17_embedded_zh.md](why_cpp17_embedded_zh.md) | 为什么用 C++17：成本、收益、使用边界 |
| [cpp17_necessity_zh.md](cpp17_necessity_zh.md) | C++17 与 C 的能力差异、成本与使用边界，含术语表 |
| [coact_value_assessment_zh.md](coact_value_assessment_zh.md) | 组件价值评估：值不值、适合谁 |
| [coact_freertos_footprint_zh.md](coact_freertos_footprint_zh.md) | FreeRTOS 目标上的体积与 RAM 实测 |
| [coact_hld_zh.md](coact_hld_zh.md) | 概要设计：总体架构、事件生命周期、可靠性与监督链 |
| [interface_contract.md](interface_contract.md) | 接口契约：模块边界、签名、语义、不变量 |
| [cpp_coding_conventions_zh.md](cpp_coding_conventions_zh.md) | C++ 编码约定 |
| [coact-safety-hardening-design.md](coact-safety-hardening-design.md) | 安全加固设计 |
| [design_freertos_pal_zh.md](design_freertos_pal_zh.md) | FreeRTOS PAL 设计 |
| [design_isp_pipeline_heartbeat_zh.md](design_isp_pipeline_heartbeat_zh.md) | ISP 流水线心跳设计 |
| [design_nand_shared_access_zh.md](design_nand_shared_access_zh.md) | NAND 共享访问设计 |
| [example_isp_pipeline_design_zh.md](example_isp_pipeline_design_zh.md) | ISP 流水线示例设计说明 |
| [isp_pipeline_document_editing_guide_zh.md](isp_pipeline_document_editing_guide_zh.md) | 上一篇示例文档的编辑约定 |
| [coact_compact_logging_zh.md](coact_compact_logging_zh.md) | 编码日志与集中输出 |
| [hotpath_profiling_zh.md](hotpath_profiling_zh.md) | 热点性能测试过程（火焰图） |

## 博客与讲稿

`blogs/` 下是面向外部读者的系列文章，可以独立阅读：

| 文章 | 主题 |
|---|---|
| [blogs/11-crtp-skeleton-hooks-static-polymorphism.md](blogs/11-crtp-skeleton-hooks-static-polymorphism.md) | CRTP、骨架与钩子、静态多态 |
| [blogs/12-crtp-principle.md](blogs/12-crtp-principle.md) | CRTP 原理 |
| [blogs/13-zero-copy.md](blogs/13-zero-copy.md) | 零拷贝 |
| [blogs/14-heartbeat-necessity.md](blogs/14-heartbeat-necessity.md) | 心跳为什么必要 |
| [blogs/15-request-lifecycle-and-safety-boundary.md](blogs/15-request-lifecycle-and-safety-boundary.md) | 请求生命周期与安全边界 |
| [blogs/16-why-use-coact.md](blogs/16-why-use-coact.md) | 为什么用 coact |
| [blogs/17-zero-copy-value.md](blogs/17-zero-copy-value.md) | 零拷贝的价值 |

另有三篇讲稿：《C++编译期多态：用模板替代虚函数》《现代 C++17 相比 C 的不可替代优势》《现代C++嵌入式消息总线的回调优化》。

《一文快速弄懂零拷贝原理》是收藏的外部参考文章（CSDN 剪藏，配图在 `images/`），不属于 coact 文档，保留原样。
