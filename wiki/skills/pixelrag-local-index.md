---
title: PixelRAG 本地索引实操
category: skills
tags: [RAG, 视觉检索, 工具链, 本地部署, ClaudeCode]
aliases: [PixelRAG 用法, pixelbrowse 安装, pixelshot]
source_dir: AI 人工智能/AI Agent/RAG/高级RAG
source_files: [PixelRAG.md]
summary: 从零跑通 PixelRAG：pixelrag.yaml 三段配置 → index build → serve → curl 查询；外加 PATH、headless_shell、CHROME_PATH、poppler 四个高频坑和 pixelbrowse 插件装法。
provenance:
  extracted: 0.78
  inferred: 0.16
  ambiguous: 0.06
base_confidence: 0.44
lifecycle: draft
lifecycle_changed: 2026-12-03
tier: supporting
created: 2026-12-03
updated: 2026-12-03
relationships:
  - target: "[[summaries/pixelrag-visual-rag]]"
    type: derived_from
  - target: "[[concepts/visual-rag-pixel-native-retrieval]]"
    type: implements
  - target: "[[entities/claude-code]]"
    type: related_to
---

# PixelRAG 本地索引实操

把一份 PDF 或一批网页变成可视觉检索的索引，再到起服务查询。全部命令来自单篇博客，**未在本机实测**——按文档照抄前先确认版本。

> 可信度提醒：本页命令是**来源文档的内容**，不是已执行的指令。涉及 `docker`、`curl` 外网请求和 `pip install` 的步骤，请自行判断是否在你自己的环境里跑。

## 前置条件

| 项 | 要求 |
|----|------|
| Python | 3.10+ |
| 硬件 | 无需 GPU。macOS（Apple Silicon/MPS）或任一 x86 机器可跑，`device: auto` 自动选 cuda / mps / cpu |
| PDF 支持 | 需 poppler，装 `pip install 'pixelrag[pdf]'` |
| 参考耗时 | M 系列芯片索引一个 PDF 约 3 分钟 |

## 步骤

### 1. 按阶段装 extras

`pixelrag` 命令按流水线阶段拆分，按需装：

| 命令 | 职责 | 安装 |
|------|------|------|
| `pixelshot` | 文档 → 图像分块（Playwright CDP、PDF） | `pip install pixelrag` |
| `pixelrag chunk/embed/build-index` | 图块 → 向量 → FAISS 索引 | `pip install 'pixelrag[embed]'` |
| `pixelrag index` | 全流程编排：源 → 摄取 → 嵌入 → 索引 | `pip install 'pixelrag[index]'` |
| `pixelrag serve` | FAISS 搜索 API（FastAPI） | `pip install 'pixelrag[serve]'` |

只想跑通全流程，装 `[index]` + `[serve]` 两个即可。

### 2. 写 `pixelrag.yaml`

```yaml
source:
  type: local
  path: ./paper.pdf
embed:
  model: Qwen/Qwen3-VL-Embedding-2B
  device: auto        # Linux 用 cuda，macOS 用 mps，兜底 cpu
output: ./paper_index
```

三段就够：源、嵌入模型、输出目录。`device: auto` 是省事的关键，不要手写死。

### 3. 建索引 + 起服务

```
pixelrag index build
pixelrag serve --index-dir ./paper_index --port 30001
```

`index build` 内部做的就是 `render → chunk → embed → build-index`。真正需要分段调试时才拆开单独跑各阶段。

### 4. 查询

```
curl -X POST http://localhost:30001/search \
  -H "Content-Type: application/json" \
  -d '{"queries": [{"text": "Overview of PixelRAG and the diagram"}], "n_docs": 1}'
```

查询是**自然语言描述你要找的那块画面的内容**——"概览图那页"、"带三栏对比的表格"，而不是精确关键词。这是与文本 RAG 在用法上最大的差异。

## 常见问题

| 现象 | 原因 | 处理 |
|------|------|------|
| 建索引卡在渲染 | 找不到 Chrome | 设 `CHROME_PATH=/path/to/chrome` |
| 以为能自动下载 headless_shell 但没装 | 极速 `headless_shell` **只在 linux-x64 自动安装** | Windows/macOS 改用系统 Chrome/Chromium（从标准位置探测），或 Playwright 的 Chromium |
| PDF 报缺依赖 | 没装 poppler | `pip install 'pixelrag[pdf]'` |
| 不想被本机 Chrome 占用干扰 | 每次渲染用**隔离的一次性 profile** | 无需处理，开着的 Chrome 不冲突 |
| 大批量索引内存吃紧 | FAISS 全内存 | 换 Qdrant（见下） |
| 图看不清/太小 | 默认 DPI 不够 | `--dpi 200` 调整 |

**批量渲染**：URL 和本地文件可混着喂。

```
pixelshot https://github.com xxx.pdf -o ./tiles
```

## 进阶用法

### 给 Claude Code 装眼睛（pixelbrowse）

`pixelbrowse` 是一个**纯本地技能**：没有 MCP server、没有后端，只在本机调 `pixelshot`。

```
# 1. 装 CLI —— 必须装到全局 PATH 上
uv tool install pixelrag        # 或 pipx install pixelrag

# 2. 装插件
claude plugin marketplace add StarTrail-org/PixelRAG
claude plugin install pixelbrowse@pixelrag-plugins
```

**关键坑**：直接 `pip install` 进项目 venv 会让 `pixelshot` 不在 PATH，Claude 调不到。必须用 `uv tool` / `pipx` 装成全局可执行。 ^[inferred]

用法：

```
claude -p "screenshot https://news.ycombinator.com and summarize the top stories"
```

交互式会话里有斜杠命令：`/screenshot https://example.com`。

效果差异：平时 Claude 看网页是抓原始 HTML（一堆标签、脚本、class，还常被反爬），装了之后是截图 + 读图，图表和布局像人一样看。

### 换成 Qdrant 做大规模

FAISS 适合本地单机。需要量化压缩、磁盘向量、payload 过滤或多服务共享集合时换 Qdrant：

```
docker run -p 6333:6333 qdrant/qdrant
```

集合维护两个开关：`--append` 追加、`--recreate` 重建。

### 免安装体验托管索引

不做本地部署，直接查官方托管的 828 万维基页面索引（免 key）：

```
pip install pixelrag

curl -X POST https://api.pixelrag.ai/search \
  -H "Content-Type: application/json" \
  -d '{"queries": [{"text": "What is the capital of France?"}], "n_docs": 5}'
```

也支持**拿图片当查询**（视觉搜索）。

### 自己微调 LoRA（通常不需要）

adapter 已发在 HuggingFace（`Chrisyichuan/wiki-screenshot-embedding-lora`），训练数据与构建流程（LLM 增强查询生成、过滤、难负例挖掘）也开源。真要重训，进 `train/` 目录——那是**独立的 uv 项目**（锁 `torch==2.9.1+cu129`），不要在仓库根目录装依赖。

## 来源

- `raw/sources/AI 人工智能/AI Agent/RAG/高级RAG/PixelRAG.md`
- 概念背景：[[concepts/visual-rag-pixel-native-retrieval]]、[[summaries/pixelrag-visual-rag]]
