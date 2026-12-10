---
title: 协程原理：用户态并发与上下文切换
category: summaries
tags: [协程, 用户态, 上下文切换, epoll, 并发]
aliases: [协程原理, coroutine, 协程三操作, create yield resume]
source_dir: Linux 操作系统/Linux 进程管理
source_files: [协程.md]
summary: 从 create/yield/resume 三操作讲透协程：switch 的三种实现（setjmp、ucontext、汇编 __switch）、协程结构体与调度器定义，结论是协程底层仍是 epoll，性能只能趋近 reactor。
provenance:
  extracted: 0.77
  inferred: 0.20
  ambiguous: 0.03
base_confidence: 0.44
lifecycle: draft
lifecycle_changed: 2026-12-02
tier: supporting
created: 2026-12-02
updated: 2026-12-02
relationships:
  - target: "[[concepts/coroutine-implementation]]"
    type: related_to
  - target: "[[concepts/linux-io-models]]"
    type: implements
---

# 协程原理：用户态并发与上下文切换

一篇从零手写协程调度器的教程，把「协程」拆成 create / yield / resume 三个原语加一个 switch 汇编块，最后用 `struct coroutine` + `nty_schedule` 两个结构体收口。

> **编者前言（源文件自带）**：协程不是 Linux 或任何操作系统的概念，而是一种由编程语言或运行时库提供的**用户态并发编程机制**。Go 的 goroutine、Python 的 `asyncio`、C++ 协程都能在 Linux 上跑，但这只说明「在 Linux 上运行」，不等于「协程属于 Linux」。

## 概述

协程被定义为「用户态的轻量级线程」：调度权完全在用户空间，不进入内核，因而绕开了系统调用与内核态切换的开销。它让开发者用**同步的写法**拿到**异步的性能**——这是全文的立意，也是它区别于线程池 + 回调的地方。

原文用两张并发模型图给出起点：**多线程异步**把 8 个任务摊到 8 条线程上并行，「线程特别多，线程上下文切换很重」；**协程异步**只用 3 条线程、把任务切成 8 段在各自线程内串行推进，「线程很少，几乎没有切换开销」。

![[coroutine-thread-vs-async-model.png]]
*原文图：多线程异步（上，8 线程）vs 协程异步（下，3 线程承载 8 任务）*

## 核心观点

- 协程的适用边界是「小计算量、低资源占用、高并发」场景：网络数据刷新、资源加载、UI 更新、I/O 读写。计算密集任务上协程没有优势。^[inferred]
- 线程/进程的创建与调度相对「笨重」；协程用极低成本维护并发，代价是调度器必须自己写。
- 多线程异步的优点是任务划分清晰、并行缩短总时长；固有缺点是**共享数据同步复杂**——数据竞争与死锁让模块间数据管理异常困难。协程在单线程内并发，从根上消掉了线程间共享变量的竞态。^[inferred]
- 协程的三原语：**create**（分配独立栈 + 上下文 + 入口函数 + 唯一 ID，入就绪队列）、**yield**（主动让出 CPU，保存上下文，切回最近一次 resume 它的协程）、**resume**（恢复目标协程上下文，精确跳回上次 yield 的位置）。
- yield 是**协作式**而非抢占式：协程必须自觉让出，否则其他协程饿死。
- resume/yield 被称为「可逆过程的原子操作」：**可逆性**（配对出现，一 yield 必有一 resume）+ **原子性**（执行中不被其他协程或中断打断，靠禁中断、锁等同步原语实现）。
- `epoll_ctl()` 的 `ADD`/`DEL` 保证**任一时刻某个 `sockfd` 只被一个协程上下文操作**，从而避免同一 I/O 资源上的数据竞争——epoll 提供的是 I/O 的顺序性与独占性。 ^[inferred]
- **最关键的结论**：协程的底层仍然是 epoll 等 I/O 多路复用器，**性能上只能趋近 reactor**，不会超越它。

核心机制可一句话概括：**一个线程一条死循环，循环体里只做两件事——把「无限」协程切换执行，以及用 epoll 监听并处理事件；单个线程内，协程串行执行、永不交错**。

![[coroutine-single-thread-concurrency.png]]
*原文图：主线程内的协程 A→B→C 串行交替，线程 1/2 各自独立成环*

## 关键细节

### switch 的三种实现

| 方式 | 机制 | 代价 |
|------|------|------|
| `setjmp`/`longjmp` | C 标准库，非局部跳转，`jmp_buf` 存上下文 | 不会自动释放资源或执行析构函数 → 资源泄漏 / 未定义行为 |
| `ucontext` | POSIX 的 `getcontext`/`setcontext`/`makecontext`/`swapcontext` | 更灵活安全，但 POSIX 标准漂移、跨平台实现有差异，现代已被取代 |
| 汇编 | 直接操作 CPU 寄存器，保存/加载上下文 | 最底层也最高效，是内核任务调度器的核心做法 |

- **`goto` 不能实现切换**：它只能在同一个函数内部跳转，无法跨函数边界，更无法切换栈空间。
- X86-64 有 16 个 64 位通用寄存器：`rax`（返回值）、`rdi`/`rsi`/`rdx`/`rcx`/`r8`/`r9`（前六个参数，超出部分压栈）、`rbp`（栈帧基址）、`rsp`（栈顶）、`rbx`/`r10`–`r15`；另加 `eip`（下一条指令地址）。
- 汇编 `__switch` 的套路：把 `rsp`/`rbp`/返回地址/`rbx`/`r12`–`r15` 依次存入源上下文（偏移 0/8/16/24/32/40/48/56），再从目标上下文反向恢复，最后 `ret` 靠恢复出的栈顶返回地址完成跳转。全文给出的偏移布局即协程 `context` 结构的 ABI 契约。

### 创建与调度

- 栈大小决定协程能承受的函数调用深度与局部变量数量，需按预期行为调优以避免栈溢出。
- 就绪队列通常 FIFO 尾插；部分调度器用优先级队列让高优协程更早执行。
- yield 指定的下一跳目标是「最近一次 resume 本协程的那个协程」，这维护了一条协程间的调用链。

调度器的全部状态迁移只有四条边，原文用一张图穷举：

![[coroutine-scheduler-context-switch.png]]
*原文图：独享队列 ↔ 就绪队列（`create` / `yield(&RUNNING)` / `resume(&READY)`）、独享队列 ↔ 等待队列（`yield`/`resume` 的 `BLOCKED` 变体）、独享队列 → 死亡状态（`yield(&DEAD)`）*

读这张图要抓住「独享队列」这个隐含概念：**RUNNING 状态的协程不在任何队列里**，它由当前正在执行它的线程私有持有。所谓 `resume`，本质是把目标协程从就绪队列**摘出**、塞进当前线程的独享位置；所谓 `yield`，是把当前协程**放回**就绪队列。这也解释了为什么状态机是五态而非三态——`BLOCKED`（等 I/O）与 `SUSPENDED`（主动挂起）必须分开记账。 ^[inferred]

### 一次完整的 I/O 切换时序

原文给了一张时序图，把「协程看起来是同步的」拆成九步：

![[coroutine-io-switch-sequence.png]]
*原文图：`swim()` 协程与主线程的 epoll 协同时序*

1. `main` 创建并注册 `swim()` 协程，`yield` 让出
2. 主线程执行 `swim()`，写 `sck_fd1` 时触发回调，`epoll_ctl(ADD)` 注册读事件
3. 尚未可写，`swim()` 调 `yield` 让出，主线程进入 `epoll_wait`
4. `sck_fd1` 可读回调，`epoll_ctl(DEL)` 摘除
5. `resume` 目标协程，从上次 `yield` 处继续
6. 数据准备好，继续写 `sck_fd2`，`epoll_ctl(ADD)`
7. 尚不可写，再次 `yield`
8. `sck_fd2` 就绪，`epoll_ctl(DEL)` → `resume` → 继续执行
9. `swim()` 完成，`yield(&DEAD)`

**这张图的阐释价值在于第 2 步与第 4 步**：`epoll_ctl(ADD)` 与 `DEL` 严格成对，且都在**同一个协程的上下文里**执行——这正是「任一时刻一个 `sockfd` 只归一个协程」的实现方式。协程的「同步写法」不是幻觉：它确实是一段从上往下顺序执行的代码，只是中间被 `yield`/`resume` 切成若干片，切片边界恰好落在「等 I/O」处。 ^[inferred]

### 协程与多核的关系

![[coroutine-single-core-flow.png]]
*原文图：协程 A/B/C 同处 core0，线程 1/2 各占 core1/core2*

这张图容易被误读为「协程只能用单核」。准确的说法是：**一个调度器实例只绑一个核**，实例内部协程串行；要压多核，就起多个调度器实例（各自一个 epoll、一个 `eventfd`），再把连接按 `sockfd` 哈希分派到实例——这就是 M:N 模型的由来。原文写的是 N:1，未展开 M:N。 ^[inferred]

### 协程的八个组成部分

ID、上下文（PC / SP / 寄存器）、入口函数 `void *(*func)(void*)`、状态（`READY` / `RUNNING` / `BLOCKED` / `SUSPENDED` / `DEAD`）、独立栈、返回值、状态集合（就绪队列 / 等待队列 / 睡眠队列，用**红黑树或队列**组织）、调度器。

`struct coroutine` 与 `nty_schedule` 的字段在源文中给出，其中调度器持有 `poller_fd`（epoll 实例）、`eventfd`、`eventlist[NTY_CO_MAX_EVENTS]`，以及 `ready` 队列 + `sleeping`/`waiting` 两棵红黑树。

## 未解问题

- 源文只说了「协程性能趋近 reactor」，没有给出与线程池 / io_uring 的量化对比。 ^[inferred]
- `epoll_ctl` 保证的「独占性」是否等价于真正的内存序保证？协程间若绕过 epoll 直接共享用户态数据，仍需显式同步。 ^[inferred]
- `ucontext` 被「现代更高效方案取代」，但源文未点名是哪些方案（粗略指向汇编实现与语言级协程）。 ^[ambiguous]
- 调度器用红黑树管理 sleep/wait 集合的时间复杂度与 CFS 的 `rb_leftmost` 缓存是否为同类优化，源文未展开。 ^[inferred]

## 来源

- `raw/sources/Linux 操作系统/Linux 进程管理/协程.md`（23,768 B，2026-12-02 入库；原文 `cloud.tencent.com/developer/article/2517358`，作者 Lion 莱恩呀，2025-04-30）
- 原文配图 5 张，已随本页归档至 `raw/resources/`：`coroutine-thread-vs-async-model.png`、`coroutine-single-thread-concurrency.png`、`coroutine-scheduler-context-switch.png`、`coroutine-io-switch-sequence.png`、`coroutine-single-core-flow.png`
- 蒸馏至 [[concepts/coroutine-implementation]] — 协程的机制定位与跨层连接
