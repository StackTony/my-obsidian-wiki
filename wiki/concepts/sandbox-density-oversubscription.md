---
title: 高密度资源管理与超卖
category: concepts
tags: [虚拟化, 资源管理, virtio-pmem, 内存回收, 调度]
aliases: [高密度部署, CPU 超卖, 沙盒密度]
summary: CPU 超卖 50 倍以上的工程支撑：virtio-pmem+DAX 让多 MicroVM 共享宿主页缓存（峰值内存 −40.2%），DAMON+balloon 回收空闲页（累计内存 −21.2%），核心调度把干扰时延增幅从 45.2% 压到 17.3%。
source_dir: AI 人工智能/AI Agent/Deepseek
source_files: [DeepSeek 弹性计算 (DSec)：面向大规模 Agent 训练的沙盒基础设施.md]
provenance:
  extracted: 0.70
  inferred: 0.27
  ambiguous: 0.03
base_confidence: 0.47
lifecycle: draft
lifecycle_changed: 2026-12-01
tier: supporting
created: 2026-12-01
updated: 2026-12-01
relationships:
  - target: "[[concepts/linux-virtio-architecture]]"
    type: extends
  - target: "[[concepts/linux-memory-management]]"
    type: uses
  - target: "[[concepts/container-vs-microvm]]"
    type: related_to
  - target: "[[concepts/copy-on-write]]"
    type: related_to
  - target: "[[concepts/agent-training-sandbox-infrastructure]]"
    type: related_to
---

# 高密度资源管理与超卖

多租户虚拟化的经典矛盾是"隔离要好"与"密度要高"打架：MicroVM 隔离强，但每个 VM 一份独立内核与页缓存，内存账单随 VM 数线性上升。本页蒸馏 DSec 在**生产 CPU 超卖 50 倍以上**前提下用到的三类机制——它们分别作用在内存共享、内存回收、CPU 调度三个面上，可作为高密度部署的机制清单。

## 概述

前提条件（负载画像）：约 **90% 的沙盒平均 CPU 用量不超过其申请量的 5%**，CPU 长期闲置；但为了保留文件与进程状态，**内存必须持续驻留**。

这形成了一个很特殊的资源曲面：**CPU 可以极端超卖，内存必须精打细算。** 于是三类机制的分工是：

| 面 | 机制 | 目标 | 实测 |
|----|------|------|------|
| 内存共享 | virtio-pmem + DAX | 多 VM 共享同一份宿主页缓存 | 峰值内存 **−40.2%** |
| 内存回收 | DAMON + balloon 空闲页报告 | 把真闲置的页还给宿主 | 时间累计内存 **−21.2%** |
| CPU 调度 | 分级保障 + 核心调度 | 降低同机干扰，保护时延敏感任务 | 干扰下时延增幅 45.2% → **17.3%** |

两者内存机制结合时总体内存消耗最低（即两者不是互斥选项，收益可叠加）。 ^[inferred]

## 核心观点

### virtio-pmem + DAX：把"每 VM 一份页缓存"变成"全机一份"

常规 VM 的文件读写路径是：guest 发起 IO → 宿主文件系统读盘 → 数据进宿主页缓存 → 拷进 guest 页缓存。**同一份文件被 N 个 VM 读，就在内存里存了 N+1 份。**

virtio-pmem 把一段宿主内存以持久内存设备的形式暴露给 guest，DAX（Direct Access）让 guest 直接按字节访问这段内存而**不经过 guest 页缓存**。效果是：多个 MicroVM 映射到同一份宿主页缓存，重复数据在内存里只有一份。

在 Agent 沙盒场景里这特别对路：大量沙盒用的是同一批基础镜像/工作区层里的**相同文件**（同一个 `libc.so`、同一份 Python 标准库），共享页缓存直接乘上了沙盒数量。 ^[inferred]

这也是 [[concepts/linux-virtio-architecture]] 里 virtio 设备家族的一个成员——virtio-pmem 与 virtio-blk/net/scsi 同属半虚拟化设备，但优化目标从"IO 吞吐"变成了"内存去重"。

### DAMON + balloon：把"看起来在用"的页识别出来

共享解决的是"重复"，回收解决的是"闲置"。DAMON 做访问模式监测，balloon 的空闲页报告把 guest 里长期不访问的页上报给宿主回收。

需要注意的是口径差异：**峰值内存 −40.2%**（共享机制）与**时间累计内存 −21.2%**（回收机制）不是同一个指标，不能直接相加比较——一个看瞬时水位，一个看时间积分。 ^[inferred]

### 核心调度：干扰的来源是超线程

高密度下最容易被忽略的干扰源是**同物理核上的超线程**：两个逻辑核共享执行单元与缓存，一个跑满会拖慢另一个。DSec 的做法是优先保障时延敏感任务、让宽松任务吃空闲 CPU，并通过**核心调度**（把任务绑定到物理核而非随意落在兄弟线程上）减少这种干扰。

实测：当同机其他任务占用节点 50% CPU 容量时，时延敏感任务相对无干扰基线的时延增幅从 **45.2% 降到 17.3%**。

这个数字的含义值得展开：干扰没有消失，只是被**从 45% 压到 17%**——即核心调度是"减轻"而非"消除"。在 50 倍超卖的前提下，任何声称"零干扰"的方案都不可信。 ^[inferred]

## 关键细节

### 三类机制的组合逻辑

```
        问题                      机制                     起作用的对象
─────────────────────────────────────────────────────────────────────
同一文件被 N 个沙盒读    →  virtio-pmem + DAX      宿主页缓存（去重）
guest 里长期不访问的页    →  DAMON + balloon        匿名页/文件页（回收）
同物理核超线程互相拖慢    →  分级保障 + 核心调度      CPU 时间片与亲和性
创建/启动的开销          →  EROFS 按需加载          见 composable-environment-layers
```

四类机制各自独立，正交叠加。这一点是 DSec 架构里最可复用的部分：**高密度不是一个技巧，而是一张覆盖内存/IO/CPU/供给四个面的清单。** ^[inferred]

### 与本 vault 已有内存知识的衔接

- [[concepts/linux-memory-management]] — 页缓存、回收（LRU/watermark）、内存分配的整体框架。DAMON 属于"主动回收"路线，与传统的周期性 reclaim 不同：它先用采样建立访问画像再决策。
- [[concepts/copy-on-write]] — 页级共享的另一条路线（写时复制 vs 读共享）。virtio-pmem 共享的是**只读**内容，写仍落在各自的可写层。
- [[concepts/container-vs-microvm]] — 该页列出 microVM 的代价是"资源开销大"，本页正是对这个代价的工程化补偿。

### 适用边界

这套机制成立的前提是"**CPU 闲置 + 内存驻留**"这个特定画像。对 CPU 密集的负载（编译农场、渲染农场、推理服务），50 倍超卖会直接变成排队与超时——不能照搬。 ^[inferred]

## 未解问题

- virtio-pmem 共享页缓存在 guest 侧的正确性边界？guest 认为自己在读块设备，实际读的是宿主页缓存，一致性模型如何保证？
- DAMON 的采样开销在 50 倍超卖的高密度下占比多少？
- 核心调度的判据（哪些任务算"时延敏感"）未公开，是否依赖静态标注？
- 内存与 CPU 之外，网络与磁盘 IO 的超卖策略是什么？文中未涉及。 ^[ambiguous]

## 来源

- `raw/sources/AI 人工智能/AI Agent/Deepseek/DeepSeek 弹性计算 (DSec)：面向大规模 Agent 训练的沙盒基础设施.md`
- 摘要页：[[summaries/dsec-sandbox-infrastructure]]
