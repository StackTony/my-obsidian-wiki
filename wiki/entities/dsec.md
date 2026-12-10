---
title: DSec（DeepSeek 弹性计算）
category: entities
tags: [AI, DeepSeek, 沙盒, 基础设施, Agent]
aliases: [DSec, DeepSeek Elastic Compute, DeepSeek 弹性计算]
summary: DeepSeek 自研的 Agent 训练沙盒平台，支撑 V3.2→V4.1 全部训练/评测/数据预处理的沙盒负载；四种执行后端 + libdsec SDK，单分片日产约 300 万沙盒、峰值并发超 38 万。
source_dir: AI 人工智能/AI Agent/Deepseek
source_files: [DeepSeek 弹性计算 (DSec)：面向大规模 Agent 训练的沙盒基础设施.md]
provenance:
  extracted: 0.85
  inferred: 0.12
  ambiguous: 0.03
base_confidence: 0.44
lifecycle: draft
lifecycle_changed: 2026-12-01
tier: supporting
created: 2026-12-01
updated: 2026-12-01
relationships:
  - target: "[[concepts/agent-training-sandbox-infrastructure]]"
    type: implements
  - target: "[[concepts/composable-environment-layers]]"
    type: implements
  - target: "[[concepts/sandbox-density-oversubscription]]"
    type: implements
  - target: "[[entities/dsh-plugin-ecosystem]]"
    type: uses
  - target: "[[concepts/container-vs-microvm]]"
    type: uses
---

# DSec（DeepSeek 弹性计算）

DSec（DeepSeek Elastic Compute）是 DeepSeek 自研的沙盒基础设施，承载 DeepSeek-V4 的**全部**训练、评测与数据预处理流程中的沙盒负载（从 V3.2 到 V4.1）。技术报告公开于 arXiv 2609.22978。

## 简介

定位一句话：**给 Agent 训练用的"运行 Agent 的平台"**。它同时承担三类工作——训练期的 rollout 环境、评测环境、以及用 Agent 自动构建环境——三者统一在同一平台上，从而保证"构建环境 == 运行时环境"。

## 关键属性

| 属性 | 值 |
|------|-----|
| 归属 | DeepSeek |
| 接入方式 | 统一 Python SDK `libdsec` |
| 执行后端 | FnCall / Container / MicroVM / Full VM |
| 环境分层 | base image + workspace + toolkit（EROFS 存储，OverlayFS 组合） |
| 镜像存储 | 3FS 分布式文件系统 + 按需加载（实际访问 4.2%–13.3%） |
| CPU 超卖 | 生产环境 >50 倍 |
| 快照机制 | `pack_diff` 增量快照，支持轨迹分叉 |
| 安全 | AppArmor（文件/套接字）+ eBPF（网络白名单） |
| 单分片规格 | 约 160 台服务器 / ~3 万 CPU 核 / 250 TB 内存 |
| 单分片吞吐 | 约 300 万沙盒/天，峰值并发 >38 万，>5,000 创建/秒 |
| 技术报告 | arXiv 2609.22978 |

## 与其他实体的关系

- **[[entities/dsh-plugin-ecosystem|DeepSeek Harness]]** 在 DSec 里被作为 **toolkit 层**的典型例子列出——即 DSH 是跑在 DSec 沙盒里的工具包，而不是与 DSec 平级的平台。这是一个明确的、由来源直接给出的层级关系。 ^[inferred]（来源只说"工具包，例如 DeepSeek Harness"，未展开二者接口）
- **与 [[concepts/container-vs-microvm]] 的容器/microVM 生态**：DSec 不是某个开源运行时的替代品，而是把多种后端统一在自己的调度与存储层之下——它的价值在"上层统一"，而非"下层自研"。 ^[inferred]
- **与 [[concepts/llm-infra-landscape|大模型基础设施五层栈]]**：DSec 位于"应用/运营"层与"系统软件"层之间——它消费虚拟化能力（MicroVM/virtio/OverlayFS），向上支撑 RL 训练流水线。现有五层栈没有这一层，见该页的更新说明。

## 设计取向（提炼）

1. **先认清负载画像，再谈架构** — 脉冲创建、CPU 闲置、内存驻留、环境异构、抢占中断，五条特征几乎推导出全部设计。
2. **不为 Agent 训练和造环境各建一套平台** — 统一到同一个平台，顺带获得构建/运行时一致性。
3. **把状态所有权放在不可抢占侧** — 抢占从"回滚"变成"暂停"。
4. **承认防御上限** — 对内核缺陷级破坏"目前仍缺乏通用防御机制"，写在正式发布的技术博客里。

## 来源

- `raw/sources/AI 人工智能/AI Agent/Deepseek/DeepSeek 弹性计算 (DSec)：面向大规模 Agent 训练的沙盒基础设施.md`
- 摘要页：[[summaries/dsec-sandbox-infrastructure]]
