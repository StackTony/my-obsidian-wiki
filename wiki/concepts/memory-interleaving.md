---
title: 内存交织机制（NUMA/通道/Rank/Die 四级）
category: concepts
tags: [硬件, 内存, 交织, NUMA, 带宽]
aliases: [内存交织, Memory Interleaving, 通道交织, Rank交织, Die交织]
source_dir: 物理硬件/内存
source_files: [内存交织 memory interleaving.md, 服务器内存一共 4 大类交织.md, Linux Numa架构.md]
summary: 连续地址被轮流分发到不同通路以并联带宽，服务器上分 NUMA/通道/Rank/Die 四级；各级交织都只是"用哪几个地址位选哪条路"的实例化，而开关策略恰好相反——NUMA 关，其余开。
provenance:
  extracted: 0.66
  inferred: 0.26
  ambiguous: 0.08
base_confidence: 0.55
lifecycle: draft
lifecycle_changed: 2026-12-10
tier: supporting
created: 2026-12-10
updated: 2026-12-10
relationships:
  - target: "[[concepts/dram-physical-hierarchy]]"
    type: extends
  - target: "[[concepts/linux-memory-management]]"
    type: related_to
  - target: "[[concepts/cpu-cache-coherence]]"
    type: related_to
---

# 内存交织机制（NUMA/通道/Rank/Die 四级）

一台服务器上，"内存交织"不是一个开关，而是**四层各自独立的开关**。把它们分开看，才能解释为什么 NUMA 节点交织必须关、而通道/Rank/Die 交织必须开——它们看着同名，实际在解决相反的问题。

## 概述

交织的本质：把同一块连续内存的地址按固定粒度（256 B / 512 B / 1 KB / 2 KB）轮流分给不同通路，让多个通路并行供数。软件看到的仍是连续内存，硬件看到的是被打散的数据流。

## 核心观点

- **动因是时序而非带宽**：DDR 访存受 CL / tRCD / tRP 约束，单条内存无法连续满速供数；多通道并行才拉得起带宽，`总带宽 = 单条带宽 × 通道数`。
- **多通道不会自动生效**：程序不会主动把数据摊到各条 DIMM，Cache 预取又进一步掩盖了并行收益——必须由交织强制分布。
- **交织粒度**是 256 B / 512 B / 1 KB / 2 KB，跨粒度的 transaction 由 NOC 或内存控制器拆分。
- **四级地址流**：`整机地址 → NUMA 节点交织（跨 CPU）→ 通道交织（同 CPU 不同通道）→ Rank 交织（同通道不同 Rank）→ Die 交织（单条内存内部颗粒）`。
- **四级开关策略相反**：
  - **NUMA 节点交织：关。** 开则地址轮流分给各 CPU 内存池，所有访问都要过互联总线——"性能暴跌"。对应 BIOS 的 `OneNumaPerSocket`（开启即 1 CPU = 1 Node，不做交织）。
  - **通道交织：开。** 2/4/6/8 路，拉满整机带宽。
  - **Rank 交织：开（满插必开）。** 同一通道多 Rank 时轮流写，提升同通道并发。
  - **Die 交织：开（默认全开）。** 单 DIMM 内多颗粒轮流读写，2/4/8 路。
- **不交织同样有正当理由**：可按流量类型显式划分工作负载，可让不同区域独立调电源模式与频率。 ^[inferred]

## 关键细节

- **为什么 NUMA 交织是例外**：前三级的通路都在 CPU 内部或很近，交织只增加并行；NUMA 交织把通路延伸到远端 CPU 的内存控制器，并行收益被互联总线延迟吃掉。 ^[inferred]
- **粒度的选择是在"并行度"与"局部性"之间权衡**：粒度太小，每次突发都跨通路，开销大；粒度太大，单个连续访问落在一条通道上，并行度不足。 ^[inferred]
- **层级 = 地址位分配**：地址位从高到低依次决定走哪个 NUMA 节点、哪个通道、哪个 Rank、哪个 Bank——交织就是刻意让低位轮转。这与 [[concepts/dram-physical-hierarchy]] 的物理层级是同一条地址链的两端。 ^[inferred]
- **NUMA 交织常被误开**：因为名字里都有"交织"，运维容易把 `OneNumaPerSocket` 与通道交织搞混，导致跨节点流量暴增。 ^[inferred]
- **与 cache 一致性无直接关系**：交织发生在内存侧，cache line 仍按 64 B 管理；交织粒度 ≥ 256 B，天然是 cache line 的整数倍。 ^[inferred]

## 未解问题

- 交织粒度 256 B / 512 B / 1 KB / 2 KB 如何与 64 B cache line 对齐？粒度小于 cache line 会怎样？原文未讨论（`内存交织 memory interleaving.md` §3「NOC 实现内存交织」为**空标题、无正文**）。^[ambiguous]
- NUMA 交织关闭是硬件强制还是运维惯例？原文措辞接近经验法则。 ^[ambiguous]
- 混合负载（部分流量需要本地性、部分需要带宽）下如何选择？原文未涉及。

## 来源

- `raw/sources/物理硬件/内存/内存交织 memory interleaving.md` — SoC/NOC 视角，参考 Xilinx PG313
- `raw/sources/物理硬件/内存/服务器内存一共 4 大类交织.md` — 四级清单与开关建议
- `raw/sources/Linux 操作系统/Linux 内存管理/Linux Numa架构.md` — `OneNumaPerSocket` 与 Node 交织语义

另见摘要 [[summaries/interleaving-four-levels]] 与 [[summaries/linux-numa-architecture]]。
