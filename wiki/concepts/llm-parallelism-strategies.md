---
title: LLM并行策略
category: concepts
tags: [AI, LLM, 并行, 3D并行, ZeRO, 训练]
summary: 3D并行策略（DP/TP/PP/SP/EP/ZeRO）的组合选择：按瓶颈组合——内存切DP、计算切TP、通信切PP
source_dir: AI 人工智能/AI infra/大模型基础设施工程系列
source_files: [【大模型基础设施工程】06：3D 并行深度——数据  -  张量  -  流水  -  序列  -  ZeRO.md, "../../AI Agent/Deepseek/MoE（混合专家）架构深度解析：原理、困境、优化与未来.md"]
provenance:
  extracted: 0.63
  inferred: 0.30
  ambiguous: 0.07
base_confidence: 0.75
lifecycle: draft
lifecycle_changed: 2026-06-02
tier: core
created: 2026-06-02
updated: 2026-12-02
relationships:
  - target: "[[concepts/llm-training-pipeline]]"
    type: uses
  - target: "[[concepts/gpu-interconnect-networks]]"
    type: uses
  - target: "[[concepts/cuda-software-stack]]"
    type: uses
  - target: "[[entities/megatron-deepspeed]]"
    type: uses
---

# LLM并行策略

万卡训练中，DP、TP、PP、SP、EP、ZeRO不是都开越多越好。正确做法是按瓶颈组合——哪些并行策略切的是内存、哪些切的是计算、哪些切的是通信。

## 六种并行策略对比

| 策略 | 切分对象 | 内存节省 | 通信开销 | 适用场景 |
|------|----------|----------|----------|----------|
| **DP（数据并行）** | 数据batch | 优化器状态可切（ZeRO） | AllReduce梯度 | 模型能装进单卡时首选 |
| **TP（张量并行）** | 模型权重矩阵 | 权重和激活按切分比减少 | AllReduce每层前后 | 单节点NVLink内通信快 |
| **PP（流水并行）** | 模型层 | 各stage只存自己层 | 点对点传递激活 | 跨节点、网络慢时 |
| **SP（序列并行）** | 序列长度/token | 激活按token数切 | AllGather/ReduceScatter | 长上下文训练 |
| **EP（专家并行）** | MoE专家 | 各GPU只存部分专家 | All-to-All路由分发 | MoE模型 |
| **ZeRO** | 优化器状态/梯度/权重 | 三级递增 | 与DP相同但通信量不同 | 大模型DP时节省显存 |

## 三个约束

1. **内存约束**：权重+优化器+激活+临时buffer必须装进HBM → DP+ZeRO、TP、PP分别切不同部分
2. **通信约束**：TP要求NVLink（600GB/s）、PP可走InfiniBand（400Gbps） → TP放节点内、PP放节点间
3. **流水bubble**：PP的stage间存在空闲时间 → micro-batch填充、 interleaved schedule减少bubble

## 组合策略

### 小模型（<7B）→ DP为主
- 单卡装下全部权重+优化器+激活
- ZeRO-1切优化器状态即可，通信仅AllReduce梯度

### 中等模型（7B-70B）→ DP + TP
- 单节点8卡，TP=8在NVLink内切权重
- DP跨节点，ZeRO-2切优化器+梯度

### 大模型（70B+）→ DP + TP + PP（3D并行）
- TP在节点内切权重（TP=4或8）
- PP跨节点切层（PP=2或4）
- DP跨更多节点，ZeRO-3切全部状态

### MoE模型 → DP + EP + TP/PP
- EP按专家切分，All-to-All通信
- 共享专家不走EP，用TP/PP处理
- DeepSeek的DualPipe方案：PP+EP同时优化 ^[inferred]

#### EP 的通信账为什么比 TP/PP 更难

MoE 的通信热点不是 AllReduce，而是 **All-to-All**：每个 token 的路由结果逐 token 而变，因此通信的**目标集合在运行时才确定**，无法像 TP 的 AllReduce 那样提前切好固定分片、也没法用固定拓扑做静态调度。 ^[inferred]

三个后果：

- **流量不可预测**：热点专家会被反复打到，冷门专家几乎不动，负载不均直接变成链路不均。
- **算子细碎**：All-to-All 被切成大量中小消息，内核启动开销与 CPU 下发成为新的瓶颈 ^[inferred]
- **与 PP 的气泡互相纠缠**：PP 的 bubble 是「等下一 stage」，EP 的等待是「等别的 rank 回包」，两者叠加会放大空闲。

#### DualPipe 与 DeepEP 的分工

| 手段 | 针对的浪费 | 量级（单篇低可信度来源） |
|------|-----------|------------------------|
| **DualPipe** | PP 与 EP 的流水气泡：让前向/反向的通信与计算在时间轴上双向重叠 | GPU 空闲从 **40% 以上** 降到 **不足 10%** ^[ambiguous] |
| **DeepEP**（专家并行通信库） | All-to-All 本身的带宽与延迟 | FP8 传输省约 **50%** 带宽；动态路由聚合；异步预取；跨节点 All-to-All 流量降 **60% 以上** ^[ambiguous] |

> 这些数字来自单篇低可信度个人专栏，未与官方技术报告核对，作量级参考而非精确值。编排是纯软件侧的收益——**并行策略的边际收益越来越来自「怎么重叠」，而不是「切多少份」**。 ^[ambiguous]

分工的判据很简单：**DualPipe 是时间维度的优化（把等待填满），DeepEP 是空间维度的优化（让每次搬运更便宜）**。两者不替代，缺一个都只能拿回一半收益。 ^[inferred]

详见 [[concepts/moe-training-engineering]] 的「All-to-All通信优化」一节。

## ZeRO三级详解

| 级别 | 切分内容 | 显存节省 | 通信量 |
|------|----------|----------|--------|
| **ZeRO-1** | 优化器状态 | 4×（Adam占大头） | =DP（AllReduce梯度） |
| **ZeRO-2** | 优化器+梯度 | 8× | ReduceScatter梯度+AllGather权重 |
| **ZeRO-3** | 优化器+梯度+权重 | N×（N=DP数） | AllGather权重每层前后 |

ZeRO-3的通信量是DP的1.5倍，但换来的是显存N倍节省——权衡取决于瓶颈在哪。 ^[inferred]

## 工程要点

- **不是越多越好**：TP增加→通信增加，PP增加→bubble增加，EP增加→All-to-All增加。组合需按瓶颈算账 ^[inferred]
- **拓扑优先**：TP放NVLink域内、PP放跨节点、DP放更大范围——通信带宽决定并行策略的效率上限 ^[inferred]
- **FSDP vs ZeRO**：PyTorch FSDP ≈ ZeRO-3，但实现不同；DeepSpeed ZeRO提供更多控制选项 ^[inferred]

## 来源

- 大模型基础设施工程系列06：3D并行深度（raw/sources/AI 人工智能/AI infra/大模型基础设施工程系列/）—— 主来源
- `raw/sources/AI 人工智能/AI Agent/Deepseek/MoE（混合专家）架构深度解析：原理、困境、优化与未来.md`（**跨目录来源，`source_files` 中以 `../../` 相对路径登记**；低可信度个人专栏）— DualPipe/DeepEP 的收益数字
- 蒸馏至 [[summaries/moe-architecture-deep-dive]]