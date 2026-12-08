---
title: RAG分块策略
category: concepts
tags: [AI, RAG, Chunking, 分块, 文本分割]
summary: 21种文本分块策略从基础到前沿：分块是决定RAG系统性能的关键因素——不当的分块直接影响检索质量和生成效果
source_dir: AI 人工智能/AI Agent/RAG/传统RAG
source_files: [RAG Chunk分块策略：主流方法（递归、jina-seg）+ 前沿推荐（Meta-chunking、Late chunking、SLM-SFT）.md, RAG Chunk分块策略-图解.md, RAG Chunk分块策略-代码示例.md, LangChain 递归字符文本分割器原理、源码分析和实践.md, "../高级RAG/PixelRAG.md"]
  # Self learn 补充（credibility: low）
  # source_dir: Self learn/RAG技术深入
  # source_files: [Chunk策略5层分级-BuildMVPFast.md, Chunk三种策略-Langformers.md]
provenance:
  extracted: 0.66
  inferred: 0.28
  ambiguous: 0.06
base_confidence: 0.72
lifecycle: draft
lifecycle_changed: 2026-09-16
tier: supporting
created: 2026-06-02
updated: 2026-12-03
relationships:
  - target: "[[concepts/rag-engineering]]"
    type: uses
  - target: "[[concepts/visual-rag-pixel-native-retrieval]]"
    type: related_to
---

# RAG分块策略

分块（Chunking）是RAG系统中最容易被忽视但影响最大的环节。不当的分块会让检索结果丢失上下文或包含噪声，直接影响生成效果。

## 基础分块方法

| 方法 | 描述 | 适用场景 |
|------|------|----------|
| **换行符分割** | 按换行符简单分割 | FAQ文档、笔记、聊天记录 |
| **固定大小分块** | 按预设字符数分割，不考虑语义边界 | OCR输出、无结构标记的文本 |
| **滑动窗口** | 固定大小+重叠区域维持上下文 | 学术论文、叙述性报告 |

## 结构感知分块

| 方法 | 描述 | 适用场景 |
|------|------|----------|
| **递归字符分割** | 依次尝试多种分隔符（段落→句子→字符） | 最常用的通用方法（LangChain默认） |

### ChineseRecursiveTextSplitter实现细节

LangChain的递归字符分割器在中文场景下有专门优化版本`ChineseRecursiveTextSplitter`（来自Langchain-Chatchat项目），其核心流程：

1. **分隔符优先级**：`\n\n` → `\n` → `。|！|？` → `\.|!|?`（英文标点+空格） → `；|;\s` → `，|,\s`——优先使用高优先级分隔符预切分，超长块再用低优先级分隔符递归拆分
2. **暂存集合(good_splits)**：按顺序将不超过chunk_size的子块暂存，直到遇到超长块触发批处理——合并暂存集合+递归拆分超长块
3. **重叠预留(chunk_overlap)**：合并后从左侧弹出子块直到剩余长度小于overlap，保留部分和后续块合并——既在A块又在B块，防止短句切分语义 ^[inferred]
4. **递归停止条件**：某块超长但连最低优先级分隔符都没有时直接加入最终集合，不再拆分

```python
# 核心流程伪代码
for s in splits:
    if length(s) < chunk_size:
        good_splits.append(s)  # 暂存
    else:
        merge good_splits → final_chunks  # 批处理
        if new_separators available:
            recursively split s with next-level separators  # 递归拆分
        else:
            final_chunks.append(s)  # 无法再分
```
| **Markdown分割** | 按标题层级（#→##→###）分割 | Markdown文档、技术文档 |
| **代码分割** | 按函数/类定义分割 | 代码仓库、API文档 |
| **HTML分割** | 按DOM结构分割 | 网页抓取内容 |

## 语义驱动分块（前沿方法）

| 方法 | 描述 | 特点 |
|------|------|------|
| **语义分割** | 用Embedding相似度决定分割点 | 保持语义完整性但计算成本高 |
| **Meta-chunking** | 先粗切再按语义精切 | 两阶段策略，平衡粒度和语义 ^[inferred] |
| **Late chunking** | 先Embedding整文档再切分 | 避免切断语义边界，但需要长上下文Embedding模型 ^[inferred] |
| **SLM-SFT** | 小模型微调后专门做分块决策 | 专用分块模型，成本可控但需训练数据 ^[inferred] |
| **jina-seg** | Jina AI的语义分割API | 商业方案，无需自建 |

## 分块参数权衡

| 参数 | 影响 |
|------|------|
| **Chunk大小** | 太小→上下文不足；太大→噪声多+检索慢 |
| **Overlap** | 增加重叠→减少信息丢失但增加存储和重复检索 |
| **Separator选择** | 错误分隔符→切断语义完整单元 |

经验值：Chunk 500-1000 tokens、Overlap 50-100 tokens是大多数场景的起点。 ^[inferred]

## 图解：11种策略对比

来自 RAG Chunk分块策略-图解 的11种策略分类：

| 类别 | 方法 | 优势 | 不足 |
|------|------|------|------|
| 基础 | 固定长度 | 简单 | 不保语义 |
| 基础 | 句子 | 保句子边界 | 跨句语义丢失 |
| 基础 | 段落 | 保段落完整 | 段落太长时噪声 |
| 基础 | 滑动窗口 | overlap保上下文 | 存储/计算冗余 |
| 语义 | 语义分割 | 保语义完整 | 计算成本高 |
| 结构 | 递归字符 | 多级分隔 | LangChain默认 |
| 结构 | 上下文增强 | 加前后文 | 存储膨胀 |
| 混合 | 模态特定 | 不同类型不同策略 | 需文档类型识别 |
| 混合 | 代理分块 | Agent决策 | LLM调用成本 |
| 混合 | 子文档 | 层级结构 | 父子关系管理 |
| 混合 | 混合策略 | 综合 | 实现复杂 |

**选型建议**：80%场景用递归字符分割（LangChain默认），剩余20%按文档类型选结构或语义方法 ^[inferred]。

## 代码实现要点

RAG Chunk分块策略-代码示例提供了21种方法的Python实现，核心亮点：

- **HybridChunker类**：组合多种策略的统一接口，先按结构切再按语义精切
- **表格感知分块**：识别表格为原子Element，不切分
- **层次化分块**：父子chunk关系（父chunk存全文摘要，子chunk存细节）
- **模态感知**：图片/代码/表格/文本分别处理

**几何分块（渲染路线的另一种切法）**：上面所有策略都在回答「语义边界在哪」。[[concepts/visual-rag-pixel-native-retrieval|像素原生检索]]把这个问题换掉了——不按语义切，按**页面高度**切成截图块（tile）。

| | 语义分块 | 几何（tile）分块 |
|---|---|---|
| 边界依据 | 段落/标题/句子相似度 | 像素高度 |
| 判断成本 | 需要模型或规则判断，可能判错 | 零判断，边界客观 |
| 失败模式 | 切在语义完整处但破坏版式 | 切在版式完整处但可能切断语义（跨 tile 的大表格被切开） |

这是「用几何确定性换语义准确性」。适用前提仍是那条判据：**信息由布局承载**时才划算；纯文本语料上几何切块只是更贵、更粗。 ^[inferred]

## 工程要点

- **Chunking是数据工程而非算法工程**：选择正确的分块策略比调检索参数更重要 ^[inferred]
- **评测驱动**：用RAGAS等框架量化不同分块策略的检索质量差异 ^[inferred]
- **混合策略**：不同类型文档用不同策略（代码→代码分割、论文→语义分割） ^[inferred]

## Self learn 补充：五级分级与量化数据（2026-09-16，credibility: low）

来源：`raw/sources/Self learn/RAG技术深入/`（Chunk策略5层分级-BuildMVPFast + Chunk三种策略-Langformers）。

### Greg Kamradt 五级分级框架

| 级别 | 方法 | 机制 | 成本 |
|------|------|------|------|
| L1 | 字符分割 | 每 N 字符硬切 | 最低 |
| L2 | 递归字符分割 | 分隔符优先级回退（\n\n→\n→空格→字符） | 低 |
| L3 | 文档结构分割 | 尊重 Markdown 标题/HTML 标签/代码块 | 低 |
| L4 | 语义分块 | 相邻句子 embedding 余弦距离超阈值即切分 | 高（慢 10-14×） |
| L5 | Agentic 分块 | LLM 逐句判断归属当前块还是新块 | 最高（~100×） |

### 关键量化证据

**固定大小并不落后**（NVIDIA 测试，15% overlap）：最优 chunk 大小因数据集而异——KG-RAG/FinanceBench 1024 tokens、Earnings 512、SQuAD 实体型答案仅 64 tokens（64.1% recall@1）。**没有万能尺寸，必须按数据集评测**。

**Chonkie 基准**（100K Wikipedia 篇，A100）：Token 分块 58s vs 递归 1m19s vs 语义分块 **14 分钟（慢 10×）**——语义分块的代价被量化。

**Late chunking（Jina AI）"先嵌入后切分"**：解决代词指代丢失（"Its population..."不知道 Its 是谁）——整文档先过嵌入模型获得上下文化 token 表示，再池化成 chunk 向量。BeIR 实测：长文档收益显著（NFCorpus +6.5 nDCG@10），**短文档零收益**。

**Contextual retrieval（Anthropic）**：每个 chunk 前用 Haiku 生成 50-100 token 上下文描述再嵌入——检索失败率降 **67%**，成本仅 $1.02/百万文档 token（prompt caching 加持）。

**Parent-child 模式**：小 chunk（128-256 tokens）做嵌入检索保精度，命中后返回大 parent chunk（512-1024 tokens）给 LLM 保生成上下文——检索精度和生成质量兼得。

### 升级路径（原文推荐）

```
起点：RecursiveCharacterTextSplitter 256-512 tokens + 10-15% overlap（覆盖 80% 场景）
→ 检索精度好但生成差？加 parent-child
→ 在升级分块策略之前，先加混合检索（embedding+BM25）——Anthropic 数据显示提升比分块策略更大
→ 文档有明确多主题结构才上语义分块
→ Agentic 分块须先论证 100× 成本合理性
```

注意：本页前文"经验值 Chunk 500-1000 tokens"与新证据（多数据集最优在 64-1024 之间波动）提示**经验值只是起点，评测才是依据**。^[inferred]

## 来源

- RAG Chunk分块策略（raw/sources/AI 人工智能/AI Agent/RAG/传统RAG/）
- RAG Chunk分块策略：主流方法+前沿推荐（raw/sources/AI 人工智能/AI Agent/RAG/传统RAG/）
- RAG Chunk分块策略-图解（raw/sources/AI 人工智能/AI Agent/RAG/传统RAG/）
- RAG Chunk分块策略-代码示例（raw/sources/AI 人工智能/AI Agent/RAG/传统RAG/）
- Self learn（credibility: low）：Chunk策略5层分级-BuildMVPFast（Kamradt 五级+NVIDIA/Chonkie/Jina/Anthropic 量化数据）、Chunk三种策略-Langformers
- 关联：[[concepts/rag-engineering]]、[[concepts/rag-storage-technology]]