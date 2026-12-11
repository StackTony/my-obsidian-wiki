---
title: DRAM 物理层次结构原文摘要（Bank→Chip→Rank→DIMM→Channel）
category: summaries
tags: [硬件, 内存, DRAM, Rank, 服务器]
aliases: [内存物理结构原文摘要, DRAM层次原文摘要, Bank与Rank]
source_dir: 物理硬件/内存
source_files: [内存物理结构.md]
summary: 从 Bank 的 Row/Column 寻址一路推到 Channel：CPU 内存接口是 64bit，而单颗粒只有 4/8/16bit，因此必须多颗粒并联成一个 Rank 才凑够位宽——64bit 宽度约束是整条层级的成因。
provenance:
  extracted: 0.82
  inferred: 0.15
  ambiguous: 0.02
base_confidence: 0.44
lifecycle: draft
lifecycle_changed: 2026-12-10
tier: supporting
created: 2026-12-10
updated: 2026-12-10
---

# DRAM 物理层次结构原文摘要（Bank→Chip→Rank→DIMM→Channel）

一篇 SegmentFault 文章按"由小到大"的顺序拆解内存的物理构成：一个 CELL 怎么被寻址、颗粒容量怎么算、Rank 为什么存在、DIMM 与 Channel 怎么叠上去，最后落到 SPD 是什么。

概念层面的整合见 [[concepts/dram-physical-hierarchy]]。

## 核心观点

- **Bank 是 cell 矩阵**：用 Row + Column 两个坐标定位矩阵中的一个 CELL，这是最内层的寻址方式。
- **Bank Group 是从 DDR4 起引入的编组层**：把多个 Bank 再编成一组，原文未给出它与 Bank 的定量关系。
- **颗粒（Chip）容量 = 每个 Bank 的格子数 × Bank 数 × 芯片位宽**；DDR4/DDR5 还要再乘 Bank Group 数。
- **整个层级的存在理由是一条位宽约束**：CPU 与内存之间的数据接口位宽是 **64 bit**，而单个颗粒的位宽只有 4 / 8 / 16 bit（个别 32 bit）。所以必须把多颗粒并联成一个 64 bit 的集合才能对话——这个集合就是一个 **Rank**。
- **算例**：128 MB @ 8 bit 的颗粒 × 8 颗 = 1 GB 的 DIMM。
- **同一 Rank 的所有颗粒接同一个 CS（片选）信号**，被一起选中、共同提供那 64 bit。这是 Rank 的定义方式，也是为什么"Rank 内颗粒必须同步"。
- **DDR3/DDR4 一个通道是 64 bit**；DDR5 单根 DIMM 即双通道、每通道 32 bit（含 ECC 时 40 bit），两通道合计仍是 64 bit。
- **层次总序**：`channel > DIMM > rank > chip > bank > row/column`，地址选择能力自上而下逐级细分。
- **双通道不是把一条路拓宽成 128 bit**：4 个插槽给出的是 4 条 64-bit 道路，同一时刻每条通道仍然只有 64 bit 可用——提升的是并行通路数，不是单路宽度。

## 关键细节

| 层级 | 是什么 | 关键数字 |
|------|--------|----------|
| Bank | cell 矩阵 | Row × Column 定位一个 CELL |
| Bank Group | Bank 的编组（DDR4 起） | 颗粒容量要再乘组数 |
| Chip（颗粒） | 单颗内存芯片 | 位宽 4/8/16 bit，个别 32 bit |
| Rank | 并联凑够 64 bit 的颗粒组 | 同一 CS 片选 |
| DIMM | 内存条 | 常见 1~2 Rank（正反面） |
| Channel | 内存控制器通道 | DDR3/4：64 bit；DDR5：2×32 bit |

- 单 Rank DIMM 与双 Rank DIMM：双 Rank 就是正反两面各一组颗粒，各自有独立片选。
- 内存控制器早期在北桥，现代大部分已并入 CPU——这条演进与 [[concepts/linux-memory-management]] 里描述的"内存墙"压力同源。 ^[inferred]
- DDR4 需两根 DIMM 才构成双通道，DDR5 一根 DIMM 就是双通道、两根就是 4 通道。总量同为 128 bit，但通道数更多 ⇒ 速率更快。
- **SPD 是 DIMM 的描述信息**，存在板上可擦写 EEPROM 里，记录厂商/频率/电压/速度/容量/行列地址带宽，出厂前由制造商写入。山寨产品会改 SPD 鱼目混珠——这是 [[concepts/memory-spd-xmp-ecc]] 里 SPD 的物理落脚点。

## 未解问题

- DDR5 的 32 bit 子通道与 Rank 交织之间如何相互作用？原文只说"一根 DIMM 即双通道"，没有讨论 Rank 与子通道的对应关系。 ^[inferred]
- Bank Group 与 Rank 交织是否可以在同一个 BIOS 开关下配置？原文把两者分开讲，但未说明配置界面。 ^[inferred]

## 来源

- `raw/sources/物理硬件/内存/内存物理结构.md` — SegmentFault 文章，原文链接见文件头部
