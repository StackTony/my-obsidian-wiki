---
title: 协程实现机制
category: concepts
tags: [协程, 用户态, 上下文切换, epoll, 并发]
aliases: [协程, coroutine, 用户态线程, 有栈协程, 协作式调度]
source_dir: Linux 操作系统/Linux 进程管理
source_files: [协程.md]
summary: 协程是用户态并发机制而非内核对象：靠 create/yield/resume 三原语 + 汇编 switch 在单线程内实现并发，底层仍是 epoll，因此它是 reactor 的用户态封装而非替代品。
provenance:
  extracted: 0.66
  inferred: 0.30
  ambiguous: 0.04
base_confidence: 0.44
lifecycle: draft
lifecycle_changed: 2026-12-02
tier: supporting
created: 2026-12-02
updated: 2026-12-02
relationships:
  - target: "[[concepts/linux-task-types]]"
    type: related_to
  - target: "[[concepts/linux-io-models]]"
    type: uses
  - target: "[[concepts/linux-process-scheduling]]"
    type: related_to
  - target: "[[concepts/red-black-tree]]"
    type: uses
---

# 协程实现机制

协程不是内核概念。Linux 内核里没有 `coroutine` 这个词——它没有任何对应的 `task_struct`、没有进程描述符、也不进 runqueue。它是一套**完全跑在用户态的并发机制**，由语言运行时或第三方库自己实现调度。

## 概述

把协程和内核线程放在一起看，差别只有一个维度：**谁掌握调度权**。内核线程的切换必须陷入内核，由 `schedule()` 选中下一个 `task_struct` 并保存/恢复 `cpu_context`；协程的切换在用户态直接改寄存器完成，内核全程不知情。这一个差别同时带来了协程的全部优势和全部限制。

## 核心观点

### 协程不是「更轻的线程」，是「另一种模型」

| 维度 | 内核线程 / 进程 | 协程 |
|------|----------------|------|
| 在内核里有没有身份 | 有，是 `task_struct` | **没有**，内核不可见 |
| 调度者 | 内核调度器（CFS / RT） | 用户态自写调度器 |
| 切换方式 | 陷阱 → `switch_to` → 保存 `cpu_context` | 用户态 `switch`（汇编/setjmp/ucontext） |
| 切换成本 | 需特权级转换、TLB/缓存影响 | 仅寄存器保存恢复，成本低一个量级 |
| 抢占 | 抢占式（时间片到即换） | **协作式**，必须主动 yield |
| 并行度 | 可多核并行 | 单个线程内并发，**不并行** |

关键结论：协程只买到「切换便宜」和「单线程内无竞态」，**买不到并行**。要压满多核，仍然得开多个线程、每个线程跑一个协程调度器（即 M:N 模型）。^[inferred]

### 与内核调度的关系：不是替代，是分层

协程调度器与内核调度器是**两层**，不是二选一：内核负责把 CPU 分给若干个线程（每个线程可能承载成千上万个协程），用户态调度器再在自己这个线程里把 CPU 细分给协程。因此协程把「调度粒度」从毫秒级压到微秒级，但**长尾延迟仍受内核调度约束**。^[inferred]

这也解释了为什么协程无法解决 CPU 密集问题——一个协程死循环，同线程内所有协程全部饿死，因为没有抢占。 ^[inferred]

### 底层仍是 epoll：性能上限是 reactor

源文最诚实的一句结论：**协程的底层还是使用 epoll 等 I/O 多路复用器，性能上只能趋近 reactor。**

也就是说协程不产生新的 I/O 能力，它只是把 reactor 模式的回调地狱改写成了同步顺序代码。`epoll_ctl(ADD/DEL)` 保证任一时刻一个 `sockfd` 只属于一个协程上下文，这既是并发安全的手段，也说明 I/O 事件的所有权仍是 epoll 在管。详见 [[concepts/linux-io-models]] 中 epoll 的红黑树 + 就绪链表实现。

### 与红黑树的关系

手写调度器通常用**红黑树**管理 `sleep` 与 `wait` 两个集合（按超时时间 / 事件键排序），与 CFS 用红黑树按 `vruntime` 排序是同一类做法。见 [[concepts/red-black-tree]]。

## 关键细节

### 三个原语

1. **create** — 分配独立栈（大小决定可承受的调用深度，需按预期调优避免溢出）、填上下文结构、设入口函数 `void *(*func)(void*)`、分配唯一 ID、入就绪队列（通常 FIFO 尾插）。
2. **yield** — 协作式让出。保存寄存器与栈指针，切到「最近一次 resume 本协程的那个协程」——这条调用链是协作式调度的核心不变量。
3. **resume** — 恢复目标协程的寄存器与栈，精确跳回上次 yield 之后的位置。

resume/yield 被称作「可逆过程的原子操作」：可逆性 = 成对出现；原子性 = 切换过程不可被打断（靠禁中断、锁等实现），否则上下文会撕裂。 ^[inferred]

### switch 的实现三选一

- `setjmp`/`longjmp`：C 标准库，非局部跳转。**不会释放资源、不执行析构函数** → 泄漏与未定义行为。
- `ucontext`：POSIX 的 `getcontext`/`setcontext`/`makecontext`/`swapcontext`，更安全灵活，但标准漂移、现代已被取代。
- 汇编：直接操作寄存器，最高效，内核任务调度器也是这么干的。X86-64 下 16 个通用寄存器 + `eip`；`__switch` 把 `rsp`/`rbp`/返回地址/`rbx`/`r12`–`r15` 写入源上下文的固定偏移，再从目标上下文恢复，末尾 `ret` 借恢复出的栈顶返回地址跳转。

**`goto` 做不到这件事**——它不能跨函数边界，更不能换栈。

### 协程对象的构成

ID、上下文（PC / SP / 寄存器）、入口函数、状态（`READY` / `RUNNING` / `BLOCKED` / `SUSPENDED` / `DEAD`）、独立栈、返回值、状态集合（就绪队列 + 等待队列 + 睡眠队列，队列和红黑树混用）、调度器。

调度器侧持有 epoll 实例（`poller_fd`）、`eventfd`、`epoll_event` 数组，以及 `ready` 队列与 `sleeping` / `waiting` 两棵树。

## 未解问题

- 有栈协程 vs 无栈协程（Go 的 goroutine 早期分段栈 / 后来的连续栈，C++20 的无栈）在切换成本与实现复杂度上的取舍，源文未涉及。 ^[inferred]
- 协程与 io_uring 结合后，「底层仍是 epoll」的结论是否失效？io_uring 把异步下沉到内核，可能真正突破 reactor 上限。 ^[ambiguous]
- 用户态调度器多线程化（work-stealing）后，协程跨线程迁移时的内存序与 `sockfd` 所有权如何保证，是 epoll 独占性设计的一个缺口。 ^[inferred]

## 来源

- [[summaries/coroutine-principles]] — 协程原理原文蒸馏（create/yield/resume、switch 三实现、结构体定义）
- [[concepts/linux-task-types]] — 内核侧的进程/线程/内核线程三分，作为对照面
- [[concepts/linux-process-scheduling]] — 内核调度器视角的上下文切换与 runqueue
- [[concepts/linux-io-models]] — epoll 与多路复用，协程的底层依赖
- [[concepts/red-black-tree]] — 调度器状态集合与 CFS 的共用数据结构
