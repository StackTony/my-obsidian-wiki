---
title: Linux文件系统与Mount机制
category: concepts
tags: [linux, 内核, 文件系统, mount, VFS]
aliases: [Linux Mount, 文件系统挂载, VFS挂载, mount结构体]
relationships:
  - target: "[[concepts/linux-io-stack]]"
    type: related_to
  - target: "[[concepts/linux-memory-management]]"
    type: related_to
  - target: "[[concepts/linux-namespace-cgroups]]"
    type: related_to
  - target: "[[concepts/overlayfs-internals]]"
    type: related_to
source_dir: Linux 操作系统/Linux 文件系统
source_files: [Linux 文件系统mount过程.md, Linux VFS 虚拟文件系统.md, Linux overlayfs 可叠加文件系统.md]
summary: VFS挂载三大数据结构(mount/mountpoint/vfsmount)+mount系统调用五分支流程+do_new_mount两步挂载(内核挂载vfs_kern_mount+关联挂载点do_add_mount)；无设备文件系统(overlayfs)走mount_nodev，全部配置在4KB的-o参数里。
provenance:
  extracted: 0.82
  inferred: 0.15
  ambiguous: 0.03
base_confidence: 0.675
lifecycle: draft
lifecycle_changed: 2026-09-15
tier: supporting
created: 2026-09-15
updated: 2026-12-01
---

# Linux文件系统与Mount机制

文件系统挂载是磁盘分区文件系统接入内核根文件系统的过程：将磁盘分区（如sda1）的文件系统根目录与根文件系统中的某个目录项（挂载点）建立关联。挂载点可以同时挂载多个文件系统——后挂载的可见，先挂载的被隐藏；卸载上层后下层自动可见。

## 核心观点

### VFS 的四大核心对象

VFS 用四个结构体把"任意文件系统"抽象成同一套接口，挂载机制只是把它们串起来：^[inferred]

| 对象 | 结构体 | 抽象的是什么 |
|---|---|---|
| 超级块 | `super_block` | 一个**已挂载**的文件系统实例（设备 + 布局 + 操作集） |
| 挂载描述符 | `mount` 结构体 | 一次挂载动作，把文件系统根接到某个挂载点 |
| 索引结点 | `inode` | 一个文件/目录的元数据与数据块定位信息 |
| 目录项 | `dentry` | 路径中的一个名字节点；由 dcache 缓存，加速路径解析 |

前三者在本页的挂载流程里各有落点：`sget()` 造 `super_block`、`fill_super` 造根 `inode`、`d_make_root()` 造根 `dentry`、`graft_tree()` 造 `mount`/`mountpoint`。dentry 缓存（dcache）与挂载点标记（`DCACHE_MOUNTED`）共同决定了路径解析时"何时跨进另一个文件系统"。^[inferred]

### 三大数据结构

**mountpoint**（fs/mount.h）——根文件系统中的挂载点：
- `m_dentry` — 指向挂载点dentry实例（根文件系统中目录项，**不是**挂载文件系统的根目录项）
- `m_list` — 链接挂到该点的mount实例链表头
- `m_count` — 该挂载点执行挂载操作的次数
- 所有mountpoint实例由全局散列表 `mountpoint_hashtable` 管理

**mount**——一次挂载操作：
- `mnt_parent` — 父mount实例（指向自身则为root mount，代表rootfs）
- `mnt_mountpoint` — 挂载点dentry实例指针
- `mnt` — 内嵌vfsmount结构体
- `mnt_instance` — 链入超级块双链表 `sb->s_mounts`
- `mnt_ns` — 指向所属挂载命名空间（与 [[concepts/linux-namespace-cgroups]] 的Mount Namespace关联）
- mount实例组成父子层次结构 + 全局散列表 `mount_hashtable`

**vfsmount**（include/linux/mount.h）——mount与文件系统的关联：
- `mnt_root` — 指向挂载文件系统根目录项dentry
- `mnt_sb` — 指向文件系统超级块super_block

关键关系：**mount是vfsmount的封装**。一个文件系统可创建多个mount实例挂到不同挂载点，每个mount实例对应一个vfsmount。

### mount系统调用流程

```
sys_mount() → do_mount()
  ├─ do_remount()        # MS_REMOUNT 重新挂载/改选项
  ├─ do_loopback()       # MS_BIND 绑定挂载
  ├─ do_change_type()    # MS_SHARED/PRIVATE/SLAVE/UNBINDABLE 传播类型
  ├─ do_move_mount()     # MS_MOVE 移动挂载
  └─ do_new_mount()      # 全新挂载
```

- `sys_mount` 先将type/dev_name/data三参数从用户空间拷贝到内核，再委托 `do_mount`
- `do_mount` 用 `user_path()` 把挂载点目录解析成 `struct path {mnt, dentry}`，做安全检查（security_sb_mount），将MS_*用户标志转成MNT_*内核标志
- 五分支按flags路由，最常见的是 `do_new_mount()`

### do_new_mount两步挂载

**第一步：内核挂载 `vfs_kern_mount()`**
1. `alloc_vfsmnt()` — 从slab缓存分配mount实例并初始化
2. `mount_fs()` — 调用文件系统类型的 `type->mount()` 回调，创建（或查找）超级块、根dentry、根inode
3. 建立关联：`mnt_root`→根dentry、`mnt_sb`→超级块、`mnt_parent`暂指向自身、插入 `sb->s_mounts` 链表

磁盘文件系统走通用路径：`ext4_mount()` → `mount_bdev()`：
- `blkdev_get_by_path()` 由设备路径获取block_device描述符
- `sget()` 查找或创建super_block（已存在则复用——同一设备重复挂载共享超级块）
- 新建时调用 `fill_super`（如 `ext4_fill_super`）：读磁盘超级块→填充VFS超级块→读块组描述符→读磁盘根inode建VFS根inode→`d_make_root()` 创建根dentry

**第二步：关联挂载点 `do_add_mount()`**
1. `lock_mount(path)` — 创建（或查找）mountpoint实例，设置挂载点dentry的 `DCACHE_MOUNTED` 标记位，加入全局散列表
2. 检查避免同一文件系统重复挂载到同一挂载点（-EBUSY）
3. `graft_tree()` — 建立mount↔mountpoint↔挂载点dentry关联，插入全局散列表头部和父子层次结构

两步执行完，挂载点dentry与挂载文件系统根dentry之间通过mount实例建立联系。

### 路径查找如何"穿过"挂载点

当内核打开文件搜索路径到达挂载点时（dentry带DCACHE_MOUNTED标记），调用 `lookup_mnt(path)` 在mount全局散列表中查找第一个关联该挂载点dentry的mount实例，搜索路径随后进入mount实例关联的文件系统根目录项。这就是"后挂载遮蔽先挂载"的实现机制。

### 无设备挂载：overlayfs 走的是另一条路

上面那条 `mount_bdev() → sget()` 是**磁盘文件系统**的通用路径，前提是有块设备（`FS_REQUIRES_DEV`）。overlayfs 没有：它不划分磁盘，只把若干**已有目录**叠成一个视图，因此 `mount -t overlay` 的设备名位置写什么都是占位串：

```
mount -t overlay overlay -o lowerdir=l1:l2:l3,upperdir=u,workdir=w merged
```

于是它走 `mount_nodev` 一族（无设备挂载），lowerdir/upperdir/workdir 全部作为 `data` 字符串在 `parse_options` 里解析——这类文件系统的"全部配置都在挂载参数里"，没有磁盘超级块可读。 ^[inferred]

| 选项 | 含义 | 约束 |
|------|------|------|
| `lowerdir=` | 只读层，`:` 分隔 | 左高右低；最多 500 层 |
| `upperdir=` | 可写层 | 所在 fs 必须可写且非 nfs/cifs/vfat/fuse 等 |
| `workdir=` | 内核中转目录 | 给了 upperdir 就必须给；不能是 upperdir 的父/子目录 |
| `redirect_dir=on\|off` | 允许 rename merged/lower 目录 | 默认由编译选项决定，一般关 |
| `index=on\|off` | 修复硬链接 copyup 断链 | 默认由编译选项决定，一般关 |

**`-o` 参数只有一个内存页（4KB）**：`data` 是拷进内核的一个页，路径串超长会溢出、挂载直接失败。这是"层数很多"在真实环境里的第一道墙，比内核的 500 层上限更早撞上。 ^[inferred]（同一参数限制对所有 data 驱动的文件系统都成立，不只 overlayfs。）

只读挂载的唯一做法：不给 `upperdir` 与 `workdir`，且 `lowerdir` ≥ 2 层。overlayfs 的完整挂载规则与底层文件系统准入条件见 [[concepts/overlayfs-internals]]。

## 关键细节

- mount()的flags宏在 include/uapi/linux/fs.h（MS_RDONLY、MS_NOATIME等），VFS层解析；data是各文件系统私有挂载选项——**overlayfs 把全部配置都塞在这一个参数里**，这也解释了它为什么受 4KB 限制
- 可用 `strace mount ...` 查看最终系统调用：`mount("/dev/loop0", "/mnt/foobar", "xfs", MS_MGC_VAL|MS_NODEV, "noquota") = 0`
- `struct file_system_type`（如 `ext4_fs_type`）定义 `.mount` 和 `.kill_sb` 回调 + `FS_REQUIRES_DEV` 标志；磁盘文件系统普遍复用 `mount_bdev()`
- ext4_fill_super 五大工作：读磁盘超级块→填充关联VFS超级块→读块组描述符→读磁盘根inode建VFS根inode→创建根dentry
- 挂载点遮蔽与卸载自动可见的行为，本质是 `lookup_mnt` 总是取散列表中"最后插入"（头部）的mount实例 ^[inferred]

## 未解问题

- 共享/从属挂载传播（shared/subordinate propagation）的 `do_change_type` 细节本文未展开，需要补充来源
- mount命名空间（mnt_namespace）与容器场景的挂载隔离交互 ^[inferred]

## 来源

- [[summaries/linux-fs-mount-process]] — 原文：Linux 文件系统mount过程（知乎 zhuanlan.zhihu.com/p/606596107）
- `raw/sources/Linux 操作系统/Linux 文件系统/Linux VFS 虚拟文件系统.md` — VFS 四大数据结构清单（super_block / mount / inode / dentry），本次仅取目录框架，细节待补
- `raw/sources/Linux 操作系统/Linux 文件系统/Linux overlayfs 可叠加文件系统.md` — 无设备挂载、`-o` 选项与 4KB 限制（2026-12-01 补充）
