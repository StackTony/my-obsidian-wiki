---
title: Linux OverlayFS 可叠加文件系统（原文蒸馏）
category: summaries
tags: [linux, 文件系统, OverlayFS, 容器, Copy-on-Write]
aliases: [overlayfs szembed, Linux overlayfs 可叠加文件系统]
relationships:
  - target: "[[concepts/overlayfs-internals]]"
    type: related_to
  - target: "[[concepts/overlayfs-container-images]]"
    type: related_to
source_dir: Linux 操作系统/Linux 文件系统
source_files: [Linux overlayfs 可叠加文件系统.md]
summary: CSDN szembed 两篇连排（内核 4.13.y/4.14）：四目录模型与三条合并规则、Overlay/Overlay2 驱动对比、挂载选项与底层 fs 准入、删除创建三场景、copy-up 六类触发、目录 rename 的 -EXDEV 与 redirect、workdir 四场景原子化、五个 xattr、index 修硬链接断链、限制与修复版本表。
provenance:
  extracted: 0.86
  inferred: 0.11
  ambiguous: 0.03
base_confidence: 0.44
lifecycle: draft
lifecycle_changed: 2026-12-01
tier: supporting
created: 2026-12-01
updated: 2026-12-01
---

# Linux OverlayFS 可叠加文件系统（原文蒸馏）

一篇按"概念 → 挂载 → 语义 → 原子性 → 元数据 → 限制"逐层下钻的内核分析长文，两个 CSDN 帖子连排：Part 1（内核 4.13.y）讲基本概念、应用场景与 6 项使用限制，Part 2（内核 4.14）讲挂载细节、删除/创建语义、copy-up、rename、workdir 原子性、扩展属性、index 特性与约束。示例环境为 Raspberry Pi 3。原文大量使用 Miklos Szeredi 2017 年 *overlayfs and containers* 演讲的架构图。

## 概述

OverlayFS 是 aufs 的后继，2014 年随 Linux 3.18 进主线。它**不划分磁盘空间**，而是把已有底层文件系统（ext4/xfs 等）中的若干目录叠成一个合并视图。本篇的独特价值在于：把"看起来只是一个联合挂载"的东西，拆解成一串为了**伪装完整 POSIX 语义**而存在的持久化机制（whiteout、opaque、redirect、origin、impure、nlink、index）。

## 核心观点

- **三条合并规则**：上下层同名目录合并；同名文件上层覆盖下层（多 lower 时靠左者胜）；lower 文件写时复制。
- **Overlay vs Overlay2 的差别是内核能力**：多层 lower 到 Linux 4.0 才合入，早期 `overlay` 驱动靠硬链接逐层累积，`overlay2` 直接把各镜像层目录当多 lowerdir 挂，不用硬链接、更省 inode；最多支持 500 个 lowerdir。
- **6 项使用限制**（Part 1 归纳）：挂载后不得再操作原 lower/upper；copy-up 慢；目录 rename 返回 `-EXDEV`；硬链接会断；不完全符合 POSIX；社区仍在补 NFS export / freeze snapshot / overlayfs snapshot。
- **删除与创建各三场景**，区别只在"upper 层有没有同名实体"，而目录的"删除后重建"必须用 opaque 才能挡住下层。 ^[inferred]
- **workdir 是原子性的关键**：所有非原子步骤在 workdir 完成，最后用 rename / exchange-rename 切指针，崩溃最坏只留下 `#` 开头的垃圾文件。
- **两个特性都"不向前兼容"且默认关闭**：`redirect_dir`（4.10）与 `index`（4.13）都需要编译期 CONFIG 开启。

## 关键细节

### 挂载（Part 2）

```bash
mount -t overlay overlay -o lowerdir=lower1:lower2:lower3,upperdir=upper,workdir=work merged
```

- 层序 `lower1 > lower2 > lower3`，左高右低。
- 选项：`lowerdir` / `upperdir` / `workdir` / `default_permissions`（原文注明"功能未使用"）/ `redirect_dir=on|off` / `index=on|off`。
- 只读挂载唯一方式：不给 `upperdir` 与 `workdir`，且 `lowerdir` ≥ 2 层。
- 给了 `upperdir` 就必须给 `workdir`，且 workdir 不能是 upperdir 的父/子目录。
- **upperdir/workdir 的 fs 受限**：不能是 nfs、cifs、gfs2、vfat、ocfs2、fuse、isofs、jfs、另一个 overlayfs；lowerdir 可以是 nfs/cifs/另一个 overlayfs。
- upperdir/workdir 的 `readdir` 必须返回 `dtype`（否则白障暴露，仅告警）、必须支持 xattr（否则 opaque/redirect/index 不可用）。
- upper 与 lower 同属一个基础 fs 时 copyup 前后 st_dev/st_ino 不变，否则会变。
- `-o` 只接受 1 个内存页（4KB），lowerdir 路径串过长会溢出导致挂载失败。

### 语义（Part 2）

删除三场景、创建三场景、copy-up 六类触发、目录 rename 的 `-EXDEV` 与 `mv` 兜底（附完整 strace 链）、workdir 四场景、五个 xattr、index 的硬链接修复——这些机制的完整梳理见 [[concepts/overlayfs-internals]]，本页只记录原文的结论骨架。

原文对 redirect 的定性值得单独记一笔：**redirect dir 只是一种特殊类型的 merge dir**，被 merge 的 lower 目录由 xattr 记录的名字决定，而非同名目录。

### 版本时间线（原文散落各处的汇总）

| 版本 | 变化 |
|------|------|
| 3.18（2014） | 进主线，只支持单 lowerdir |
| 4.0 | 支持多 lower 层 |
| 4.10 | `redirect_dir`（`CONFIG_OVERLAY_FS_REDIRECT_DIR`） |
| 4.11 | `concurrent copy up`（workdir tempfile） |
| 4.13 | `index`（`CONFIG_OVERLAY_FS_INDEX`）；st_ino 部分修复 |
| 4.12 / 4.13 | st_dev/st_ino 在同挂载点内保持不变 |

## 未解问题

- 原文 Part 1 与 Part 2 对 st_ino 修复条件的表述不一致（"同一个文件系统挂载点" vs "同一个基础文件系统"）。 ^[ambiguous]
- 500 层上限与 4KB `-o` 缓冲之间没有给出"多长路径会撞线"的量化。 ^[ambiguous]
- "不向前兼容"未说明旧内核挂载时的具体表现。
- 原文自述源码实现（`ovl_lookup`、`ovl_copy_up_one`）留待下一篇，本篇只到行为层。

## 来源

- 原始文档：`raw/sources/Linux 操作系统/Linux 文件系统/Linux overlayfs 可叠加文件系统.md` — CSDN `szembed` 两篇连排
  - Part 1（内核 4.13.y）：https://blog.csdn.net/szembed/article/details/141675406
  - Part 2（内核 4.14）：https://blog.csdn.net/szembed/article/details/141675433
- 蒸馏后的机制页：[[concepts/overlayfs-internals]]
- 容器侧用法与驱动选型：[[concepts/overlayfs-container-images]]
