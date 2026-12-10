---
title: 用户态定时器 API（alarm / sleep / itimer / POSIX timer）
category: concepts
tags: [linux, 用户态, 定时器, posix, 信号]
aliases: [alarm, sleep, setitimer, itimer, POSIX timer, timer_create]
relationships:
  - target: "[[concepts/hrtimer]]"
    type: uses
  - target: "[[concepts/linux-tick-and-hz]]"
    type: related_to
  - target: "[[concepts/timer-implementation-structures]]"
    type: related_to
  - target: "[[summaries/linux-timers]]"
    type: derived_from
source_dir: Linux 操作系统/Linux 时钟系统
source_files: [Linux 定时器.md]
summary: alarm 只是 setitimer(ITIMER_REAL) 的薄壳，sleep 是 alarm 加一个 SIGALRM handler，usleep/nanosleep 最终落到 hrtimer；三者共用 SIGALRM 因而互斥，POSIX timer 用多实例/线程通知/纳秒三项改进取代 itimer。
provenance:
  extracted: 0.72
  inferred: 0.24
  ambiguous: 0.04
base_confidence: 0.44
lifecycle: draft
lifecycle_changed: 2026-12-08
tier: supporting
created: 2026-12-08
updated: 2026-12-08
---

# 用户态定时器 API（alarm / sleep / itimer / POSIX timer）

用户态"等一段时间"这一件事，Linux 上有四代接口：`alarm`/`sleep`（秒级、信号驱动）、`setitimer`（微秒、三种时间域）、`nanosleep`（纳秒、无信号）、POSIX timer（多实例、可起线程）。它们看起来是四个独立的 API，实际上**共用一条极短的实现链**，而且前三代之间还因为 SIGALRM 而互相排斥。

理解这条链的价值在于：排障时"进程莫名收到 SIGALRM"、"sleep 被提前唤醒"、"定时器在高负载下少触发了几次"这几类问题，答案几乎都在这条链的某一环上。

## 核心观点

- **`alarm` 不是独立实现**：glibc 里它直接转 `__setitimer(ITIMER_REAL, &new, &old)`。`unsigned int alarm(unsigned int seconds)` 返回 0（此前无定时器）或旧定时器的剩余秒数，默认动作是**终止进程**。
- **`sleep` 是 `alarm` 的特化**：原文的原话是「sleep 就是对 alarm 的特化」——注册 `SIGALRM` handler（`act.sa_handler = sleep_handler`、`act.sa_flags = 0`）后调 `alarm()`，handler 负责把进程唤醒。因此 `sleep` 的符号是 `weak_alias(__sleep, sleep)`，签名上看不出它依赖信号。 ^[inferred]
- **`usleep` 有两条实现**：glibc 版本把微秒拆成 `timespec` 后调 `__nanosleep`；BSD 版本用 `__select(0, NULL, NULL, NULL, &delay)` 拿 `select` 当延时器。后者是历史包袱，不是推荐做法。
- **整条链的终点是 hrtimer**：`nanosleep` → 内核 `nanosleep` 系统调用 → hrtimer。所以"用户态定时器的精度上限"其实由内核高精度定时器决定，见 [[concepts/hrtimer]]。
- **SIGALRM 是硬约束**：`alarm`、`sleep` 系列、`ITIMER_REAL` 全部基于 SIGALRM 触发，**不能同时使用**。原文明确写死了这条限制。
- **POSIX timer 的三项改进正对 itimer 的三个痛点**：每进程多个定时器、通知方式可选信号或线程、纳秒而非微秒。

## 关键细节

### 四代 API 对照

| API | 时间粒度 | 通知方式 | 每进程实例数 | 自动重装 | 状态 |
|---|---|---|---|---|---|
| `alarm()` | 秒 | SIGALRM | 1（与 `ITIMER_REAL` 共用） | 否 | 可用 |
| `sleep()` | 秒 | SIGALRM（内部注册） | 同上 | 否 | 可用 |
| `usleep()` | 微秒 | 无（阻塞） | 不限 | — | POSIX.1-2008 弃用 |
| `getitimer`/`setitimer` | 微秒（理论） | 信号（`ITIMER_REAL`→SIGALRM） | 每种类型 1 个 | 是（`it_interval`） | POSIX.1-2008 弃用 |
| `nanosleep()` | 纳秒 | 无（阻塞，可被信号中断） | 不限 | — | 推荐 |
| POSIX timer | 纳秒 | SIGEV_SIGNAL / SIGEV_THREAD / SIGEV_NONE | 不限 | 是（`it_interval`） | 推荐 |

### sleep 系列的实现链

```
sleep(s)
  └─ sigaction(SIGALRM, sleep_handler)      // 临时接管 SIGALRM
       └─ alarm(s)
            └─ __setitimer(ITIMER_REAL, &new, &old)
                 └─ 内核 itimer（2.6.16+ 建在 hrtimer 上）

usleep(us)  [glibc]
  └─ struct timespec { tv_sec = us/1000000, tv_nsec = (us%1000000)*1000 }
       └─ __nanosleep(&ts, NULL)
            └─ 内核 nanosleep → hrtimer

usleep(us)  [BSD]
  └─ struct timeval { tv_usec = us }
       └─ __select(0, NULL, NULL, NULL, &delay)
```

`sleep` 用 `sigaction` 而不是 `signal` 的细节有意义：`act.sa_flags = 0` 意味着**不自动重启被中断的系统调用**，且它会保存/恢复原有 handler（`act.sa_mask = oset`）。这也是"`sleep` 之后原来的 SIGALRM 处理没了"这类问题的来源。 ^[inferred]

### itimer 的三种时间域

| 类型 | 递减依据 | 到期信号 | 用途 |
|---|---|---|---|
| `ITIMER_REAL` | 真实流逝时间 | `SIGALRM` | 通用超时 |
| `ITIMER_VIRT` | 进程用户态 CPU 时间 | `SIGVTALRM` | 用户态 CPU 配额 |
| `ITIMER_PROF` | 用户态 + 内核态 CPU 时间 | `SIGPROF` | profiling |

`struct itimerval` 由两个 `struct timeval` 组成：`it_value`（下一次到期倒计时）与 `it_interval`（到期后自动重装的间隔，为 0 则只触发一次）。

**已知缺陷**：高负载下 `ITIMER_REAL` 可能在上一个信号尚未递送到用户态时就再次到期，导致第二个信号**直接丢失**——不是排队，是消失。信号作为"通知"天然不计数，这决定了 itimer 不适合做需要"一次不漏"的周期性任务。 ^[inferred]

`alarm()` 是 `ITIMER_REAL` 的低精度、不重复特化：秒级、一次性。因此 `alarm` 与 `setitimer(ITIMER_REAL)` **在同一进程内不能共存**——它们操作的是同一份内核状态。

### POSIX timer

API 与语义：

- `timer_create(clockid, &sigevent, &timerid)` → `timer_settime(timerid, flags, &itimerspec, &old)` → `timer_gettime` / `timer_getoverrun` / `timer_delete`
- `struct itimerspec { struct timespec it_interval; struct timespec it_value; }`
- 到期时内核执行 `it_value = it_interval`（自动重装）；`it_interval == 0` 表示一次性定时器，跑完回到未启动状态。
- `flags` 含 `TIMER_ABSTIME`（值为 1）时，`it_value` 被解释为**绝对时刻**而非相对延时。
- 钟类型六种：`CLOCK_REALTIME`、`CLOCK_MONOTONIC`、`CLOCK_PROCESS_CPUTIME_ID`、`CLOCK_THREAD_CPUTIME_ID`，以及 `CLOCK_REALTIME_HR` / `CLOCK_MONOTONIC_HR`。

通知方式：

| `sigev_notify` | 行为 |
|---|---|
| `SIGEV_NONE` | 不发通知，只能靠 `timer_gettime` 轮询 |
| `SIGEV_SIGNAL` | 发信号；`sigevent` 传 NULL 时退化为默认信号（`CLOCK_REALTIME` → SIGALRM） |
| `SIGEV_THREAD` | 到期时起一个线程执行 `sigev_notify_function` |

多个定时器共用一个信号时，`sigaction` 的 `sa_flags` **必须**带 `SA_SIGINFO`，否则无法从 `sigev_value` 分辨是哪一个定时器到期——这是最常见的接线错误。 ^[inferred]

### timer_getoverrun：错过的次数

1 ms 的定时器实际跑了 10 ms，`timer_getoverrun()` 返回 **9**（错过 9 次，加上本次共 10 次）。返回值上限为 `DELAYTIMER_MAX`；传入非法 `timerid` 返回 -1 并置 `EINVAL`。

这与 itimer 的"信号丢失"是同一个现象，区别在于 POSIX timer **把丢失次数变成了可查询的数字**——这本身就是设计上的进步。 ^[inferred]

### glibc 如何伪造 SIGEV_THREAD

内核在定时器到期时运行在中断上下文，**没有创建线程的能力**。glibc 用三层接力模拟出这个语义：

1. `pthread_once(&__helper_once, __start_helper_thread)`：全局只建一个辅助线程
2. 注册一个普通 POSIX 定时器，通知方式 `SIGEV_SIGNAL | SIGEV_THREAD_ID`，信号为 `SIGTIMER`，`sigev_value` 携带用户的回调指针
3. 内核把 `SIGTIMER` 定向发给辅助线程；辅助线程 `pthread_create()` 出真正的线程，在其中调用用户的 handler

代价是每次到期多一次线程创建，且所有 `SIGEV_THREAD` 定时器共享同一个辅助线程作为入口。这对"到期后要立刻做低延迟工作"的场景是实质性的负担。 ^[inferred]

## 常见陷阱

- **`sleep` 与 `alarm` 混用**：两者都动 `ITIMER_REAL`，后设的会覆盖先设的。
- **在库里调 `sleep`**：`sleep` 会临时接管 SIGALRM handler，若调用方已经注册了自己的 handler，双方互相覆盖。
- **以为 `setitimer` 是微秒精度就可靠**：理论微秒，实际受 tick 与调度延迟支配；真正需要精度就得走 `nanosleep`/POSIX timer（即 hrtimer）。
- **`SIGEV_THREAD` 用在信号处理函数里**：POSIX timer 的回调是普通线程上下文（可睡眠），但 `SIGEV_SIGNAL` 的回调不是，两者约束完全不同。

## 未解问题

- `CLOCK_*_HR` 两个 clockid 在 glibc/内核中的实际可用性与历史状态，本来源未给出验证方法。 ^[ambiguous]
- `setitimer` 在 2.6.16 切到 hrtimer 之后，"微秒精度"的实际达成率与 `CONFIG_HIGH_RES_TIMERS=n` 时的退化行为未覆盖。
- `timerfd_*` 与 POSIX timer 的关系（同为 hrtimer 消费者，但 fd 可 poll）来源未涉及。
- `ITIMER_PROF` 在 cgroup/虚拟化下 CPU 时间的归属口径。

## 来源

- [[summaries/linux-timers]] — 原始长文蒸馏（含 glibc 源码片段与 C 测试程序）
- [[concepts/hrtimer]] — 整条链的终点实现
- [[concepts/linux-tick-and-hz]] — 与内核节拍的边界
- [[concepts/timer-implementation-structures]] — 应用层自研定时器的结构选择
- 原始文档：`raw/sources/Linux 操作系统/Linux 时钟系统/Linux 定时器.md`
