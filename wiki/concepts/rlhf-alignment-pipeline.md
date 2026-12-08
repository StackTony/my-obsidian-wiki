---
title: RLHF与对齐流水线
category: concepts
tags: [AI, LLM, RLHF, DPO, 对齐, PPO]
summary: 对齐是在数据、奖励、采样和训练稳定性之间做工程取舍——SFT+奖励模型+PPO/DPO/GRPO串成完整对齐流水线
source_dir: AI 人工智能/AI infra/大模型基础设施工程系列
source_files: [【大模型基础设施工程】09：RLHF 与对齐流水线.md]
provenance:
  extracted: 0.60
  inferred: 0.35
  ambiguous: 0.05
base_confidence: 0.75
lifecycle: draft
lifecycle_changed: 2026-06-02
tier: supporting
created: 2026-06-02
updated: 2026-12-01
relationships:
  - target: "[[concepts/llm-training-pipeline]]"
    type: extends
  - target: "[[concepts/agent-training-sandbox-infrastructure]]"
    type: related_to
---

# RLHF与对齐流水线

对齐（Alignment）让模型从"能生成文本"升级为"生成安全、有用、可控的回答"。但对齐不是一次训练，而是数据、奖励、采样和训练稳定性之间的工程取舍。

## 对齐流水线

```
SFT模型 → 奖励模型训练 → PPO/DPO/GRPO → 评估 → 发布
```

## 奖励模型（Reward Model）

- 从SFT模型初始化，去掉最后一层语言模型头，换成奖励值输出头
- 训练数据：人类偏好对比（同一个问题，两个回答，标注哪个更好）
- 损失函数：Bradley-Terry偏好排序模型
- 工程要点：奖励模型的质量直接决定PPO的效果 ^[inferred]

## PPO（Proximal Policy Optimization）

- 从SFT模型初始化Policy（待对齐模型）和Reference（SFT模型副本）
- Policy生成回答 → Reward Model评分 → PPO更新Policy
- KL散度惩罚：防止Policy偏离Reference太远（奖励黑客问题）
- 工程难点：
  - 四个模型同时运行（Policy+Reference+Reward+Value）→ 显存大
  - 训练稳定性差 → 需要careful超参调优
  - Reward hacking → Policy可能找到奖励模型漏洞 ^[inferred]

## DPO（Direct Preference Optimization）

- 不需要奖励模型！直接从偏好数据训练
- 损失函数：将偏好对比转化为Policy与Reference的log概率差
- 优势：无奖励模型→省显存、更稳定、训练更简单
- 劣势：缺乏奖励模型的细粒度信号 ^[inferred]

## GRPO（Group Relative Policy Optimization）

- DeepSeek-R1提出的变体
- 同一个问题生成多个回答，组内相对排名代替绝对奖励值
- 不需要Value Model → 三模型变两模型
- 更适合大规模训练 ^[inferred]

## 对齐方法对比

| 方法 | 需要奖励模型 | 需要Value Model | 训练稳定性 | 显存需求 | 适用场景 |
|------|------------|----------------|-----------|----------|----------|
| PPO | ✅ | ✅ | 低 | 高（4模型） | 有明确奖励信号 |
| DPO | ❌ | ❌ | 高 | 低（2模型） | 有偏好对比数据 |
| GRPO | ❌ | ❌ | 中 | 中（2模型） | 大规模对齐 |

## 被省略的一层：rollout 环境（2026-12 补充）

上面的流水线有一个隐含前提——**"生成多个回答"是免费的**。在语言任务上这几乎成立：采样就是解码，一个 `generate` 调用出 N 条候选。这也是为什么对齐流水线的图里从来不画"环境"这一格。

但这个前提只在语言任务上成立。当训练目标是 Agent，每个"回答"是一条**在真实环境里跑出来的长轨迹**，需要：

- 一个能装依赖、跑测试、起服务的沙盒（状态要在多轮之间保留）；
- 能反复重置与**分叉**（同一状态起多个分支并行探索，才谈得上"组内相对排名"）；
- 在训练任务被抢占时不随之死亡。

于是 GRPO 的"同一问题生成多个回答"在 Agent 场景下展开成：**N 个沙盒并行、各自跑一条轨迹、回来算组内相对分数**。采样侧的瓶颈从 GPU 解码变成沙盒创建速率——这是原图里完全看不见的成本。 ^[inferred]

这类系统见 [[concepts/agent-training-sandbox-infrastructure]]（对应实现：[[entities/dsec]]）。三个与原流水线的差异值得记住：

| 维度 | 语言任务（本页原图） | Agent 任务 |
|------|---------------------|-----------|
| "生成回答" | 一次解码调用 | 数十轮工具调用 + 真实执行 |
| 状态 | 无（纯文本） | 文件/进程/已装依赖，必须驻留 |
| 采样成本瓶颈 | GPU 显存与解码吞吐 | 沙盒创建速率、内存密度 |
| 组内排名 | 直接比较文本 | 需先保证各分支起点状态一致（快照/分叉） |

**结论**：本页的算法层（PPO/DPO/GRPO）在 Agent 场景下不变，但它在流水线里的上方多出一整层基础设施。把这一层当成"运维细节"会被严重低估——它是 Agent RL 能否 scale 的决定因素。 ^[inferred]

另外注意一个反向约束：**只要环境里存在获取奖励的捷径，模型就可能利用它**（例如读到残留的答案文件、伪造 RPC 请求）。语言任务上的 reward hacking 是"学会讨好奖励模型"，Agent 任务上的 reward hacking 是"攻击评测环境"——后者是安全边界问题，见 [[concepts/agent-security]]。

## 来源

- 大模型基础设施工程系列09：RLHF与对齐流水线（raw/sources/AI 人工智能/AI infra/大模型基础设施工程系列/）
- `raw/sources/AI 人工智能/AI Agent/Deepseek/DeepSeek 弹性计算 (DSec)：面向大规模 Agent 训练的沙盒基础设施.md` — Agent RL 的 rollout 环境层（2026-12-01 补充）