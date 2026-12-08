---
title: Linux 进程上下文切换
category: summaries
tags: [linux, 内核, 进程, 上下文切换, ARM64]
aliases: [进程上下文切换, context_switch, cpu_context, cpu_switch_to, switch_mm]
relationships:
  - target: "[[concepts/linux-process-scheduling]]"
    type: extends
  - target: "[[summaries/linux-task-struct-mm-struct]]"
    type: uses
  - target: "[[summaries/linux-tlb-management]]"
    type: related_to
  - target: "[[concepts/virtual-memory-and-paging]]"
    type: uses
  - target: "[[concepts/linux-task-types]]"
    type: related_to
source_dir: Self learn/cpp_blog
source_files: [OK【NO.625】Linux内核进程上下文切换深入理解.md, "Linux 操作系统/Linux 进程管理/Linux 进程上下文切换.md"]
summary: 以 linux-5.0/arm64 源码拆解进程切换：pt_regs 与 cpu_context 两层保存、switch_mm_irqs_off 写 ttbr0_el1、cpu_switch_to 换内核栈与执行流、三条 mm 切换规则与 ASID 版本号回收。
provenance:
  extracted: 0.80
  inferred: 0.15
  ambiguous: 0.05
base_confidence: 0.60
lifecycle: draft
lifecycle_changed: 2026-11-28
tier: supporting
credibility: high
created: 2026-11-28
updated: 2026-12-02
---

# Linux 进程上下文切换

本文以 linux-5.0 内核 + arm64 架构为背景，从源码层面拆解"进程换人"的完整动作。核心结论：**上下文切换 = 地址空间切换 + 处理器状态切换**，前者只在用户任务之间发生，后者对所有调度单位（进程、线程、内核线程）都发生；而这两步用的不是同一块内存——现场在**内核栈的 `pt_regs`**，硬件上下文在 **`task_struct.thread.cpu_context`**。

> ⚠️ 原文为知乎专栏博客（zhuanlan.zhihu.com/p/395970274），先在 `raw/sources/Self learn/cpp_blog/`（低可信度，AI 自主收集），后经人工归档至 `raw/sources/Linux 操作系统/Linux 进程管理/`（高可信度，已审核）——**同一篇文章的两份副本**，内容一致，故可信度按归档后的高可信度树计。本篇全部结论以 linux-5.0 + arm64 为准，x86 侧对应物（CR3/PCID）见 [[summaries/linux-tlb-management]]。

## 概述

进程上下文包括**虚拟地址空间**和**硬件上下文**两部分。前者由 `mm_struct` 描述、以 `pgd` 为根；后者是 CPU 寄存器集合，arm64 用 `task_struct.thread.cpu_context` 描述，含 x19–x28、fp(x29)、sp、pc(lr)。

切换总入口是一条三段式的调用链：

```
__schedule                    // kernel/sched/core.c
->context_switch
  ->switch_mm_irqs_off        // 地址空间切换（仅用户任务）
  ->switch_to                 // 处理器状态切换（所有任务）
```

## 核心观点

- **地址空间切换的本质就是改一个寄存器**：把新进程 `pgd` 的**物理地址**写进 `ttbr0_el1`。用户态访存时 MMU 从该寄存器取页表基址，因此"换掉它"就等于换掉了整个虚拟地址空间。
- **`ttbr1_el1` 永不切换**：它指向内核页表基址，所有进程共享。这也直接解释了"切换到内核线程不需要也没有地址空间"——内核线程本来就只用 `ttbr1`。 ^[inferred]
- **两层保存互不替代**：中断/异常入口把**全部通用寄存器**压到本进程的内核栈（`pt_regs`）；切换时只把**调用者保存寄存器 + sp + pc** 存进 `task_struct`（`cpu_context`）。前者是"回到用户态现场"，后者是"回到内核栈与执行流"。
- **地址空间是否切换，比较的是 `prev->active_mm` 与 `next->mm`**，不是 `prev->mm`——因为内核线程会借用前一个用户任务的 `mm`。 ^[inferred]
- **ASID 把"每次切换必刷 TLB"降级为"ASID 回绕时才刷"**：TLB 命中由虚拟地址 + ASID + nG 位共同决定，不同进程的同类虚拟地址因此可以共存于 TLB。 ^[inferred]

## 关键细节

### 两层上下文保存的对照

| 维度 | `pt_regs`（现场） | `cpu_context`（硬件上下文） |
|------|-------------------|------------------------------|
| 存放位置 | 进程自己的**内核栈**顶部 | `task_struct.thread.cpu_context` |
| 保存时机 | 中断/异常进入内核时（硬件+入口代码） | 上下文切换时（`cpu_switch_to`） |
| 内容 | 全部通用寄存器（x0–x30、sp、pc、pstate 等） | x19–x28（callee-saved）、fp(x29)、sp、pc(lr) |
| 恢复路径 | `kernel_exit` 弹出，回到用户态 | 恢复 sp → 回到自己内核栈；恢复 pc → 回到 `cpu_switch_to` 下一条指令 |
| 服务对象 | 被打断的用户态执行流 | 被换下的内核态执行流 |

恢复链条是三段接力的：`cpu_context.pc` 让进程回到 **自己** 的内核栈上（`cpu_context.sp`），继续走完 `__schedule` 的返回路径，最后 `pt_regs` 出栈把通用寄存器还原，回到用户态**被中断的那条指令**。全程都在内核空间完成，对用户进程透明。^[inferred]

### 地址空间切换：`context_switch → switch_mm_irqs_off → cpu_do_switch_mm`

调用链：

```
context_switch
->switch_mm_irqs_off
  ->switch_mm -> __switch_mm
    ->check_and_switch_context
    ->cpu_switch_mm
      ->cpu_do_switch_mm(virt_to_phys(pgd), mm)   // arch/arm64/include/asm/mmu_context.h
```

`cpu_do_switch_mm` 落在 `arch/arm64/mm/proc.S`，核心只有两句（其余是 CNP、PAN 的 patch 位处理）：

```asm
bfi  x2, x1, #48, #16      // 把 ASID 写进 ttbr1_el1 副本的高 16 位
msr  ttbr1_el1, x2
isb
msr  ttbr0_el1, x3         // ★ 核心：写入新 pgd 的物理地址
isb
```

- **`pgd` 存的是虚拟地址，写进 `ttbr0_el1` 前要 `virt_to_phys()`**——硬件要的是物理地址。 ^[inferred]
- **`pgd` 在 `fork` 时就分配好了**：创建进程时分配 `mm_struct` 与页全局目录所在页，首地址赋给 `pgd`。所以切换时不需要建页表，只是换指针。
- 真正的页表填充发生在**缺页异常**里：进程不断触发缺页，由处理程序分配物理页帧、把页帧号与属性填进自己的页表条目。这也是"多个进程可以使用相同虚拟地址而互不干扰"的根源——各自的页表把同一 VA 映射到不同 PA（共享内存除外）。

### 处理器状态切换：`switch_to → cpu_switch_to`

```asm
ENTRY(cpu_switch_to)              // arch/arm64/kernel/entry.S
        mov  x10, #THREAD_CPU_CONTEXT
        add  x8, x0, x10          // x8 = &prev->thread.cpu_context
        mov  x9, sp
        stp  x19, x20, [x8], #16  // 保存 callee-saved
        ...
        stp  x29, x9,  [x8], #16  // fp 与 sp
        str  lr,       [x8]       // pc
        add  x8, x1, x10          // x8 = &next->thread.cpu_context
        ldp  x19, x20, [x8], #16  // 恢复 callee-saved
        ...
        ldp  x29, x9,  [x8], #16
        ldr  lr,       [x8]
        mov  sp, x9               // ★ 换内核栈
        msr  sp_el0, x1           // ★ 把 next 的 task_struct 存入 sp_el0
        ret                       // ★ 换执行流
```

- `x19–x28` 是 AAPCS64 规定的 callee-saved 寄存器，调用者假定它们跨函数不变，因此切换只需存这一组；其余寄存器在切换点已无活跃值。
- **`sp_el0` 存 `task_struct` 指针**：arm64 用 `sp_el0` 保存当前任务描述符，`current` 宏据此取值——所以切换任务必须同步换掉它，否则 `current` 会指向前一个进程。 ^[inferred]
- `mov sp, x9` 与 `ret` 是"换栈 + 换流"两个动作：恢复 sp 让当前执行流落到新进程的内核栈上，恢复 pc 让它从新进程上次停下的位置继续。

### 三条地址空间切换规则

判定只看向 `mm`：

1. **`next->mm == NULL`** → 即将运行的是内核线程，不切换地址空间（所有任务共享内核地址空间）。
2. **内核线程借用前一个任务的 `mm`** 填进自己的 `active_mm`（自身 `mm` 为空）；比较时用 **prev 的 `active_mm`** vs **next 的 `mm`**。
3. **`prev` 与 `next` 的 `mm` 相同**（同线程组共享地址空间）→ 不切换。

四类切换的结论：

| 切换类型 | 地址空间 | 处理器状态 |
|----------|----------|------------|
| 普通用户进程 → 普通用户进程 | 切换 | 切换 |
| 同线程组线程 → 线程 | **不切换**（共享 mm） | 切换 |
| 用户任务 → 内核线程 | **不切换** | 切换 |
| 内核线程 → 内核线程 | **不切换** | 切换 |

场景验证 `Uc → Ua1 → Ua2 → Ub → Ka → Kb → Ub`（U=用户任务，K=内核线程，同数字=同线程组）：

- `Uc→Ua1` 不同进程，切；`Ua1→Ua2` 同线程组，不切；`Ua2→Ub` 不同进程，切。
- `Ub→Ka`、`Ka→Kb` 内核线程，不切。
- `Kb→Ub` **也不切**——Ka/Kb 借的是 Ub 的 `active_mm`，而 `Ub->active_mm == Ub->mm`，两边相同。 ^[inferred]

### ASID：让切换不必刷 TLB

不刷 TLB 会命中上一个进程的表项，所以朴素做法是每次切换清空全部 TLB；代价是新进程面对空 TLB，大量 miss 要重走多级页表。arm64 的解法是在 TLB 表项里加**非全局位（nG）**区分内核/用户页表项，再用 **ASID 区分不同进程**。

- **硬件 ASID 可选 8 位或 16 位**：8 位时 0 保留，可分配 1–255，最多同时标识 255 个进程。
- **软件 ASID 是 64 位**，存在 `mm_struct.context.id`：低 8 位是硬件 ASID，高 56 位是**版本号**；进程创建时初始化为 0。
- **全局变量 `asid_generation`**（64 位）标识当前分配批次。
- **配套数据结构**：`asid_map` 位图管硬件 ASID 分配、`asid_bits` 记长度、per-CPU `active_asids` / `reserved_asids`、per-CPU `tlb_flush_pending` 位图标记需刷 TLB 的核。
- 切换时由 `check_and_switch_context` 比较进程版本号与全局版本号：同批次走快速路径（`switch_mm_fastpath` 直接设 `ttbrx_el1`），不同批次进 `new_context` 分配。

四条分配策略：

| # | 情形 | 动作 |
|---|------|------|
| 1 | 版本号相同（同批次） | 不重新分配，直接快速路径 |
| 2 | 版本号不同，且原硬件 ASID 已被别人占用 | 分配新硬件 ASID，写回软件 ASID |
| 3 | 版本号不同，且原硬件 ASID 空闲 | 保留原硬件 ASID，只更新版本号 |
| 4 | 版本号不同，需分配但 `asid_map` 已满 | **`asid_generation` 递增**（回绕）、清空所有 CPU 的 TLB、清 `asid_map`，再分配 |

实例（从版本 800 走到 801）：

- `C→D` 同批次 → 策略 1，不分配。
- 第 256 个新进程 `E` 被调度（软件 ASID 初始化 0 ≠ 800）→ `asid_map` 全 1 → 策略 4：版本号 +1 到 **801**、刷所有核 TLB、`E` 拿到 ASID 1。
- `E→B`（B 在 800 批次拿到过 ASID 5，现在 5 空闲）→ 策略 3：沿用 5，版本号改 801。
- `B→A`（A 原 ASID 1 已被 E 占用）→ 策略 2：从 `asid_map` 找下一个空闲，分到 6。

结论：**只有 ASID 耗尽回绕时才刷全系统 TLB**，而不是每次切换都刷——这是 ASID 相对朴素实现的性能来源。 ^[inferred]

### 全景视图的一句话总结

时钟中断打断用户进程 A → 现场存进 A 的内核栈 `pt_regs` → 调度器选中 B → 写 `ttbr0_el1` 指向 B 的 `pgd` → `cpu_switch_to` 把 A 的 x19–x28/fp/sp/pc 存进 `A->thread.cpu_context`、再恢复 B 的同组寄存器与 sp/pc → B 从自己上次的 `__schedule` 之后继续，出栈自己的 `pt_regs` 回到用户态。三步保存（`pt_regs` / `ttbr0_el1` / `cpu_context`）各司其职，缺一不可。

## 未解问题

- 来源以 arm64 + linux-5.0 为准，**x86 侧的对应链**（`switch_to` 的 `__switch_to_asm`、TSS/`sp0` 栈切换、`CR3` 与 PCID 的配合）未展开，需要 x86 侧来源补齐。 ^[ambiguous]
- `cpu_do_switch_mm` 片段中的 **CNP（Common Not Private）位**与 `CONFIG_ARM64_SW_TTBR0_PAN` 两条 alternative patch 只给了代码未解释语义——CNP 是让多核共享同一 ASID 翻译的优化，但其与 ASID 分配的冲突边界未说明。 ^[ambiguous]
- **ASID 位数（8 vs 16）的运行时选择依据**未给出：何时选 16 位、`asid_bits` 由谁决定（推测与 `ID_AA64MMFR0_EL1.ASIDBits` 及 KASAN/vHE 需求有关）。 ^[inferred]
- 上下文切换的**实测开销**（1–10 μs 这个量级）来源未给出测量方法与机器规格，仅可作数量级参考。 ^[ambiguous]
- FPU/SIMD 寄存器切换在 `__switch_to` 中被标为"..."省略，`fpsimd_context` 的懒加载（`TIF_FOREIGN_FPSTATE`）机制未涉及。

## 来源

- `raw/sources/Linux 操作系统/Linux 进程管理/Linux 进程上下文切换.md`（原文：zhuanlan.zhihu.com/p/395970274，作者 linux，linux-5.0 / arm64，`credibility: high`）
- `raw/sources/Self learn/cpp_blog/OK【NO.625】Linux内核进程上下文切换深入理解.md`（同一篇文章的早期副本，`credibility: low`；2026-11-30 文件加 `OK` 前缀改名，键已迁移）
- 相关页面：[[concepts/linux-process-scheduling]]（调度器视角）· [[concepts/linux-task-types]]（进程/线程/内核线程的 `mm` 判据，本页三条规则的抽象来源）· [[summaries/linux-task-struct-mm-struct]]（`mm`/`active_mm` 结构）· [[summaries/linux-tlb-management]]（TLB 与 PCID）· [[concepts/virtual-memory-and-paging]]（分页基础）
