---
title: 内存交织原文摘要（NUMA/通道/Rank/Die 四级）
category: summaries
tags: [硬件, 内存, 交织, NUMA, 带宽]
aliases: [内存交织原文摘要, 四级交织, 通道交织原文摘要]
source_dir: 物理硬件/内存
source_files: [内存交织 memory interleaving.md, 服务器内存一共 4 大类交织.md]
summary: 内存交织是把连续地址轮流分发到不同通路以并联带宽的机制，服务器上分为 NUMA 节点/通道/Rank/Die 四级——前一级默认关闭（否则全走互联总线），后三级默认开启。
provenance:
  extracted: 0.80
  inferred: 0.16
  ambiguous: 0.04
base_confidence: 0.50
lifecycle: draft
lifecycle_changed: 2026-12-10
tier: supporting
created: 2026-12-10
updated: 2026-12-10
---

# 内存交织原文摘要（NUMA/通道/Rank/Die 四级）

两篇博客合并蒸馏：一篇从 DDR 时序约束与 SoC 内部 NOC 的视角讲交织为什么存在、在哪一层做；另一篇直接给出服务器上的四级交织清单以及每一级的开关建议。合并后得到一条完整链路——**地址从整机地址一路往下分，每一级交织都只是选择了"哪几个地址位决定走哪条路"**。

概念层面的整合见 [[concepts/memory-interleaving]]。

## 核心观点

- **交织的动因是时序而非带宽**：DDR 访存需要 CL / tRCD / tRP 等间隔，单条内存无法连续满速供数，因此需要多通道并行；`总带宽 = 单个内存条带宽 × 通道数`。
- **但多通道不会自动生效**：程序不会主动把数据分散到各条 DIMM 上，再加上 CPU Cache 的预取，很多时候多通道的提速并不明显。必须由交织机制强制把同一块连续内存分布到不同通道。
- **交织的粒度**是 256 B / 512 B / 1 KB / 2 KB，按这些粒度把地址分配到不同 memory controller，或同一 controller 的不同通道。
- **两个视角的差异是交织的本质**：master（或软件）看到的仍是连续内存；NOC 视角下这段内存已经被均匀打散。跨粒度的 transaction 由 NOC 负责拆分。
- **服务器上的四级地址流**：`整机地址 → NUMA 节点交织（跨 CPU）→ 通道交织（同 CPU 不同通道）→ Rank 交织（同通道不同 Rank）→ Die 交织（单条内存内部颗粒）`。
- **四级交织的开关策略截然不同**：
  - **NUMA 节点交织：服务器一律关闭。** 开启后地址轮流分给 CPU0 / CPU1 的内存池，所有访问都要走互联总线，"性能暴跌"。
  - **通道交织：必开。** 2 路 CH0↔CH1、4 路 CH0..CH3、6 路（Intel）、8 路（鲲鹏），作用是拉满整机带宽。
  - **Rank 交织：满插内存必开。** 同一通道上有多组物理 Rank 时，数据轮流写不同 Rank，提升同通道并发。
  - **Die 交织：服务器默认全开。** 单根 DIMM 内多颗颗粒轮流读写，2/4/8 路，提升单条内部速度。
- **不交织也有它的正当理由**：可以按流量类型显式划分工作负载，可以让不同区域独立做电源模式与频率切换。^[inferred]

## 关键细节

- 原文给出的 SoC 场景：多个 master 经 NOC 访问 DDR，中间有多个 DDRC，DDRC 自身还可能支持多通道——交织既可以跨 controller，也可以在同一 controller 内的多通道之间做。
- 交织的优点被归纳为三条：统一地址空间、自动负载均衡、带宽与交织通道数成正比。
- 与 Node 交织对应的 BIOS 开关就是 `OneNumaPerSocket`（见 [[summaries/linux-numa-architecture]] 与 [[concepts/memory-interleaving]]）。
- 四级交织的开关组合，实际上就是同一套"地址位选路"机制在四个不同层级的实例化。 ^[inferred]

## 未解问题

- 原文 §3 「NOC 实现内存交织」**只有一个标题、没有正文**——该节本应给出 NOC 侧的具体实现（地址译码表？hash？），实际内容缺失。 ^[ambiguous]
- 交织粒度 256 B / 512 B / 1 KB / 2 KB 如何与 cache line（通常 64 B）对齐？原文未讨论粒度小于/大于 cache line 的后果。 ^[inferred]
- Rank 交织"满插必开"与 NUMA 节点交织"一律关闭"是硬件保证还是运维经验？原文措辞接近经验法则。 ^[ambiguous]

## 来源

- `raw/sources/物理硬件/内存/内存交织 memory interleaving.md` — CSDN，SoC/NOC 视角，参考 Xilinx PG313
- `raw/sources/物理硬件/内存/服务器内存一共 4 大类交织.md` — CSDN，四级交织清单与开关建议
