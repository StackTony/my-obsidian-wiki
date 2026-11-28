---
title: 什么是算子——大模型的底层动力单元
category: summaries
tags: [AI, 算子, kernel, 编译, GPU]
aliases: [算子, operator, 什么是算子]
source_dir: AI 人工智能/AI infra
source_files: [算子.md]
summary: 算子是最小可执行计算单元，也是抽象计算与硬件指令之间的桥梁；torch.relu(x) 只是点菜，真正被执行的是硬件 kernel。
provenance:
  extracted: 0.70
  inferred: 0.28
  ambiguous: 0.02
base_confidence: 0.44
lifecycle: draft
lifecycle_changed: 2026-11-28
tier: supporting
created: 2026-11-28
updated: 2026-11-28
relationships:
  - target: "[[concepts/ai-operator]]"
    type: related_to
  - target: "[[concepts/cuda-software-stack]]"
    type: related_to
  - target: "[[concepts/gpu-computing-architecture]]"
    type: related_to
---

# 什么是算子——大模型的底层动力单元

原文是一篇面向入门者的知乎长文（约 2.7 万字节），用「厨房做菜」的比喻把算子这一层从框架代码一路拆到硬件指令。核心主张是：**算子不是 Python 函数，而是最终被硬件执行的计算核（kernel）**——它同时决定了模型能不能跑、以及跑得快不快。

## 核心观点

### 一、两个本质

- **最小可执行计算单元**：一次矩阵乘法、一次卷积、一次点积、一次 Softmax 都是原子操作。200 层的模型一次前向可能执行几千到几万个算子，训练中一次 forward/backward 会复用数万亿次。
- **抽象与硬件之间的桥梁**：`Q·K^T`、`Softmax`、`Linear` 这些数学表达，最终都要落成一段 CUDA kernel、一段 CANN kernel，或一段利用向量化 / 访存优化 / 并发调度的底层代码。

### 二、`torch.relu(x)` 只是「点菜」

调用 `torch.relu(x)` 时，PyTorch 并不自己算，而是去查「谁能算」：GPU 上查 CUDA kernel，昇腾 NPU 上查 CANN，CPU 上查 MKL 或 OpenMP。所以同一个模型换硬件跑不起来，报的是「xxx 算子不支持」——那是**目标硬件上没有这个算子的实现，不是 bug** ^[inferred]。

### 三、五段式链路

原文把一次计算拆成五段：

1. **剧本** — `y = torch.relu(x @ W + b)`，用户写的模型代码。
2. **计算图** — `x @ W ——> Add ——> ReLU ——> y`，框架把剧本翻译成图。
3. **图节点映射到算子** — PyTorch 侧 MatMul→cuBLAS、Add→fused add kernel、ReLU→CUDA kernel；昇腾侧 MatMul→CANN 的 MatmulV2、ReLU→TBE 实现的 ReLU。**框架不负责做计算，只负责找到「能做这个计算的人」。**
4. **算子翻译成 Kernel** — GPU 用 CUDA C++，昇腾用 CANN TBE / Cube / CANN Dialect，CPU 用 SIMD 向量化，Apple M 用 Metal kernel。「如果说算子是动作指令，kernel 就是具体动作流程。」
5. **硬件执行 Kernel** — 数据在算子之间像流水线物料一样流动。

一句话收束：**框架负责组织和调度，算子负责实际计算，硬件负责跑算子。**

### 四、算子内部比想象中重得多

`attn = softmax(Q @ K.T) @ V` 在框架看来是三个算子（BatchMatMul + Softmax + BatchMatMul），但每个算子背后可能再拆成几十个 kernel：矩阵分块（tile）、线程调度、循环展开、向量化、Cache 调用、指令流水。原文给的 MLP 例子最能说明体量差——`x = torch.matmul(x, W)` 加 `y = torch.relu(x)` 只有 **2 个算子**，落到 GPU 上是 load tile、访存、matmul kernel、add kernel、thread block 调度、warp 分配、向量化执行……整套流程可能发生**上千次**。

### 五、FlashAttention 的本质是算子融合

「让推理快 2~4 倍」的 FlashAttention，作者归类为算子的优化：把原本多个算子 + 多个访存步骤合并成一个更高效的算子。

### 六、为什么这层最值得关注

「这个算子太慢了，得换一个」「这个算子在 GPU 上有优化版本」「昇腾上这个算子要用 TBE 自定义」——这三句话分别对应性能调优、后端可用性、跨硬件迁移三个工程场景。算子是**最接近硬件的那一层**，性能、兼容性、训练效率的问题最终都在这里结算。

## 未解问题

- 原文大量依赖约 13 张知乎图床插图（`pic*.zhimg.com`），本次 ingest 无法取图，比喻与分层图的实际画法只能靠文字还原 ^[ambiguous]。
- 「一次前向几千到几万个算子」「训练中复用数万亿次」是量级估计，原文未给测算口径与来源。
- 原文讲的是映射与翻译的**概念模型**，没有涉及算子融合（fusion）在编译器层（如 TorchInductor / XLA）的自动决策边界——自动融合与手写算子融合（如 FlashAttention）的分工尚待补充。

## 来源

- 纯文本路径：`raw/sources/AI 人工智能/AI infra/算子.md`（原文链接：https://zhuanlan.zhihu.com/p/1979137045701100290）

> ⚠️ 原文结构缺陷 ^[ambiguous]：原文第二节的小节 1 与小节 2 内容重复，两处都重新介绍了「框架把剧本翻成计算图」并重复了同一个代码块。本摘要与概念页已合并为一处，不复制该编辑残留。
