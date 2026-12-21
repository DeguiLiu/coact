# 热点性能测试过程（火焰图）

想知道 coact 的 CPU 时间花在哪里，常规做法是 perf 加火焰图。但开发机上没有 perf 和 root 权限，于是用"穷人采样器"代替：SIGPROF 定时器加 `backtrace` 采集调用栈，自己折叠成火焰图。工具是 `src/core/bench_hotpath.cpp` 和 `tools/flamegraph_svg.py`，用 `--cores 1 --tick-hz 100` 复现 RT-Thread 单核 100 Hz 的多线程场景。

## 1. 构造持续热路径负载

负载要持续跑数秒，采样器才有样本可采。两种派发机制隔离成独立 mode，避免相互干扰：

- `--mode staged`：2 个非 direct AO（Normal + High）加 2 个 producer，覆盖 submit、staging、Dispatcher、`Ao::dispatch`、action、event_gc 全链路。
- `--mode direct`：1 个 direct-eligible AO 加 1 个 producer，覆盖 M1 线程内直派。

## 2. 采集调用栈

采样器的工作方式：

1. SIGPROF 间隔定时器（默认 1000 Hz，`--hz` 可调到 100 Hz）只在进程占用 CPU 时触发。
2. 信号处理器里用 `backtrace()` 把被中断线程的调用栈写入环形缓冲（16384 槽）。
3. 退出时用 `dladdr` 加 `__cxa_demangle` 符号化，按 root 到 leaf 折叠并去重计数。

## 3. 复现单核 100 Hz 场景

- `--cores 1`：`sched_setaffinity` 把整个进程钉到 CPU 0（线程继承亲和性），producer 与 Dispatcher 单核抢占，模拟 RT-Thread 单核调度。
- `--tick-hz 100`：单调时钟按 10 ms 量化（Posix PAL 的 `set_tick_hz` 仿真钩子），匹配 RT-Thread 100 Hz tick 的时间粒度。

## 4. 生成火焰图

```sh
cmake --build build_bench --target bench_hotpath
./build_bench/src/core/bench_hotpath --mode staged --cores 1 --tick-hz 100 \
    --hz 1000 --seconds 5 --sample out.folded
python3 tools/flamegraph_svg.py out.folded out.svg "coact staged 1c/100Hz"
```

读图方法：横轴条宽是函数累计样本占比（CPU 占用），自宽条向上就是调用链。

## 5. 结果与优化落点

单核 100 Hz staged（`-O2`）下，condvar 唤醒加等待约 31%，`clock_gettime` 约 14%；多核下 EventPool 的 `std::mutex` 约 47%。

据此落地的优化：Dispatcher 仅在 idle 时唤醒（signal 调用减少 28%）、队列 cell 按 32 字节对齐、EventPool 改为无锁 indexed tagged-CAS free-list（设计文档 6.4 节的原子倾向，复用 newosp `data_dispatcher.hpp` 的索引加 ABA-tag 模式，TSan 无数据竞争）。

无锁池实测（RelWithDebInfo，100 核）：

- direct 模式吞吐 +13%（15.4M 到 17.4M ev/s）：未竞争时 CAS alloc 优于 mutex。
- staged 模式聚合吞吐 -12 到 -15%（0.90 到 1.22M，对比 mutex 版 1.38M ev/s）：单个共享 `free_head` 原子同时被多生产者 alloc 和单消费者 reclaim 锤击，cache-line ping-pong 比短临界区 mutex 更贵。多核 staged 要追回损失，需要多头或批量回收；单核 RT-Thread 目标上池锁本来不是热点，此改动偏向中性。
- 池锁（`pthread_mutex_*`）帧已从多核热点 top 中消失。

## 局限

- Debug 构建会虚高框架占比，结论以 `-O2` 为准。
- `backtrace` 需要 `-g -fno-omit-frame-pointer -rdynamic`。
