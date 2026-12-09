---
title: hrtimer 使用与取消规范
category: skills
tags: [linux, 内核, 定时器, hrtimer, 实操]
aliases: [hrtimer 用法, hrtimer_start, hrtimer_cancel 用法]
relationships:
  - target: "[[concepts/hrtimer]]"
    type: uses
source_dir: Linux 操作系统/Linux 时钟系统
source_files: [Linux 高精度定时器 hrtimer.md]
summary: 写一个 hrtimer 定时器的骨架（init/setup→start→回调→cancel），以及上下文选择、cancel 返回值三态、重编程丢失等五个高频坑。
provenance:
  extracted: 0.45
  inferred: 0.50
  ambiguous: 0.05
base_confidence: 0.44
lifecycle: draft
lifecycle_changed: 2026-12-08
tier: supporting
created: 2026-12-08
updated: 2026-12-08
---

# hrtimer 使用与取消规范

`timer_list` 的骨架解决"每隔 N 毫秒做点事"，hrtimer 解决"在 300 微秒之后，精确地叫醒我"。代价是初始化更繁琐、上下文约束更硬、取消必须处理"回调正在跑"这一态。本页给出可照抄的骨架与踩坑清单。

## 前置条件

- 内核头文件 `<linux/hrtimer.h>`、`<linux/ktime.h>`，以及 `CONFIG_HIGH_RES_TIMERS=y`（否则退化为低分辨率路径，精度掉回 jiffies 级） ^[inferred]
- 明确回调的执行上下文：默认硬中断上下文，**不能睡眠**；需要睡眠逻辑就加 `HRTIMER_MODE_SOFT` 转软中断，再把耗时工作丢给 workqueue
- 明确时间基座：睡眠/超时用 `CLOCK_MONOTONIC`；只有确实要绑墙上时间才用 `CLOCK_REALTIME`（注意相对时间的 `CLOCK_REALTIME` 会被内核改判成 `CLOCK_MONOTONIC`）

## 步骤

### 1. 定义定时器与私有结构

```c
struct my_dev {
    struct hrtimer timer;      // 嵌入，便于 container_of 反推
    ktime_t period;
    int count;
};
```

### 2. 初始化

```c
hrtimer_init(&dev->timer, CLOCK_MONOTONIC, HRTIMER_MODE_REL);
dev->timer.function = my_hrtimer_fn;
dev->period = ktime_set(0, 500 * NSEC_PER_USEC);   // 500 µs
```

较新内核提供 `hrtimer_setup(&dev->timer, my_hrtimer_fn, CLOCK_MONOTONIC, HRTIMER_MODE_REL)` 一步完成，返回值为 `struct hrtimer *` ^[ambiguous]（不同版本签名有差异，以目标内核头文件为准）。

### 3. 启动

```c
hrtimer_start(&dev->timer, dev->period, HRTIMER_MODE_REL);
```

`hrtimer_start()` 内部会 `ktime_add_safe(now, period)` 转成绝对时间、按需迁移 CPU、并可能触发 `tick_program_event()` 重编程硬件。

### 4. 回调（默认硬中断上下文）

```c
static enum hrtimer_restart my_hrtimer_fn(struct hrtimer *t)
{
    struct my_dev *d = container_of(t, struct my_dev, timer);

    /* 这里不能睡眠、不能拿可能睡眠的锁 */
    d->count++;

    if (need_more)
        return HRTIMER_RESTART;      // 框架负责按原 period 续期
    return HRTIMER_NORESTART;        // 不再续期，框架不再入树
}
```

返回 `HRTIMER_RESTART` 时，`__run_hrtimer()` 会在回调结束后把定时器重新排上；返回 `HRTIMER_NORESTART` 就到此为止。

### 5. 取消与销毁

```c
static void __exit my_exit(void)
{
    hrtimer_cancel(&dev->timer);   // 会等到回调退出
    kfree(dev);                    // 之后才能释放
}
```

`hrtimer_cancel()` 是循环调用 `hrtimer_try_to_cancel()`，遇到 `-1`（回调正在跑）就等，直到返回值 ≥ 0。

## 常见问题

| 症状 | 原因 | 处理 |
|---|---|---|
| 卸载后 panic / use-after-free | 只用 `hrtimer_try_to_cancel()` 且没检查 `-1` | 用 `hrtimer_cancel()`，它在回调执行时会等待 |
| `BUG: scheduling while atomic` | 在默认（硬中断）基座的回调里 `msleep`/`mutex_lock`/`kmalloc(GFP_KERNEL)` | 加 `HRTIMER_MODE_SOFT`，或把工作转 workqueue |
| 定时器莫名延后很久 | `expires_next` 与实际硬件闹钟不一致（删除了最早的定时器但没重编程），撞上 `hang_detected` 场景 | 依赖内核的重编程逻辑；自己频繁启停定时器时尤其注意 ^[inferred] |
| 精度只有毫秒级 | `CONFIG_HIGH_RES_TIMERS=n`，或未切到高精度模式 | 确认配置与 `dmesg` 中的 high resolution mode 提示 |
| 改了系统时间后定时器乱跳 | 用了 `CLOCK_REALTIME` 的绝对时间 | 改用 `CLOCK_MONOTONIC` |
| 回调里 `hrtimer_start()` 自己后再次入树 | 未检查 `HRTIMER_STATE_ENQUEUED` | 框架已处理；自写封装时注意别重复入树 ^[inferred] |
| 大量定时器同时到期导致卡顿 | 同一纳秒的定时器过多，中断/回调堆积 | 打散到期时间、合并周期任务、毫秒级以上改用 `timer_list` |

## 进阶用法

- **周期定时器**：回调返回 `HRTIMER_RESTART`，或用 `hrtimer_forward()` 手动推进 `expires` 后返回 `HRTIMER_RESTART`
- **软基座**：`HRTIMER_MODE_SOFT` 或 `HRTIMER_MODE_REL_SOFT`，回调在 `HRTIMER_SOFTIRQ` 中执行，仍不可睡眠但可减少硬中断占用
- **精度容忍度**：`hrtimer_start_range_ns()` 允许给一个松弛区间，让内核把唤醒合并到相邻事件，省电 ^[inferred]
- **别拿它做秒级任务**：几十毫秒到秒级一律 `timer_list`，见 [[skills/linux-kernel-timer-template]]
- **观测**：`/proc/timer_list` 查看活动定时器（依赖配置）；`trace-cmd`/`ftrace` 跟踪 `hrtimer_*` 事件 ^[inferred]

## 来源

- [[summaries/linux-hrtimer]] — 源文的启动、执行、取消三段源码
- [[concepts/hrtimer]] — 红黑树、重编程、上下文语义
- [[skills/linux-kernel-timer-template]] — 对照的 `timer_list` 骨架
- 原始文档：`raw/sources/Linux 操作系统/Linux 时钟系统/Linux 高精度定时器 hrtimer.md`
