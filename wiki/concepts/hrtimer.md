---
title: hrtimer（高精度定时器）
category: concepts
tags: [linux, 内核, 定时器, hrtimer, 红黑树]
aliases: [高精度定时器, ktime_t, hrtimer_start, hrtimer_cancel]
relationships:
  - target: "[[concepts/linux-tick-and-hz]]"
    type: extends
  - target: "[[concepts/clocksource-and-clockevent]]"
    type: uses
  - target: "[[concepts/kernel-timer-wheel]]"
    type: related_to
source_dir: Linux 操作系统/Linux 时钟系统
source_files: [Linux 高精度定时器 hrtimer.md, Linux 定时器.md]
summary: hrtimer 用 per-CPU 红黑树 + ktime_t 纳秒精度取代 jiffies 粒度，直接编程 clockevent 单次中断；代价是更高的开销，适合几百微秒级以下，毫秒级以上应交回 timer_list。
provenance:
  extracted: 0.60
  inferred: 0.34
  ambiguous: 0.06
base_confidence: 0.44
lifecycle: draft
lifecycle_changed: 2026-12-08
tier: supporting
created: 2026-12-08
updated: 2026-12-08
---

# hrtimer（高精度定时器）

内核有两套定时器，分界线是"精度是否受 HZ 限制"。`timer_list` 挂在时间轮上，只能精确到 jiffies 粒度；hrtimer 换了一套完全不同的实现——用红黑树按纳秒排序，然后直接命令硬件"在某一个纳秒叫醒我"。两者的差别不是参数调整，而是数据结构、触发源和开销模型的整体替换。

## 核心观点

- **精度问题的根源是 jiffies**：jiffies 只在 tick 中断里推进，所以任何短于 1/HZ 的时间间隔都无法表达。hrtimer 不依赖 tick 计数，改用 `ktime_t`（64 位纳秒）作为唯一时间单位，精度上限由硬件时钟决定。
- **两种定时器是两种数据结构问题**：`timer_list` 用分级时间轮（按 `expires - jiffies` 分槽），适合"大量定时器、粗粒度"；hrtimer 用红黑树（按绝对到期时间排序），适合"需要随时取最小值的精确排序"。前者 O(1) 插入但扫描成本随槽位累积，后者 O(log N) 插入换 O(1) 取最早。 ^[inferred]
- **触发方式从"被动等 tick"变成"主动编程硬件"**：插入新定时器后，若它比已知的 `expires_next` 更早，就调用 `tick_program_event()` 让 clockevent 设备在该时刻产生**一次**中断；中断里处理完到期者再编程下一次。这条链的终点是 [[concepts/clocksource-and-clockevent]] 的 `set_next_event()`。
- **精度是买来的，价签是开销**：树操作、频繁重编程时钟硬件、以及大量定时器同时到期时的中断堆积，都是 `timer_list` 不会付的成本。 ^[inferred]
- **不存在"越精确越好"**：几十毫秒到秒级的需求用 hrtimer 属于纯粹的性能浪费；反过来，亚毫秒需求也别指望调 HZ。
- **它是 NO_HZ 的前提而非结果**：既然要停掉周期 tick，就必须能"精确编程下一次唤醒"——这件事只有 hrtimer 做得到。 ^[inferred]

## 关键细节

### 内核自己列出的四类消费者

hrtimer 源码里有一段注释直接说明了它服务谁（`Linux 定时器.md` 引用）：

```
 *  These timers are currently used for:
 *   - itimers
 *   - POSIX timers
 *   - nanosleep
 *   - precise in-kernel timing
```

四项里**三项是用户态 API**（`itimers`、POSIX timers、`nanosleep`），只有最后一项是内核内部用途。这解释了 hrtimer 存在的重心：它不是给内核自己图方便，而是为了兑现系统调用层对精度的承诺。具体链条见 [[concepts/posix-timers-and-itimer]]。 ^[inferred]

### 与时间轮的结构对比

| 维度 | `timer_list`（时间轮） | hrtimer（红黑树） |
|---|---|---|
| 时间表示 | `unsigned long expires`（jiffies） | `ktime_t`（64 位纳秒） |
| 排序方式 | 按 `expires - jiffies` 落槽 | 按绝对到期时间全序 |
| 取下一个到期 | 扫描当前槽链表 | 取树最左节点，O(1) |
| 插入 / 删除 | O(1) 入链 | O(log N) |
| 触发源 | tick 中断 → `TIMER_SOFTIRQ` | clockevent 单次中断 |
| 回调上下文 | 软中断（不可睡眠） | 硬中断，或 `_SOFT` 基座的软中断 |
| 32 位回绕 | 需 `time_after()` 系列宏 | 不受影响（64 位纳秒） |

### 三个时间基座

每个 CPU 的 `hrtimer_cpu_base` 同时维护多棵树，分别对应不同的 `clock_id`：

- `CLOCK_MONOTONIC`：单调递增，不受系统时间调整影响，睡眠/超时的默认基座
- `CLOCK_REALTIME`：墙上时间，会因 NTP step 或手动改钟跳变
- `CLOCK_BOOTTIME`：包含 suspend 时长，`CLOCK_MONOTONIC` 不含
- `CLOCK_TAI`：国际原子时

每个基座各有硬、软（`_SOFT`）两份，共 8 个。选错基座的后果很具体：把超时挂在 `CLOCK_REALTIME` 上，一次 NTP 校正就能让定时器提前触发或延后很久。

### 一个容易忽略的语义修正

POSIX 的「相对时间」请求（`CLOCK_REALTIME` + `HRTIMER_MODE_REL`，例如 `nanosleep(10ms)`）在内核里会被**改判成 `CLOCK_MONOTONIC`**。否则每次系统时间跳变都会污染相对延时的语义。这说明"用哪个 clock base"不完全由调用者说了算。

### 选择判据

| 场景 | 选择 | 理由 |
|---|---|---|
| `nanosleep` / `clock_nanosleep` / 高精度 POSIX timer | hrtimer | 用户态精度契约要求 ns |
| 音频周期唤醒（1–2 ms 填缓冲） | hrtimer | 抖动会直接变成爆音 |
| 网络协议几百 µs 的 ACK 超时 | hrtimer | 亚 jiffy |
| 驱动 500 µs 轮询 | hrtimer | 亚 jiffy |
| `tick_sched_timer`（周期 tick 本身） | hrtimer | NO_HZ 下要能精确停/启 |
| 几十 ms 到秒级的延时任务（如 200 ms 重传） | `timer_list` | hrtimer 是"不必要的性能浪费" |
| 只要读"现在几点" | `sched_clock()` / clocksource | 不需要排队，直读计数器 |

`sched_clock()` 只解决"读现在"，不能排未来事件，所以它不是 hrtimer 的替代品——三者在能力上是互补而非竞争。

### 可观测性

- `/proc/timer_list` 会列出活动定时器，含 hrtimer 树的内容（依赖内核配置）
- `dmesg` 中 `Switched to high resolution mode on CPU N` 是切到高精度模式的标志 ^[inferred]
- `/sys/devices/system/clocksource/clocksource0/current_clocksource` 确认底层时钟源是否为 TSC ^[inferred]

### 常见误区

- **"用了 hrtimer 就一定高精度"**：若 `hrtimer_hres_active()` 为假（未切高精度模式），hrtimer 会退化成按 jiffy 检查的低分辨率路径。
- **"hrtimer 回调可以睡眠"**：硬基座回调运行在硬中断上下文，绝对不能睡眠；需要睡眠逻辑要用 `_SOFT` 基座并转 workqueue。
- **"hrtimer_cancel 一定成功"**：回调正在跑时它只能等，不能强杀；`hrtimer_try_to_cancel()` 返回 `-1` 就是这个信号。

## 未解问题

- `hang_detected` 的检测与恢复路径：谁置位、置位后系统如何自我修复，现有来源只提到标志本身。
- `CONFIG_HIGH_RES_TIMERS=n` 时 hrtimer 的完整退化行为（精度、开销、与 `timer_list` 的边界是否模糊）未覆盖。
- broadcast 场景：CPU 进入深度 C-state 后本地 clockevent 关闭，hrtimer 如何与 broadcast 设备协作维持高精度——与 [[concepts/clocksource-and-clockevent]] 的缺口同源。
- 虚拟化下 Guest 的 hrtimer 精度（kvm-clock 与 TSC 死线、`MSR_IA32_TSC_DEADLINE` 的单次触发语义）无来源。

## 来源

- [[summaries/linux-hrtimer]] — 源码级拆解（红黑树、`__run_hrtimer`、reprogram、cancel 语义）
- [[summaries/linux-timers]] — 四类消费者的源码注释、用户态调用链，以及与时间轮的层次对照
- [[concepts/kernel-timer-wheel]] — 对照的另一套实现
- [[concepts/posix-timers-and-itimer]] — 三个用户态消费者的具体 API
- [[concepts/linux-tick-and-hz]] — hrtimer 要取代的那套心跳
- [[concepts/clocksource-and-clockevent]] — 被 hrtimer 编程的硬件抽象
- 原始文档：`raw/sources/Linux 操作系统/Linux 时钟系统/Linux 高精度定时器 hrtimer.md`
- 原始文档：`raw/sources/Linux 操作系统/Linux 时钟系统/Linux 定时器.md`
