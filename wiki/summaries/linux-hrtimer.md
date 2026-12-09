---
title: Linux 高精度定时器 hrtimer
category: summaries
tags: [linux, 内核, 定时器, hrtimer, 红黑树]
aliases: [hrtimer 源码分析, 高精度定时器]
relationships:
  - target: "[[concepts/hrtimer]]"
    type: related_to
  - target: "[[concepts/kernel-timer-wheel]]"
    type: contradicts
source_dir: Linux 操作系统/Linux 时钟系统
source_files: [Linux 高精度定时器 hrtimer.md]
summary: hrtimer 源码级拆解：per-CPU 红黑树按 ktime_t 排序、clockevent 单次编程、__run_hrtimer 三段解锁回调模型、reprogram 与 hang 检测、hrtimer_active 的 seqlock 无锁判定。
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

# Linux 高精度定时器 hrtimer

一句话：hrtimer 是 2.6.16 引入的高精度定时器框架，用 per-CPU 红黑树按 `ktime_t`（64 位纳秒）排序到期时间，再直接编程 clockevent 设备在"那一个纳秒"产生一次中断——把定时精度从 jiffies 的毫秒级推进到硬件允许的纳秒级。

## 核心观点

- **存在理由是 `timer_list` 的精度天花板**：jiffies 精度受 HZ 限制，"通常在 4 ms 到 10 ms 之间"，亚毫秒的超时无从表达。
- **四类刚性需求**：POSIX `nanosleep()` / `clock_nanosleep()` / 高精度 POSIX timers；音频（每 1–2 ms 唤醒填充声卡缓冲）；网络与金融的微秒级超时；以及 `NO_HZ` 必须"精确编程下一次唤醒"才能停掉周期 tick。
- **2.6.16 由 Thomas Gleixner 与 Ingo Molnar 引入**，随后成为 `nanosleep()`、`setitimer(ITIMER_REAL)`、POSIX timer 的公共后端；在 `NO_HZ` 下周期调度 tick 本身就是"一个周期性 hrtimer"。
- **统一时间表示**：全部基于 `ktime_t`（64 位纳秒），因此不存在 jiffies 的 32 位回绕问题。 ^[inferred]
- **数据结构的胜负手**：per-CPU `hrtimer_cpu_base` 用红黑树按到期时间排序，最左节点即最早到期者 → 查下一个到期 **O(1)**，插入/删除 **O(log N)**。
- **用法边界明确**：几百微秒级的场景（`nanosleep`、500 µs 轮询驱动、`tick_sched_timer`、网络 ACK 超时）该用 hrtimer；**几十毫秒到秒级（如 200 ms）用 hrtimer 是"不必要的性能浪费"**，那属于 `timer_list` 的地盘。

## 关键细节

### 与 jiffies / timer_list / sched_clock 的三方对比

| 维度 | hrtimer | jiffies + timer_list | `sched_clock()` |
|---|---|---|---|
| 分辨率 | 纳秒（受硬件限制） | 毫秒（由 HZ 决定） | 纳秒 |
| 数据结构 | 红黑树 | 分级时间轮 | 直读硬件计数器 |
| 开销 | 较高（树操作 + 频繁重编程） | 较低 | 极低 |
| 能力 | 可排未来事件 | 可排未来事件 | **只能读现在，不能排未来** |

### 机制主干

1. 每个 CPU 一个 `hrtimer_cpu_base`，内含多个 red-black tree 根（按 clock base 分组）
2. `hrtimer_start()` 把定时器按 `expires` 插入对应的树
3. 取树最左节点，与 `cpu_base->expires_next` 比较，若更早则调用 `tick_program_event()` 编程 clockevent，让硬件在那一刻产生**一次性**中断
4. 中断到来 → 遍历树上所有已到期节点 → 逐个执行回调 → 重新编程下一次事件

### 八个 base 与 `_SOFT` 变体

`enum hrtimer_base_type` 定义 8 个基座：MONOTONIC / REALTIME / BOOTTIME / TAI 四个硬基座，加各四个 `_SOFT` 变体，总数由 `HRTIMER_MAX_CLOCK_BASES` 约束。`_SOFT` 表示回调放在软中断里执行，不打断硬中断上下文。`__hrtimer_setup()` 里用 `softtimer = !!(mode & HRTIMER_MODE_SOFT)` 判定，基座下标算法是 `base = softtimer ? HRTIMER_MAX_CLOCK_BASES/2 : 0; base += hrtimer_clockid_to_base(clock_id);`。

在 `CONFIG_PREEMPT_RT` 下，未标记的定时器会被强制转成 soft——这是 RT 内核"尽量缩短硬中断临界区"的必然结果。 ^[inferred]

### `__run_hrtimer()`：为什么能在回调执行期间放锁

源文最值得看的一段。执行一个到期定时器分三段，每段之间插 `raw_write_seqcount_barrier(&base->seq)`：

1. **queued 段**：置 `base->running = timer`，`__remove_hrtimer(..., HRTIMER_STATE_INACTIVE, 0)` 把节点摘出树
2. **callback 段**：`raw_spin_unlock_irqrestore(&cpu_base->lock, flags)` 放锁并开中断，执行 `restart = fn(timer)`，再 `raw_spin_lock_irq(&cpu_base->lock)`
3. **post 段**：仅当 `restart != HRTIMER_NORESTART` 且 `!(timer->state & HRTIMER_STATE_ENQUEUED)` 才重新入树

放锁期间回调里可以调 `hrtimer_start_range_ns()` 把自己重新排上——所以第三步必须检查 `HRTIMER_STATE_ENQUEUED`，否则会二次入树破坏红黑树。而放锁之所以安全，是因为 `base->running = timer` 让其他路径知道"这个定时器正在跑、不能迁移也不能销毁"。

### `hrtimer_reprogram()` 与 hang 检测

`__hrtimer_reprogram()` 开头两道闸：`if (!hrtimer_hres_active(cpu_base) || cpu_base->hang_detected) return;`，然后 `tick_program_event(expires_next, 1)`。另外三个 bail-out 条件：`base->cpu_base != cpu_base`（定时器不在本 CPU）、`expires >= cpu_base->expires_next`（已有更早的闹钟）、`cpu_base->in_hrtirq`（正在中断处理中）。

源文给的 hang 场景很具体：T1 定在 50 ms、T2 定在 5 s。硬件已按 T1 编程；随后 T1 被删除，但**删除路径没有重新编程硬件**，设备仍会在 5 s 后才响。此时若 `hrtimer_start()` 想排一个 10 ms 后的事件，重编程的判断（`expires >= expires_next`）可能让它以为"已有更早闹钟"而跳过——系统就一直等到 5 s，表现为整体卡住。`hang_detected` 标志正是为此类"硬件闹钟与树不一致"的事故做的保险。

### `hrtimer_active()`：不能返回假阴性的无锁判定

```c
do {
    base = READ_ONCE(timer->base);
    seq = raw_read_seqcount_begin(&base->seq);
    if (timer->state != HRTIMER_STATE_INACTIVE || base->running == timer)
        return true;
} while (read_seqcount_retry(&base->seq, seq) || base != READ_ONCE(timer->base));
return false;
```

语义要求苛刻：**允许假阳性（说 active 其实已不 active，最多多等一轮），绝不允许假阴性**——假阴性意味着一路把还在跑的定时器当成已死，直接 UAF。循环条件同时检查 seqcount 是否被改写、以及 `timer->base` 是否在读取期间换了 CPU（迁移），二者任一成立就重读。

### 取消语义：`hrtimer_cancel()` 与 `hrtimer_try_to_cancel()`

`hrtimer_try_to_cancel()` 返回三态：

- `0`：`!hrtimer_active(timer)` 或回调不在跑且成功摘链 → 已取消
- `1`：定时器在跑，摘链但回调仍在执行
- `-1`：`hrtimer_callback_running(timer)` 为真，无法取消

`hrtimer_cancel()` 是 `do { ret = hrtimer_try_to_cancel(); if (ret == -1) hrtimer_cancel_wait_running(timer); } while (ret < 0);` 的循环，等到回调退出为止。源文给出的 `hrtimer_cancel_wait_running()` 函数体只有一句 `cpu_relax();` ^[ambiguous]（主线实现更像是在等 `base->running` 清空并配合 `HRTIMER_STATE_MIGRATE`，此处可能简化或对应旧版本）。

### `__hrtimer_start_range_ns()` 的三处细节

- `force_local` 启发式：已知目标就是本 CPU 时跳过 `switch_hrtimer_base()`，避免重复重编程
- `HRTIMER_MODE_REL` 会先 `ktime_add_safe(tim, base->get_time())` 转成绝对时间
- 定时器换了 CPU（`switch_hrtimer_base()`）且新 CPU 不是本核时，用 `smp_call_function_single_async(new_cpu_base->cpu, &new_cpu_base->csd)` 异步踢一下对方，`csd` 的回调是 `retrigger_next_event`
- `hrtimer_update_lowres()` 负责在低分辨率模式下把 ns 到期时间裁到 jiffies 边界

### POSIX 魔力：`CLOCK_REALTIME` + `HRTIMER_MODE_REL` 被改判

`__hrtimer_setup()` 里有一行：

```c
if (clock_id == CLOCK_REALTIME && mode & HRTIMER_MODE_REL)
    clock_id = CLOCK_MONOTONIC;
```

因为"从现在起 10 ms"这种相对请求若挂在墙上时间上，任何一次系统时间调整（NTP step、手动改钟）都会让定时器提前或延后触发；改挂单调时钟才符合 POSIX 语义。

### 低分辨率回退：`hrtimer_run_queues()`

`hrtimer_run_queues()` 由**本地定时器中断在每个 jiffy 调用一次**。若 `hrtimer_hres_active(cpu_base)` 为真，立即返回。否则走低分辨率路径：`tick_check_oneshot_change(!hrtimer_is_hres_enabled())` → 可能触发 `hrtimer_switch_to_hres()` 切到高精度模式；随后当 `!ktime_before(now, cpu_base->softirq_expires_next)` 时 `raise_timer_softirq(HRTIMER_SOFTIRQ)`，把 soft 定时器丢给软中断。

### 初始化链

- `hrtimers_prepare_cpu()` / `hrtimers_cpu_starting()`：后者把 `expires_next` 设为 `KTIME_MAX`、`online` 置 1
- `hrtimers_init()`：`open_softirq(HRTIMER_SOFTIRQ, hrtimer_run_softirq)`
- `hrtimer_update_base()`：`ktime_get_update_offsets_now(&base->clock_was_set_seq, offs_real, offs_boot, offs_tai)`
- `DEFINE_PER_CPU(struct hrtimer_cpu_base, hrtimer_bases)` 的初始化器列出全部 8 个 base，各自的 `get_time` 分别是 `ktime_get` / `ktime_get_real` / `ktime_get_boottime` / `ktime_get_clocktai`

## 未解问题

- 源文出自 CSDN 博客（代码转自 GitHub `wdfk-prog/linux-study`），函数签名与部分实现细节对应哪个内核版本未标注，`__hrtimer_setup` 这一命名与主线 `hrtimer_setup` / `hrtimer_init` 的关系需要核对。
- `hang_detected` 的检测阈值与恢复动作（`watchdog` 上报？强制重编程？）源文只提标志、未给后续路径。
- `_SOFT` 基座与 `CONFIG_PREEMPT_RT` 的交互只到"未标记即强制 soft"一句，条件编译的边界未展开。
- hrtimer 与 broadcast 设备的交互（CPU 深度 C-state 时本地 clockevent 关闭后如何维持高精度）缺失，见 [[concepts/clocksource-and-clockevent]] 的同类缺口。

## 来源

- 原始文档：`raw/sources/Linux 操作系统/Linux 时钟系统/Linux 高精度定时器 hrtimer.md`（CSDN 博客，2026-12-08 落入 raw）
- 原文出处：`https://blog.csdn.net/qq_39665253/article/details/154112326`
- 派生页面：[[concepts/hrtimer]]、[[concepts/kernel-timer-wheel]]、[[concepts/linux-tick-and-hz]]
