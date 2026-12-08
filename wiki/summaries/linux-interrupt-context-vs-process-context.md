---
title: Linux 中断上下文与进程上下文
category: summaries
tags: [linux, 内核, 中断, 上下文, 锁]
aliases: [中断上下文, 进程上下文, interrupt context, process context]
relationships:
  - target: "[[concepts/linux-interrupt-system]]"
    type: extends
  - target: "[[concepts/linux-lock-mechanisms]]"
    type: related_to
  - target: "[[skills/linux-lock-selection]]"
    type: related_to
  - target: "[[summaries/linux-softirq-detail]]"
    type: related_to
  - target: "[[concepts/linux-task-types]]"
    type: related_to
source_dir: Linux 操作系统/Linux 中断系统
source_files: [Linux 中断上下文和进程上下文.md]
summary: 两张上下文的判定标准与 API 白名单：进程上下文有 task_struct 可睡眠，中断上下文不属于任何进程只能自旋；并点明 softirq/tasklet 属中断上下文而 workqueue 属进程上下文这一高频混淆点。
provenance:
  extracted: 0.80
  inferred: 0.15
  ambiguous: 0.05
base_confidence: 0.59
lifecycle: draft
lifecycle_changed: 2026-11-28
tier: supporting
created: 2026-11-28
updated: 2026-11-30
---

# Linux 中断上下文与进程上下文

一份 1 KB 的速记，价值不在篇幅而在**判定标准 + 白名单**：给一段内核代码，先问"它属于哪个上下文"，答案直接决定哪些 API 合法。核心一句话——**进程上下文有 `task_struct`、可以让出 CPU；中断上下文不属于任何进程、一旦让出就再也回不来**。

## 概述

| | 进程上下文 | 中断上下文 |
|---|---|---|
| 判定依据 | 执行某个用户态/内核态进程的代码，**有 `task_struct`** | 硬件触发中断，CPU 打断当前代码去跑 handler，**不属于任何进程** |
| 能否睡眠/阻塞 | 可以 | 不可以 |
| 典型入口 | `sys_read`、驱动 `open`/`write` | 硬中断 ISR、softirq、tasklet |

## 核心观点

- **禁止清单**（拿不到就会睡眠，睡在中断上下文 = 再也醒不来）：睡眠、阻塞、`schedule()`、mutex、semaphore、rwsem。
- **允许清单**（纯忙等或原子指令，不让出 CPU）：spinlock、rwlock、bit spinlock、seqlock、MCS 锁、原子操作。
- **softirq 与 tasklet 属于中断上下文**，上述禁止/允许规则原样适用。
- **workqueue 属于进程上下文**（kworker 内核线程）——这是来源反复强调的高频踩坑点：同为"下半部"，workqueue 里可以合法睡眠，softirq/tasklet 里不行。 ^[inferred]
- 分界线不是"在不在下半部"，而是"背后有没有一个可被调度的执行实体"：有 `task_struct` → 能睡；没有 → 只能自旋。 ^[inferred]

## 关键细节

### 同 CPU 自旋死锁与解法

经典场景（来源原文）：

1. 进程上下文拿到 spinlock；
2. 此时本地中断到来，同一 CPU 转去执行 ISR；
3. ISR 尝试拿**同一把** spinlock；
4. 锁的持有者（被中断打断的那个进程）永远没有机会执行到 unlock → ISR 原地自旋 → **死锁**。

解法是在拿锁前关掉本地中断：`spin_lock_irqsave()` / `spin_lock_irq()`。

这条链只能解释"同 CPU 递归"，解释不了跨核互斥——**spinlock 提供跨 CPU 互斥，`_irqsave` 只解决同 CPU 被自己打断的问题**，两者不可互相替代 ^[inferred]。API 层级的完整选择表见 [[skills/linux-lock-selection]]。

### 与已有页面的一致性

本页与 [[concepts/linux-interrupt-system]] 已有内容高度重合（`workqueue` 在进程上下文、三种延迟机制对比表、`preempt_count` 跟踪），属于**强化型来源**而非补缺——它的增量是用"白名单"这种更贴近编码的表述，把"上下文 → 可用 API"这条推理固定下来。`preempt_count` 的位域划分两页口径不一致，已在 [[concepts/linux-interrupt-system]] 标注 ^[ambiguous]。

## 未解问题

- 来源没有给出 `in_interrupt()` / `in_atomic()` 这类**运行时判定接口**，实际写代码时如何自检上下文仍缺一环 ^[inferred]。
- ~~线程化中断（`request_threaded_irq`）的 threaded handler 算进程上下文还是中断上下文？~~ **2026-11-30 已解**：`thread_fn` 由内核为每个 IRQ 创建的内核线程执行，有 `task_struct`、`mm == NULL`，按本页判据属**进程上下文，可以睡眠** ^[inferred]。由此得到一条易混的边界：**进程上下文 ≠ 用户任务上下文**——只要背后有一个可被调度的 `task_struct` 就是进程上下文。见 [[concepts/linux-task-types]]。

## 来源

- `raw/sources/Linux 操作系统/Linux 中断系统/Linux 中断上下文和进程上下文.md`（1.05 KB 速记，2026-11-28 入库）
- [[concepts/linux-interrupt-system]] — 中断系统全景（`preempt_count`、三种延迟机制对比）
- [[skills/linux-lock-selection]] — 锁与上下文匹配的 API 选择表
- [[concepts/linux-task-types]] — 任务身份判据（`mm` 三个取值），线程化中断归属的判定依据
