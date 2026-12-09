---
title: 用户态时钟与 vDSO（clock_gettime 为什么不走系统调用）
category: concepts
tags: [linux, 内核, 定时器, vdso, tsc]
aliases: [vDSO, 用户态时钟, CLOCK_MONOTONIC, TSC]
relationships:
  - target: "[[concepts/linux-tick-and-hz]]"
    type: extends
  - target: "[[concepts/clocksource-and-clockevent]]"
    type: uses
source_dir: Linux 操作系统/Linux 时钟系统
source_files: [Linux 用户态时钟与内核tick时钟区别.md]
summary: 用户态 clock_gettime 能到纳秒，不靠 tick：vDSO 把 clocksource（TSC）的换算参数映射进进程地址空间，读时间变成一次用户态内存读加乘法。
provenance:
  extracted: 0.62
  inferred: 0.30
  ambiguous: 0.08
base_confidence: 0.44
lifecycle: draft
lifecycle_changed: 2026-12-08
tier: supporting
created: 2026-12-08
updated: 2026-12-08
---

# 用户态时钟与 vDSO（clock_gettime 为什么不走系统调用）

`clock_gettime()` 能给出纳秒级时间，靠的不是内核 tick，而是 vDSO 把硬件计数器（x86 上是 TSC）的换算参数映射到进程地址空间，让"读时间"退化为一次纯用户态的内存读加固定乘法——不陷内核、不产生中断。

## 核心观点

- **精度量级差几个数量级**：tick 的精度上限由编译期 `HZ` 决定，常见 100 / 250 / 1000 Hz，即"每 1 ms 到 10 ms 才触发一次时钟中断并更新 jiffies"；"任何小于这个间隔的时间变化，单靠 tick 都无法感知"。
- **用户态时钟并不读 tick 计数**：`clock_gettime(CLOCK_MONOTONIC, ...)` 的实际精度可达纳秒或微秒级，走的是 clocksource + vDSO 这条路，与 jiffies 无关。
- **clocksource 提供时间轴**：x86 上主力是 TSC（时间戳计数器），"每纳秒都在递增"；内核在启动时标定它的频率与偏移，才能把裸计数换成时间 → [[concepts/clocksource-and-clockevent]]
- **vDSO 省掉的正是系统调用**：内核"将硬件时钟的基准参数映射到用户态进程的地址空间"，用户态"无需陷入内核态（无系统调用开销），直接在用户空间读取 CPU 的 TSC 寄存器并做简单换算"。
- **两者职责不同而非替代**：tick 是粗粒度心跳，驱动进程时间片轮转、粗粒度软件定时器、CPU 负载统计；高精度计时服务性能分析、音视频同步、高频交易与 `nanosleep`。 ^[inferred]

## 关键细节

### 三条轴的对比

| 轴 | 内核 tick | 用户态 `clock_gettime` |
|---|---|---|
| 精度 | 受 `HZ` 限制（100 Hz → 10 ms） | 纳秒 / 微秒级 |
| 底层 | 硬件定时器的周期性中断 | clocksource（TSC）+ vDSO |
| 触发方式 | 被动，中断驱动 | 主动，随用随读 |
| 单次开销 | 一条完整的中断进出路径 | 一次内存读 + 定点乘除 |

### 一次 clock_gettime 实际发生了什么

1. 进程调用 `clock_gettime(CLOCK_MONOTONIC, &ts)`，glibc 先确认 vDSO 是否可用
2. 可用则跳到 vDSO 内的实现，直接读计数器（x86 上是 `rdtsc`） ^[inferred]
3. 用映射在用户态的 mult/shift 参数把计数换算成 `timespec` 后返回 ^[inferred]

三步全在用户态完成，没有 `syscall` 指令，也没有中断参与。 ^[inferred]

### 为什么不能把 HZ 调高来代替

源文的判据很硬：如果把 tick 频率调到纳秒级，"CPU 光是处理时钟中断就会彻底卡死"。中断每次都要走保存现场 → 执行 → 恢复现场，频率越高，纯开销占比越大；而 vDSO 把"读时间"从"中断通知"改成"按需读取"，二者不是同一维度的事，不能用调 HZ 互换。

### 三类场景该找谁

| 需求 | 用什么 | 原因 |
|---|---|---|
| 进程时间片、CPU 负载统计 | tick | 粗粒度够用，全系统共享一次中断 |
| 几十 ms 到秒级的延时任务 | `timer_list` | jiffies 粒度够用，实现最便宜 |
| 亚毫秒 / 纳秒级定时 | hrtimer | ns 分辨率，红黑树 + clockevent 单次编程 |
| 只要读"现在几点" | `clock_gettime` + vDSO | 无系统调用，纳秒级 |
| 微秒级短睡 | `nanosleep` / `clock_nanosleep` | 落到 hrtimer 做高精度唤醒 |

## 未解问题

- vDSO 在 `CLOCK_REALTIME` 上的一致性维护（timekeeper 用 seqcount 更新、用户态发现变化后重读）源文未展开。
- TSC 的跨核同步问题（`constant_tsc` / `nonstop_tsc`、进程迁移后的漂移、clocksource watchdog 的降级路径）在 vault 中仍无来源。
- 非 x86 平台（ARM 的 `CNTVCT_EL0` 是否同样经 vDSO 暴露）源文未覆盖。
- `vdso=0` 启动参数与 `CONFIG_VDSO` 关闭后实测精度退化多少，缺少数据。

## 来源

- 原始文档：`raw/sources/Linux 操作系统/Linux 时钟系统/Linux 用户态时钟与内核tick时钟区别.md`（AI 汇总整理，中可信度）
- [[summaries/linux-tick-timer]] — tick 侧的全景
- [[concepts/linux-tick-and-hz]] — HZ / jiffies 与 tickless
- [[concepts/clocksource-and-clockevent]] — clocksource 与 clockevent 的硬件抽象
