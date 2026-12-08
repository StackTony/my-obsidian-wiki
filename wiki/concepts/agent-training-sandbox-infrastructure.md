---
title: Agent 训练沙盒基础设施
category: concepts
tags: [AI, Agent, 沙盒, 强化学习, 基础设施]
aliases: [Agent训练沙盒, Agent sandbox, rollout 基础设施]
summary: Agent RL 训练的隐藏瓶颈是沙盒而非 GPU：负载画像（突发创建/CPU 闲置/内存驻留/环境异构/抢占中断）决定架构，四后端分档、环境三层组合、rollout 与训练解耦、增量快照支撑轨迹分叉。
source_dir: AI 人工智能/AI Agent/Deepseek
source_files: [DeepSeek 弹性计算 (DSec)：面向大规模 Agent 训练的沙盒基础设施.md]
provenance:
  extracted: 0.52
  inferred: 0.43
  ambiguous: 0.05
base_confidence: 0.50
lifecycle: draft
lifecycle_changed: 2026-12-01
tier: core
created: 2026-12-01
updated: 2026-12-01
relationships:
  - target: "[[concepts/rlhf-alignment-pipeline]]"
    type: extends
  - target: "[[concepts/llm-training-pipeline]]"
    type: related_to
  - target: "[[concepts/container-vs-microvm]]"
    type: uses
  - target: "[[concepts/composable-environment-layers]]"
    type: uses
  - target: "[[concepts/sandbox-density-oversubscription]]"
    type: uses
  - target: "[[concepts/agent-security]]"
    type: related_to
  - target: "[[concepts/agent-architecture-landscape]]"
    type: related_to
---

# Agent 训练沙盒基础设施

LLM 训练基础设施的讨论通常止步于"万卡并行 + 容错 + checkpoint"。但一旦训练目标是 **Agent**——模型要学会读代码、改文件、装依赖、跑测试、起服务——瓶颈就从 GPU 侧移到了**环境侧**。本页蒸馏 DSec（见 [[entities/dsec]]）披露的这类系统的设计逻辑，并与已有的训练/对齐/虚拟化知识对接。

## 概述

Agent 训练与常规 SFT/对齐的关键差别：**奖励来自模型在真实环境中的行为结果**，而不是标注好的偏好对。这意味着训练循环里必须嵌入一个能跑代码、能保存状态、能被反复重置与分叉的执行环境——即沙盒。 ^[inferred]

沙盒不是"一次性容器"。它必须：

- 在多轮交互中**保留状态**（文件、进程、已装依赖）——一次 `pip install` 之后的环境，下一轮还得是那个环境；
- 能在任意一轮被**快照 / 恢复 / 分叉**（轨迹分叉的需求，见下）；
- 在训练任务被抢占时**不随之死亡**。

## 核心观点

### 负载画像决定了全部设计取舍

| 特征 | 后果 |
|------|------|
| 创建请求脉冲式突发 | 镜像/环境的供给路径必须极快，且不能靠"提前全量拉取" |
| CPU 长期闲置（约 90% 沙盒平均 ≤ 申请量 5%） | 可以做极端 CPU 超卖（生产 >50 倍） |
| 内存需持续驻留 | 内存是真正的稀缺资源，必须靠共享页缓存与空闲页回收 |
| 环境种类极多、基础镜像复用率低 | 必须做分层组合，否则任何一处更新都触发大规模重建 |
| 任务时间长 + 训练被抢占 | 执行循环必须与可抢占的 GPU 池解耦 |

这张表是本页最重要的产出：**先认清负载画像，架构选择几乎是推导出来的**，而不是照着通用云原生经验套。 ^[inferred]

### 四后端分档：隔离强度是一条连续光谱

FnCall（复用预置容器的短任务）/ Container（通用软件工程与工具调用）/ MicroVM（安全类任务）/ Full VM（图形、Android 等完整 OS）。统一由一套 SDK 接入，按任务选择。

这与 [[concepts/container-vs-microvm]] 的结论同构：容器与 microVM 不是替代关系而是**信任边界的分档**。生产系统不会只押一种。 ^[inferred]

### 环境三层组合：base image / workspace / toolkit

三层各自版本化、各自更新、运行时用 OverlayFS 叠加，存储用 EROFS（元数据与数据分离 + 跨镜像去重）。详见 [[concepts/composable-environment-layers]]。

### rollout 与 GPU 训练解耦

早期架构里 Agent 执行循环与 GPU 训练同处一个 Pod，抢占后要靠**重放命令日志**把"框架保存的进度"与"沙盒真实状态"重新缝合。这是一个典型的分布式状态一致性问题，复杂度高、跨组件协调成本大。

V4.1 起的解法是把执行逻辑整体搬出 GPU 池，拆成两层：

```
可抢占 GPU 资源池               不可抢占（或独立管理）的沙盒侧
┌──────────────┐          ┌─────────────────────────────┐
│ 训练任务      │  ←────→  │ 工作容器（管沙盒、推进交互）  │
│ (随时被抢占)  │          │    └── Agent 沙盒（框架+工具包）│
└──────────────┘          └─────────────────────────────┘
                              ↑ 进度与环境状态都保存在这边
```

要点不是"拆进程"，而是**把状态所有权从可抢占侧转移到不可抢占侧**。抢占变成"暂停"而非"回滚"。 ^[inferred]

### 快照即数据：每一轮交互都能变成环境

`pack_diff` 增量快照让 Agent 能指挥平台对沙盒打增量快照并恢复为新沙盒。两个推论：

1. **环境自举**：造环境的 Agent 本身跑在它造的环境里 → 构建环境与运行时环境天然一致，不需要两套平台。
2. **轨迹分叉**：第 k 步存快照，从同一状态起多个沙盒并行探索，共享只读层、只记变更。这是 RL 采样效率的结构性提升——不用重跑分叉之前的全部步骤。 ^[inferred]

能力边界需记住：MicroVM 快照覆盖内存 + 进程状态，容器侧目前主要只有磁盘级快照。**快照粒度决定了哪种后端能真正支撑"分叉后继续跑服务"类任务。**

## 关键细节

### 与已有训练知识的位置关系

已有页面把训练拆成 Pre-train → 中训 → SFT → 对齐四段（[[concepts/llm-training-pipeline]]），对齐段里 GRPO 被描述为"同一问题生成多个回答、组内相对排名"（[[concepts/rlhf-alignment-pipeline]]）。在**语言任务**上这只需要采样；在 **Agent 任务**上，每个"回答"其实是一条与环境交互的长轨迹，需要真实执行环境才能产生。

所以本页的位置是：**GRPO/RL 的 rollout 层，在语言任务上隐形的部分，在 Agent 任务上长成了一整套基础设施。** ^[inferred]

### 规模量级参照

单分片 160 台服务器 / 约 3 万核 / 250 TB 内存；日产约 300 万沙盒、峰值并发 >38 万、每秒创建 >5,000 个。这组数字的用途是校准直觉：**"沙盒创建速率"是这类平台的一等 SLO**，而不是容器平台的附属指标。 ^[inferred]

### 与 Agent 运行时的边界

本页讲的是**训练期**的沙盒；Agent 产品运行期用的是另一套执行环境（本地工具循环、Claude Code 式 CLI、MCP 工具）。二者共享的问题（隔离、状态持久化、工具权限）相同，但优化目标不同：训练期重吞吐与成本，运行期重交互延迟与可观测。 ^[inferred]

## 未解问题

- 沙盒内产生的轨迹如何落成训练样本的"一行一样本"格式？增量快照（环境态）与对话轨迹（文本态）是两套数据，对齐口径未在本来源中出现。
- 轨迹分叉在容器后端只有磁盘级快照时，能否支撑"分叉后继续跑一个已启动的服务"？
- 超卖 50 倍以上时，时延敏感任务与宽松任务的判定与调度策略细节未公开。
- 沙盒逃逸/内核缺陷破坏目前无通用防御，长期是否只能靠 MicroVM/Full VM 兜底？

## 来源

- `raw/sources/AI 人工智能/AI Agent/Deepseek/DeepSeek 弹性计算 (DSec)：面向大规模 Agent 训练的沙盒基础设施.md` — 主要来源
- 摘要页：[[summaries/dsec-sandbox-infrastructure]]
