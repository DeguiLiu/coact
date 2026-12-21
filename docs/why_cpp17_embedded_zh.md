# 为什么 coact 用 C++17

在 MCU 上用 C++，通常先被问两个问题：固件会不会变大，会不会引入看不见的开销。coact 的做法是只用 C++17 的一个很小的子集：关闭异常和 RTTI，禁止堆，所有资源静态分配。在这个子集里，成本是可以实测的。同一 FreeRTOS 配置下，裁剪后的 coact 比等价 C 实现多约 1 到 2 KiB Flash，RAM 基本持平；换来的是容量、类型和生命周期错误在编译期就被拦下，而不是留到联调阶段。

这篇文档回答三个问题：成本有多大，换来了什么，子集的边界在哪里。逐条论证见 [cpp17_necessity_zh.md](cpp17_necessity_zh.md)，实测数据见 [coact_freertos_footprint_zh.md](coact_freertos_footprint_zh.md)。

## 成本有多大

测量基线是同一 FreeRTOS 内核、启动代码、链接脚本和 `-Os` 编译选项，只替换应用层：

| 镜像 | Flash 增量 | RAM 增量 | 说明 |
|---|---:|---:|---|
| 裸 FreeRTOS 基线 | 0 | 0 | 调度器 + 1 任务 + 1 信号量 |
| coact 默认配置 | +8.8 KiB | +9.3 KiB | Dispatcher 栈 4 KiB、Staging 4.4 KiB |
| coact 小配置 + LTO | +7.9 KiB | +6.3 KiB | 容量裁剪后，仍通过 Renode 测试 |

等价 C 实现的估算为 +5 到 7 KiB Flash、+6 到 10 KiB RAM。按同一功能口径相减，coact 小配置比 C 多 Flash 1 到 2 KiB、RAM 0 到 1 KiB。这部分差额主要来自模板实例化和通用装配，不是语言本身的开销。RAM 的大头是派发线程的栈和事件队列，C 版本同样需要，与语言无关。

## 换来了什么

C 项目里，"队列深度不能超过 16""这个句柄用完必须释放""第二个参数是优先级不是信号"这类约束只能写进注释、命名前缀和评审清单，执行靠人。C++17 把其中一部分写进类型系统，执行靠编译器。

**错误更早暴露。** `static_assert`、`constexpr` 转移表和强类型句柄把容量配错、对齐不对、状态机表接错变成编译错误。`TargetId`、`LogicalPrio`、`Expected` 这类类型让参数顺序错误和单位混用直接编译失败；忘记检查返回值会收到 `[[nodiscard]]` 告警，而不是静默吞掉失败。

**资源上限可以核算。** 配置、队列和策略都是模板参数，`enum class`、`Span` 和定容容器不引入隐藏分配或调度，RAM 上限在链接前就能算出来。

**错误路径不漏资源。** RAII 把临界区、预约回滚、句柄释放绑定到对象生命周期。函数里无论加多少个提前返回，析构都会走，不存在"新增分支忘了释放"这种缺陷。

**模块边界清楚。** 类和封装只用在模块接口上，组合优先于继承，整个框架只有 `AoBase` 保留一层受控虚调用。跨模块传递的是强类型，不是裸整数加口头约定。命名空间和重载隔离模块，底层 BSP 仍通过 C 接口连接，不需要为了用 C++ 重写驱动。

工具链不变：`arm-none-eabi-g++`、GDB、map 文件、Renode 的用法和 C 项目一样，产物仍是普通 ELF，可以继续用 `size`、`nm`、`objdump` 审计。

需要分清贵的是什么。`constexpr` 表、`enum class`、`std::array`、`Span`、`string_view`、`static_assert` 都是零或接近零的运行时开销；贵的是异常、RTTI、`iostream`、`shared_ptr`、`std::function` 和热路径虚函数，coact 把这些全部禁用。标准库只用 `std::array`、`std::atomic`、`Span`、`string_view` 和冷路径算法，分配容器一律不用。

## 模板的三种用法

coact 里的模板不是炫技，三种用法各解决一类问题：

- **函数模板与类模板**：`Hsm<Context>`、定容队列和 `Expected<V, E>` 把类型与容量放到编译期，存储后端是静态数组或内存池节点，不做动态分配。
- **模板特化**：用全特化或偏特化消除特定配置的分支。例如零槽快照环 `AdmissionSnapshotRing<0U>` 不分配记录存储，关闭功能就不占空间。硬件差异优先通过 Profile / PAL 类型参数表达，避免散落的 `#ifdef`。
- **CRTP（奇异递归模板模式）**：`examples/isp_pipeline/sensor_irsc.hpp` 的 `WorkerBase<Derived, ...>` 用编译期下转型绑定 `execute()`，不引入虚表。核心 HSM 没有硬套 CRTP，而是用模板参数绑定 `Context` 和函数指针表，达到同样的"骨架加钩子"效果。

## 使用边界

这套写法有明确的纪律，超出边界就失去成本优势：

- 异常和 RTTI 必须关闭；`new/delete`、`iostream`、`std::function`、`shared_ptr` 等带堆或间接调用的设施禁止使用。
- 只实例化产品实际使用的 Config、PAL 和策略。多翻译单元用 LTO 或显式实例化收敛重复代码；新增模板实例前先比较 `size`。
- 热路径避免虚函数、深模板递归和 64 位软件除法，用 `-Os`、栈水位和 `arm-none-eabi-size` 做门禁。
- `std::transform` 等标准算法不是禁用项，但只在纯元素变换且边界清晰时使用。它不减少 RAM；热路径仍优先显式循环，把临界区、早退和错误分支摆明在代码里。
- 第三方库和 BSP 继续用 C 接口，C++ 只负责模块边界和上层装配。

最后说清一点：C++17 不替代 MPU、OS 保护域、AUTOSAR 或功能安全认证流程。它把一部分约束前移到编译期，剩下的仍然要靠系统设计和验证。
