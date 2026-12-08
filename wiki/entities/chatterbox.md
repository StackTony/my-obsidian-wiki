---
title: Chatterbox（Resemble AI 开源 TTS 家族）
category: entities
tags: [TTS, Chatterbox, Resemble AI, 开源模型, 语音克隆]
aliases: [Chatterbox, chatterbox-tts, Chatterbox-Turbo, Chatterbox-Multilingual, Resemble AI]
source_dir: AI 人工智能/AIGC
source_files: [Chatterbox TTS-文本转语音工具.md]
summary: Resemble AI 的开源 TTS 家族：Turbo 350M 靠梅尔解码 10→1 步换延迟，Multilingual 500M 换 23 语种，原版 500M 换 CFG+夸张度控制；三者共用零样本克隆与 Perth 水印。
provenance:
  extracted: 0.70
  inferred: 0.22
  ambiguous: 0.08
base_confidence: 0.44
lifecycle: draft
lifecycle_changed: 2026-12-03
tier: supporting
created: 2026-12-03
updated: 2026-12-03
relationships:
  - target: "[[concepts/tts-engineering]]"
    type: implements
  - target: "[[summaries/chatterbox-tts]]"
    type: related_to
---

# Chatterbox（Resemble AI 开源 TTS 家族）

`github.com/resemble-ai/chatterbox`，Python，Resemble AI 出品，原文标 `stars: 17.6k`（无统计日期 ^[ambiguous]）。**不是单个模型，是一个三型号家族**——同一个底座在不同方向上做了三种取舍，这是这个项目最值得记的结构。

## 简介

三个型号并列，各自放弃了一部分通用性换取一个专长：

| 型号 | 参数 | 放弃了什么 | 换到了什么 |
|------|------|-----------|-----------|
| **Chatterbox-Turbo** | 350M | 参数量（也就放弃了质量余量）、多语种 | **梅尔解码 10 步 → 1 步**，低延迟生产可用 |
| **Chatterbox-Multilingual** | 500M | 低延迟 | 23 种语言 + 零样本克隆 |
| **Chatterbox** | 500M | 多语种（仅英语） | **CFG + 夸张度**的创意控制 |

**「低延迟」与「多语种」在家族里没有交集**——没有 Turbo-Multilingual，原文也没提路线图。做面向全球的实时语音代理时这是硬缺口。^[inferred]

## 关键属性

**共同能力**（三个型号都有）：
- 零样本语音克隆——参考音频即条件，不训练不微调
- 副语言标签——`[cough]`、`[laugh]` 之类插在文本里生成对应发声
- **Perth 感知阈值水印**——每个生成文件都嵌，原文称 MP3 压缩与音频编辑后仍有近 100% 检出率 ^[ambiguous]，仓库附提取脚本

**安装**：
- `pip install chatterbox-tts`（直接用）
- conda 环境 + `git clone` + `pip install -e .`（要改代码/依赖时）

> 以上命令是**源文内容**，按 Content Trust Boundary 仅作蒸馏，未执行。

**调参**（原文最可操作的一段，两个旋钮互相补偿）：

| 场景 | 设置 |
|------|------|
| 默认 | `exaggeration=0.5`、`cfg_weight=0.5` |
| 参考音频与语言标签不匹配 | `cfg_weight=0`（**不是调小，是关掉**） |
| 参考说话者语速快 | `cfg_weight≈0.3` |
| 表达性/戏剧性 | `cfg_weight≈0.3` + `exaggeration≥0.7` |
| 提了 exaggeration 语速变快 | 继续降 `cfg_weight` 拉回节奏 |

核心机制：`exaggeration` 与 `cfg_weight` 在**语速**上反向作用，想同时要「更夸张」和「更从容」必须成对调。详见 [[concepts/tts-engineering]]。

## 与其他实体的关系

**与推理引擎家族的同构性**：[[entities/vllm-sglang-tensorrt|推理引擎四强对比]] 里同样是「一个大模型拆成几个专精型号」，同样用「生态/延迟/吞吐」三个轴定位。Chatterbox 用的是「延迟/语种/控制力」三个轴。**这种多型号并存的形态本身说明：单点模型无法在多个轴上同时最优，工业界的答案是分叉而不是折中。** ^[inferred]

**与 LLM 推理优化的同构性**：Turbo 的 10→1 步与 [[concepts/speculative-decoding-mtp|推测解码]] 的「每步验证 K 个 token」是同一个思路——砍步数而非砍参数。

**与溯源体系的反向关系**：vault 的 `.manifest.json`、`provenance:`、`credibility:` 全部记录**输入**来自何处；Chatterbox 的 Perth 水印记录**输出**由谁生成。两者是溯源的两端，此前 vault 只有一端。详见 [[concepts/tts-engineering]]。

## 未解问题

- **没有一条延迟数据。** 一个以低延迟为卖点的家族，原文只给了「10→1 步」这个相对量，无 ms、无 RTF、无首包时间。Turbo 是否真的比 500M 兄弟快、快多少，无法判断。
- **中文效果完全未验证。** 中文在 23 语种清单里，但原文关于中文只有「有代码示例」一句——代码覆盖不等于效果覆盖。
- **「近 100% 检测率」无条件。** 码率、转码代数、剪辑方式、检测阈值全部缺失。
- **Resemble AI 本身没有实体页**——本篇只提到它是出品方，没有任何公司层面的信息（规模、商业模式、是否同时提供闭源 API）。单篇来源撑不起一个公司实体页。^[inferred]

## 来源

- `raw/sources/AI 人工智能/AIGC/Chatterbox TTS-文本转语音工具.md` — CSDN 项目速览文（无作者无日期，`credibility: low`）。本页全部数字为其单方陈述，未经联网核验 ^[ambiguous]
- 蒸馏摘要见 [[summaries/chatterbox-tts]]
