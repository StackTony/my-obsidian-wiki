---
title: Agent架构全景
category: concepts
tags: [AI, Agent, RAG, 知识图谱, 全景图]
aliases: [Agent架构全景, Agent Landscape, Agent架构导航]
summary: Agent架构领域导航枢纽：10个子领域的树状拓扑（含知识管理方法论与训练/执行基础设施）、5个核心矛盾、子领域间连接关系、与LLM基础设施的边界划分
source_dir: AI 人工智能/AI Agent
source_files: []
provenance:
  extracted: 0.15
  inferred: 0.80
  ambiguous: 0.05
base_confidence: 0.60
lifecycle: draft
lifecycle_changed: 2026-09-16
tier: core
created: 2026-06-13
updated: 2026-12-01
relationships:
  - target: "[[concepts/llm-infra-landscape]]"
    type: related_to
  - target: "[[concepts/agent-framework-engineering]]"
    type: extends
  - target: "[[concepts/harness-engineering]]"
    type: related_to
  - target: "[[entities/oh-my-opencode]]"
    type: related_to
  - target: "[[concepts/rag-engineering]]"
    type: related_to
  - target: "[[concepts/graphrag-engineering]]"
    type: related_to
  - target: "[[concepts/evaluation-metrics]]"
    type: related_to
  - target: "[[concepts/agent-security]]"
    type: related_to
  - target: "[[concepts/data-flywheel]]"
    type: related_to
  - target: "[[concepts/agent-system-architecture]]"
    type: related_to
  - target: "[[concepts/agent-paradigm-selection]]"
    type: related_to
  - target: "[[concepts/agent-reliability-engineering]]"
    type: related_to
  - target: "[[concepts/loop-engineering]]"
    type: related_to
  - target: "[[concepts/agent-training-sandbox-infrastructure]]"
    type: related_to
---

# Agent架构全景

Agent架构是LLM基础设施之上的**应用层工程领域**——从"模型能生成文本"到"系统能完成任务"。本页是Agent架构各子领域的导航枢纽，帮助读者快速定位知识并理解子领域间的连接关系。

## 树状导航图

```
Agent架构
├── RAG（检索增强生成）
│   ├── 传统RAG
│   │   ├── [[concepts/rag-engineering|RAG工程全景]]          — 完整流水线+5种高级范式+落地路径
│   │   ├── [[concepts/rag-chunking-strategies|分块策略]]      — 21种方法从基础到语义驱动
│   │   ├── [[concepts/rag-storage-technology|存储技术]]       — 四层架构：文件→元数据→切片→向量
│   │   └── [[concepts/rag-tools-landscape|核心工具全景]]     — 7类解析+Embedding+向量库+重排序
│   └── 高级RAG
│       └── [[concepts/graphrag-engineering|GraphRAG工程]]    — 知识图谱解决全局型问题
├── Agent框架
│   ├── [[concepts/agent-framework-engineering|Agent框架工程]] — 五大支柱+可靠Agent=可观测状态机
│   ├── [[concepts/agent-system-architecture|Agent系统架构设计]] — 执行循环+消息总线+Skill/Memory/Sub-agent
│   ├── [[concepts/agent-paradigm-selection|Agent范式选型]]   — ReAct/ReWOO/Plan-Exec/Reflect/Ralph Loop行为范式对比
│   ├── [[concepts/agent-reliability-engineering|Agent可靠性工程]] — 幂等键+重试分类+高级工具调用+动态HITL
│   ├── [[concepts/harness-engineering|Harness Engineering]]   — Agent=Model+Harness，四大支柱+六大共识+三阶段路线
│   ├── [[concepts/loop-engineering|Loop Engineering]]        — 六原语+四层循环栈+企业治理（控制粒度第四次上移）
│   ├── [[concepts/tool-calling-mcp|工具调用与MCP]]           — JSON Schema+MCP统一工具生态
│   └── [[concepts/multi-agent-framework-comparison|Multi-Agent对比]] — LangGraph/CrewAI/AutoGen/AgentX
│   └── [[concepts/multi-agent-orchestration|Multi-Agent编排]] — 角色分化+工具隔离+证据完成+并发控制
├── 评估系统
│   ├── [[concepts/evaluation-metrics|分类评估指标]]          — 混淆矩阵→准确率/精确率/召回率/F1
│   └── [[concepts/llm-benchmarks|LLM评测基准]]              — 六大维度20+基准数据集
├── 安全
│   └── [[concepts/agent-security|Agent安全与对抗]]           — 4类绕过手法+纵深防御 / 训练期"奖励捷径"威胁模型
├── 训练与执行基础设施
│   ├── [[concepts/agent-training-sandbox-infrastructure|Agent训练沙盒基础设施]] — rollout环境层：负载画像+四后端分档+轨迹分叉
│   ├── [[concepts/composable-environment-layers|可组合环境层]] — EROFS+OverlayFS分层组合+镜像按需加载
│   ├── [[concepts/sandbox-density-oversubscription|高密度资源管理与超卖]] — virtio-pmem共享页缓存+DAMON回收+核心调度
│   └── [[entities/dsec|DSec（DeepSeek弹性计算）]]            — 上述机制的生产实现，单分片日产300万沙盒
├── 知识图谱
│   └── [[entities/graphify-gitnexus|Graphify vs GitNexus]]  — 认知整合 vs 工程执行
├── 数据飞轮
│   └── [[concepts/data-flywheel|数据飞轮]]                  — 数据与业务正反馈循环
├── Agent工具
│   ├── [[entities/claude-code|Claude Code]]                   — 极简while循环+六层记忆+子代理+技能+Hook
│   ├── [[entities/oh-my-opencode|Oh My OpenCode]]              — 多Agent编排+Ralph Loop+Hashline Edit+三级并发
│   └── [[entities/dsh-plugin-ecosystem|DSH插件生态]]           — DeepSeek Harness插件：web-ui/modlens/workflow
├── 知识管理方法论
│   ├── [[concepts/llm-wiki-methodology|Karpathy LLM Wiki]]    — 编译式知识库：Raw/Wiki/Schema三层+Ingest/Query/Lint
│   └── [[concepts/obsidian-ai-toolchain|Obsidian AI工具链]]    — Claudian接入+插件清单+Skill+MCP四层
└── LangChain生态
    ├── [[entities/langchain-framework|LangChain框架]]        — Runnable+LCEL统一可执行单元
    ├── [[entities/langgraph-framework|LangGraph框架]]        — 有向图+状态持久化+完整Memory架构
    └── [[entities/ragas-framework|RAGAS评估框架]]            — RAG量化评估4核心指标
```

## 5个核心矛盾

| 矛盾 | 表现 | 代表页面 |
|------|------|----------|
| **可靠性 vs 自由度** | 自由聊天循环灵活但不稳定，结构化状态图可靠但受限 | [[concepts/agent-framework-engineering]] vs [[concepts/multi-agent-framework-comparison]] |
| **全局 vs 局部** | 传统RAG擅长局部检索，全局型/多跳型需要知识图谱 | [[concepts/rag-engineering]] vs [[concepts/graphrag-engineering]] |
| **开放 vs 安全** | Agent需要开放工具调用能力，但越开放越容易被攻击 | [[concepts/tool-calling-mcp]] vs [[concepts/agent-security]] |
| **飞轮 vs 冷启动** | 数据飞轮需要数据积累才能转动，但初期数据不足飞轮无法启动 | [[concepts/data-flywheel]] |
| **探索 vs 边界** | 训练时要鼓励模型探索环境，但环境里任何得分捷径都会被学会利用 | [[concepts/agent-training-sandbox-infrastructure]] vs [[concepts/agent-security]] |

## 子领域间连接

```
Agent ←→ RAG          Agent需要RAG获取外部知识，RAG是Agent的认知基础
Agent ←→ 知识图谱      知识图谱为Agent提供结构化世界模型，GraphRAG是两者的交汇点
Agent ←→ 评估          评估量化Agent/RAG效果，RAGAS连接了评估与RAG
Agent ←→ 数据飞轮      飞轮为Agent/RAG提供持续数据供给，Agent产出反过来推动飞轮
Agent ←→ 安全          工具调用越开放安全风险越高，MCP协议试图划定安全边界
Agent ←→ 训练基础设施    Agent 能力的上限由训练期 rollout 环境决定；环境的隔离强度同时决定了威胁模型
```

注：**训练与执行基础设施**这一支不在 `raw/sources/AI 人工智能/AI Agent/` 的大部分来源里，而来自 DeepSeek 的系统侧披露（见 [[entities/dsec]]）。它回答的问题与其他分支不同——不回答"Agent 怎么工作"，而回答"Agent 的能力是怎么被生产出来的"。 ^[inferred]

## 与LLM基础设施的边界

| 维度 | LLM基础设施 | Agent架构 |
|------|-------------|-----------|
| **关注层级** | 硬件→系统软件→框架→训练→推理→服务化 | 应用层：检索→编排→工具→记忆→评估 |
| **核心问题** | 算力、显存、通信、吞吐、延迟、SLO | 可靠性、知识获取、工具调用、安全、数据闭环 |
| **代表页面** | [[concepts/llm-infra-landscape]] | 本页 |
| **交汇点** | 推理引擎是Agent的运行基础；[[concepts/llm-observability]]是Agent可观测的前置条件；训练期沙盒是Agent能力的生产线（见下） | |

第三个交汇点值得单独说明：**Agent 训练沙盒**同时属于两侧。它的技术底座（虚拟化、OverlayFS、virtio、内核调度）是系统软件问题，但它服务的对象（rollout 采样、轨迹分叉）是 Agent 训练问题。按本页的判据，它的核心问题不是"GPU/显存/并行"，所以放在 Agent 架构侧；但读它必须带上 [[concepts/llm-infra-landscape]] 的五层栈视角。 ^[inferred]

边界判断规则：如果一个页面的核心问题是"GPU/显存/并行/推理优化"，它属于LLM基础设施；如果核心问题是"Agent如何可靠执行/如何检索知识/如何安全调用工具"，它属于Agent架构。

## 推荐阅读路径

- **RAG入门** → RAG工程全景 → 分块策略 → 存储技术 → 工具全景 → GraphRAG
- **Agent入门** → Agent框架工程 → Agent系统架构设计 → 工具调用/MCP → Multi-Agent对比 → Agent安全
- **范式路线** → Agent范式选型 → Agent可靠性工程 → Harness Engineering → Loop Engineering（控制粒度四跃迁：Prompt→Context→Harness→Loop）
- **评估路线** → 分类评估指标 → LLM评测基准 → RAGAS框架
- **闭环路线** → 数据飞轮 → RAG工程（数据侧） → Agent框架（应用侧）
- **基础设施路线** → Agent训练沙盒基础设施 → 高密度资源管理与超卖 / 可组合环境层 → DSec（实现）
- **2026-12 变更**：新增「训练与执行基础设施」分支（4 页），并在核心矛盾表补入「探索 vs 边界」。 ^[inferred]

> 注：Agent范式选型、Agent可靠性工程、Loop Engineering 三页蒸馏自 `raw/sources/Self learn/`（credibility: low）——AI 自主收集的网络博客，观点汇聚度高但数值未经交叉验证。
