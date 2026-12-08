---
title: RAG工程全景
category: concepts
tags: [AI, RAG, 检索, 向量库, 知识图谱]
summary: RAG工程不是"向量检索+大模型生成"这么简单，而是从文档解析到答案评估的完整流水线——准确率更多取决于数据和检索工程
source_dir: AI 人工智能/AI Agent/RAG/传统RAG
source_files: [2-RAG 全栈介绍.md, 1-RAG 核心术语速查表.md, RAG 搭建研究.md, 3-RAG 工程全景.md, RAG 核心工具大全 - 7大解析工具+向量模型+数据库+检索排序.md, RAG 存储技术：文件、元数据、切片、向量.md, "../高级RAG/RAG进阶：下一代RAG演进方向.md", "../高级RAG/PixelRAG.md", "../../向量数据库/LEANN-让你的电脑成RAG神器，97%存储节省率.md"]
provenance:
  extracted: 0.70
  inferred: 0.24
  ambiguous: 0.06
base_confidence: 0.85
lifecycle: draft
lifecycle_changed: 2026-06-02
tier: core
created: 2026-06-02
updated: 2026-12-03
relationships:
  - target: "[[concepts/llm-infra-landscape]]"
    type: uses
  - target: "[[concepts/rag-chunking-strategies]]"
    type: uses
  - target: "[[concepts/agent-framework-engineering]]"
    type: related_to
  - target: "[[entities/vector-database-comparison]]"
    type: uses
  - target: "[[concepts/data-flywheel]]"
    type: uses
  - target: "[[concepts/graphrag-engineering]]"
    type: uses
  - target: "[[concepts/rag-storage-technology]]"
    type: uses
  - target: "[[concepts/rag-tools-landscape]]"
    type: uses
  - target: "[[concepts/visual-rag-pixel-native-retrieval]]"
    type: related_to
---

# RAG工程全景

RAG（Retrieval-Augmented Generation，检索增强生成）是大模型应用落地的核心武器。但RAG效果差，通常不能只怪大模型或Prompt——需要沿离线解析→清洗→切片→Embedding→索引→混合检索→重排→上下文组装→引用和评估逐层排查。

## RAG解决什么、不解决什么

**解决**：知识时效性（外部库随时更新）、幻觉抑制（答案有据可查）、私有知识接入、可追溯性、成本可控

**未解决**：复杂推理（多步逻辑推导）、极致实时性、跨文档关联推理——这些是Advanced RAG和Agentic RAG的目标 ^[inferred]

## RAG五代演进

| 代际 | 时间 | 特征 | 局限 |
|------|------|------|------|
| 第一代 | 2020 | 端到端可训练（Facebook AI Research） | 训练成本高、工程难度大 |
| 第二代 | 2022-2023 | 松散耦合：检索器+生成器，Prompt Engineering | Demo效果好、生产效果差 |
| 第三代 | 2023-2024 | Advanced RAG：查询重写、混合检索、重排 | 各组件优化但流水线僵化 |
| 第四代 | 2024-2025 | Modular RAG：模块化pipeline，可替换组件 | 模块组合需编排引擎 |
| 第五代 | 2025+ | Agentic RAG：Agent决定何时检索、检索什么、检索几次 | 复杂度高、可控性差 ^[inferred] |

## RAG完整流水线

```
离线处理链：
  文档 → 解析(PDF/HTML/Office) → 清洗 → 切片(Chunking) → Embedding → 索引(向量+倒排+图)

在线服务链：
  用户Query → 查询改写/路由 → 混合检索(向量+BM25) → 重排(Rerank)
            → 上下文组装(Prompt模板) → LLM生成 → 引用回填 → 返回
```

### 文档解析

工业RAG的准确率70%以上取决于文档解析质量。没有单一工具能打通所有文档类型，生产上分文件类型路由再加VLM兜底链路。

| 文档类型 | 难点 | 典型工具 |
|----------|------|----------|
| 原生PDF | 双栏排版、页眉页脚、公式、表格 | PyMuPDF、pdfplumber、Unstructured |
| 扫描PDF/图片 | OCR精度、版式还原 | PaddleOCR、OlmOCR、MinerU |
| HTML/Markdown | 噪声（广告、导航）、嵌套结构 | trafilatura、readability |
| Office | 批注、嵌入对象 | python-docx、python-pptx |
| 表格 | 跨页、合并单元格 | Camelot、Tabula、pdfplumber |
| 图像/图表 | 语义理解 | GPT-4o、Qwen-VL |
| 代码 | 语法边界 | tree-sitter |

关键工程细节：
- **清洗不是可选项**：去掉页眉页脚、合并断句、规范化空白、抽出标题层级
- **metadata必须打标**：`doc_id/page/section/source_url`，决定能否按部门/时间/权限过滤
- **表格不切**：标记为原子Element，独占一个chunk，大表单建索引
- **VLM兜底**：对解析失败的"图片+表格+公式"页面，喂给Qwen-VL/GPT-4o转Markdown

### Chunking

详见 [[concepts/rag-chunking-strategies]]

核心经验值：中文300–800字/英文256–512 token，overlap 10–15%。必须用目标Embedding模型的tokenizer计数，不能按字符估算。

### Embedding与索引

**主流模型**：

| 模型 | 维度 | 特色 |
|------|------|------|
| BGE-M3 | 1024 | 中文强，同时出稠密+稀疏+ColBERT多向量 |
| Qwen3-Embedding | 1024–4096 | 阿里2025新出，C-MTEB SOTA |
| OpenAI text-embedding-3-large | 3072(可截断) | Matryoshka，闭源 |
| E5-Mistral-7B | 4096 | 大参数，MTEB强 |
| Jina jina-embeddings-v3 | 1024 | 长文(8K) |
| m3e-base/m3e-large | 768/1024 | 国产中文专属，效果稳速度快，社区常用 |

**ColBERT**：Late Interaction，每个token存一个向量，MaxSim求和。精度接近cross-encoder，但存储膨胀~30×。代表：Jina-ColBERT-v2、BGE-M3 multi-vector模式。

**索引三元组**：向量(HNSW)负责语义召回、倒排(BM25)负责关键词和过滤、图(Neo4j)负责多跳推理。工程上三者往往同时存在。

**「向量索引」不等于「必须常驻向量矩阵」**：主流做法是存 embedding 再建图，但端侧场景出现了第三条路——只存原文与剪枝图，检索时对候选按需现算 embedding（代表 [[summaries/leann-low-storage-vector-index|LEANN]]，用算力换存储）。这条路牺牲的是每次查询的推理开销，因此只在单机低 QPS 下成立，不是服务端的替代方案。 ^[inferred]

**工程坑**：归一化(cosine vs dot product)要确认；指令式embedding(E5/Qwen3)需加prompt前缀否则精度下降；Embedding升级意味着全量重建索引，必须有A/B双写机制。

### 混合检索与融合

单独向量不够——专有名词、型号、错误码(`ORA-00942`)embedding经常分不清。BM25在这些场景稳如老狗。两者互补。

**融合方法**：
- **RRF**（工业默认）：`score = Σ 1/(k + rank_i)`，k=60，不需要分数归一化
- **Weighted Sum**：`α * vec + (1-α) * bm25`，需min-max归一化
- **Learned Fusion**：小模型学融合权重，适合大型搜索系统

### 重排（Rerank）

Embedding是bi-encoder（query与doc独立编码），Rerank用cross-encoder一起编码精度更高但O(N)只能在Top-K上做。

| 模型 | 特点 |
|------|------|
| BGE-Reranker-v2(m3/gemma) | 开源中英双语，m3轻量gemma质量更好 |
| Jina-Reranker-v2 | 多语，延迟友好 |
| Cohere Rerank 3 | 闭源API，开箱即用 |
| Qwen3-Reranker | 阿里2025，中文场景优势 |

**三级漏斗**：向量召回Top-200 → ColBERT rescore Top-50 → cross-encoder Top-5。精度与延迟最佳平衡，但工程复杂度高。

**工程要点**：cross-encoder最大512 token；rerank分数低于阈值直接拒答可降幻觉；多语混检需多语版本reranker。

### Query改写与路由

- **HyDE**：LLM先"假装回答"，假答案embedding检索，对事实问答型+5–15个百分点
- **Multi-Query**：一个问题改写3–5表述，分别检索RRF合并
- **Subquery分解**：复杂问题拆多个子问题并行检索（Agentic RAG基础）
- **Query路由**：意图分类→知识库选择→改写vs直连

### 上下文组装与引用回填

- "禁止脱离资料"指令放在最前面，LLM对指令位置敏感
- 每块带编号`[i]`方便引用，后处理映射回URL+页码
- 长上下文按Relevance倒序摆放（重要放开头结尾，对抗Lost in the Middle）
- 加"不知道就说不知道"——一句指令显著降幻觉

## 高级RAG范式

| 范式 | 核心思路 | 工程复杂度 | 适用场景 |
|------|----------|-----------|----------|
| Self-RAG | 模型自己决定是否检索、检索到的是否相关 | 高(需微调模型) | 动态控制检索 |
| CRAG | 检索评估器判correct/ambiguous/incorrect，错误走Web搜索 | 低(加评估模型即可) | 最易落地的纠偏方案 |
| Adaptive RAG | 按问题难度路由：简单→单跳→多跳 | 中 | 节省成本与延迟 |
| GraphRAG | 实体→关系→社区发现→社区摘要 | 高(LLM调用量大) | 全局型/综述型问题 |
| Agentic RAG | 规划→子查询→检索→反思→再查→综合 | 高(延迟3–5×) | 多跳问答、跨库综合 |

**Long-context vs 小chunk RAG**：现实答案几乎总是混合——大部分问题走小chunk RAG，少数需全局视角的走长上下文或GraphRAG ^[inferred]。

## 下一代RAG演进方向

基础RAG解决80%问题，但20%难题需要更进阶技术。三大天花板：孤立片段处理不了关联、缺乏深层语义理解、搞不定领域特有关系。

### GraphRAG：用知识图谱把关系显式建出来

**核心做法**：实体抽取 → 关系抽取 → 知识图谱 + 图检索。不仅检索相关Chunk，还检索实体和关系路径。

| 问题类型 | 基础RAG | GraphRAG | 提升 |
|----------|---------|----------|------|
| "A和B是什么关系？" | 33% | 71% | +38% |
| "涉及X的所有法规" | 28% | 75% | +47% |
| "A→B→C关联路径" | 15% | 68% | +53% |
| 简单事实问答 | 82% | 85% | +3% |

**务实的起步方式**：先用基础RAG → 找出高频关联推理问题 → 优先构建"小图谱+大检索"混合架构。全量图谱成本很高，不要一开始铺。^[inferred]

### HyDE：让大模型"猜"答案再检索

Query → 大模型生成假答案 → 假答案embedding检索 → 真实文档。假答案包含完整语义描述，更容易命中相关文档。

**适用**：用户问题表述模糊、问法和文档表述差异大。**局限**：多一次大模型调用；模型猜错时检索跑偏。建议HyDE作为混合检索的一路，用RRF融合。^[inferred]

### Self-RAG：让模型自己决定要不要检索

不是所有问题都需要检索。Self-RAG引入Reflection Token：Retrieve（需要检索）、Relevant（检索相关）、Supported（检索支持回答）、Utility（回答有帮助）。

**局限**：需微调模型识别Reflection Token，标准API无法直接实现。

### Code-RAG：代码场景的专门设计

- **Chunk策略**：按函数/类/文件边界切分，整个函数作为最小单位
- **Embedding模型**：需专门的代码模型（CodeBERT、GraphCodeBERT、Cohere/code）
- **检索多路并进**：代码语义检索+关键词检索+文档检索+示例检索

### 行业黑话文档RAG

三种解法（建设顺序）：
1. **术语词典+Query扩展**（最小成本，立即见效）
2. **知识图谱+术语映射**（与GraphRAG结合最好）
3. **领域自适应Embedding**（微调，成本高不建议一开始做）

### 多模态RAG

图片→CLIP/BLIP转向量+描述文本双索引；表格→TaBERT提取转结构化文本；视频/音频→Whisper语音转文字+关键帧图像索引。

**两种路线的分野**：上面这些做法把图像当作**新增的模态**——文本仍是主干，图像走旁路索引，最后靠描述文本回接到文本空间。另一条路线把图像当作**文本的替代载体**：不解析、直接渲染，整页做成截图块进视觉嵌入空间。后者见 [[concepts/visual-rag-pixel-native-retrieval]]（像素原生检索）。

分叉点在于「表格」怎么处理：TaBERT 路线要先把表格**还原成结构化文本**，还原错了后续全错、且不报错；渲染路线不做还原，行列关系以像素形式保留，代价是拿到的是图、要精确取值仍需阅读模型看图转录。 ^[inferred]

### SAG：用SQL替代全局图构建

SAG（SQL-Retrieval Augmented Generation）是GraphRAG的替代范式：不提前建全局图，而是在查询时用SQL join临时激活局部Hyperedge结构。新数据来了只需append event/entity记录，不需要重建全局图。在MuSiQue多跳基准上Recall@5=80.0（HippoRAG 2仅65.1）。

**关键区别**：GraphRAG问"图怎么建得更大"，SAG问"哪些结构可以查询时再临时生成"。详见 [[concepts/sag-sql-retrieval-augmented-generation]]。

### 持续关注的方向

- **Agent + RAG**：RAG从被动工具变主动推理组件——质变 ^[inferred]
- **长上下文RAG**：100K+上下文窗口让RAG形态变化——不再需要激进压缩 ^[inferred]
- **实时学习RAG**：知识库实时更新、增量学习 ^[inferred]
- **多模态原生RAG**：从一开始就把文本/图像/音频作为原生输入；极端做法是连「先转文本」都省掉，直接对渲染后的像素检索 ^[inferred]

## 评估

**两层评估**（底层指标原理见 [[concepts/evaluation-metrics]]）：
- 检索层：Recall@K、MRR、nDCG@K
- 生成层（RAGAS，详见 [[entities/ragas-framework]]）：Faithfulness、Answer Relevancy、Context Precision、Context Recall

评估数据集：自建500–2000条人工标注、开源(CRAG/MS MARCO/BEIR/T2Ranking/MultiHop-RAG)、LLM-as-Judge(GPT-4o/DeepSeek-V3)；评测基准分类见 [[concepts/llm-benchmarks]]

## 生产架构

**离线ETL**：源系统→采集→解析清洗(Spark/Ray/Prefect)→Chunking+Embedding(GPU批推)→写入(Milvus+ES+MySQL)→索引校验

**在线服务**：API Gateway→Router→Query Rewriter→Retriever(向量+BM25并行→RRF)→Reranker→Prompt Builder→LLM Gateway→Citation Postprocessor→返回+记录观测

**延迟预算**（中文企业问答）：改写150–400ms / 向量召回20–80ms / BM25 10–30ms / Rerank 100–300ms / LLM首字300–1000ms / 全程1.5–4s

## 国内外生态

| 维度 | 托管云(百炼/Bedrock KB) | 开源低代码(Dify/FastGPT/RagFlow) | 自研(LlamaIndex/LangChain) |
|------|-------------------------|----------------------------------|----------------------------|
| 上线速度 | 天级 | 周级 | 月级 |
| 可定制性 | 低 | 中 | 高 |
| 数据主权 | 看部署 | 私有化友好 | 完全自主 |

经验法则：**POC快速验证→中期用开源平台沉淀→核心业务再走自研** ^[inferred]。

## 落地路径与避坑

**三阶段落地**：
- **阶段一(1–2周)**：跑通流程，PyMuPDF+Chroma+BGE-M3+GPT-4o-mini+LlamaIndex，验收：回答率≥70%
- **阶段二(2–4周)**：建评估集、查询改写、混合检索+重排序、Prompt优化，目标70%→85%+
- **阶段三(4–8周)**：迁移生产向量库、全链路日志、数据飞轮、监控仪表盘、定期评估 ^[inferred]

**常见坑**：
- ❌ 过早优化：没跑通基础RAG就玩GraphRAG/Agentic RAG
- ❌ 一刀切Chunk：不同文档用同一套切分参数
- ❌ 只依赖向量检索：精确词场景必须配合BM25
- ❌ 只看最终答案不看召回质量：检索坏了LLM再强也没用
- ❌ Demo好就上生产：生产数据远比Demo脏 ^[inferred]

## 延伸阅读

相关概念：[[concepts/data-flywheel]] — 数据飞轮与RAG的数据基础循环
相关概念：[[concepts/graphrag-engineering]] — GraphRAG工程（全局型问题的解决方案）
相关概念：[[concepts/rag-storage-technology]] — RAG四层存储架构
相关概念：[[concepts/rag-tools-landscape]] — RAG核心工具全景
相关实体：[[entities/vector-database-comparison]]、[[entities/graphify-gitnexus]]

## 来源

- 2-RAG 全栈介绍（raw/sources/AI 人工智能/AI Agent/RAG/传统RAG/）
- 1-RAG 核心术语速查表（raw/sources/AI 人工智能/AI Agent/RAG/传统RAG/）
- RAG 搭建研究（raw/sources/AI 人工智能/AI Agent/RAG/传统RAG/）
- 3-RAG 工程全景（raw/sources/AI 人工智能/AI Agent/RAG/传统RAG/）
- RAG 核心工具大全（raw/sources/AI 人工智能/AI Agent/RAG/传统RAG/）
- RAG 存储技术（raw/sources/AI 人工智能/AI Agent/RAG/传统RAG/）
- RAG进阶：下一代RAG演进方向（raw/sources/AI 人工智能/AI Agent/RAG/高级RAG/）
- PixelRAG（`raw/sources/AI 人工智能/AI Agent/RAG/高级RAG/PixelRAG.md`）— 「多模态RAG」新增「渲染替代解析」路线的唯一来源；单篇 CSDN blog 拼合，`credibility: low`，「多模态RAG」一段的分野论述主要由它推出 ^[ambiguous]
- LEANN（`raw/sources/AI 人工智能/AI Agent/向量数据库/LEANN-让你的电脑成RAG神器，97%存储节省率.md`）— 「Embedding与索引」新增「向量索引不必常驻向量矩阵」一句的唯一来源；微信公众号搬运文，`credibility: low`，存储数字未核实 ^[ambiguous]