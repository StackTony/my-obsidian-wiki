---
title: LEANN：不存向量，按需重算的低存储向量索引
category: summaries
tags: [RAG, 向量库, 存储优化, HNSW, 本地部署]
aliases: [LEANN, Leann, 低存储向量索引, Low-Storage Vector Index]
source_dir: AI 人工智能/AI Agent/向量数据库
source_files: [LEANN-让你的电脑成RAG神器，97%存储节省率.md]
summary: 微信公众号项目介绍文：LEANN 主张个人电脑上做本地 RAG 不必常驻全部 embedding，改由图剪枝+按需重算；宣称 60M 切片 6GB vs 传统 201GB，后端可选 HNSW/DiskANN。
provenance:
  extracted: 0.62
  inferred: 0.21
  ambiguous: 0.17
base_confidence: 0.44
lifecycle: draft
lifecycle_changed: 2026-12-03
tier: supporting
created: 2026-12-03
updated: 2026-12-03
relationships:
  - target: "[[concepts/rag-storage-technology]]"
    type: extends
  - target: "[[entities/vector-database-comparison]]"
    type: related_to
  - target: "[[concepts/rag-engineering]]"
    type: implements
---

# LEANN：不存向量，按需重算的低存储向量索引

一篇微信公众号项目介绍文（`mp.weixin.qq.com/s/7557WJXw0O9FL6NCf-MuyA`），标题主打「97% 存储节省」。它介绍的开源项目 **LEANN**（`github.com/yichuan-w/LEANN`，Python）目标是**在个人笔记本上跑私有 RAG**——把本地文件、邮件、浏览器历史、聊天记录喂进去，语义检索，数据不出本机。

正文是典型的产品速览体：项目概述 / 核心功能 / 优势亮点 / 安装与使用 / 应用场景 / 架构与原理 / 基准测试，无作者、无发表日期。文中的唯一插图指向 `i-blog.csdnimg.cn`（CSDN 图床），说明这是一篇**跨平台搬运拼合**的介绍文，不是项目作者的原始设计文档。

## 概述

常规向量库的成本结构是「**存**」：原始文本切片 + 每个切片的 embedding + 近似最近邻图（HNSW / DiskANN）索引，三份数据都落在磁盘（追求速度时进一步塞进内存）。一亿条切片往往对应百 GB 级占用。

LEANN 的立论是：**个人场景下 embedding 可以不算好存着，用的时候再算**。检索时先在剪枝过的图上游走定位候选，再对候选按需调 embedding 模型现算、现比。存储的是图和文本，不是向量矩阵。

文中给的量级对比：**6000 万文本切片，LEANN 占 6 GB，传统方案占 201 GB**。^[ambiguous]

## 核心观点

- **它的省钱姿势不是「压得更小」，而是「根本不存」**。这是与 [[concepts/rag-storage-technology]] 里已有的两条路（量化压缩、磁盘驻留）**结构上不同**的第三条路，见下文「与既有降存储路线的判据差异」。
- **三项技术支撑这个主张**：① **基于图的选择性重新计算**（graph-based selective recomputation）——只为真正可能命中的候选现算 embedding；② **高程度保留剪枝**（high-degree preserving pruning）——剪图时保住高度数节点，避免枢纽被削掉导致图连通性崩塌；③ **动态批处理 + 两级搜索**——把零散的现算请求攒成批，减少重复调用开销。
- **剪枝必须保度数，否则图就废了**。这是整个方案能否成立的关键约束：HNSW 类图的检索质量依赖高连通节点作为「高速公路」，无差别剪枝会让长程跳转断裂。^[inferred]
- **后端是可选的，不是唯一的**：默认 **HNSW**（存储节省最大化，适合多数数据集），可切 **DiskANN**（搜索性能更好，速度-精度折中更优）。注意这意味着 LEANN 在 DiskANN 模式下**自己也用**「向量下盘」这条路，它真正的独立贡献只有「按需重算」。^[inferred]
- **定位是个人/端侧，不是服务端高并发**。卖点是隐私（不经 OpenAI/云）、轻量、可搬迁知识库、能吃杂乱个人数据；这些都不是线上高 QPS 场景要的东西。
- **作者声称精度与传统方案持平**，但文中没有给基准名、召回率数字或数据集说明。 ^[ambiguous]

## 关键技术参数

| 项 | 内容 |
|----|------|
| 项目地址 | `github.com/yichuan-w/LEANN` |
| 语言 / star | Python；`stars: 6.0k`（文中未标统计日期） ^[ambiguous] |
| 核心索引 | 图 + 高程度保留剪枝 + 按需重算 embedding |
| 后端选项 | HNSW（默认，省存储）/ DiskANN（更快） |
| 三层 API | `LeannBuilder`（建索引）/ `LeannSearcher`（检索）/ `LeannChat`（对话封装） |
| CLI 能力 | build / search / 交互式 chat / list / delete |
| 安装 | `uv pip install leann`；全局 CLI 用 `uv tool install leann-core --with leann` |
| 附加能力 | metadata 过滤、**grep 精确文本匹配**、embedding 模型/搜索策略可配 |
| 论文 | arXiv `2506.08276`《LEANN: A Low-Storage Vector Index》 ^[ambiguous] |

**可接入的数据源**：本地文件系统、邮件、浏览器历史、聊天记录（微信 / iMessage）、Agent 记忆、实时数据（Slack / Twitter）、代码仓库、外部知识库。

**应用场景**（文中列举）：个人文档问答（PDF/TXT/MD）、开发者工作流（**与 Claude Code 集成**做语义代码检索与上下文感知调试）、Slack 团队消息检索、Twitter 书签检索。

## 与既有降存储路线的判据差异

本 vault 原先记录了两条降低向量存储成本的路线，LEANN 补上第三条，三者的**判据**不同：

| 路线 | 做法 | 代价 | 代表 |
|------|------|------|------|
| ① 压得更小 | 量化：fp16 / int8 SQ / PQ / RaBitQ | 精度损失（RaBitQ 号称 <5%） | [[entities/vector-database-comparison]] |
| ② 搬到更便宜的介质 | 向量与全精度副本放 SSD，内存只留 PQ 码 | 查询延迟上升（DiskANN P99 <10ms） | DiskANN / Vamana |
| ③ **根本不存** | 只存图与原文，embedding 检索时现算 | **算力换存储**：每次查询都要跑 embedding 推理 | LEANN |

路线 ③ 的取舍性质与 ①② 完全不同：①② 是**精度或延迟**换存储，③ 是**GPU/CPU 算力**换存储。这解释了它为什么只适合个人端侧——单机、低 QPS、文档量百万级时，多花的算力是免费的，省下的 200 GB 磁盘是真金白银；换成线上高并发，同样逻辑立刻变成灾难。^[inferred]

反过来说，本 vault 里「存储是不可避免的成本」这个隐含前提，在**个人规模**下被这条路线部分证伪了；但它在服务端不成立，二者不是替代关系。

## 未解问题

- **全部关键数字均无法离线核实**：97% 节省率、60M 切片 6 GB vs 201 GB、「精度与传统持平」——文中没有一个基准名、数据集名或召回率数值。本轮 tavily MCP 连接超时（30000ms），无法联网比对论文原文。 ^[ambiguous]
- **arXiv 编号 `2506.08276` 与项目归属待确认**：`2506` 对应 2025 年 6 月，但文中未给论文标题外的任何可交叉验证信息（作者、机构、会议）。 ^[ambiguous]
- **`stars: 6.0k` 无统计日期**，属易过期数字，引用时须重新核对。
- **按需重算的实际延迟代价文中完全没给**。查询时要跑多少次 embedding 推理、单次查询耗时多少、是否依赖 GPU——这三项缺失使「速度-精度折中更优」无从判断。这是整篇最强的成本主张的最弱证据面。 ^[inferred]
- **与 Claude Code 的集成只有一句话**，没有说明是 MCP server、插件还是 CLI 调用。

## 来源

- `raw/sources/AI 人工智能/AI Agent/向量数据库/LEANN-让你的电脑成RAG神器，97%存储节省率.md` — 微信公众号搬运文，`credibility: low`，单篇 blog 级来源，`base_confidence` 按公式为 0.44
- 相关概念：[[concepts/rag-storage-technology]] — RAG 存储四层架构，本页为其 Layer 4「存储优化」补第三条路线
- 相关实体：[[entities/vector-database-comparison]] — 向量库选型总览，含 RaBitQ / DiskANN 两条既有降存储路线
- 相关概念：[[concepts/rag-engineering]] — RAG 工程全景，索引三元组出处
