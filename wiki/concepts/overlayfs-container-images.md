---
title: OverlayFS 与容器镜像分层
category: concepts
tags: [云原生, OverlayFS, 容器, 存储, Copy-on-Write]
aliases: [OverlayFS, overlay2, 容器镜像]
relationships:
  - target: "[[concepts/container-runtime-deep-dive]]"
    type: related_to
  - target: "[[concepts/linux-io-stack]]"
    type: uses
  - target: "[[concepts/linux-memory-management]]"
    type: uses
  - target: "[[concepts/copy-on-write]]"
    type: related_to
  - target: "[[concepts/composable-environment-layers]]"
    type: related_to
  - target: "[[concepts/overlayfs-internals]]"
    type: related_to
source_dir: 云原生/容器运行时/从零造容器系列
source_files: [【从零造容器】5 OverlayFS：一层一层像洋葱.md, Linux 操作系统/Linux 文件系统/Linux overlayfs 可叠加文件系统.md]
summary: OverlayFS联合挂载四目录(lowerdir+upperdir+workdir+merged)；Copy-on-Write首次写100MB文件慢263倍(47.32ms vs 0.18ms)；overlay2是Docker默认驱动(多lower层省inode)；层数上限128(Docker)≠500(内核)≠4KB(-o缓冲)；数据库文件必须放在volume上
provenance:
  extracted: 0.82
  inferred: 0.14
  ambiguous: 0.04
base_confidence: 0.80
lifecycle: draft
lifecycle_changed: 2026-06-02
tier: supporting
created: 2026-06-02
updated: 2026-12-01
---

# OverlayFS 与容器镜像分层

OverlayFS 是容器镜像分层的核心机制——把多个目录叠成合并视图，像洋葱一层一层。它是 Docker 18.09 开始的默认存储驱动（overlay2），替代了已弃用的 aufs 和性能不佳的 devicemapper。

## 核心观点

- **OverlayFS 四个关键目录**：lowerdir（只读，可多层）、upperdir（读写）、workdir（内核用）、merged（合并视图）。
- **Copy-on-Write 是性能杀手**：修改1字节需要先复制整个文件到upperdir。100MB文件首次写47.32ms vs 第二次0.18ms——慢263倍（实测数据）。
- **数据库文件必须放在volume上**：不要放在overlay可写层。数据库频繁随机写触发大量copy-up。 ^[inferred]
- **overlay2 成为默认的三大理由**：内核主线支持、inode效率、配置简单。
- **读性能几乎等于直接读底层文件系统**：OverlayFS转发到底层inode，无额外开销。

## OverlayFS 结构

```
merged (合并视图，用户看到的)
  ├── lowerdir (只读，可多层: lower1, lower2, ...)
  ├── upperdir (读写层，容器修改)
  ├── workdir  (内核内部使用)
```

### Copy-on-Write (copy-up) 机制

修改lowerdir文件时：
1. 整个文件先从lowerdir复制到upperdir
2. 修改在upperdir的副本上进行
3. merged视图呈现修改后的版本

**性能代价**：首次写100MB文件 47.32ms（copy-up）vs 第二次0.18ms（只写upperdir已有副本）。263倍差距。

注意与内存层的 COW 区分：OverlayFS 的复制单位是**整个文件**（copy-up），而 [[concepts/copy-on-write]] 的单位是 4KB 物理页——前者改 1 字节可能复制 100MB，后者只复制一页。粒度差异是这条性能差距的根源。 ^[inferred]

### Whiteout 删除机制

删除文件时在upperdir创建whiteout字符设备(0,0)标记"不存在"；删除**目录**同样是建 whiteout，不是建 opaque。opaque（`trusted.overlay.opaque=y`）管的是另一件事：在**被删掉的目录位置新建**一个同名空目录时，遮住下层同名目录的全部内容。

两者的分工容易被混为一谈——whiteout 表达"此处什么都没有"，opaque 表达"此目录视作空"。完整的三场景（纯 upper / 纯 lower / 上下层都有）与创建场景见 [[concepts/overlayfs-internals]]。 ^[inferred]

## Docker overlay2 存储驱动

### 镜像层结构

Docker镜像在 `/var/lib/docker/overlay2/` 下存储：
- 每层一个目录（lower层只读）
- 最上层是容器的upperdir（可写层）
- `-init` 层包含 `/etc/hostname`、`/etc/resolv.conf`，放在lower和upper之间

**Docker 默认限制镜像最多 128 层**：层数越多 `open()` 查找越慢。（这是 Docker 侧的约束，与内核的 500 层上限不是同一个数字，见下文「128 不是 500」。）

### 存储驱动对比

| 驱动 | 机制 | COW方式 | 状态 |
|------|------|---------|------|
| **overlay2** | 内核OverlayFS | 文件级copy-up | 默认，推荐 |
| **devicemapper** | LVM块设备 | 块级COW | 已弃用 |
| **btrfs** | 子卷快照 | 子卷级 | 可用但不主流 |
| **zfs** | 克隆 | 数据集级 | 可用但不主流 |
| **aufs** | 内核外模块 | 文件级 | 已弃用 |

### Overlay vs Overlay2：两个驱动，同一个内核特性

两者的差别不在内核，而在**内核支不支持多 lower 层**。多层 lower 能力在 Linux 4.0 才合入（3.18 只能指定一个 lowerdir），于是同一个"镜像多层 + 容器一层→merge 成 rootfs"的需求出现了两条实现路径：

| 维度 | Overlay Driver（早期） | Overlay2 Driver |
|------|------------------------|-----------------|
| 镜像层组织 | 每下一层以**硬链接**方式出现在上一层，层层累积 | 各层目录**直接**作为多个 lowerdir |
| lowerdir 数量 | 只有最顶层镜像层目录一个 | 每个镜像层一个，最多 500 层 |
| inode 消耗 | 高（硬链接链） | 低（无硬链接） |
| 容器隔离 | 镜像层 lower 共享，各容器 upper 不同 | 同左，机制更直接 |

早期 `overlay` 驱动那套硬链接是**纯粹的内核能力不足的绕道**——不是因为硬链接更好。这也解释了为什么 overlay2 一出现就成了默认：它省掉的不只是实现复杂度，还有整条硬链接链上的 inode。^[inferred] 机制细节（多 lower 层、500 层上限的真实约束）见 [[concepts/overlayfs-internals]]。

### 128 不是 500：层数上限要分三层看

"层数越少越好"的直觉底下其实是三个不同层的约束，别混成一个数字：

| 层 | 数字 | 撞线的后果 |
|----|------|-----------|
| 内核 overlayfs | 最多 500 个 lowerdir | 超了不合法 |
| 挂载命令行 | `-o` 只接受 1 个内存页（4KB） | 路径串太长**先撞这个**，挂载失败 |
| Docker | 镜像最多 128 层 | 逐层 `open()` 查找变慢 |

**128 是 Docker 为查找性能自己加的商业约束，500 是内核能力，两者之间还夹着一道 4KB 参数长度墙** ^[inferred]（旧来源给 128、新来源给 500，此处按层归位而非取其一）。真实运维里先失败的往往既不是 128 也不是 500，而是 `-o` 的 4KB 缓冲区。^[inferred] 挂载选项与底层文件系统准入条件的完整清单见 [[concepts/overlayfs-internals]]。

## 关键细节

### XFS inode 源溢出

Linux < 4.17 的XFS有inode编号溢出问题（overlay2需要大量inode）。生产推荐 ext4 + overlay2。 ^[inferred]

### 只读根文件系统

容器安全最佳实践：`MS_REMOUNT | MS_RDONLY | MS_BIND` 将根挂载为只读。选择性挂载tmpfs给 `/tmp`、`/run` 等需要写入的路径。

tmpfs用 `size=65536k` 限制大小防止吃光内存。 `/tmp` 权限 `01777` 中 `1` 是sticky bit。

### Volume vs overlay 可写层

| 场景 | 推荐 | 原因 |
|------|------|------|
| 数据库文件 | Volume (bind mount) | 避免copy-up性能损失 |
| 日志文件 | Volume 或 tmpfs | 避免copy-up |
| 配置文件 | ConfigMap/Secret mount | 只读挂载 |
| 临时文件 | tmpfs | 自动清理 |

## 十万级环境下的另一种用法：overlay 变成装配台（2026-12 补充）

本页讲的是"镜像层 = 构建历史快照"，层序由 Dockerfile 决定。DSec（[[entities/dsec]]）在十万级 Agent 环境上给出另一种用法，值得作为本文结论的边界条件记下来：

| 维度 | 本页描述的经典用法 | DSec 的用法 |
|------|--------------------|-------------|
| 分层依据 | 构建历史（每条 RUN/COPY 一层） | 变化频率（OS / 代码仓库 / 工具包） |
| 层序 | 固定，构建时固化 | 运行时按需装配，同一位置可换版本 |
| 存储格式 | 各驱动的层目录（overlay2 为目录树） | EROFS 只读镜像（元数据与数据分离、跨镜像去重） |
| 本地数据量 | 镜像全量 | 元数据 + 实际访问的 4.2%–13.3% |

一句话差别：**overlay 从"版本栈"变成了"装配台"**——层不再是不可变的历史，而是可替换的组件。 ^[inferred] 详见 [[concepts/composable-environment-layers]]。

三点必须保持一致的结论：

1. **copy-up 的 263× 差距不会因为换了存储格式而消失。** EROFS 只解决"镜像怎么存、怎么供给"，写时复制仍然发生在上层 overlay。所以本文"数据库/日志不要放可写层"的结论在沙盒场景里同样成立，只是对应做法变成"把运行期产出限制在 upper 层"。 ^[inferred]
2. **减少 copy-up 的杠杆多了一条：少搬运。** DSec 的工作区供给从"逐沙盒解压 tar.gz"改成"直接挂载 EROFS 层"，79 分钟降到 45 分钟、写量降到约 1/5.5——省掉的是那遍搬运本身，不是 IO 带宽。 ^[inferred]
3. **层数上限的约束依然存在，但要说清是哪一层的约束。** 这里指的是 Docker 的 128 层限制（源于 `open()` 逐层查找），不是内核的 500 个 lowerdir；DSec 用三层装配规避的也是前者。 ^[inferred]（来源未给出该场景下的层数上限）

## 未解问题

- overlay2在大规模镜像仓库中的inode消耗问题？
- copy-up对不同文件大小（1KB vs 1GB）的性能影响量化？
- overlay2与btrfs/zfs在容器场景下的全面性能对比？
- EROFS 层作为 lowerdir 时，跨镜像去重与 overlay 的 inode 视图如何对齐？ ^[ambiguous]

## 来源

- 从零造容器系列 #05 — OverlayFS机制+overlay2驱动+实测性能数据
- `raw/sources/Linux 操作系统/Linux 文件系统/Linux overlayfs 可叠加文件系统.md` — Overlay/Overlay2 驱动差异、500 层上限、挂载约束（2026-12-01 补充，机制细节见 [[concepts/overlayfs-internals]]）
- `raw/sources/AI 人工智能/AI Agent/Deepseek/DeepSeek 弹性计算 (DSec)：面向大规模 Agent 训练的沙盒基础设施.md` — EROFS 分层与按需加载（2026-12-01 补充）