---
title: 用户进程、用户线程与内核线程
category: summaries
tags: [linux, 内核, 进程, 线程, 调度]
aliases: [内核线程, 轻量级进程, LWP, kthreadd, futex]
relationships:
  - target: "[[concepts/linux-task-types]]"
    type: extends
  - target: "[[summaries/linux-task-struct-mm-struct]]"
    type: uses
  - target: "[[summaries/linux-process-context-switch]]"
    type: related_to
source_dir: Linux 操作系统/Linux 进程管理
source_files: [Linux 用户进程，用户线程，内核线程.md]
summary: 进程/线程/内核线程是同一个 task_struct 在资源共享程度上的三种取值：线程靠 clone 共享 mm/files/signal，内核线程 mm==NULL 只在内核态运行、由 kthreadd 派生，并补上 futex 作为用户态线程同步的内核兜底。
provenance:
  extracted: 0.78
  inferred: 0.19
  ambiguous: 0.03
base_confidence: 0.50
lifecycle: draft
lifecycle_changed: 2026-11-30
tier: supporting
created: 2026-11-30
updated: 2026-12-02
---

# 用户进程、用户线程与内核线程

一篇面向初学者的科普长文，价值不在源码深度，而在把"进程 / 线程 / 内核线程"三者的**区别定位到一个字段上**：它们不是三种内核对象，而是同一个 `task_struct` 在**共享了哪些资源**上的三种取值。配套给出的 `clone()` 标志、`kthreadd` 派生关系与 futex 补充，正好补上现有 wiki 缺的那一段"谁共享什么"。

## 概述

Linux 内核本身是运行在特权态、把硬件封装成系统调用接口的程序。用户程序要操作硬件必须经系统调用陷入内核；为了同时管理成千上万个任务，内核用 `task_struct` 描述每一个执行实体，并挂在全局链表（文中写作 `task_list`）上由调度器统一挑选。

在这套抽象里：

- 有独立用户地址空间、能通过系统调用进出内核的任务 → **用户进程**；
- 与父进程共享用户地址空间的任务 → **线程（LWP, Light Weight Process）**；
- 只有内核态、没有用户地址空间的任务 → **内核线程**。

## 核心观点

- **判据就一个字段：`mm`**。`p->mm = NULL` 即内核线程，否则为用户任务；线程与进程的差别不在 `mm` 是否为空，而在**是否指向同一个 `mm_struct`**。
- **`task_struct` 是唯一的任务抽象**：进程、线程、内核线程全部是 `task_struct`，差别只在资源共享程度；调度器不区分它们，统一按调度类排队。（[[concepts/linux-task-types]]）
- **内核线程不需要、也没有地址空间**：所有内核线程共享同一份内核空间映射（`ttbr1_el1` 全局共享），各自不同的只有内核栈、寄存器上下文与调度状态。 ^[inferred]
- **线程由 `clone()` 的共享标志定义，而不是由另一个"线程对象"定义**：`CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SIGHAND` 一挂，新任务就共享地址空间、文件系统信息、打开文件表与信号处理函数。
- **"进程组"与"线程组"是两个维度**：线程组按共享 `mm` 划分（多线程程序），进程组服务于信号广播与作业控制（shell 前后台切换）。二者在 POSIX 里本来就是不同概念，只是同名易混。 ^[inferred]
- **futex 是用户态线程同步的地基**：`pthread_mutex_lock()` 底层落到 `futex(uaddr, FUTEX_WAIT/FUTEX_WAKE, ...)`；无竞争时纯用户态完成，只有竞争才进内核睡眠。内核线程没有用户空间，自然不会用到它。

## 关键细节

### 用户态与内核态：两个映射区

每个用户程序运行时的虚拟地址空间被分成用户区与内核区；CPU 也相应有用户态与内核态两种运行模式，前者权限受限、后者可访问全部硬件资源。系统调用是唯一的合法越界通道。

### 内核线程：`mm == NULL` 的任务

`copy_process()` 里一句分支就决定了身份：

```c
if (clone_flags & CLONE_KERNEL)
    p->mm = NULL;
else
    p->mm = current->mm;
```

由此推出的三条性质（原文直述）：没有用户态虚拟地址空间、不会从用户态通过系统调用进入、只能在内核中被创建和调度。

常见内核线程：

| 线程 | 职责 |
|------|------|
| `ksoftirqd/N` | 软中断积压后的兜底处理 |
| `kworker/*` | 通用工作队列（workqueue 的执行者） |
| `kswapdN` | 内存回收 |
| `flush-*` | 文件系统脏页回写 |

创建入口是 `kthread_create()` / `kthread_run()`（后者等于 create + wake_up_process），并统一由 **`kthreadd`** 负责实际 fork——`kthreadd` 自身是内核启动早期就存在的内核线程，所有 kthread 都是它的子任务 ^[inferred]。

> 原文强调的一点：各内核线程的内核空间映射完全相同（内核空间全局共享），区别只在内核栈、寄存器上下文与调度状态。

### 线程：共享 `mm` 的轻量级进程

```c
clone(CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SIGHAND, 0);
```

四个标志各自对应一份"要不要复制"的决定：

| 标志 | 共享的对象 | 含义 |
|------|-----------|------|
| `CLONE_VM` | `mm_struct` | 同一份虚拟地址空间（含页表 `pgd`） ^[inferred] |
| `CLONE_FS` | `fs_struct` | cwd / root / umask 共享 ^[inferred] |
| `CLONE_FILES` | `files_struct` | 打开文件表共享（fd 号互通） ^[inferred] |
| `CLONE_SIGHAND` | `sighand_struct` | 信号处理函数表共享 ^[inferred] |

`copy_process()` 中对应写的是 `p->signal = current->signal; p->mm = current->mm;`——信号与用户空间双共享。同组任务靠 `group_leader` 指针与 `signal->thread_head` 链表组织成线程组 ^[ambiguous]（原文写作 `thread_group_leader` 与 `signal->thread_group`，与主线 5.x 字段名不符，功能描述正确）。

典型例子：一个 Chrome 进程内含 UI、网络、渲染等多个线程，共用同一虚拟地址空间。

### 进程组与线程组

| | 进程组（process group） | 线程组（thread group） |
|---|---|---|
| 组成 | 多个**独立进程**（各自有 `mm_struct`） | 共享同一 `mm_struct` 的多个线程 |
| 用途 | 信号广播、作业控制（shell 前后台切换） | 实现多线程程序 |
| 内核落点 | `task_struct->pids[PIDTYPE_PGID]` 的 pgid ^[inferred] | `tgid` = 线程组 leader 的 pid ^[inferred] |

### futex：用户态同步的内核兜底

多线程共享地址空间之后，线程间同步成为刚需。futex（fast userspace mutex）的设计是"能不进内核就不进内核"：

```c
futex(uaddr, FUTEX_WAIT, val, timeout, NULL, 0);   // 期望 uaddr 仍等于 val，否则立即返回
futex(uaddr, FUTEX_WAKE, n, NULL, NULL, 0);        // 唤醒至多 n 个等待者
```

- **无竞争**：`pthread_mutex_lock()` 只用原子指令改一个用户态整数就完成加锁，全程不陷入内核。
- **有竞争**：走 `FUTEX_WAIT` 把线程挂到内核等待队列上睡眠，解锁方 `FUTEX_WAKE` 唤醒。
- 内核线程没有用户空间，因此**不会使用 futex**。^[inferred]

futex 与内核内的 [[concepts/linux-lock-mechanisms|自旋锁 / mutex]] 不是一类东西：前者是**用户态锁的实现底座**（内核只提供等待队列），后者保护内核数据结构。两者的行为边界恰好互为镜像——内核 mutex 睡眠、futex 也睡眠，但 futex 的快路径完全不经过内核。 ^[inferred]

### 三者对照

| 类型 | 用户空间 | 共享地址空间 | 内核结构 | 创建方式 | 示例 |
|------|----------|--------------|----------|----------|------|
| 普通进程 | 有 | 否 | `task_struct` + `mm_struct` | `fork()` / `exec()` | bash、vim |
| 线程（LWP） | 有 | 是 | 多个 `task_struct` 共享一个 `mm_struct` | `clone()` / `pthread_create()` | pthread |
| 内核线程 | 无 | N/A | 仅 `task_struct`（`mm = NULL`） | `kthread_create()` | `kswapd`、`ksoftirqd` |

### 示例代码要点

- **内核线程**：需以模块形式加载或编译进内核；主体是 `while (!kthread_should_stop()) { ... }` 循环，用 `kthread_run(fn, data, "name")` 启动，用 `current->pid` 打印自己的 pid。
- **用户线程**：`pthread_create()` 后可用 `syscall(SYS_gettid)` 取**内核视角的 tid**——这正是 `task_struct.pid` 的值，与 `pthread_t` 不是一回事。 ^[inferred]

## 未解问题

- 原文的线程组字段名（`thread_group_leader`、`signal->thread_group`）与主线源码（`group_leader`、`signal->thread_head`）不一致，需以源码为准核对 ^[ambiguous]。
- 内核线程**临时借用**用户任务 `mm` 的机制（`kthread_use_mm()`，io_uring worker、vhost 等场景）原文未涉及；这类线程 `mm == NULL` 却会短暂使用用户地址空间，是"内核线程永不访问用户空间"这条简化结论的例外 ^[inferred]。
- `PF_KTHREAD` 才是内核判定"是否内核线程"的标志位，`mm == NULL` 只是结果；两者在 `kthread_use_mm` 场景下会出现分歧 ^[inferred]。
- cgroup v2 的线程模式（`CLONE_INTO_CGROUP`、`cgroup.threads`）改变了线程组与资源域的对应关系，本文与现有 wiki 均未覆盖 ^[inferred]。

## 来源

- `raw/sources/Linux 操作系统/Linux 进程管理/Linux 用户进程，用户线程，内核线程.md`（原文：blog.csdn.net/qq_45652092/article/details/152928402）
- 相关页面：[[concepts/linux-task-types]]（跨来源整合的概念页）· [[summaries/linux-task-struct-mm-struct]]（`mm`/`active_mm` 字段）· [[summaries/linux-process-context-switch]]（三类任务切换时的地址空间判定）· [[concepts/linux-lock-mechanisms]]（内核侧锁机制，与 futex 对照）
