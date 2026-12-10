---
title: 中断来临后的软件处理主线
category: concepts
tags: [linux, 内核, 中断, irq, 上下文]
aliases: [中断处理主线, 中断软件处理流程, IRQ 处理入口链, interrupt handling path]
relationships:
  - target: "[[concepts/linux-interrupt-system]]"
    type: extends
  - target: "[[summaries/linux-interrupt-lifecycle]]"
    type: derived_from
  - target: "[[summaries/linux-softirq-detail]]"
    type: uses
  - target: "[[summaries/linux-interrupt-context-vs-process-context]]"
    type: uses
  - target: "[[concepts/linux-process-scheduling]]"
    type: related_to
  - target: "[[synthesis/linux-kernel-subsystem-interactions]]"
    type: related_to
source_dir: Linux 操作系统/Linux 中断系统
source_files: ["Linux 中断流程介绍.md", "Linux 硬中断 irq + 软中断 softirq原理.md", "Linux 软中断 softirq.md"]
summary: 一个外设中断从 GIC 投递到 CPU、直到被打断的进程恢复执行的完整软件主线：向量入口 el0_irq/el1_irq → handle_domain_irq(irq_enter) → generic_handle_irq → 流控 handler → action->handler → irq_exit → __do_softirq → kernel_exit；含 preempt_count 两次记账与三条铁律。
provenance:
  extracted: 0.70
  inferred: 0.26
  ambiguous: 0.04
base_confidence: 0.70
lifecycle: draft
lifecycle_changed: 2026-11-30
tier: supporting
created: 2026-11-30
updated: 2026-11-30
---

# 中断来临后的软件处理主线

本页回答一个具体问题：**一个进程正在 CPU 上跑，一个外设中断来了，从这一刻到进程恢复，内核在软件层面到底按什么顺序做了什么。** 硬件侧（Distributor → Redistributor → CPU interface）与 softirq 内部实现分别由 [[summaries/linux-interrupt-lifecycle]]、[[summaries/linux-softirq-detail]] 覆盖；本页补的是夹在两者之间、此前 wiki 缺失的那条**软件主线**：向量入口 → 通用中断层记账 → 流控 handler → 设备 ISR → 退账 → 软中断 → 恢复现场。

## 核心观点

- 软件主线是一条单向链，每一跳职责边界很清楚：**架构入口只压栈**，**通用中断层只记账**，**流控 handler 只决定怎么调 action**，**设备 ISR 只清源 + 登记**。任何一环试图做别的事，都会破坏中断延迟。^[inferred]
- 所谓"中断上下文"不是一个状态机，而是 `preempt_count` 上的一个计数：`irq_enter()` 加、`irq_exit()` 减，减到 `!in_interrupt()` 才允许接软中断。这是"硬中断里不能睡"的物理原因，不是编码约定。
- 硬中断和异常走的是**同一张**异常向量表：arm64 上有效入口只有 `el0_sync`/`el1_sync`/`el0_irq`/`el1_irq` 四个，中断落在后两个。保护现场、中断处理、恢复现场这三段划分来自源码结构本身。
- 被打断的进程既没被销毁也没被调度走，它只是**不在 CPU 上**：现场压在它自己的内核栈里，恢复点由 `pt_regs.pc` 决定。中断返回并不是简单的"回去"，中间还要过一次补账。^[inferred]

## 关键细节

### 全景时序

| # | 阶段 | 关键动作 |
|---|------|----------|
| 0 | 硬件投递 | 外设 → Distributor → 目标核 Redistributor → CPU interface，CPU 在指令边界产生异步异常 |
| 1 | 向量入口 | `kernel_ventry 0, irq` / `kernel_ventry 1, irq` 展开为 `el0_irq` / `el1_irq`，`kernel_entry` 压 `pt_regs` |
| 2 | 切栈 + 取中断号 | `irq_handler` 切到 IRQ 栈，调 `handle_arch_irq`（= `gic_handle_irq`，由驱动 init 里 `set_handle_irq()` 注册） |
| 3 | 通用层记账 | `handle_domain_irq` → `__handle_domain_irq`：`irq_enter()` 抬 `preempt_count`，`irq_find_mapping()` 把 hwirq 翻成 virq |
| 4 | 流控 handler | `generic_handle_irq` → `generic_handle_irq_desc` → `desc->handle_irq`（`handle_fasteoi_irq` 共享中断 / `handle_percpu_devid_irq` 私有中断） |
| 5 | 设备 ISR | `handle_irq_event` → 遍历 `irq_desc->action` 链 → `action->handler`（驱动 `request_irq` 注册的那个） → 之后写 EOIR 做 priority drop + deactivate |
| 6 | 退账 + 软中断 | `irq_exit()` 减 `preempt_count`；`!in_interrupt() && local_softirq_pending()` 则 `invoke_softirq()` → `__do_softirq()` |
| 7 | 恢复现场 | `ret_to_user`：`disable_daif` → 查 `thread_info.flags & _TIF_WORK_MASK` → `work_pending`（调度/信号）→ `kernel_exit` 弹 `pt_regs` |

第 0 行只说结论，GIC 中断状态机（Inactive → Pending → Active → Active-and-pending）与亲和路由见 [[summaries/linux-interrupt-lifecycle]]；第 1–7 行是本页主体。

### 软件调用链

```text
el0_irq / el1_irq                     // arch/arm64/kernel/entry.S，由 vectors 中 kernel_ventry 展开
  kernel_entry 0|1                    // 压 pt_regs：x0-x30, sp, pc, pstate
  irq_handler                         // 切到 IRQ 栈，x0 = pt_regs
    handle_arch_irq                   // 函数指针，gic 驱动 init 时 set_handle_irq(gic_handle_irq)
      gic_handle_irq
        read ICC_IAR1_EL1  → hwirq     // 读中断确认寄存器，同时把该中断置为 Active
        handle_domain_irq
          __handle_domain_irq
            irq_enter()                // ★ 第一次记账：HARDIRQ 域 +1
            irq_find_mapping(domain, hwirq) → virq
            generic_handle_irq
              generic_handle_irq_desc
                desc->handle_irq       // 流控 handler
                  handle_irq_event
                    action->handler    // ★ 设备驱动的 ISR
                  irq_eoi()            // 写 ICC_EOIR1_EL1：priority drop + deactivate
            irq_exit()                 // ★ 第一次退账：HARDIRQ 域 -1
              invoke_softirq()         // 仅当 !in_interrupt() && local_softirq_pending()
                __do_softirq()         // ★ 第二次记账：SOFTIRQ 域 +1
  kernel_exit 0|1                     // 弹 pt_regs，eret 回到被打断的指令
```

`irq_enter()`/`irq_exit()` 的位置值得单独注意：它们**不在**最外层入口，而是在控制器 handler 之后、包住流控 handler——也就是说 `gic_handle_irq` 里读 IAR 那几行仍然算"进程上下文"。^[inferred]

x86 的对应链更薄一层：`IDT` 向量 → `common_interrupt` → `do_IRQ(regs)` → `irq_enter()` → `generic_handle_irq()` → `irq_exit()` → `exiting_irq()` → `invoke_softirq()`，没有 arm64 的 GIC + irq_domain 翻译那一段。^[inferred]

### preempt_count 的两次记账

| 时点 | 动作 | 后果 |
|------|------|------|
| `irq_enter()` | `HARDIRQ` 域 +1，`in_hardirq()` 为真 | 任何 `might_sleep()` / `schedule()` / `mutex_lock()` 当场报警或 BUG；抢占被压住，`need_resched` 只能置位不能生效 |
| `irq_exit()` | `HARDIRQ` 域 -1 | 若此时已不在任何中断上下文且有 pending 软中断 → 顺势进软中断 |
| `__do_softirq()` 入口 | `__local_bh_disable(SOFTIRQ_OFFSET)` | `SOFTIRQ` 域 +1，同样不可睡眠，但**硬中断是开着的**（可被新中断打断） |

位域划分与 `in_interrupt()` / `in_task()` 的完整语义见 [[concepts/linux-interrupt-system]]；两个页面口径上的位宽差异已在那页标注 `^[ambiguous]`。

### 上半部到底做什么

| 必须做 | 不许做 |
|--------|--------|
| 读状态寄存器确认"这是我的中断"（共享中断里尤其重要，不是就返回 `IRQ_NONE`） | 睡眠、阻塞、拿 mutex/semaphore |
| 清中断源（设备寄存器或 GIC EOIR），电平触发不清会立刻重入 | `kmalloc(GFP_KERNEL)` 等可能睡眠的分配 |
| 把数据搬出设备 / 登记后续工作：`raise_softirq()`、`napi_schedule()`、`wake_up_process()` | 长循环、大块拷贝、等硬件握手 |
| 需要线程化时返回 `IRQ_WAKE_THREAD` | 直接调用可能睡眠的上层协议栈函数 |

"只做两件事——清源、登记"是这条主线最重要的设计约束：上半部的时长直接决定中断延迟，而延迟是全局的（同一 CPU 上所有中断一起等）。^[inferred]

### 进程视角：它经历了什么

| 时点 | 进程在哪里 | 现场存在哪 |
|------|-----------|-----------|
| 中断到达 | PC 停在某条指令上，通用寄存器在 CPU 里 | 无（还没保存） |
| `kernel_entry` | 已被打断，不再执行 | `pt_regs` 压在该进程**内核栈**上；随后 `irq_handler` 切到独立 IRQ 栈（arm64 4.14+、x86_64 4.14+ 均有独立 IRQ 栈） |
| 整条中断处理中 | 不动，`current` 仍指向它 | `pt_regs` 在内核栈 |
| `__do_softirq()` | 不动，**软中断借用它的上下文执行** | 同上——所以 `/proc/softirqs` 的会计记在"谁被中断了"头上 ^[inferred] |
| `ret_to_user` | 仍不动，但开始补账 | 检查 `_TIF_WORK_MASK`：有 `_TIF_NEED_RESCHED` 就在这里 `schedule()`，有信号就走信号投递 |
| `kernel_exit` | 恢复执行 | 弹 `pt_regs`，`eret` 回到被打断的那条指令 |

两个容易说错的点：一是进程**没有**"被挂起"或"被保存到磁盘"，主线上唯一的副本就是栈上的 `pt_regs`；二是**中断是内核抢占的主要触发点**这句话，代码上落点就在 `ret_to_user` 对 `thread_info.flags` 的检查，而不在中断处理本身。^[inferred]

### 四种变体

- **线程化中断**（`request_threaded_irq`）：primary handler 只判真伪后返回 `IRQ_WAKE_THREAD`，实际处理跑在 `[irq/N-name]` 内核线程里（`ps` 可见 `irq_thread`，SCHED_FIFO 实时线程），此时是**进程上下文，可以睡**。`IRQF_ONESHOT` 让中断线在 `thread_fn` 全部执行完之前保持关闭，避免同一源反复触发。这也解释了 [[summaries/linux-interrupt-context-vs-process-context]] 里悬着的问题：threaded handler 有 `task_struct`，按该页判据算进程上下文。^[inferred]
- **NMI**：不进常规 EOI 流程，`preempt_count` 记在 `NMI` 域；因为 `cli` 关不掉它，handler 只能碰无锁或 `raw_spin_lock` 保护的数据。lockup 检测正是利用这一点在"中断全关"的场景下抓栈，见 [[concepts/kernel-lockup-detection]]。
- **IPI/SGI**：同一套入口，`gic_handle_irq` 按 `intid < 16` 分派到 `handle_IPI()`，用于 resched、TLB shootdown、stop CPU。SGI 虽然由软件写寄存器发起，但走的是完全相同的投递与处理路径。
- **中断嵌套**：handler 执行期间若来了更高优先级的中断，会再走一次入口，`HARDIRQ` 域计数可 >1 而 `in_hardirq()` 恒真；`IRQF_NO_THREAD`、`IRQF_ONESHOT` 等标志改变的是"能否被嵌套/能否被线程化"，不改变主线结构。^[inferred]

### 三条铁律

1. **上半部不睡**——不是纪律要求，是 `preempt_count` 的 `HARDIRQ` 域非零，`might_sleep()` 会当场捕获。想睡就必须把工作搬到 workqueue 或 threaded handler。
2. **只能做两段式**——上半部清源 + 登记，其余交给下半部。违反的症状不是报错而是延迟：`/proc/interrupts` 的计数与 `top` 的 `si`/`hi` 会先告状，随后是丢包与超时。
3. **恢复现场前必须补账**——中断返回要过 `_TIF_WORK_MASK`，所以"抢占点"落在返回路径而非处理路径；把耗时工作塞进上半部，等于推迟了所有进程的补账时刻。

## 未解问题

- 5.11 起通用入口重构为 `irqentry_enter()` / `irqentry_exit()`（`kernel/entry/common.c`），arm64 与 x86 均已迁移，lockdep/trace hook 的位置随之变化；本页主线按 5.10 及更早的 `irq_enter`/`irq_exit` 叙述，两代未逐行对照。 ^[ambiguous]
- threaded IRQ 中 primary handler 与 `irq_thread` 之间的握手（`IRQ_WAKE_THREAD` → `irq_wake_thread()` → `irq_thread` 循环）在来源里只有 `ps` 级别的证据，缺代码级链路。
- 中断时间记账（`irqtime_account_irq()`，对应 `/proc/stat` 的 `irq`/`softirq` 两列）在 5.10 中的调用点未核对；本页"`si` 记在被中断进程头上"是据此推的。 ^[inferred]
- `el1_irq` 与 `el0_irq` 的差异（内核态被打断 vs 用户态被打断）在来源中只说"略有不同"，具体到 `ret_to_user` vs `kernel_exit 1` 的分叉未展开。

## 来源

- `raw/sources/Linux 操作系统/Linux 中断系统/Linux 中断流程介绍.md`（41 KB，异常向量表 `vectors`/`kernel_ventry`、`set_handle_irq(gic_handle_irq)`、`irq_desc->handle_irq` 的 `handle_fasteoi_irq`/`handle_percpu_devid_irq`、`ret_to_user` 源码、中断线程 `ps` 输出）
- `raw/sources/Linux 操作系统/Linux 中断系统/Linux 硬中断 irq + 软中断 softirq原理.md`（21 KB，`do_IRQ()` → `irq_exit()` → `invoke_softirq()` 调用栈）
- `raw/sources/Linux 操作系统/Linux 中断系统/Linux 软中断 softirq.md`（22 KB，`__do_softirq()` 预算循环）
- [[summaries/linux-interrupt-lifecycle]] — GIC 硬件、irq_domain 映射、注册链（本页的前半段）
- [[summaries/linux-softirq-detail]] — softirq 内部实现与 ksoftirqd（本页的后半段）
- [[summaries/linux-interrupt-context-vs-process-context]] — 上下文判定与 API 白名单
- [[concepts/linux-interrupt-system]] — 中断系统全景（分类、上下半部、preempt_count）
- [[concepts/linux-process-scheduling]] — 返回路径上的 `schedule()` 与上下文切换
- [[synthesis/linux-kernel-subsystem-interactions]] — `preempt_count` 作为统一上下文追踪器
