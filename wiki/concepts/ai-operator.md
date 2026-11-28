---
title: 算子（AI Operator）
category: concepts
tags: [AI, 算子, kernel, GPU, 编译]
aliases: [算子, operator, AI算子, 神经网络算子]
source_dir: AI 人工智能/AI infra
source_files: [算子.md]
summary: 算子是深度学习最小的可执行计算单元，也是抽象计算图与硬件 kernel 之间的桥梁——它决定模型能不能跑、跑得多快。
provenance:
  extracted: 0.68
  inferred: 0.30
  ambiguous: 0.02
base_confidence: 0.44
lifecycle: draft
lifecycle_changed: 2026-11-28
tier: supporting
created: 2026-11-28
updated: 2026-11-28
relationships:
  - target: "[[concepts/cuda-software-stack]]"
    type: related_to
  - target: "[[concepts/gpu-computing-architecture]]"
    type: uses
  - target: "[[concepts/llm-inference-engine]]"
    type: related_to
  - target: "[[concepts/llm-infra-landscape]]"
    type: related_to
---

# 算子（AI Operator）

算子（operator）是深度学习里最小的**可执行计算单元**，同时也是「模型代码的抽象计算」与「硬件实际指令」之间唯一的翻译层。本页回答三个问题：算子究竟是什么、它如何从代码落到硬件、以及为什么性能与跨硬件兼容性问题最终都在这一层结算。

## 核心观点

### 1. 算子不是函数，是「能被硬件执行的计算」

一个常见误解是把 `torch.relu(x)` 当作算子的本体。实际上这行代码只是**点菜**：框架拿着「需要做一次 ReLU」去查谁能做——GPU 上查 CUDA kernel，昇腾 NPU 上查 CANN，CPU 上查 MKL 或 OpenMP。

> **算子的本体不是 Python 实现，而是最终被硬件执行的计算核（kernel）。**

这条区分解释了一个高频疑问：把 HuggingFace 模型直接丢到昇腾上，报「xxx 算子不支持」，那是目标硬件上**没有这个算子的实现**，不是代码 bug ^[inferred]。因此跨硬件迁移的失败形态几乎总是「算子缺失」而非「框架不兼容」。

### 2. 算子 = 最小可执行计算单元

一次矩阵乘法、一次卷积、一次点积、一次 Softmax 都是原子操作。数量级值得记住：200 层的模型一次前向可能执行**几千到几万个算子**，训练中一次 forward/backward 会复用**数万亿次**。这也意味着单个算子的常数开销会被放大到系统级。

### 3. 算子 = 抽象与硬件之间的桥梁

数学表达 `Q·K^T`、`Softmax`、`Linear` 本身不可执行，需要落成一段 CUDA kernel、一段 CANN kernel，或一段能利用「向量化、访存优化、并发调度」的底层代码。这层翻译的质量直接决定硬件利用率。

## 关键细节

### 从代码到硅：五段式链路

```
① 剧本      y = torch.relu(x @ W + b)          ← 用户写的模型代码
② 计算图    x @ W ——> Add ——> ReLU ——> y        ← 框架把剧本翻译成图
③ 映射      MatMul → cuBLAS / MatmulV2          ← 图节点映射到算子
            Add    → fused add kernel
            ReLU   → CUDA kernel / TBE ReLU
④ Kernel    CUDA C++ / CANN TBE / SIMD / Metal  ← 算子翻译成 kernel
⑤ 硬件      执行 kernel，数据在算子间流动        ← 硬件跑 kernel
```

第 ③ 步的分工最容易被忽略：**框架不负责做计算，它只负责找到「能做这个计算的人」。** PyTorch 侧 MatMul 交给 cuBLAS，昇腾侧交给 CANN 的 MatmulV2，ReLU 在 GPU 上是 CUDA kernel、在昇腾上是 TBE 实现。

第 ④ 步的对应关系则是：「如果算子是动作指令，kernel 是具体动作流程。」

一句话概括整个分层：**框架负责组织和调度，算子负责实际计算，硬件负责跑算子。**

这个分层与 [[concepts/cuda-software-stack]] 的软件栈视图是同一件事的两种切法：那边按库（cuBLAS/cuDNN/NCCL/Triton/CUTLASS）分，这边按「图节点 → 算子 → kernel」的编译链路分 ^[inferred]。

### 一个算子背后是几十个 kernel

以 Attention 为例，`attn = softmax(Q @ K.T) @ V` 在框架看来只是三个算子：

```
BatchMatMul  →  Softmax  →  BatchMatMul
```

但每个算子背后可能再拆成几十个 kernel：矩阵分块（tile）、线程调度、循环展开、向量化、Cache 调用、指令流水。因此「框架层看到的算子数」和「硬件层实际执行的 kernel 数」是两个相差一到两个数量级的量。

MLP 的例子最能说明这个量级差：

```python
x = torch.matmul(x, W)   # 算子 1
y = torch.relu(x)        # 算子 2
```

两个算子，落到 GPU 上却是 load tile、访存、matmul kernel、add kernel、thread block 调度、warp 分配、向量化执行……整套流程可能发生**上千次**。即使是看起来最简单的 ReLU，也要调度 kernel、控制线程、做访存优化。

### FlashAttention 的本质是算子融合

FlashAttention 常被当作推理加速「魔法」，它的本质是**算子融合**：把原本多个算子 + 多个访存步骤合并成一个更高效的算子，从而减少 HBM 往返。原文给的量级是推理提速 2~4 倍。这也说明算子这一层同时决定了「模型能不能跑」和「模型跑得快不快」。相关推理侧背景见 [[concepts/llm-inference-engine]]。

### 为什么工程师反复提到算子

三类高频表述，其实对应三个不同的工程问题：

| 表述 | 真实问题 | 归属 |
|------|----------|------|
| 「这个算子太慢了，得换一个」 | 单算子实现质量 / 是否走库 | 性能调优 |
| 「这个算子在 GPU 上有优化版本」 | 后端是否有该算子的高效实现 | 后端可用性 |
| 「昇腾上这个算子要用 TBE 自定义」 | 目标硬件缺算子，需要自己写 | 跨硬件迁移 |

算子是**最接近硬件的那一层**，性能、兼容性、跨硬件迁移、训练效率的问题最终都在这里结算。往上看，它由 [[concepts/gpu-computing-architecture]] 的执行模型（Grid/Block/Warp/Thread、SM、Tensor Core）约束；整个五层工程栈的位置见 [[concepts/llm-infra-landscape]]。

## 未解问题

- 原文约 13 张插图托管在知乎图床（`pic*.zhimg.com`），本次 ingest 无法取图，分层图与比喻图的实际画法未能核对 ^[ambiguous]。
- 「几千到几万个算子」「数万亿次复用」是量级估计，原文未给测算口径。
- **自动融合 vs 手写融合的边界未覆盖**：编译器层（TorchInductor / XLA / CANN 图引擎）能在多大程度上自动做算子融合，什么情况下必须像 FlashAttention 那样手写融合算子，原文未讨论 ^[inferred]。
- 算子粒度与硬件特性的耦合（如 Tensor Core 要求的 tile 形状、昇腾 Cube 单元的矩阵尺寸）只有概念描述，缺少具体数字。

## 来源

- [[summaries/ai-operator-explained]] — 原始长文摘要（`raw/sources/AI 人工智能/AI infra/算子.md`）
- 原文链接（纯文本）：https://zhuanlan.zhihu.com/p/1979137045701100290

> ⚠️ 原文结构缺陷 ^[ambiguous]：原文第二节的小节 1 与小节 2 重复介绍了「框架把剧本翻成计算图」并重复贴出同一代码块；本页已合并为一处，未复制该编辑残留。
