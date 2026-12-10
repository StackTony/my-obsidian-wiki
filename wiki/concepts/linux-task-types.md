---
title: Linux 任务类型：进程、线程与内核线程
category: concepts
tags: [linux, 内核, 进程, 线程, 内核线程]
aliases: [任务类型, 用户进程, 内核线程, LWP, 线程组]
relationships:
  - target: "[[concepts/linux-process-scheduling]]"
    type: related_to
  - target: "[[summaries/linux-task-struct-mm-struct]]"
    type: uses
  - target: "[[summaries/linux-process-context-switch]]"
    type: related_to
  - target: "[[concepts/linux-lock-mechanisms]]"
    type: related_to
source_dir: Linux 操作系统/Linux 进程管理
source_files: [Linux 用户进程，用户线程，内核线程.md]
summary: Linux 没有"进程对象"和"线程对象"之分——进程、线程、内核线程都是 task_struct，差别只在 mm 是否为空、是否与他人共享 mm；线程由 clone 的共享标志定义，内核线程由 kthreadd 派生且没有用户地址空间。
provenance:
  extracted: 0.62
  inferred: 0.33
  ambiguous: 0.05
base_confidence: 0.68
lifecycle: draft
lifecycle_changed: 2026-11-30
tier: supporting
created: 2026-11-30
updated: 2026-12-02
---

# Linux 任务类型：进程、线程与内核线程

理解 Linux 任务模型的关键，是放弃"进程是一个东西、线程是另一个东西"的直觉。内核里只有一种对象——`task_struct`，所谓进程、线程、内核线程，是**同一个结构在资源共享程度上的三个点**。这条抽象直接决定了调度器为什么不需要区分它们、上下文切换为什么只对部分任务切地址空间，以及为什么内核线程能跑在任何进程的"上下文"里。

## 核心观点

- **一个抽象，三个取值**：任务身份由 `mm`（用户地址空间描述符）决定——`mm == NULL` 是内核线程；`mm` 与他人相同是线程；`mm` 独占是进程。 ^[inferred]
- **线程 = 共享标志的组合，不是一个内核类型**：`clone(CLONE_VM|CLONE_FS|CLONE_FILES|CLONE_SIGHAND)` 产出的就是"轻量级进程"，它与父进程共用同一份 `mm_struct`、文件系统信息、打开文件表与信号处理表。
- **内核线程没有用户地址空间，也没有系统调用入口**：它只能在内核里被创建（`kthread_create()`/`kthread_run()`），由 `kthreadd` 统一派生，运行在共享的内核空间映射上，各自独立的只有内核栈、寄存器上下文与调度状态。
- **线程组与进程组是正交的两个概念**：线程组按"是否共享 `mm`"划分（`tgid` 相同），进程组按"作业控制"划分（shell 的前后台）。它们同名易混，但在内核里落在不同的 id 类型上。 ^[inferred]
- **调度器对三者一视同仁**：所有 `task_struct` 都进同一个运行队列、走同一套调度类，内核从不问"这是进程还是线程"。（[[concepts/linux-process-scheduling]]）
- **地址空间切换只发生在"跨 `mm` 的用户任务"之间**：内核线程 `mm == NULL` 不切；同线程组共享 `mm` 不切；处理器状态则所有切换都要切。（[[summaries/linux-process-context-switch]]）

## 关键细节

### 身份判定表

| 类型 | `mm` | 用户空间 | 进入内核的方式 | 创建方式 | 示例 |
|------|------|----------|----------------|----------|------|
| 用户进程 | 独占 `mm_struct` | 有 | 系统调用 / 异常 / 中断 | `fork()` + `exec()` | bash、vim |
| 用户线程（LWP） | 与同组共享 `mm_struct` | 有 | 同上（同组任一线程陷入即可） | `clone()` / `pthread_create()` | Chrome 的渲染线程 |
| 内核线程 | `NULL` | 无 | 无入口，本身就在内核态 | `kthread_create()` / `kthread_run()` | `kswapd`、`ksoftirqd`、`kworker/*`、`flush-*` |

> 表里最右一列是"运维上能看到的痕迹"：`ps` 里带方括号的 `[ksoftirqd/0]` 就是内核线程——没有 cmdline、没有用户态映像。

### `mm` 与 `active_mm`：内核线程怎么"借"地址空间

内核线程的 `mm` 为 `NULL`，但 CPU 上的 `ttbr0_el1` 不能为空（MMU 总要有个用户页表基址）^[inferred]。于是调度器让内核线程**借用**上一个任务的 `mm` 填进自己的 `active_mm`，这样切进内核线程时连 `ttbr0_el1` 都不用改。字段层面的 `mm`/`active_mm` 对照见 [[summaries/linux-task-struct-mm-struct]]。

这也解释了上下文切换的判定为什么比较 `prev->active_mm` 与 `next->mm`，而不是 `prev->mm`：内核线程的 `mm` 恒为 `NULL`，拿它比会误判为"地址空间不同"。

### 线程组：共享怎么落实

共享不是"线程之间互相知道"，而是**多个 `task_struct` 指向同一批结构体**：

- `p->mm = current->mm` → 同一地址空间（同一份 `pgd`，因此也共享页表）
- `p->signal = current->signal` → 同一信号处理表（信号可以发给整个线程组，由任一线程处理）
- `CLONE_FILES` → 同一 `files_struct`，一个线程 `open` 的 fd 另一个线程直接可用
- `CLONE_FS` → 同一 `fs_struct`，一个线程 `chdir` 全体生效

同组任务通过 leader 指针与 `signal` 里的线程链表串起来，`tgid` 即 leader 的 `pid`——所以在 `ps -eLf` 里看到的是"同一个 PID（tgid）下多个 LWP（tid）" ^[inferred]。

### 内核线程的家族与创建

内核启动早期由 `kthreadd`（pid 2）接管所有内核线程的 fork 工作，用户态看到的 `kthread_create()` 只是往 `kthreadd` 的队列里投递请求 ^[inferred]。常见家族按职责分：

| 家族 | 职责 | 归属子系统 |
|------|------|-----------|
| `ksoftirqd/N` | 软中断积压超过预算后转由线程处理 | 中断（[[concepts/linux-interrupt-system]]） |
| `kworker/*` | workqueue 的实际执行者 | 中断下半部 / 驱动 |
| `kswapdN` | 每 NUMA 节点的内存回收 | 内存（[[concepts/linux-memory-management]]） |
| `flush-*` | 脏页回写 | 文件系统 / 块层 |

其中 `kworker` 与 `ksoftirqd` 的存在，正是"下半部"两类机制的分界实物：workqueue 的代码跑在 `kworker` 这个**有 `task_struct` 的实体**上，所以能睡眠；softirq 跑在中断退出的瞬时上下文里，不能睡眠 ^[inferred]。（对照 [[summaries/linux-interrupt-context-vs-process-context]]）

### 线程化中断是一个"跨界"例子

`request_threaded_irq()` 把上半部（硬中断里的 `handler`）与下半部（`thread_fn`）拆开，`thread_fn` 由内核为每个 IRQ 创建的内核线程执行。按本页判据：它有 `task_struct`、`mm == NULL`，因此**属于进程上下文，可以睡眠** ^[inferred]。这条正好把"内核线程"与"进程上下文"两个概念接上——**进程上下文 ≠ 用户任务上下文**，只要背后有一个可被调度的 `task_struct` 就是进程上下文。

### 用户态同步：futex 的位置

线程共享地址空间之后，同步必须由用户态自己完成，内核只在"要睡"时介入。futex 就是这条分界线的实现：

- 快路径：`pthread_mutex_lock()` 用原子指令改用户态整数，全程不陷入内核；
- 慢路径：竞争时 `FUTEX_WAIT` 把线程挂进内核等待队列睡眠，解锁方 `FUTEX_WAKE` 唤醒。

它与内核内的 [[concepts/linux-lock-mechanisms|mutex/spinlock]] 是两套东西：那套保护**内核数据结构**，futex 保护**用户态共享变量**，内核只提供等待队列这一层"睡眠基础设施" ^[inferred]。

## 未解问题

- **判定内核线程的正确标志是 `PF_KTHREAD` 而非 `mm == NULL`**：`kthread_use_mm()` 会让内核线程临时接管某个用户 `mm`（io_uring worker、vhost、NVMe target 等），此时 `mm != NULL` 却仍是内核线程 ^[inferred]。现有来源未涉及这一层。
- 线程组字段名存在版本差异：来源写 `thread_group_leader` / `signal->thread_group`，主线 5.x 为 `group_leader` / `signal->thread_head` ^[ambiguous]。
- `ps`/`top` 的 `%CPU` 统计按 tgid 聚合，多线程进程的 CPU 归属与 cgroup 记账口径（`cpuacct` 到 cgroup v2 的迁移）现有来源均未展开 ^[inferred]。
- `clone3()` 与 `CLONE_INTO_CGROUP` 让"新线程直接落到目标 cgroup"成为可能，线程组与资源域的对应关系因此不再简单等同 ^[inferred]。

## 来源

- [[summaries/linux-process-thread-kernel-thread]] — 用户进程/用户线程/内核线程的对照与 `clone()` 标志、futex 补充
- [[summaries/linux-task-struct-mm-struct]] — `task_struct.mm` / `active_mm` 字段与四级结构链
- [[summaries/linux-process-context-switch]] — 三类任务切换时的地址空间判定（`mm` 三条规则）
- [[summaries/linux-interrupt-context-vs-process-context]] — 进程/中断上下文的判定与 workqueue 归属
- [[concepts/coroutine-implementation]] — 用户态对照面：协程在内核里没有 `task_struct`、不进 runqueue，是用户态的第四种「任务」形态
