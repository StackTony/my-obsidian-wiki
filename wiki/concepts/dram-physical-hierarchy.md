---
title: DRAM 物理层次结构（Channel→DIMM→Rank→Chip→Bank）
category: concepts
tags: [硬件, 内存, DRAM, Rank, 服务器]
aliases: [DRAM层次结构, 内存物理结构, Rank与DIMM, 内存颗粒位宽]
source_dir: 物理硬件/内存
source_files: [内存物理结构.md, 内存交织 memory interleaving.md]
summary: 内存从 Bank 的 Row/Column 矩阵一路叠到 Channel，每一层都由同一条约束驱动——CPU 接口只有 64 bit，而单颗颗粒只有 4/8/16 bit，所以必须并联成 Rank；层级不是设计出来的，是被位宽逼出来的。
provenance:
  extracted: 0.74
  inferred: 0.22
  ambiguous: 0.04
base_confidence: 0.52
lifecycle: draft
lifecycle_changed: 2026-12-10
tier: supporting
created: 2026-12-10
updated: 2026-12-10
relationships:
  - target: "[[concepts/memory-interleaving]]"
    type: related_to
  - target: "[[concepts/memory-spd-xmp-ecc]]"
    type: related_to
  - target: "[[concepts/linux-memory-management]]"
    type: related_to
---

# DRAM 物理层次结构（Channel→DIMM→Rank→Chip→Bank）

内存的层级不是一个分类学练习——每一层都在回答同一个问题：**怎么把 CPU 的 64 bit 接口与一颗只有 4/8/16 bit 的颗粒对接起来**。理解这条约束，就能自己推导出 Rank 为什么存在、DIMM 为什么有正反面、Channel 为什么是并列而非加宽。

## 概述

自上而下：`Channel → DIMM → Rank → Chip → Bank → Row/Column`。地址选择能力逐级细化，而位宽逐级收窄。整条链的锚点是 CPU 侧的 64 bit 数据接口。

## 核心观点

- **Bank 是 cell 矩阵**，由 Row + Column 两个坐标定位一个 CELL——这是最内层的寻址。
- **Bank Group 是 DDR4 引入的编组层**，把多个 Bank 再分组；颗粒容量计算要再乘组数。
- **颗粒容量 = 每 Bank 格子数 × Bank 数 × 芯片位宽**（DDR4/5 再 × Bank Group 数）。
- **Rank 的成因是位宽拼凑**：单颗粒 4/8/16 bit（个别 32 bit）凑不满 64 bit，必须把多颗并联起来共同提供那 64 bit。
- **同一 Rank 的颗粒共享一个 CS（片选）信号**，被一起选中、同步工作——这既是 Rank 的定义，也解释了「Rank 内必须同步」。
- **算例**：128 MB @ 8 bit 颗粒 × 8 颗 = 1 GB DIMM。
- **DDR3/DDR4 一个通道 64 bit；DDR5 单根 DIMM 即双通道、每通道 32 bit（含 ECC 40 bit）**，两通道合计仍是 64 bit。
- **双通道不是把一条路拓宽成 128 bit**：4 个插槽给的是 4 条独立的 64-bit 通路，单条通路宽度不变，增加的是并行度。 ^[inferred]

## 关键细节

| 层级 | 是什么 | 关键数字 |
|------|--------|----------|
| Bank | cell 矩阵 | Row × Column 定位一个 CELL |
| Bank Group | Bank 编组（DDR4 起） | 颗粒容量需再乘组数 |
| Chip（颗粒） | 单颗内存芯片 | 位宽 4/8/16 bit，个别 32 bit |
| Rank | 并联凑够 64 bit 的颗粒组 | 共享同一 CS 片选 |
| DIMM | 内存条 | 常见 1~2 Rank（正反两面） |
| Channel | 内存控制器通道 | DDR3/4：64 bit；DDR5：2×32 bit |

- **位宽约束是载荷性抽象**：正是因为接口固定 64 bit、颗粒窄，才有"必须并联"这一步；如果颗粒本身就是 64 bit，Rank 这一层就不需要存在。 ^[inferred]
- 内存控制器早期在北桥，现代大部分已并入 CPU——与 [[concepts/linux-memory-management]] 所述的"内存墙"压力同源。 ^[inferred]
- **SPD 是 DIMM 的描述信息**，存在板上可擦写 EEPROM 里，记录厂商/频率/电压/速度/容量/行列地址带宽——这是 [[concepts/memory-spd-xmp-ecc]] 中 SPD/XMP 的物理落脚点。
- **层级与交织是同一枚硬币的两面**：地址位每下探一层，就有一组位被用来"选路"——选 Channel、选 Rank、选 Bank。交织机制只是把这组位刻意设计成轮转。 ^[inferred] 详见 [[concepts/memory-interleaving]]。

## 未解问题

- DDR5 的 32 bit 子通道与 Rank 交织如何相互作用？原文只说"一根 DIMM 即双通道"，未讨论 Rank 与子通道的对应关系。 ^[inferred]
- Bank Group 与 Rank 交织是否由同一个 BIOS 开关配置？原文把两者分开讲，但未说明配置界面。 ^[inferred]
- Rank 数增加对访存延迟的影响：更多 Rank 意味着更多片选切换，切换代价原文未量化。 ^[inferred]

## 来源

- `raw/sources/物理硬件/内存/内存物理结构.md` — SegmentFault 文章，按由小到大顺序拆解内存物理构成
- `raw/sources/物理硬件/内存/内存交织 memory interleaving.md` — 提供"地址位逐级选路"的交叉视角

另见摘要 [[summaries/memory-physical-structure]]。
