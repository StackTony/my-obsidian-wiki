---
title: OverlayFS 内部机制：白障、扩展属性与原子性
category: concepts
tags: [linux, 文件系统, OverlayFS, 容器, Copy-on-Write]
aliases: [OverlayFS internals, overlayfs 白障, whiteout, opaque, redirect_dir, overlayfs 扩展属性]
summary: 下层不可变却要伪造完整可写 POSIX 文件系统的代价：whiteout(0:0 字符设备)与 opaque/redirect/origin/impure/nlink 五个 xattr、6 类 copy-up 触发、workdir 四场景原子化、index 修复硬链接断链，及各限制的修复内核版本。
relationships:
  - target: "[[summaries/linux-overlayfs-stacked-fs]]"
    type: derived_from
  - target: "[[concepts/overlayfs-container-images]]"
    type: related_to
  - target: "[[concepts/copy-on-write]]"
    type: implements
  - target: "[[concepts/linux-fs-mount]]"
    type: related_to
  - target: "[[concepts/composable-environment-layers]]"
    type: related_to
  - target: "[[concepts/linux-io-stack]]"
    type: related_to
source_dir: Linux 操作系统/Linux 文件系统
source_files: [Linux overlayfs 可叠加文件系统.md]
provenance:
  extracted: 0.80
  inferred: 0.16
  ambiguous: 0.04
base_confidence: 0.44
lifecycle: draft
lifecycle_changed: 2026-12-01
tier: supporting
created: 2026-12-01
updated: 2026-12-01
---

# OverlayFS 内部机制：白障、扩展属性与原子性

本页讲机制层：挂载完成之后，内核如何用几个普通目录伪造出一个**完整的、可写的、符合 POSIX 的**文件系统。分工上，[[concepts/overlayfs-container-images]] 回答"它在容器里长什么样、性能差多少"，本页回答"它为什么必须做这么多看起来多余的事"。来源为 CSDN `szembed` 两篇（Part 1 基于内核 4.13.y，Part 2 基于 4.14，示例环境 Raspberry Pi 3），故下文所有"某版本引入"的结论都以 4.x 中段为基准。

## 核心观点

- **全部复杂度源自一个矛盾**：下层的 lowerdir 必须只读不变（多个容器共享同一份镜像层，谁都不许改它），但用户看到的必须是一个可写、可删、可改名、inode 稳定的普通文件系统。 ^[inferred]
- 于是每一类 POSIX 语义都由一个**额外的持久化机制去"假装"**：删除 → whiteout / opaque；重命名 → redirect xattr；inode 稳定 → origin + impure；硬链接 → index 目录 + nlink。这是本页后面所有细节的组织轴。 ^[inferred]
- **白障不是扩展属性，而是一种特殊 inode**（主次设备号 0:0 的字符设备）。这一点常被混淆：五个 xattr 里没有 whiteout，因为它用**设备号**表达"此处什么都没有"，用 xattr 表达的是"此目录视作空"（opaque）。 ^[inferred]
- **workdir 是一条通用事务模式**：把所有非原子步骤放进 workdir 做，最后一步用 rename / exchange-rename 切换指针（原子性由底层文件系统保证）。崩溃的最坏结果是 workdir 里留下一个 `#` 开头的垃圾文件，下次挂载时清除——用户可见状态始终只有"改前"或"改后"两态。 ^[inferred]
- **层数上限有三个数字，分属三层**：内核支持 500 个 lowerdir；`-o` 参数只接受 1 个内存页（4KB），路径串长了先撞这个；Docker 的 128 层是第三方约束（逐层 `open()` 查找成本）。实操中真正会失败的是第二个。
- **所有"已修复"都带开关且默认关闭**（`redirect_dir` / `index`），因为 xattr 一旦写进底层目录就**不向前兼容**——降级内核会看到它不认识的元数据。

## 关键细节

### 挂载：overlayfs 没有块设备

```
mount -t overlay overlay -o lowerdir=lower1:lower2:lower3,upperdir=upper,workdir=work merged
```

设备名位置写的是占位串 `overlay`，因为 overlayfs **没有任何底层块设备**——它不划分磁盘空间，只合并已有目录。所以它不走 `mount_bdev()`/`sget()` 那条路径，而是走无设备挂载（`mount_nodev` 一族），lowerdir/upperdir/workdir 全部作为 data 字符串解析。 ^[inferred]（对照 VFS 的两条挂载路径见 [[concepts/linux-fs-mount]]）

层序：`lower1 > lower2 > lower3`，**靠左的层级更高**。多 lower 层能力在 Linux 4.0 合入，3.18 只能指定一个 lowerdir——这正是 Docker 早期 `overlay` 驱动要硬链接、`overlay2` 不需要的原因（见 [[concepts/overlayfs-container-images]]）。

挂载选项（`-o`）：

| 选项 | 作用 | 备注 |
|------|------|------|
| `lowerdir=` | 只读层，`:` 分隔，最多 500 层 | 左高右低 |
| `upperdir=` | 可写层 | 所在 fs 必须可写 |
| `workdir=` | 内核中转目录 | 挂载后内容被清空，运行期不可见 |
| `default_permissions` | —— | 来源注明"功能未使用" |
| `redirect_dir=on\|off` | 支持 merged/lower 目录 rename | 默认由 `CONFIG_OVERLAY_FS_REDIRECT_DIR` 决定，一般关闭 |
| `index=on\|off` | 避免硬链接 copyup 断链 | 默认由 `CONFIG_OVERLAY_FS_INDEX` 决定，一般关闭 |

**只读挂载的唯一做法**：不给 `upperdir` 和 `workdir`，且 `lowerdir` ≥ 2 层。反过来，一旦给了 `upperdir`，就必须同时给 `workdir`，且 workdir 不能是 upperdir 的父目录或子目录。

**底层文件系统的准入条件**（这是实操最容易踩的一组）：

| 位置 | 可以用 | 不可以用 | 原因 |
|------|--------|----------|------|
| upperdir / workdir | ext4、xfs 等常规可写 fs | nfs、cifs、gfs2、vfat、ocfs2、fuse、isofs、jfs、另一个 overlayfs | 需可写 + 需保持一致语义（如 vfat 大小写不敏感） |
| lowerdir | 上述全部，**外加** nfs / cifs / 另一个 overlayfs | —— | 只读，要求低 |

另外两条元数据能力要求：upperdir/workdir 的 `readdir` 必须返回 `dtype`，否则本应隐藏的 whiteout 会暴露给用户（主流 fs 都支持；不支持只告警、不拒绝挂载）；必须支持 xattr，否则 opaque / redirect / index 全部不可用。

**同一基础文件系统时 st_dev/st_ino 不变**：若 upperdir 与各 lowerdir 来自同一个基础文件系统，copyup 前后用户在 merge 层 `ls`/`stat` 看到的 Device 与 inode 保持不变；否则会变。

### 删除：whiteout 与 opaque 是两种不同机制

| 场景 | upper 层有无覆盖 | 动作 |
|------|------------------|------|
| 1 | 文件/目录纯来自 upper，lower 无同名 | 直接从 upper 删除，无需任何标记 |
| 2 | 来自 lower，upper 无覆盖 | 在 upper 建**同名 whiteout** |
| 3 | upper 覆盖 lower 的文件 / 上下层合并的目录 | 删 upper 实体，**再建同名 whiteout**（否则下层文件会重新露出来） |

**whiteout**＝主次设备号均为 0 的字符设备：`mknod <name> c 0 0` 即可手工造出来。它在 merge 层完全不可见；用户 `ls`（`readdir`）时，overlayfs 过滤掉 whiteout 自身以及所有与它同名的 lower 层目录项，于是"删除"在观感上成立，而 lower 层一个字节都没动。

**opaque**＝upper 层目录上的 xattr `trusted.overlay.opaque=y`。对上下层同名目录做 `readdir` 时，若 upper 侧同名目录带 opaque，则**忽略下层同名目录的全部目录项**——新建目录因此是真正的空目录。一个可验证的推论：离线去掉这个 xattr，下层同名目录里的文件会立刻冒出来 ^[inferred]（来源以实测演示了这一点）。这说明 opaque 不是"删除标记"，而是"此目录视作空"的**视图指令**。

### 创建：三种场景

| 场景 | 处理 |
|------|------|
| 上下层都不存在 | 直接在 upper 创建 |
| lower 有、upper 有同名 whiteout（文件） | 用新文件替换 upper 的 whiteout |
| lower 有、upper 有同名 whiteout（目录） | 新建 upper 目录，**并给它设 opaque** —— 否则 lower 同名目录的内容会立刻冒出来 |

第三行是 opaque 存在的真正理由：它不是为了"删除目录"而降生的，而是为了"在**曾经被删掉**的位置**新建**一个同名空目录"。

### copy-up 的 6 类触发

写文件只是其中一类。完整清单：

1. 以写方式打开 lower 层文件：`open()` 带 `O_WRITE` / `O_RDWR`
2. 改属性或扩展属性：`chmod`、`chown`、设置 ACL 等
3. `rename` 一个 lower 层文件
4. 对 lower 层文件建**硬链接**
5. 在 lower 层目录**内部**创建任何东西（文件/目录/链接）→ 该**父目录**copy-up
6. 对 lower 层文件或目录做删除、rename、或任何会触发 copy-up 的动作 → 其**祖先目录自下而上递归** copy-up

第 5、6 条说明：copy-up 的单位不只是"被操作的文件"，还包括路径上的目录链——这是"改一个文件却要复制一整个目录树"的来源。

**代价有两块**：数据块复制 + `fsync` 同步。Linux 4.11 引入 `concurrent copy up`，用 workdir 下的 tempfile 提升并行度，但**对大文件没有明显改善**；真正的解法是底层文件系统支持 reflink 这类延迟拷贝（如 XFS 的 `cloneup` + `flink`），此时数据块根本不复制。这条与 [[concepts/copy-on-write]] 的"文件级 COW 复制整个文件"是同一件事的机制面。

### 目录 rename：-EXDEV 与 redirect

文件 rename 支持；**目录 rename 要分情况**：

- **未开 redirect_dir**：纯 upper 目录可以 rename；纯 lower 目录、上下层合并目录一律返回 `-EXDEV`。
- `mv` 命令会兜底：`mkdir` 目标目录 → 子目录递归走同一套 → 文件直接 rename（触发 copyup）→ `unlinkat` 删源。**整个过程非原子**，中途崩溃会留下源和目标同时存在（与跨文件系统 rename 的失败模式相同）。来源给了完整 `strace` 链：`rename → -1 EXDEV`、`mkdir`、`rename`（文件成功）、`unlinkat`（目录）……
- **开了 redirect_dir**（Linux 4.10，`CONFIG_OVERLAY_FS_REDIRECT_DIR`）：在 upper 的目标目录上设一个 **redirect xattr**，内容是原始 lower 目录的相对路径，**不 copy-up 目录里的任何子项**。扫目录时读这个 xattr，把原始 lower 目录的目录项一并返回。

来源给出了一个很准的抽象：**redirect dir 只是一种特殊类型的 merge dir**，区别仅在于"被 merge 的 lower 目录"不是同名目录，而是 xattr 里记的那个名字。 ^[inferred]（这是把 redirect 从"另一种特性"归位到"合并视图的一个变体"，能省掉一整类心智负担。）

代价：**不向前兼容**，且默认关闭——所以"生产环境能不能 rename 目录"取决于内核编译选项，不是你能在运行时决定的。

### workdir：非原子操作的中转站

四个场景，同一个套路（先写旁路，最后切指针）：

1. **删除 upper 文件并建 whiteout**：(1) 在 workdir 建 whiteout → (2) 与 upper 的同名文件 `rename`（目录用 exchange rename）原子替换 → (3) 删掉 workdir 里的残留。崩在任一步，磁盘上最多多出一个 `#` 开头的带序号文件（不是目标文件名），重挂载时清掉。
2. **在 whiteout 上建同名文件/目录**：角色对调，流程同上。
3. **删除上下层合并的目录**：合并目录里可能残留 whiteout（删前要求 upper 侧目录"干净"）。做法：(1) 在 workdir 建一个 **opaque 目录** → (2) 与 upper 同名目录 exchange rename → (3) 清空 workdir 侧目录里的 whiteout 后删除。这套流程对 upper 层其实是三个内部状态（原始目录 / opaque 目录 / whiteout），但**用户只看到两态**（已删 / 未删），所以中间的 opaque 状态不破坏一致性。
4. **copy-up**：若底层 fs 支持 tempfile，就在 workdir 建临时文件（这正是 `concurrent copy up` 的入口）；否则建真实文件。然后拷数据 + 属性 + xattr，再 link（tempfile 路径）或 rename（普通路径）进 upper，最后释放临时 dentry。**非原子部分全部落在 workdir**，所以一致性成立。若底层支持 `flink`，这一步的数据拷贝退化为 `cloneup`，不复制数据块。

### 五个扩展属性

| xattr | 设在哪 | 作用 |
|-------|--------|------|
| `trusted.overlay.opaque` | upper 目录 | 该目录视作空，忽略下层同名目录全部内容 |
| `trusted.overlay.redirect` | upper 目录 | 指向被 rename 的原始 lower 目录（需 `redirect_dir=on`） |
| `trusted.overlay.origin` | upper 的 copyup 文件/目录 | 指向 lower 原始 inode，用于还原 st_ino |
| `trusted.overlay.impure` | upper 目录 | 标记"此目录含 copyup 上来的子项"，强制 lookup 查 origin |
| `trusted.overlay.nlink` | upper 文件 | 展示链接数时用上层 nlink **+1**（值形如 `U+1`） |

`origin` 存的是内核结构体按二进制转 ASCII 后的串（不是原文件名），这一点和 `index` 目录里的文件名同一编码方式。

**origin + impure 如何保住 st_ino**：两个目录在用户看来一样——一个是 upper 原生的 `Dir/File`，一个是 `Dir/File` 从 lower copyup 上来。前者直接返回 upper 的 `st_ino`；后者靠 `File` 上的 origin 找到 `lower/File` 并返回它的 `st_ino`，同时 `Dir` 上的 impure 让扫描时**即使该目录不是合并目录也去查 origin**。

设置与使用 origin/impure 的五个时点：

1. copy-up 时设 origin；**多硬链接文件除外**（否则多个 upper 文件的 origin 指向同一个 lower inode，`st_ino` 就重复了）——开 index 后此例外解除
2. 开 index 时，挂载阶段检查并设置 upper 根目录的 origin 指向顶层 lower 根、index 目录的 origin 指向 upper 根
3. `ovl_lookup` 时取 origin，把 lower 原始 inode 与当前 inode 绑定
4. upper 目录下有子项发生 copyup / rename / 链接一个带 origin 的文件 → 给该目录设 impure
5. 遍历带 impure 的目录时，逐项检查 origin 并刷新 st_ino

### index：修复硬链接断链

问题演示：lower 层 `filea` 及其硬链接 `fileb`、`filec` 共享 inode 270031、nlink 3。`touch filea` 触发 copyup 后，merge 层里 `filea` 来自 upper、inode 变了、**nlink 变成 1**，而 `fileb`/`filec` 仍是 3——硬链接断了。

`index=on`（Linux 4.13，`CONFIG_OVERLAY_FS_INDEX`）的做法：挂载时在 workdir 下建一个 `index/` 目录（与内部 `work/` 平级）；硬链接文件 copyup 时**先复制到 `index/`**（文件名是一串二进制转 ASCII），再从那里 `link` 到目标位置，并给目标设 `trusted.overlay.nlink`，值 `U+1`。上层 nlink 为 2 时，用户看到 3——与 copyup 前一致。创建/删除硬链接时会重算该值。

开 index 后**挂载规则收紧三条**：

1. 同一个 upperdir/workdir 不能被两个 overlayfs 共用——不再只告警，**直接拒绝挂载**（并发操作会破坏 index 的一致性）
2. 所有底层文件系统都必须支持 `export_operations`：upperdir 不支持只告警，**lowerdir 不支持直接拒绝挂载**
3. 一套 lowerdir/upperdir/workdir 一旦配套挂载过，之后必须用**同一套三元组**，否则拒绝挂载（上一次挂载写入的 origin xattr 会失效）

与 redirect_dir 一样**不向前兼容**。

### 限制与修复版本对照

| 问题 | 现象 | 修复 / 开关 | 4.13–4.14 时的状态 |
|------|------|-------------|--------------------|
| copy-up 慢 | 大文件或大量小文件首次写耗时可观 | 4.11 `concurrent copy up`；reflink（XFS `cloneup`） | 小文件改善，大文件仍慢 |
| 目录 rename | 返回 `-EXDEV`，`mv` 兜底非原子 | 4.10 `redirect_dir=on` | 有开关，默认关 |
| 硬链接断链 | copyup 后 nlink 由 3 变 1 | 4.13 `index=on` | 有开关，默认关 |
| st_dev/st_ino 变 | copyup 前后 inode 变化 | 4.12 / 4.13 部分修复 | 同挂载点已修，跨文件系统仍在 |
| fd 失效 | copyup 前只读 open 的 fd1 读不到 copyup 后写入的数据 | 无 | **主线仍未修复** |
| 挂载后操作底层 | 直接改 lower/upper 可能出不可预期结果（不含 kernel crash） | 无，属使用纪律 | — |

两条纪律：挂载后对文件系统的任何操作都只在 merge 层做；umount 时不要手改 whiteout 或 xattr，否则重新挂载后的状态与一致性可能出错。来源还列出社区在做的扩展方向：NFS export、freeze snapshots、overlayfs snapshots（尚未实现）。

## 未解问题

- **500 层与 4KB 的真实边界**：内核允许 500 个 lowerdir，但 `-o` 只接受 1 个内存页，路径串超长会溢出导致挂载失败。来源未给"多长的路径串会撞线"的公式或实测值。 ^[ambiguous]
- **st_ino 修复的条件表述不一致**：Part 1（4.13.y）说"lower 与 upper 在同一个文件系统**挂载点**时已修复"，Part 2（4.14）的判据是"来自同一个**基础文件系统**"。两者是否等价（同 fs 类型不同挂载点算不算）来源未澄清。 ^[ambiguous]
- **"不向前兼容"具体不兼容到什么程度**：redirect_dir 与 index 都只说了这句，没有说明旧内核挂载会怎样（拒绝？静默忽略？数据错乱？）。
- **多 overlay 共用 upperdir/workdir 在什么场景下安全**：默认只告警，开 index 则拒绝。中间的边界（只读共享？不同 workdir 共用 upperdir？）来源未展开。
- 本页只到**行为层**。`ovl_lookup`、`ovl_copy_up_one`、`ovl_workdir` 的源码实现，来源自述留待下一篇，未覆盖。

## 来源

- 原始文档：`raw/sources/Linux 操作系统/Linux 文件系统/Linux overlayfs 可叠加文件系统.md` — CSDN `szembed` 两篇连排（Part 1 内核 4.13.y：概念/应用场景/6 项限制；Part 2 内核 4.14：挂载/删除/创建/copy-up/rename/workdir 原子性/xattr/index/约束），示例环境 Raspberry Pi 3
- 原文蒸馏与版本时间线：[[summaries/linux-overlayfs-stacked-fs]]
- 容器侧用法、驱动选型与 copy-up 实测性能：[[concepts/overlayfs-container-images]]
- COW 的通用不变量（共享期只读、首写才复制）：[[concepts/copy-on-write]]
