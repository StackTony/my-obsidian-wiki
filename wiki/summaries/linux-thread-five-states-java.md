---
title: Java 线程五种状态（文件名与内容不符）
category: summaries
tags: [java, 线程, 状态机, 术语勘误]
aliases: [Java线程五态, 线程五种状态, Linux进程的五种状态]
relationships:
  - target: "[[concepts/linux-process-scheduling]]"
    type: contradicts
source_dir: Linux 操作系统/Linux 进程调度
source_files: [Linux 进程的五种状态.md]
summary: 文件名写的是 Linux 进程五态，内容实为 Java 的经典线程五态教学模型（新建/就绪/运行/阻塞/死亡）；本页如实记录内容并标注它不能用于 Linux TASK_* 状态，纯作术语勘误留档。
provenance:
  extracted: 0.70
  inferred: 0.10
  ambiguous: 0.20
base_confidence: 0.44
lifecycle: draft
lifecycle_changed: 2026-11-28
tier: peripheral
created: 2026-11-28
updated: 2026-11-28
---

# Java 线程五种状态（文件名与内容不符）

> ⚠️ **文件名与内容不符**：源文件在 `Linux 操作系统/Linux 进程调度/` 下、名为 `Linux 进程的五种状态.md`，但正文讲的是 **Java 线程**的五态模型，通篇没有出现 `task_struct`、`TASK_RUNNING` 或任何 Linux 内核状态常量。本页因此不并入 [[concepts/linux-process-scheduling]] 的 Linux 进程状态表，只作勘误留档。 ^[ambiguous]

## 概述

来源只有一页 CSDN 博客的抄录（`https://blog.csdn.net/kzadmxz/article/details/73437926`）配一张示意图，讲的是教科书式的**线程五态**：新建 → 就绪 → 运行 → 阻塞 → 死亡。它描述的是"线程"这一抽象的生命周期，落到 Java 上由 JVM 的 thread scheduler 负责在就绪态之间挑选。

## 核心观点

| 状态 | 进入方式 | 离开方式 |
|---|---|---|
| 新建 New | `new Thread(r)`，尚未启动 | 调用 `start()` |
| 就绪 Runnable | `start()` 返回后，等待 CPU | 被调度器选中获得 CPU |
| 运行 Running | 获得 CPU，执行 `run()` | 时间片耗尽 / 阻塞 / 结束 |
| 阻塞 Blocked | ①`sleep` ②阻塞式 I/O ③等一把被别的线程持有的锁 ④等某个触发条件 | 条件满足后回到就绪态 |
| 死亡 Dead | ①`run()` 正常退出 ②未捕获异常终止 `run()` | 终态 |

- 只有**获得 CPU 时间**才能从就绪转运行；单核机器同一时刻只有一个线程处于运行态，但可以有很多线程处于就绪态。
- 就绪态之间的选择由"Java 运行时系统的线程调度程序（thread scheduler）"完成——这是来源中唯一明确点出调度主体的地方。
- `isAlive()` 返回 true 的判据是"可运行或阻塞"，新建未启动与已死亡都返回 false。

## 关键细节

### 为什么不能当 Linux 状态用 ^[ambiguous]

- **术语层级不同**：Java 五态里的"阻塞"把 `sleep`、I/O 等待、等锁、等条件四种完全不同的内核处境合并成一个状态；Linux 恰恰要用 `TASK_INTERRUPTIBLE` / `TASK_UNINTERRUPTIBLE` / `TASK_KILLABLE` 把它们区分开——因为可不可被信号打断决定了 `kill -9` 能不能杀掉它。
- **缺少僵尸态**：Linux 的 `Z (Zombie)` 是父进程未 `wait()` 的已退出任务，Java 五态没有对应物。
- **不是 `java.lang.Thread.State`**：JDK 的枚举是 `NEW / RUNNABLE / BLOCKED / WAITING / TIMED_WAITING / TERMINATED` 六值，其中 RUNNABLE 还合并了操作系统的就绪与运行两态。来源讲的是更老的**教学五态模型**，两者不能混为一谈 ^[ambiguous]。
- 正确的 Linux 侧对照见 [[concepts/linux-process-scheduling]] 的「进程状态」小节（`R`/`D`/`T`/`Z`/`S` 与 `TASK_*` 常量的映射）。

### 处理建议

源文件的**内容本身没错，错的是归档位置与命名**。建议老板将它移到 Java 相关目录并改名（例如 `Java 线程的五种状态.md`），或直接在 raw 中删除——`raw/` 不可由 AI 改动，故此处仅记录建议。 ^[inferred]

## 未解问题

- 来源没说明五态模型对应的 JDK 版本区间，与 `Thread.State` 六值的演进关系无据可查 ^[ambiguous]。
- 配图 `Pasted image 20261118143236.png` 未一并核对，图中是否另含状态迁移箭头无法确认 ^[ambiguous]。

## 来源

- `raw/sources/Linux 操作系统/Linux 进程调度/Linux 进程的五种状态.md`（2.7 KB，2026-11-28 入库；内容为 Java 线程状态，标注 `^[ambiguous]`）
- 原文出处（纯文本，未验证）：`https://blog.csdn.net/kzadmxz/article/details/73437926`
