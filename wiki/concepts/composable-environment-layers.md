---
title: 可组合环境层（EROFS + OverlayFS + 按需加载）
category: concepts
tags: [云原生, 容器, EROFS, OverlayFS, 存储]
aliases: [可组合环境层, EROFS, 镜像按需加载, 分层环境]
summary: 把 Agent 环境拆成基础镜像/工作区/工具包三层各自版本化，EROFS 存储（元数据数据分离+跨镜像去重）配 OverlayFS 运行时叠加；叠加按需加载后 8192 容器创建 1.71× 加速、写量 −57%。
source_dir: AI 人工智能/AI Agent/Deepseek
source_files: [DeepSeek 弹性计算 (DSec)：面向大规模 Agent 训练的沙盒基础设施.md, Linux 操作系统/Linux 文件系统/Linux overlayfs 可叠加文件系统.md]
provenance:
  extracted: 0.60
  inferred: 0.35
  ambiguous: 0.05
base_confidence: 0.47
lifecycle: draft
lifecycle_changed: 2026-12-01
tier: supporting
created: 2026-12-01
updated: 2026-12-01
relationships:
  - target: "[[concepts/overlayfs-container-images]]"
    type: extends
  - target: "[[concepts/overlayfs-internals]]"
    type: uses
  - target: "[[concepts/container-runtime-deep-dive]]"
    type: related_to
  - target: "[[concepts/copy-on-write]]"
    type: related_to
  - target: "[[concepts/linux-io-stack]]"
    type: related_to
  - target: "[[concepts/agent-training-sandbox-infrastructure]]"
    type: related_to
---

# 可组合环境层（EROFS + OverlayFS + 按需加载）

容器镜像的常规做法是"一层层往上叠、每层是完整文件系统的增量"。当环境数量达到 10 万级、且更新节奏各不相同（OS 半年一换、代码仓库每天变、工具包每周发版），这个模型的成本会被**重建放大**：改一个工具包，所有内嵌它的镜像都得重做。

本页蒸馏 DSec 的解法：**分层 × 只读压缩镜像 × 按需读取**三件事的组合。它建立在 [[concepts/overlayfs-container-images]] 描述的 OverlayFS 机制之上，但把"镜像"这个概念换成了"环境层"。

## 概述

三个正交的维度：

| 维度 | 机制 | 解决什么 |
|------|------|----------|
| **纵向拆层** | base image / workspace / toolkit 三层独立版本化 | 局部更新不触发全量重建 |
| **存储格式** | EROFS（只读、元数据与数据分离、跨镜像去重） | 相同的文件只存一份；元数据小到可以全量拉取 |
| **运行时组合** | OverlayFS 按需叠加各 EROFS 层 | 沙盒创建时不需要物理拷贝任何层 |
| **数据供给** | 3FS 分布式存储 + 按需读取 | 只读实际访问的 4.2%–13.3% |

## 核心观点

### 拆层是对"更新频率错配"的回答

传统单体镜像：一个镜像内含 OS + 运行时 + 代码 + 工具，任意一部分变化都导致整个镜像重建。DSec 按**变化频率**分层：

- **base image** — OS 与基础软件，变化最慢；
- **workspace** — 任务所需的代码仓库与依赖，变化最快；
- **toolkit** — 例如 DeepSeek Harness 这类 Agent 工具包，中等频率。

三者版本各自管理，运行时组合。规模参照：2026 年某一周，仅容器后端使用 **11,266 个基础镜像 / 102,171 个工作区 / 数百个工具包**。若按单体镜像，这个组合爆炸是不可管理的。 ^[inferred]

### EROFS 的两个特性正好对上需求

EROFS（Enhanced Read-Only File System）在这里被选中不是"又一个只读文件系统"，而是它的两个特性恰好对上两个痛点：

1. **元数据与数据分离** → 元数据小，可以整体拉取到本地；数据大，按需读。这使"按需加载"在文件系统层就成立，不需要在容器运行时层做特殊处理。
2. **跨镜像去重** → 不同环境层里相同的文件只存一份，直接降低 3FS 上的实际占用。

第 1 点是关键设计：**按需加载的前提是"知道有什么"，而元数据就是那份索引。** ^[inferred]

### OverlayFS 是组合手段，不是存储手段

创建沙盒时，用 OverlayFS 把各 EROFS 层按需叠加（lowerdir 多层，upperdir 写）。和 [[concepts/overlayfs-container-images]] 里描述的一致，但语义上有一个微妙差别值得记住：

- 传统用法：镜像层是"历史快照"，语义上只读、顺序固定；
- 这里用法：镜像层是"可替换的组件"，同一位置可以换不同版本的 toolkit 层。

即 overlay 从"版本栈"变成了"**装配台**"。 ^[inferred]

copy-up 的代价仍然存在：写一个来自 lowerdir 的文件，要先整个复制到 upperdir。所以 DSec 的减写优化（下面）不只是镜像分发优化，也是在减少沙盒生命周期里的 copy-up 总量。 ^[inferred]

### 按需加载：只读 4.2%–13.3%，换来 1.71× 与 −57% 写

生产数据显示，沙盒运行时实际访问的镜像数据仅占镜像总大小的 **4.2%–13.3%**。于是全部镜像数据放 3FS，本地只拿元数据，数据访问时按需读。

| 实验 | 对比方案 | 结果 |
|------|----------|------|
| 集中创建 8,192 个容器 | 完整镜像拉取 vs 按需 EROFS 加载 | 60+ 分钟 → 约 35 分钟（**1.71×**），磁盘写入 **−57%** |
| 工作区供给 | 逐沙盒解压 tar.gz vs 直接挂载 EROFS 层 | 79 分钟 → 45 分钟，磁盘写入降至约 **1/5.5** |

工作区那一项尤其说明问题：tar.gz 解压是"把数据搬一遍"，而挂载 EROFS 层是"把数据指过去"。**省掉的不是 IO 带宽，而是这遍搬运本身。**

## 关键细节

### 与传统镜像分发的对比

| 维度 | 传统（pull 镜像 + 解包） | 可组合环境层 |
|------|--------------------------|--------------|
| 分层依据 | 构建历史（Dockerfile 层） | 变化频率（OS/代码/工具） |
| 更新影响面 | 内嵌该层的所有镜像重建 | 只重建变化的那一层 |
| 本地数据量 | 镜像全量 | 元数据 + 实际访问的部分 |
| 组合时机 | 构建时固化 | 运行时叠加 |
| 去重 | 层内 blob 去重（同层内容相同才有用） | 跨镜像文件级去重 |
| 写放大 | copy-up（每层首写复制整文件） | 同左，但总量因少搬运而下降 |

### 与已有 OverlayFS 知识的衔接

[[concepts/overlayfs-container-images]] 里记录的关键性能事实在这里全部适用且被放大：

- copy-up 首次写 100MB 文件约 47ms vs 之后 0.18ms（263×）——在 8,192 容器并发的场景里，这个差异会直接变成秒级到分钟级的差距；
- 数据库/日志类文件不应落在 overlay 可写层——在沙盒场景里对应的做法是把 workspace 层作为只读 lower、把运行期产出限制在 upper。

### 这套方案撞到的是哪一道墙

"层"这个词在这套设计里出现了两次，含义不同：**环境层**（base/workspace/toolkit，是业务概念，数量可控）与 **overlay 的 lowerdir**（内核概念，每个镜像层目录一层）。真正的系统上限由后者决定，而它有三级约束，实操中**最先撞上的既不是 Docker 的 128 层，也不是内核的 500 层，而是 `-o` 选项参数那 4KB**：所有 lowerdir 路径拼成一个字符串塞进一个内存页，路径一长就溢出、挂载直接失败。 ^[inferred]

| 约束 | 数值 | 归属 | 在本方案里的含义 |
|------|------|------|------------------|
| `-o` 参数长度 | 1 个内存页（4KB） | 内核挂载接口 | 每个 lowerdir 的**绝对路径长度**决定能挂多少层；层路径深一点，几十层就撞线 |
| lowerdir 个数 | 500 | OverlayFS 内核实现 | 上一条不先失败时的理论上限 |
| 镜像层数 | 128 | Docker（逐层 `open()` 查找成本） | 本方案不走 Docker 镜像，此约束不适用 ^[inferred] |

这解释了为什么"按变化频率拆三层"是这套设计里最聪明的一步：**它把层数压到个位数，从而绕开了 4KB 这道墙**，而不是去挑战 500。完整机制与各版本修复（redirect_dir / index / st_ino）见 [[concepts/overlayfs-internals]]。 ^[inferred]

另一条需要注意的边界：copy-up 前后 `st_dev`/`st_ino` 只有在 upperdir 与各 lowerdir 同属一个基础文件系统时才保持不变。沙盒的 upperdir 往往是本地盘、lowerdir 在远端 EROFS 上，因此**跨文件系统的沙盒里 inode 号会在首写时变化**——依赖 inode 稳定性的工具有可能被影响。 ^[inferred]

### 一个反直觉的推论

因为只有 **4.2%–13.3%** 会被访问，**镜像做得再全也几乎不增加创建成本**——胖镜像的传统惩罚（拉取慢）在这里被按需读消解了。但反过来，**被高频访问的那一小部分会被反复读**，热点数据在 3FS 上的布局与缓存策略就成了真正的性能变量。 ^[inferred] ^[ambiguous]（文中未给出 3FS 侧的缓存/预热策略细节）

## 未解问题

- EROFS 元数据的规模上限？十万级环境层叠加时，元数据本身会不会成为拉取瓶颈？
- 跨镜像去重是文件级内容哈希还是块级？对"编译产物只有几个字节差异"的场景效果如何？
- 按需读取的首次访问延迟（冷启动 penalty）在时延敏感任务上是否可接受？
- 这套方案对非 Linux/非 EROFS 生态（Windows、macOS 沙盒）的移植性？

## 来源

- `raw/sources/AI 人工智能/AI Agent/Deepseek/DeepSeek 弹性计算 (DSec)：面向大规模 Agent 训练的沙盒基础设施.md`
- `raw/sources/Linux 操作系统/Linux 文件系统/Linux overlayfs 可叠加文件系统.md` — lowerdir 层数三级约束、`-o` 4KB 上限、st_dev/st_ino 同 fs 条件（2026-12-01 补充）
- 摘要页：[[summaries/dsec-sandbox-infrastructure]]
- 上游机制：[[concepts/overlayfs-container-images]]、[[concepts/overlayfs-internals]]、[[concepts/copy-on-write]]
