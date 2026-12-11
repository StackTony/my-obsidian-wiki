---
title: Linux NUMA 架构（Socket/Core/Thread 与 Node）
category: summaries
tags: [硬件, 内存, NUMA, Linux, 性能]
aliases: [NUMA架构, NUMA节点, OneNumaPerSocket, Linux Numa架构]
source_dir: Linux 操作系统/Linux 内存管理
source_files: [Linux Numa架构.md]
summary: NUMA 把 core 按 Node 分组，每个 Node 有自有的 CPU、总线和内存；Node 内自有总线是它能扩展到几十核而 UMA 做不到的原因，代价是跨 Node 访存延迟增加。
provenance:
  extracted: 0.78
  inferred: 0.17
  ambiguous: 0.05
base_confidence: 0.44
lifecycle: draft
lifecycle_changed: 2026-12-10
tier: supporting
created: 2026-12-10
updated: 2026-12-10
---

# Linux NUMA 架构（Socket/Core/Thread 与 Node）

一篇 CSDN 博客对 NUMA 术语层级的拆解：先把 Socket / Core / Thread 三个硬件概念分清，再说明 Node 如何在其上再叠一层分组，最后落到 `lscpu` 输出怎么读、以及虚拟化场景下 vCPU 为什么必须考虑 Node 归属。

## 核心观点

- **三级硬件包含关系**：Socket 是主板上的 CPU 插槽；Core 是 Socket 内部一个独立的执行硬件单元；Thread 是超线程引入的逻辑执行单元——有独立上下文，但共享所属 Core 的寄存器与计算单元。
- **Node 是 Core 之上的分组层**：一个 Node 包含若干 Core，并且有自己独立的内部 CPU、总线和内存。
- **Node 也能访问其他 Node 的内存**，只是要跨互联总线，属于"非一致"（Non-Uniform）的那一半语义。 ^[inferred]
- **NUMA 最大的优势是方便增加 CPU 数量**：因为每个 Node 有自己的总线，增加核数不必把所有流量压到同一条总线上；UMA 架构在核数上不可能支持很多。 ^[inferred]
- **`OneNumaPerSocket` 开关决定了是否做节点交织**：开启 = 每个物理 CPU 就是一个 Node，不做跨节点交织（1 CPU = 1 Node）；关闭 = 相邻物理 CPU 的内存跨 Node 交织。 ^[inferred]
- **虚拟化下的关键约束**：vCPU 一旦跨 Node 调度，Guest 的内存访问延迟就会增加。NFV 这类时延敏感负载要求 vCPU 与 pCPU 同 Node，OpenStack 从 Kilo 版本起加入 NUMA 感知调度来解决这件事。
- **`lscpu` 的两个数字要分开看**：`Socket(s)` / `Core(s) per socket` / `Thread(s) per core` 相乘得到逻辑 CPU 总数，`NUMA node(s)` 与 `NUMA node0 CPU(s)` 给出的是拓扑归属，两者不是同一个维度。

## 关键细节

原文给出的 `lscpu` 实例（4 sockets / 2 threads per core / 6 cores per socket / 4 NUMA nodes / node0 = 0-5,24-29），其逻辑 CPU 数为 4 × 1 × 6 × 2 = 48——注意这里每个 socket 只对应 1 个 NUMA node。 ^[ambiguous]

原文 §1 的举例则是"4 sockets × 2 nodes × 8 threads = 64"。两处算式的 node-per-socket 与 thread 数都不同，说明是两个不同机器的输出，但原文没有说明这一点。 ^[ambiguous]

原文附带的拓扑统计脚本（从 `/proc/cpuinfo` 取 `physical id` / `core id` / `siblings` / `cpu cores`，聚合出 socket、core、thread 三级计数）其思路与 `lscpu` 一致，属于内容而非可执行指令，此处仅记录思路不转录代码。

## 未解问题

- Node 交织（`OneNumaPerSocket` 关闭）究竟在什么场景下是正收益？原文只描述了机制，没有给出量化。服务器的通行实践是关闭它——见 [[concepts/memory-interleaving]]。
- `lscpu` 里 `node0` 的 CPU 列表呈 `0-5,24-29` 这种不连续形态，是 SMT 兄弟线程被拆到同一 node 的不同编号段所致，还是 BIOS/SMT 配置的产物？原文未展开。 ^[inferred]

## 来源

- `raw/sources/Linux 操作系统/Linux 内存管理/Linux Numa架构.md` — CSDN 博客，原文链接见文件头部
