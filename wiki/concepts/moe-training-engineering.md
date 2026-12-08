---
title: MoE训练工程
category: concepts
tags: [AI, LLM, MoE, 稀疏激活, 专家混合]
summary: MoE用稀疏激活换取参数规模——路由均衡、Expert Parallel和All-to-All通信才是真正的工程难点，而非"多几个专家"
source_dir: AI 人工智能/AI infra/大模型基础设施工程系列
source_files: [【大模型基础设施工程】08：MoE 训练工程.md, "../../AI Agent/Deepseek/MoE（混合专家）架构深度解析：原理、困境、优化与未来.md"]
provenance:
  extracted: 0.58
  inferred: 0.33
  ambiguous: 0.09
base_confidence: 0.75
lifecycle: draft
lifecycle_changed: 2026-06-02
tier: supporting
created: 2026-06-02
updated: 2026-12-02
relationships:
  - target: "[[concepts/llm-training-pipeline]]"
    type: extends
  - target: "[[concepts/llm-parallelism-strategies]]"
    type: uses
  - target: "[[entities/megatron-deepspeed]]"
    type: uses
  - target: "[[concepts/moe-routing-limits]]"
    type: related_to
---

# MoE训练工程

MoE（Mixture of Experts，专家混合）的核心是用**稀疏激活**换取参数规模：模型总参数很多，但每个token只激活少数专家，实际计算量远小于Dense模型。

省下的算力不是免费的，它被转移到了三处不显眼的地方——**路由的局部决策**、**专家间的 All-to-All 搬运**、**低精度的数值下溢**。本页讲工程实现侧（怎么训得动），能力边界侧见 [[concepts/moe-routing-limits]]。

## MoE演进

| 模型 | 专家数 | 激活/总参数 | 路由方式 | 关键创新 |
|------|--------|-------------|----------|----------|
| GShard | 每层数百专家 | ~2B / 数百B | Top-2 | 首次大规模MoE |
| Switch Transformer | 每层128专家 | ~1B / 1.6T | Top-1 | 单专家路由，简化计算 |
| Mixtral 8x7B | 每层8专家 | ~2B / 47B | Top-2 | 首个开源MoE基座 |
| DeepSeek-V2 | 每层160路由专家+2共享专家 | ~21B ^[inferred] / 236B | Top-6 | 细粒度+共享专家+MLA |
| DeepSeek-V3 | 每层256专家（部署口径：64 GPU） | ~37B / 671B | 原文未给具体 K | FP8全流程+DualPipe+无辅助损失负载均衡 |

> **口径校正（2026-12）**：原表把 V2 与 V3 合成一行 `DeepSeek-V2/V3 … 236B … Top-6`，但 236B 是 V2 的总参数，V3 是 671B（单次推理激活约 37B、稀疏度 >90%）。V3 的 671B/37B 来自本轮新增的知乎长文，该文同时把 671B 归给「DeepSeek-V3/V4」，归属不严谨，故标 `^[ambiguous]`；V3 的 Top-K 具体取值两篇来源均未给出，**不得**把 V2 的 Top-6 顺延到 V3。

## 路由的微观机制

一个 token 的路由只有四步：隐状态过门控网络 → 得到每个专家的分数/概率 → 取 Top-K → 分发到选中专家做 FFN 后加权求和回写。**关键在于这四步逐 token 独立完成**，不看该 token 之前去过哪里、之后会被谁引用。

两个直接推论：

- **它是条件计算，不是降显存**：671B 权重仍须全部驻留显存，MoE 省的是乘加次数（FLOPs），不是 HBM 占用。这是推理部署时 MoE 比同算力 Dense 更吃显存的原因。
- **批内组成逐 token 而变**：不同 token 路由到不同专家，连续批（continuous batching）下每个 expert 收到的是动态子集，算子融合与 kernel 选型都更难。 ^[inferred]

## 三个工程难点

### 1. 路由均衡（Load Balancing）
- 问题：如果所有token都路由到同一个专家，其他专家空闲→浪费计算和显存
- 解决方案：
  - **Auxiliary Loss**：在训练目标中加入负载均衡惩罚项
  - **Expert Choice路由**：让专家选择token而非token选择专家
  - **共享专家**：DeepSeek首创，1-2个专家始终激活，处理通用知识 ^[inferred]
- **辅助损失是有毒的**：「均匀」与「正确」是两个目标。为均衡而硬派 token，等于用模型质量换训练稳定性。DeepSeek 的路线是**去掉辅助损失**，改用无辅助损失的负载均衡（给每个专家一个可学习 bias 按负载动态调整）。 ^[ambiguous]
- 其余三条稳定性手段（均出自同一篇低可信度来源）：
  - **熵正则化 + 历史状态记忆**：用滑动窗口或 EMA 记住各专家的历史负载，抑制路由在相邻 token 间跳变；原文称相邻 token 专家切换频率降低 **30% 以上**。^[ambiguous]
  - **归一化 Sigmoid 门控**：用有界平滑的 sigmoid 替 softmax，分数不因专家数增加而稀释。
  - **细粒度专家分割 + 共享专家锚定**：把专家切小、多选几个，同时用共享专家兜住公共知识，降低单个路由误判的代价。

### 2. Expert Parallel（专家并行）
- 每个GPU只存储一部分专家的权重 → EP
- Token路由到其他GPU的专家 → All-to-All通信
- All-to-All通信量 = batch_size × hidden_dim × 2（send+receive）
- 通信瓶颈：跨节点[[concepts/gpu-interconnect-networks|GPU互联]]的All-to-All比AllReduce更难优化 ^[inferred]
- **规模感**：DeepSeek 的 256 个专家分布在 64 张 GPU 上，每个 token 都要跨卡搬运；低可信度来源给出的实测口径是**显卡算力闲置 40% 以上**，成本结构从「算力为主」倒向「带宽与显存搬运为主」。 ^[ambiguous]

### 3. All-to-All通信优化
- MoE训练的通信热点是All-to-All（而非AllReduce）
- 优化策略：
  - **Expert Placement**：热点专家多放几个GPU副本
  - **通信计算重叠**：发送上一批token时同时计算当前批
  - **DualPipe**：DeepSeek的PP+EP并行方案，通信和计算流水重叠 ^[inferred]
  - **DeepEP**：专家并行专用通信库，三件事——FP8 传输（省约 **50%** 带宽）、动态路由聚合、异步预取。配合上述手段，GPU 空闲时间从 40%+ 降到**不足 10%**，跨节点 All-to-All 流量降 **60% 以上**。 ^[ambiguous]

## FP8 训练：精度账怎么算

DeepSeek-V3 是 FP8 全流程训练落地的标志性案例，但 MoE 对精度比 Dense 更敏感——路由分数与专家输出都要经过低精度 GEMM。

- **动态范围只有 FP16 的 1/256**：E4M3 最大约 ±448、最小精度约 0.0625，小梯度直接下溢成 0。 ^[ambiguous]
- **分块缩放是关键补丁**：每 128 个参数为一个块，每块独立缩放因子，把局部动态范围拉回可用区间。
- **选择性降精度**：GEMM 走 FP8，Softmax / LayerNorm / 反向关键层留给 FP16-BF16。这样能同时拿到约 **2×** 吞吐量和可接受的精度。
- **精度损失数字本身有争议**：同一来源一处说 FP8 对比 FP16 会损失约 **1%–3%** 绝对精度，另一处说控制在 **0.25% 以下**（MMLU 等基准）。两个数字互斥，标 `^[ambiguous]`，不做调和。详见 [[concepts/llm-quantization-engineering]]。

## [[concepts/llm-inference-engine|LLM推理引擎]]视角下的MoE推理挑战

- **Expert权重加载**：总参数远大于激活参数，显存瓶颈更严重；671B 权重需常驻，37B 只是计算量
- **路由决策开销**：每个token需要路由计算（Gating网络），增加延迟
- **动态batch**：不同token路由到不同专家，batch组成因token而异 ^[inferred]
- **KV Cache 是另一半账**：MLA 把 KV 压到约 2 MB/token（FP8，128头×7168维），1M token×32 层约 64 GB；压缩率 **93.3%**。长上下文的可行性一半靠 MLA，不是靠 MoE。 ^[inferred] 详见 [[concepts/llm-inference-engine]]

## 能力边界

工程优化能让 MoE 训得动、跑得快，但改不了路由的局部性前提：路由只看单 token、无状态、不可回溯，所以"全局一致性"没有负责人。这是长文召回衰减、跨段语义断裂、置信度漂移的共同机制假设。

**目前它只是假设** —— 支撑材料是一篇自述未部署验证的个人专栏，没有对照实验。详见 [[concepts/moe-routing-limits]]。

## 未解问题

- DeepSeek-V3 的路由 Top-K 具体取值，现有两篇来源均未给出；原页面 `Top-6` 实为 V2 口径。 ^[ambiguous]
- 「无辅助损失负载均衡」在超大规模（数千专家）下是否仍稳定，来源未讨论。 ^[ambiguous]
- `~21B` 是 V2 激活参数的常见口径，但不在本轮两篇来源的原文中，按推断标注。 ^[inferred]
- FP8 精度损失的 1%–3% 与 0.25% 两个数字互斥，需要第三方基准复核。 ^[ambiguous]

## 来源

- 大模型基础设施工程系列08：MoE 训练工程（raw/sources/AI 人工智能/AI infra/大模型基础设施工程系列/）—— 主来源，工程实现侧
- `raw/sources/AI 人工智能/AI Agent/Deepseek/MoE（混合专家）架构深度解析：原理、困境、优化与未来.md`（**跨目录来源，`source_files` 中以 `../../` 相对路径登记**；低可信度个人专栏）—— 补充路由微观机制、FP8 细节、DualPipe/DeepEP 收益数字与能力批判
- 蒸馏至 [[summaries/moe-architecture-deep-dive]]、[[concepts/moe-routing-limits]]
