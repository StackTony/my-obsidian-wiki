---
title: Linux 定时器全景（内核时钟系统 → 用户态 API → 应用层结构）
category: summaries
tags: [linux, 内核, 定时器, posix, 时间轮]
aliases: [Linux 定时器, alarm, setitimer, POSIX 定时器]
source_dir: Linux 操作系统/Linux 时钟系统
source_files: [Linux 定时器.md]
summary: 一篇贯通三层的中文长文：内核侧从 tick+时间轮 到 2.6.16 的 hrtimer；用户态侧 alarm/sleep/usleep/itimer/POSIX timer 的 glibc 落地与 SIGALRM 互斥约束；应用层自研定时器的小根堆与多级时间轮（含水表级联成本）。
provenance:
  extracted: 0.70
  inferred: 0.25
  ambiguous: 0.05
base_confidence: 0.44
lifecycle: draft
lifecycle_changed: 2026-12-08
tier: supporting
created: 2026-12-08
updated: 2026-12-08
---

# Linux 定时器全景（内核时钟系统 → 用户态 API → 应用层结构）

原文是一条自上而下的线索：先讲内核怎么维持"时间在走"（tick + 时间轮，2.6.16 后加 hrtimer），再讲进程怎么向上要一个定时器（`alarm`/`sleep`/`itimer`/POSIX timer），最后讲业务代码为什么往往还得自己造一个（小根堆、时间轮）。三层之间不是并列关系，而是**同一条调用链的不同深度**——每一层的精度上限和失败模式都由下一层决定。

内核侧的大部分内容本 vault 已有（`linux-tick-and-hz`、`kernel-timer-wheel`、`hrtimer` 三页覆盖），真正的增量和本次蒸馏的重心在第二、三层。

## 核心观点

- **2.6.16 是分水岭**：之前只有基于周期 tick 的多级时间轮，软件定时器精度被钉死在毫秒级；之后引入 hrtimer——红黑树排序 + 事件触发 + 纳秒量级，同时解决了"精度低"和"与其它内核模块耦合过重"两个缺陷。
- **hrtimer 并不取代 tick**：高精度模式下仍需要一个周期心跳来驱动调度与时间记账，内核的做法是**造一个模拟 tick 的 hrtimer**（`tick_sched_timer`），于是原有的低精度时间轮系统和调度器得以原样保留。这是"新旧并存"能成立的关键设计。
- **两个抽象撑起整个硬件层**：clocksource 设备（RTC/TSC/HPET/ACPI PM-Timer/PIT）负责"读出现在几点"，clockevent 设备负责"在某时刻打断我"（支持单次或周期）。
- **用户态的一串 API 全是同一个东西的不同包装**：`alarm` 是 `setitimer(ITIMER_REAL)` 的薄壳，`sleep` 是 `alarm` 加一个 SIGALRM handler，`usleep` 落到 `nanosleep`，`nanosleep` 落到内核 hrtimer。链条的每一层都只是换单位、换接口形状。
- **SIGALRM 是共享资源，因此互斥**：`alarm`、`sleep` 系列、`ITIMER_REAL` 全部靠 SIGALRM 触发，**不能同时使用**。这是一条硬约束，不是建议。 ^[inferred]（原文直接陈述，推断部分在于"因此 POSIX timer 的设计动机之一就是绕开它"）
- **POSIX timer 的三个改进正对着 itimer 的三个痛点**：每进程可持有多个定时器（而非每种类型一个）、可用自定义信号或直接起线程通知（而非死绑 SIGALRM）、纳秒而非微秒。
- **业务代码自研定时器的两个正统结构**：小根堆（取最早到期 O(1)、插入 O(lg n)，"最常用"）和多级时间轮（空间随跨度增长的问题用分级解决，但引入级联成本）。

## 关键细节

### 内核侧：从时间轮到 hrtimer 的过渡

- 启动时读硬件时钟源初始化系统时间，`HZ` 决定 clockevent 的配置与 tick 中断的开启。
- 作者机器 `CONFIG_HZ=250`，所以一个 tick 是 **4 ms**——这就是低精度定时器的精度天花板。
- hrtimer 的工作方式：把硬件下一次中断编程到红黑树中**最早到期**的那个定时器；该中断到来、处理完到期者后，再取出新的最早者重新编程。这条"编程—中断—再编程"的循环是 one-shot 模式的核心。 ^[inferred]
- 内核源码注释里列出的 hrtimer 消费者（原文引用）：`itimers`、`POSIX timers`、`nanosleep`、`precise in-kernel timing`——**四个消费者里三个是用户态 API**，说明 hrtimer 存在的意义大半在系统调用侧。

### 用户态：sleep 系列的实现链

| API | 实际路径 | 精度 | 备注 |
|---|---|---|---|
| `alarm(seconds)` | glibc 转 `__setitimer(ITIMER_REAL, …)` | 秒 | 返回旧值剩余秒数；默认动作是终止进程 |
| `sleep(seconds)` | `alarm()` + 注册 `SIGALRM` handler | 秒 | 原文结论：「sleep 就是对 alarm 的特化」 |
| `usleep(usec)`（glibc） | 组装 `timespec` 后 `__nanosleep()` | 微秒 | glibc 内部做 usec→sec/nsec 换算 |
| `usleep(usec)`（BSD） | `__select(0, NULL, NULL, NULL, &delay)` | 微秒 | 用 `select` 当延时器，是历史包袱 |
| `nanosleep()` | 内核 `nanosleep` → hrtimer | 纳秒 | 精度契约由 hrtimer 兑现 |

`sleep` 的实现细节值得记：它设置 `act.sa_handler = sleep_handler`、`act.sa_flags = 0`，并通过 `weak_alias(__sleep, sleep)` 暴露符号——**光看 `sleep` 的签名看不出它依赖信号**，这是排查"为什么进程被 SIGALRM 打断"时的盲点。 ^[inferred]

### itimer：三种时间域 + 一个官方 BUG

- `struct itimerval { struct timeval it_interval; struct timeval it_value; }`，到期发信号并**自动按 `it_interval` 重置**。
- 三种类型各自在不同的时间域里递减：`ITIMER_REAL`（真实时间）、`ITIMER_PROF`（用户+系统 CPU 时间）、`ITIMER_VIRT`（仅用户态 CPU 时间）。
- 2.6.16 之前建在内核时间轮上（`add_timer`/`del_timer`/`init_timer`），之后改到 hrtimer 上——**同一套 API 换了底座**。
- **已知缺陷**：高负载下 `ITIMER_REAL` 可能在上一个信号还没递送到用户态时就已经再次到期，第二个信号直接丢失。这是"信号即通知"范式的固有缺口，不是 bug 修不修的问题。 ^[inferred]
- 每进程每种类型只能有一个实例；POSIX.1-2008 已将其标记为**弃用**（obsolescent）。
- `alarm` 与 `ITIMER_REAL` 是同一份内核状态的两个入口，因此**同一进程内不能共存**。

### POSIX timer：itimer 的正统替代

- API：`timer_create` / `timer_settime` / `timer_gettime` / `timer_getoverrun` / `timer_delete`，时间结构 `itimerspec`（含 `it_interval` + `it_value`）。
- **语义要点**：到期时内核把 `it_interval` 赋给 `it_value` 完成自动重装；`it_interval == 0` 表示这是一次性定时器，跑完 `it_value` 回到未启动状态。
- 六种 clock：`CLOCK_REALTIME`、`CLOCK_MONOTONIC`、`CLOCK_PROCESS_CPUTIME_ID`、`CLOCK_THREAD_CPUTIME_ID`，以及两个高精度变体 `CLOCK_REALTIME_HR` / `CLOCK_MONOTONIC_HR`。
- 通知方式由 `struct sigevent.sigev_notify` 决定：`SIGEV_NONE`（只置标志轮询）、`SIGEV_SIGNAL`（发信号）、`SIGEV_THREAD`（起线程）。`sigevent` 传 NULL 时退化为默认信号（`CLOCK_REALTIME` 对应 SIGALRM）。
- `TIMER_ABSTIME` 标志把 `it_value` 的解释从"相对多久之后"改为"绝对到某时刻"——与 `clock_nanosleep` 的同名标志语义一致。 ^[inferred]
- 多个定时器共用一个信号时必须给 `sigaction.sa_flags` 加 `SA_SIGINFO`，才能从 `sigev_value` 分辨是哪一个到期。
- `timer_getoverrun()` 报告"错过了多少次"：1 ms 的定时器实际跑了 10 ms，返回 **9**；超过 `DELAYTIMER_MAX` 则截断；参数非法返回 -1 并置 `EINVAL`。
- `timer_delete()` 成功返回 0，失败返回 -1 + `EINVAL`。

### glibc 如何伪造 SIGEV_THREAD

这是全文最有信息量的一段：**内核在定时器到期时无法创建线程**（中断上下文里没有这个能力）。glibc 的分层方案是：

1. `pthread_once(&__helper_once, __start_helper_thread)` 保证全局只有一个辅助线程；
2. 起一个**普通的 POSIX 定时器**，通知方式设成 `SIGEV_SIGNAL | SIGEV_THREAD_ID`，让内核把信号定向发给那个辅助线程；
3. 信号是 `SIGTIMER`，`sigev_value` 里携带用户的回调函数指针；
4. 辅助线程收到信号后 `pthread_create()` 出真正的线程，在新线程里调用用户的 handler。

于是「定时器到期 → 一个新线程开始跑你的函数」这个 POSIX 语义，是靠一个常驻辅助线程 + 一次线程创建模拟出来的。 ^[inferred]（原文陈述机制，此处补充的推断是"因此 SIGEV_THREAD 的延迟包含一次线程创建开销"）

### 应用层：为什么还要自己造

原文给的动机很实用：itimer 每种类型只有一个、SIGALRM 与 `alarm`/`sleep` 冲突、业务代码里信号不可控（谁都能 `signal()` 覆盖你的 handler）。POSIX timer 大体够用，但在需要海量定时器（每连接一个超时）时，系统调用与内核对象开销仍然太高。

- **小根堆**：堆顶即最早到期，事件驱动系统可以一直睡到堆顶时刻，周期系统每次只查堆顶；到期后重新堆化再查。插入 **O(lg n)**，全部到期时处理 **O(n lg n)**。原文称其为「最常用的一种实现定时器的方式」。
- **单级时间轮**：槽数组，每槽挂一条定时器链表，指针走到哪一槽就整槽到期。精度与跨度的换算：1 ms 精度下 2^10 槽 = 1 s、2^20 槽 ≈ 17.476 min；1 s 精度下 2^10 槽 ≈ 17 min、2^20 槽 ≈ 12 天。**空间随跨度线性增长**，所以长跨度必须分级。
- **ACE 变体**：槽号 = `(触发时间 >> 分辨率位数) & (槽数 - 1)`，每槽用 `multimap` 而非链表，插入降到 O(lg n)，但最坏到期退化成 O(n lg n)（n = 该槽内定时器数）。
- **多级时间轮**：原文用水表比喻——每级基数不同，低级的槽代表基础精度，上一级的槽代表低级转一整圈的总跨度。内核旧实现是 5 级，各级槽数 8/6/6/6/6，可表达 2^32 个 tick；tick 精度 10 ms 时跨度约 **497 天**。 ^[ambiguous]（原文这句"从低级到高级分别为 8,6,6,6,6"与其乘积式 `2^6·2^6·2^6·2^6·2^8` 顺序不自洽，此处按乘积式理解）
- **调度与级联**：每个 tick 只把 tv1 的槽指针 +1 并处理该槽整条链表——因为最近的到期一定在 tv1 里。当某一级走到自己范围之外，就**级联（cascade）**到上一级的槽 +1，递归进行。原文点明的极限情况：所有级同时级联时 tv2–tv5 的 `hlist_head[0]` 都会变动，「在定时数量比较大的情况下，会是一个比较耗时的处理流程」。

## 未解问题

- 原文的 5 级时间轮是旧内核（`tvec_base`）形态；本 vault 的 [[concepts/kernel-timer-wheel]] 记录 4.15 后改为 8 级 × 64 槽 + bitmap，两套实现的级联成本不可直接换算。
- `ITIMER_PROF` / `ITIMER_VIRT` 在 cgroup 与虚拟化环境下的 CPU 时间归属口径，原文未涉及。
- `CLOCK_*_HR` 这两类 clockid 在 glibc 与内核中的实际可用性存疑（原文未给出验证方式）。^[ambiguous]
- 应用层结构只讨论了小根堆与时间轮，没有覆盖 libevent/libuv 的"最小堆 + 缓存时间"、Netty 的 HashedWheelTimer 等工程变体。

## 来源

- 原始文档：`raw/sources/Linux 操作系统/Linux 时钟系统/Linux 定时器.md`
- [[concepts/posix-timers-and-itimer]] — 用户态定时器 API 的整合页
- [[concepts/timer-implementation-structures]] — 应用层小根堆与时间轮
- [[concepts/kernel-timer-wheel]] — 内核侧时间轮（本页级联描述的另一套实现）
- [[concepts/linux-tick-and-hz]] — tick/HZ 基础
- [[concepts/hrtimer]] — 整条用户态链的终点
