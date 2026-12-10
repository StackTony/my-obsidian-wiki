---
title: 大模型基础设施2022-2026演进分析
category: synthesis
tags: [AI, LLM, 基础设施, 演进, DeepSeek]
summary: 从ChatGPT到DeepSeek-V4的四年演进：推理范式确立、开源运动爆发、成本革命——工程创新而非硬件堆量成为新范式；并给出第五轮「Agent训练基础设施」的候选判断
source_dir: AI 人工智能/AI infra/大模型基础设施工程系列
source_files: [大模型基础设施工程.md, 【大模型基础设施工程】01：大模型基础设施全景 —— 训练、推理、RAG、Agent、观测.md, 【大模型基础设施工程】26：特别篇 DeepSeek-V4 与国产芯片：从备份路线到主路径.md, 【大模型基础设施工程】27：特别篇 DeepSeek-V4 的极致性价比从哪来.md, "../AI Agent/Deepseek/MoE（混合专家）架构深度解析：原理、困境、优化与未来.md"]
provenance:
  extracted: 0.53
  inferred: 0.39
  ambiguous: 0.08
base_confidence: 0.80
lifecycle: draft
lifecycle_changed: 2026-06-02
tier: core
created: 2026-06-02
updated: 2026-12-02
relationships:
  - target: "[[concepts/llm-infra-landscape]]"
    type: derived_from
  - target: "[[concepts/llm-inference-engine]]"
    type: derived_from
  - target: "[[concepts/llm-training-pipeline]]"
    type: derived_from
  - target: "[[entities/dsec]]"
    type: related_to
---

# 大模型基础设施2022-2026演进分析

四年时间里，LLM基础设施从"单机跑一个7B"进化到"万卡训练万亿参数、百万QPS推理、RAG与Agent工业化"。这不是渐进式优化，而是四轮范式转移。

## 四轮范式转移（+1 个候选）

### 第一轮：推理范式确立（2022.11 - ChatGPT）
- 工程意义：LLM推理SaaS成为全球级运营模式
- 催生技术：流式返回、速率限制、多租户、模型路由
- 确立认知：**LLM不是传统Web服务，是新工作负载**

### 第二轮：开源运动爆发（2023.2 - LLaMA）
- 工程意义：模型分发与微调的工程栈确立
- 催生技术：llama.cpp（消费级推理）、LoRA/QLoRA（单卡微调）、HuggingFace（模型分发中心）
- 确立认知：**开源模型可以逼近闭源水平**

### 第三轮：推理引擎革命（2023.6 - [[entities/vllm-sglang-tensorrt|推理引擎对比]]/[[concepts/paged-attention-continuous-batching|PagedAttention]]）
- 工程意义：推理引擎的现代范式确立
- 催生技术：[[concepts/paged-attention-continuous-batching|PagedAttention]]（消除碎片）、Continuous Batching（吞吐2-4倍）、KV cache按页管理
- 确立认知：**推理优化首先是资源调度问题，而非算法优化**

### 第四轮：成本革命（2024末-2026 - DeepSeek-V3/V4）
- 工程意义：通过工程创新而非硬件堆量降低10倍成本
- 催生技术：MLA（KV压缩数量级级）、细粒度[[concepts/moe-training-engineering|MoE训练工程]]+共享专家、[[concepts/llm-quantization-engineering|FP8全流程训练]]、DualPipe[[concepts/llm-parallelism-strategies|并行]]
- 确立认知：**工程密度 > 硬件堆量**

**四条腿各自的量化锚点**（可作为"成本革命"是否成立的检验指标）：

| 技术 | 量化收益 | 代价 |
|------|----------|------|
| MoE 稀疏激活 | 671B 总参数 / 37B 激活，稀疏度 >90% | 权重全驻留显存；路由局部决策 |
| MLA | KV Cache 压缩 **93.3%**；FP8 下约 2 MB/token，1M×32层 ≈ 64 GB | 低秩投影带来额外计算与精度折损 ^[inferred] |
| FP8 全流程 | 约 **2×** 计算吞吐 | 动态范围仅 FP16 的 1/256，需分块缩放兜底 |
| DualPipe + DeepEP | GPU 空闲从 **40%+ 降到不足 10%**；跨节点 All-to-All 流量降 **60%+** | 流水编排复杂度 |

四个数字放在一起才看得出这一轮的实质：**不是某一项技术突破，而是四笔不同性质的浪费被同时挤掉**——算力浪费（MoE）、显存浪费（MLA）、带宽浪费（FP8 传输）、流水气泡（DualPipe）。 ^[inferred]

> 数字出处为单篇低可信度个人专栏，未经官方文档核对，作量级参考而非精确值。 ^[ambiguous] 详见 [[summaries/moe-architecture-deep-dive]]。

### 第五轮（候选）：Agent 训练基础设施（2025末-2026）

前三轮都在优化**模型怎么算**，第四轮优化**模型怎么训得便宜**。第五轮换了个对象：**模型怎么在环境里被训练出来**。

触发条件很明确——训练目标从"生成正确答案"变成"完成真实任务"。这一步跨过之后，训练循环里必须嵌入一个能跑代码、能装依赖、能起服务、能保留状态的执行环境；而每个训练样本都要在这个环境里真实跑一遍。

DSec（[[entities/dsec]]）给出的量级：单分片约 **160 台服务器 / 3 万核 / 250 TB 内存**，日产 **约 300 万沙盒**、峰值并发 **>38 万**、每秒创建 **>5,000** 个。这些数字不是 GPU 指标，而是**环境供给指标**。

与第四轮的对照最能说明范式差异：

| 维度 | 第四轮（成本革命） | 第五轮（Agent 训练基础设施） |
|------|-------------------|---------------------------|
| 优化对象 | 单位 token 的成本 | 单位 rollout 的成本（沙盒·小时） |
| 主资源 | GPU 算力与 HBM 带宽 | CPU 调度、内存密度、镜像供给 |
| 核心 SLO | tokens/s、MFU | 每秒创建沙盒数、每节点沙盒数 |
| 典型手法 | MLA、FP8、DualPipe | 分层环境 + EROFS 按需加载 + 50× CPU 超卖 |
| 隐藏收益 | — | 抢占从"回滚"变成"暂停"（rollout 与 GPU 池解耦） |

判断这一轮是否成立的关键问题：**它是 DeepSeek 一家的工程选择，还是 Agent RL 训练的普遍形态？** 从负载画像推断，任何以 Agent 任务做 RL 的团队都会遇到同一组约束（突发创建、CPU 闲置、内存驻留、环境异构、抢占），所以大概率是普遍形态——但目前只有一个公开的生产级样本，标为候选而非定论。 ^[inferred]

一个反直觉的观察：这一轮的"利润率"来源和第四轮同构——**都是靠工程密度，而不是靠更先进的硬件。** 50 倍 CPU 超卖、40% 内存省下来、镜像只读 4%–13%，全是软件侧的密度。 ^[inferred]

## 跨领域连接

### 训练→推理的工程差异

| 维度 | 训练 | 推理 |
|------|------|------|
| 算术强度 | 高（矩阵乘密集） | 低（权重+KV逐token读） |
| 瓶颈 | 计算MFU | HBM带宽利用率 |
| 状态 | TB级checkpoint | KV缓存动态增长 |
| 扩展策略 | [[concepts/llm-parallelism-strategies|3D并行]]+ZeRO | Continuous Batching+PD分离 |
| 容错 | 必须容错（故障常态） | 请求级容错（单请求重试） |

训练和推理不能共享调参逻辑——同一个GPU上，Prefill和Decode的性能特征完全不同。 ^[inferred]

### GPU硬件→推理策略→成本曲线

[[concepts/gpu-computing-architecture|GPU计算架构]]决定了推理优化空间：
- HBM带宽限制Decode吞吐 → [[concepts/paged-attention-continuous-batching|PagedAttention]]管理碎片、量化压缩KV
- Tensor Core加速Prefill → FlashAttention减少内存、Chunked Prefill混合调度
- NVLink带宽限制TP通信 → TP放节点内、PD分离把Prefill和Decode分开

每一层硬件约束都在反向塑造上层策略。 ^[inferred]

### RAG→Agent→服务化的递进关系

- **RAG**：让LLM能查外部知识 → 但流水线僵化
- **Agent**：让LLM能自主决定何时检索 → 但需要可靠编排
- **服务化**：让LLM服务可治理 → 网关+可观测+成本管控

这三者不是替代关系，而是递进叠加：RAG打底、Agent增强、服务化保障运营。 ^[inferred]

## DeepSeek-V4：工程密度的极致案例

DeepSeek-V4展示了"工程创新降低10倍成本"的完整路径：
- **MLA**：KV缓存压缩一个数量级 → 推理显存瓶颈解绑
- **[[concepts/moe-training-engineering|MoE训练工程]]+共享专家**：细粒度专家+1-2个共享专家 → 激活比极低但能力不降
- **[[concepts/llm-quantization-engineering|FP8训练]]**：全流程BF16→FP8 → 训练吞吐翻倍、显存减半
- **DualPipe**：PP+EP[[concepts/llm-parallelism-strategies|并行]]通信重叠 → 万卡利用率更高
- **磁盘级KV cache**：冷KV offload到NVMe → 长上下文推理成本可控 ^[inferred]
- **FP4 QAT**：量化感知训练到4bit → 推理成本再降
- **专家蒸馏**：大专家→小专家 → 保持能力但减少激活参数

## 来源

- 大模型基础设施工程目录页（raw/sources/AI 人工智能/AI infra/大模型基础设施工程系列/）
- 大模型基础设施工程01：全景
- 大模型基础设施工程26：DeepSeek-V4与国产芯片
- 大模型基础设施工程27：DeepSeek-V4极致性价比
- `raw/sources/AI 人工智能/AI Agent/Deepseek/DeepSeek 弹性计算 (DSec)：面向大规模 Agent 训练的沙盒基础设施.md` — 第五轮范式候选（2026-12-01 补充）
- 相关概念页：[[concepts/agent-training-sandbox-infrastructure]]、[[concepts/llm-infra-landscape]]