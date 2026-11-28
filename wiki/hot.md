---
title: Hot Cache
updated: 2026-11-28
---

# Hot Cache

*~500字的近期活动语义快照。每次重大写入操作后自动更新。*

## Recent Activity

- [2026-11-28] INGEST — `算子` 概念成篇（2 新建 / 3 更新）：新建 [[concepts/ai-operator]]（算子＝**被硬件执行的计算核**而非 Python 函数，`torch.relu(x)` 只是串「点菜」；五段式链路 剧本→计算图→映射→kernel→硬件；一组 Attention 3 个算子 / MLP 2 个算子背后可能跑上千次 kernel；FlashAttention 本质是算子融合；「xxx 算子不支持」= 目标硬件缺实现而非 bug）与 [[summaries/ai-operator-explained]]；把算子层视图分别补进 [[concepts/cuda-software-stack]]（新增「图节点→算子→kernel」映射表，与既有「按库切」视图互补）、[[concepts/gpu-computing-architecture]]（SM/Warp 执行的是 kernel，ReLU 属 Roofline 中档、FlashAttention 是带宽优化）、[[concepts/llm-inference-engine]]（引擎决定「怎么排」、算子决定「排完快不快」）。manifest 998→1000 来源、229→231 页、64→65 摘要；`raw/sources` 根目录一篇 0 字节同名主题文件（`到底什么是算子？大模型的底层动力单元详解.md`）登记为第 14 个零字节占位——文件为空故**无法判定**它是否就是本轮那篇的另一次剪藏 ^[ambiguous]
- [2026-11-28] INGEST — `Linux 操作系统` 目录增量（2 新建 / 3 更新 / 4 新源登账 + 2 哈希重同步）：新建 [[summaries/linux-interrupt-context-vs-process-context]]（进程 vs 中断上下文的三行判定表、禁止/允许 API 清单、softirq·tasklet ∈ 中断而 workqueue ∈ 进程、同 CPU 自旋死锁四步链与 `_irqsave` 解法）与 [[summaries/linux-thread-five-states-java]]（文件名写 Linux 进程五态、正文实为 Java 线程五态，标 `^[ambiguous]` 只作勘误）；更新 [[concepts/linux-interrupt-system]]（`source_files` 第 8 条 + 来源增列）、[[synthesis/linux-kernel-subsystem-interactions]]、[[skills/linux-lock-selection]]（均补 `source_files`/来源），并在前两页就 `preempt_count` **24 位 vs 32 位位宽口径冲突**双向标注 `^[ambiguous]`。CPU Cache 与 FS mount 两条仅格式变更 → 哈希重同步；rwLock（172 B）仅登账、MCS（0 B）登记为第 13 个零字节占位。manifest 994→998 来源、227→229 页、62→64 摘要
- [2026-11-28] WIKI_UPDATE — 项目页同步（0 新建 / 4 更新）：[[projects/my-obsidian-wiki]] 刷新规模（994 来源 / 227 页 / 86 提交）并新增 4 条运营模式（原子域成篇、跨领域同构优先、来源"两层混淆"靠源码对照纠正、对账先辨改名）；[[concepts/linux-lock-mechanisms]]、[[skills/linux-lock-selection]]、[[synthesis/linux-kernel-subsystem-interactions]] 的 `source_files` 同步两个改名文件。manifest 迁移 2 条改名键（Mutex / SpinLock，**保留 `ingested_at`、刷新哈希**——字节数也变了）并同步 2 条未改名键哈希；2 条待老板确认清理
- [2026-11-28] INGEST — Linux 进程上下文切换（NO.625，1 新建 / 3 更新）：新建 [[summaries/linux-process-context-switch]]（arm64/linux-5.0 源码链路 `__schedule→context_switch→{switch_mm_irqs_off, switch_to}`、`pt_regs` 在进程内核栈 vs `cpu_context` 在 `task_struct.thread` 的两层保存对照表与三段接力恢复链、`cpu_do_switch_mm` 写 `ttbr0_el1` 而 `ttbr1_el1` 永不切换、`cpu_switch_to` 换 sp 与执行流、三条 mm 切换规则 + `Uc→Ua1→Ua2→Ub→Ka→Kb→Ub` 验证、ASID 四条分配策略与 800→801 回绕）；更新 [[concepts/linux-process-scheduling]]（上下文切换小节整段重写，纠正原文把 `pt_regs` 与 `cpu_context` 混为一层）、[[summaries/linux-tlb-management]]（补「ARM ASID：位数与回收策略」，划除该未解问题）、[[concepts/virtual-memory-and-paging]]（PCID/ASID 段补位数与批次回收）。manifest 来源数保持 994（就地更新既有条目）、页数 226→227
- [2026-11-28] CAPTURE — Spinlock vs Mutex 是否让出 CPU（0 新建 / 2 更新）：[[concepts/linux-lock-mechanisms]] 新增「让出 CPU 的边界」整节（spinlock 原地自旋 + 隐含 `preempt_disable`，CPU 所有权永不转移，不关中断、`WFE` 只降功耗；mutex 挂 `wait_list` + `TASK_UNINTERRUPTIBLE` + `schedule()`，前置 `osq_lock` 乐观自旋，owner 离开 CPU 立即睡）；[[skills/linux-lock-selection]] 补两条误解陷阱；manifest 不变（994 来源 / 226 页）
- [2026-11-24] INGEST — Linux SMMU 软硬件交互（2 新建 / 3 更新）：新建 [[summaries/linux-smmu-hw-sw-interaction]]（三通道：MMIO 寄存器 / STE-CD-页表 / CMDQ-EVENTQ-PRIQ；四阶段：初始化→绑定建映射→DMA 翻译→异常与刷新；SID 定位 STE、SSID/PASID 定位 CD）与 [[concepts/iommu-command-event-queue]]（"内存环 + 双指针 + MMIO 门铃"通用模型、方向决定生产者、同步命令作屏障、与 VT-d QI / NVMe SQ-CQ / virtio vring 同构）；更新 [[concepts/linux-iommu-subsystem]]（补「三通道 + 四阶段」整节与 SVA 两个硬件支点，入链 21 → 升 `tier: core`）、[[summaries/linux-iommu-smmu-illustrated]]（消解"正文为空"缺口）、[[summaries/linux-iommu-deep-dive]]（QI 未解问题改写为 ARM 侧已明确）。manifest 993→994 来源、224→226 页
- [2026-11-17] INGEST — Linux 内核 tick 定时器（5 新建 / 4 更新）：新建 [[summaries/linux-tick-timer]]（HZ 与三层结构、clocksource/clockevent、timer_list 三段生命周期、NO_HZ）、[[concepts/linux-tick-and-hz]]（jiffies、tick 三职责、tickless 三形态、USER_HZ 混淆）、[[concepts/clocksource-and-clockevent]]（读计数 vs 生中断、rating 选型、ARM 定时器家族）、[[concepts/kernel-timer-wheel]]（五级时间轮、TIMER_SOFTIRQ 执行链、del_timer_sync 约束）、[[skills/linux-kernel-timer-template]]（六步骨架 + 六个坑）；更新 [[concepts/linux-process-scheduling]]（调度决策挂 tick）、[[concepts/kernel-lockup-detection]]（tick 从哪来）、[[concepts/linux-interrupt-system]]（TIMER_SOFTIRQ 链接）、[[concepts/linux-os-virtualization-landscape]]（导航树加时钟分支、修重复节点）。manifest 992→993 来源、219→224 页
- [2026-11-17] WIKI_UPDATE — 项目页同步（1 新建 / 3 更新）：新建 [[skills/ingest-integrity-verification]]（源文件对账三步法 + 五类判定 + 四类症状）；更新 [[projects/my-obsidian-wiki]]（992 来源 / 218 页 / 83 提交，两条 ingest 运维教训，待办按扫盘重写）。扫盘发现 15 个非空源未入库（最大 50.9KB 内核 tick 定时器）、12 个 0 字节占位、2 条 manifest 残留键、真实断链 0
- [2026-11-13] INGEST — 软锁/硬锁对比（2 新建 / 4 更新）：新建 [[summaries/linux-softlockup-hardlockup]]（七维对比、watchdog 线程 + tick、PMU→NMI 查 tick、2×/1× 阈值）与 [[concepts/kernel-lockup-detection]]（判定条件、阈值旋钮、hung_task/RCU stall 边界、dmesg 特征串）；更新 [[concepts/linux-interrupt-system]]（NMI 硬死锁小节）、[[concepts/linux-process-scheduling]]（watchdog 线程小节）、[[concepts/linux-lock-mechanisms]]（长持锁与 lockup）、[[skills/linux-kernel-debugging]]（第 8 步 lockup 排查）。manifest total_pages 215→217
- [2026-11-13] INGEST — 内存回收机制**全文重蒸馏**（3 新建 / 3 更新）：来源从 36B 占位图补全为 125KB 正文后，重写 [[summaries/linux-memory-reclaim-triggers]]（三水位、页标志与 _count 记账、swap 换入换出、shrink_zone→lruvec→list→page_list 执行链、快速/直接/kswapd 对比、swappiness/zone_reclaim_mode 调参）；新建 [[concepts/zone-watermark]]、[[concepts/lru-page-reclaim]]、[[concepts/swap-cache-mechanism]]；更新 [[concepts/linux-memory-management]]（回收节扩写）、[[concepts/virtual-memory-and-paging]]（实现对应表补三行）、[[concepts/page-cache-vs-buffer-cache]]（swap cache 同构链接）。manifest total_pages 212→215
- [2026-11-12] INGEST — Linux 驱动域 + 内存增量（6 新建 / 6 更新）：新建 [[summaries/linux-char-device-driver]]（dev_t 12+20 位、cdev_map `major%255`、五步注册、open→def_chr_fops→chrdev_open→replace_fops）、[[skills/linux-char-device-driver-template]]（六步可照抄骨架）、[[summaries/linux-system-bus]]（总线四维分类、带宽=频率×位宽/8、ISA→PCI→AGP→PCIe 演进）、[[skills/sre-interview-question-map]]（三份面试题覆盖地图）、[[summaries/linux-buddy-slab-allocator]]（阶/分裂合并/伙伴地址异或/SLAB 对象缓存）、[[summaries/linux-memory-reclaim-triggers]]（紧缺/kswapd/drop_caches 三入口）；更新 [[summaries/linux-pci-subsystem]]（BDF 8/5/3 位、ACPI 根节点→pci_scan_child_bus 递归枚举）、[[summaries/linux-interrupt-classification]]（典型例子速查表 + 10 种 softirq）、[[concepts/linux-memory-management]]（伙伴/SLAB 与回收两节）、[[concepts/linux-driver-model]]（字符设备小节）、[[concepts/linux-interrupt-system]]（源文件改名同步）、[[concepts/linux-io-stack]]（磁盘上报识别流程）。manifest 985→991，total_pages 206→212
- [2026-11-12] INGEST — 内存管理单来源 COW（9.5KB）：新建 [[summaries/linux-copy-on-write]]（fork 三代价、copy_page_range 三级复制、is_cow_mapping、handle_pte_fault 写保护分支、do_wp_page 四路分流、四步总结）与 [[concepts/copy-on-write]]（延迟复制不变量、判定速查、mmap/OverlayFS/零拷贝边界）；更新 [[concepts/virtual-memory-and-paging]]（写保护缺页小节）、[[concepts/linux-memory-management]]、[[summaries/linux-page-cache]]（私有文件映射）、[[concepts/overlayfs-container-images]]（copy-up 粒度对比）、[[concepts/zero-copy-memory-mapping]]（消除 vs 推迟复制）。manifest 984→985，total_pages 204→206
- [2026-11-11] INGEST — `Linux 操作系统` append 增量（11 非空新 / 11 空占位登记 / 10 仅格式变更 / 42 未变）：六个子系统手册（PCI 242KB、网络 231KB、SCSI 139KB、USB 95KB、块设备 54KB、DMA与IOMMU 52KB）蒸馏为 6 篇摘要 [[summaries/linux-pci-subsystem]] / [[summaries/linux-network-device-subsystem]] / [[summaries/linux-scsi-subsystem]] / [[summaries/linux-usb-subsystem]] / [[summaries/linux-block-subsystem]] / [[summaries/linux-dma-iommu-subsystem]]，加总纲 [[concepts/linux-driver-model]]；更新 [[concepts/linux-io-stack]]（blk-mq 双层队列、SCSI 中间层定位、fsync/fdatasync/sync）、[[concepts/linux-dma-mapping]]（三类 DMA 内存口径对齐、四步工作流、DMAC 六部件与总线握手）、[[concepts/linux-iommu-subsystem]]（iommu_domain/map/attach/flush API 面）、[[concepts/linux-network-stack]]（net_device 抽象层）、[[concepts/linux-io-models]]（三类 IO 各自动机）、[[concepts/linux-fs-mount]]（VFS 四大对象）；路径两次对齐（`设备驱动管理`→`驱动管理` 11 页、`Linux IOMMU` 迁入 `Linux 内核 IO 栈/` 10 页 + 8 键迁移）。manifest 964→984，total_pages 197→204
- [2026-11-11] WIKI_UPDATE — 项目枢纽页同步 3 个提交 delta；新增 [[skills/raw-source-link-sanitization]]（437 处追踪链接清洗流程）；记录 raw 目录按子系统重组与 18 个 manifest 键迁移
- [2026-11-11] INGEST — 设备驱动管理目录（1新+1修改+1重命名）：新建 [[summaries/linux-smmu-io-bypass]]（STE=Bypass 旁路、三模式对比、内核参数）；BAR 枚举流程并入 [[summaries/pci-bar-dma-space]]；SMMU图解文迁入 `Linux IOMMU/` 子目录
- [2026-11-10] INGEST — IOMMU/SMMU 图解单来源：新建 [[concepts/linux-iommu-subsystem]] / [[concepts/iommu-group-domain-isolation]] / [[concepts/vm-address-translation-chain]] + [[summaries/linux-iommu-smmu-illustrated]]
- [2026-11-10] INGEST — 目录重组增量（24新+9修改）：cpu-cache-coherence / memory-barriers / linux-io-models / page-cache-vs-buffer-cache / linux-dma-mapping 五概念页 + 2 摘要页
- [2026-11-10] 0 字节占位文件哈希碰撞（`e3b0c442...`）已解释并按独立新条目登记，非数据损坏

## Active Threads

- **驱动域骨架已闭环** ^[inferred]：驱动架构 + PCI/SCSI/Block/USB/网络设备/IOMMU 六个子系统手册 + DMA 技术 + 字符设备链路，共覆盖"LDM 总线模型 → 各类控制器 → 框架层结构体/API → 数据面通路"。字符设备补齐了 VFS→cdev→fops 这一环，见 [[summaries/linux-char-device-driver]]；上游总纲为 [[concepts/linux-driver-model]]，与 [[concepts/linux-io-stack]]、[[concepts/linux-interrupt-system]]、[[concepts/linux-dma-mapping]] 交叉成网
- **内存管理上下层已接通**：上层 meminfo/Page Cache/LRU 与下层分页/TLB 之间，分配侧（[[summaries/linux-buddy-slab-allocator]]）与回收侧（[[summaries/linux-memory-reclaim-triggers]]，2026-11-13 已补全正文）均已成篇，回收的触发（[[concepts/zone-watermark]]）、执行（[[concepts/lru-page-reclaim]]）、落地（[[concepts/swap-cache-mechanism]]）三层齐备，形成"分配→使用→回收"闭环；仍缺口：MMU、缺页异常、虚拟地址与物理地址三篇 0 字节源
- **raw 目录仍在被用户重组**（2026-11-11 全会话）：`Linux IOMMU/` 已从 `Linux 驱动管理/` 迁至 `Linux 内核 IO 栈/`，文件系统、内存、IO 栈三个目录陆续建/改名。ingest 前务必重新扫盘，不能沿用会话早期的路径快照
- **空占位补齐进度**：本轮补上 `Linux 系统总线`、`Linux PCIe设备枚举`、`Linux 伙伴分配器与 SLAB 分配器`、`Linux 内存回收机制` 四个原 0 字节/占位来源；当前仍有 14 个 0 字节 .md：内存管理（MMU / 缺页异常 / 虚拟地址和物理地址）、IO 栈（异步AIO libaio、io_uring / 用户态驱动IO SPDK、DPDK）、文件系统（ext4 / proc / sysfs）、网络（NAT协议）、AI（ACL访问控制 / Ollama）、数据结构（有向无环图）、锁机制（MCS锁）、根目录（`到底什么是算子？大模型的底层动力单元详解`，2026-11-28 与 MCS 同日登账，计数 13→14）。0 字节文件 SHA-256 相同（`e3b0c442…`），不可作改名判据
- **时钟与定时器域已成篇** ^[inferred]：[[concepts/linux-tick-and-hz]] 讲 HZ/jiffies 与 tickless，[[concepts/clocksource-and-clockevent]] 讲硬件抽象，[[concepts/kernel-timer-wheel]] 讲 timer_list 执行链，向上接调度（[[concepts/linux-process-scheduling]]）与 lockup 检测（[[concepts/kernel-lockup-detection]]），向下接中断（[[concepts/linux-interrupt-system]] 的 TIMER_SOFTIRQ）。仍缺口：hrtimer 专题、timekeeping/timekeeper、jiffies 回绕、broadcast 与虚拟化时钟
- **待入库积压 14 个非空真新增源**（2026-11-28 扫盘，其中 3 条已于当日 ingest 消化；另有 MCS 1 个 0 字节占位已登账 + 4 个改名/移动，后 5 个不可当新源重复蒸馏）：`Self learn/Harness Engineering/` 2 篇、`Self learn/ACP协议/` 6 篇（均 `credibility: low`）、`AI Agent/提问+逆向工程/` 3 篇、`CPLD和FPGA`、`Raid卡缓存策略`；~~`Linux 进程的五种状态`~~（已建 [[summaries/linux-thread-five-states-java]]）、~~`Linux 中断上下文和进程上下文`~~（已建 [[summaries/linux-interrupt-context-vs-process-context]]）、~~`Linux rwLock锁（读写锁）`~~（172 B，已登账并入 [[concepts/linux-lock-mechanisms]] 的 `source_files`）；`Linux VFS 虚拟文件系统.md` 仅 180 B 存根，等同未入库。另有 `AI 人工智能/AI infra/算子.md`（26.8 KB）于本轮消化但**从未进过该清单**——说明清单已失真，下次 ingest 前必须重扫而非照抄。清单与扫描法见 [[projects/my-obsidian-wiki]]、[[skills/ingest-integrity-verification]]
- **子系统解析下一步缺口**：SCSI 的 ULD（sd/sr/st）与 LLD 具体驱动、Block 的 io_uring 直通路径（当前源仅讲 bio/blk-mq 与 libaio）、网络 NAPI 与 XDP 的分界、DTS 中断/clk/reset 属性全集
- **DMA/IOMMU 域双轴完备，且协议面已补到寄存器级**：x86 轴（SWIOTLB 软件 bounce vs Intel VT-d 硬件 I/O 页表，互斥）+ ARM/框架轴（统一抽象层、Group/Domain 隔离、SVA、STE 级 bypass）；2026-11-24 补上 SMMU 软硬件交互面（[[summaries/linux-smmu-hw-sw-interaction]]）后，域内问题从"是什么"落到"寄存器/表/队列怎么配合"。仍缺口：VT-d 侧 QI 与中断重映射表、STE/CD 位域编码、`arm-smmu-v3` 驱动源码路径
- **待人工审核**：几乎全库 `lifecycle: draft`；manifest 顶层 `vault_path` 仍为旧机器路径（`C:\Users\23363\Data\code\...`），实际在 `D:\lkj_Data\`——多次上报待老板决策；manifest 残留 2 条待清理（`Linux 内核 IO 栈/Linux 缓存IO和直接IO.md` 旧键——删除提交 `d605389` 早于上次同步点属长期遗留；`Self learn/cpp_blog/【NO.358】ClickHouse…` 源已完全不存在）。锁机制 2 条改名键已于 2026-11-28 迁移完毕

## Key Takeaways

- **tick 是三个子系统的公共分母**：调度靠 `scheduler_tick()` 拿检查点，时间靠 jiffies 推进，定时器靠 `run_local_timers()` 扫到期；HZ 决定这个分母的粒度（100Hz=10ms），tickless 只决定它什么时候停
- **clocksource 报数、clockevent 报时**：前者提供自由运行计数换算时间，后者编程中断产生 tick；两者常由同一颗硬件定时器兼任，按 rating 择优——没有 clockevent 就没有 tick，clockevent 坏了 lockup 检测会一起哑
- **timer_list 不是 tick，执行在软中断里**：tick 只负责 `raise_softirq(TIMER_SOFTIRQ)`，回调在 `call_timer_fn` 中运行，所以不能睡眠；`del_timer` 只摘链，`del_timer_sync` 才等回调退出，且必须进程上下文、不能持自旋锁
- **HZ 与定时精度已解耦**：`timer_list` 受 jiffy 粒度限制，但亚毫秒需求走 hrtimer；`getconf CLK_TCK` 返回的是用户态 USER_HZ（固定 100），不是 `CONFIG_HZ`
- **字符设备 open 是"两段式"绑定**：inode 起初只挂通用 `def_chr_fops`，`chrdev_open()` 用 `inode->i_rdev` 在 `cdev_map`（`major % 255` 散列）中查出 `cdev`，`replace_fops()` 把 `file->f_op` 换成驱动 fops，再回调驱动 `open()`；设备号 `dev_t` 高 12 位主、低 20 位次，主号标识驱动、次号标识实例
- **系统总线带宽的口径**：带宽 = 频率 × 位宽 / 8（单沿），DDR 乘 2；PCI 32bit/33MHz≈133MB/s、AGP 8x≈2.1GB/s、PCIe 3.0 x16≈15.75GB/s（编码开销前）；ISA→PCI→AGP→PCIe 的演进主线是"并行共享 → 串行点对点"
- **BDF 是配置空间的全局地址**：Bus 8 位（0–255）、Device 5 位（0–31）、Function 3 位（0–7），每 Function 4KB 配置空间（前 256B 兼容 PCI）；枚举从 ACPI `PNP0A03` 根节点开始，`pci_scan_child_bus` 遍历 32 Device × 8 Function，遇桥再建子总线递归
- **物理内存是两级分配**：伙伴系统按 `2^n` 页管页框，分配向上取整后逐级分裂、释放用 `伙伴地址 = 块地址 ^ (1 << (order+12))` 找伙伴递归合并；SLAB 从伙伴取整页切固定对象（`kmem_cache_alloc`），前者治外部碎片、后者治内部碎片
- **内存回收由水位触发、按引用计数收割**：zone 的 min/low/high 三条线决定何时回收（[[concepts/zone-watermark]]）；快速/直接/kswapd 三种回收共用同一执行代码，只是 `scan_control` 的 `priority`/`may_writepage`/`may_unmap`/`may_swap` 不同；最终只有 `shrink_zone`（页框）与 `shrink_slab`（可回收对象）两个执行器，回收失败才进 OOM
- **LRU 是"双链表 + 访问位"的近似**：五个链表中只有非活动匿名页/非活动文件页会被回收；PTE Accessed 与 `PG_referenced` 决定升级，Active 尾部老化降级；回收终点是把 `page->_count` 降到 0，解映射后 `_count==2` 即可从 `address_space` 摘除并释放（[[concepts/lru-page-reclaim]]）
- **swap cache 是匿名页的 page cache**：两者都是 `address_space`；匿名页换出必须加入 swap cache、把 PTE 改写成 swap 页表项并按页槽回写，文件页则回写文件 page cache、直接清空 PTE（[[concepts/swap-cache-mechanism]]）
- **COW 的开关是 PTE 保护位**：fork 只复制页表、把私有可写页在父子两侧置只读，写保护缺页才复制；`do_wp_page` 先判是否真共享（`reuse_swap_page` 且 `total_mapcount==1` 则 `wp_page_reuse` 直接复用）。**粒度决定代价**：页级 COW 复制 4KB，OverlayFS copy-up 复制整个文件（100MB 首次写慢 263 倍）
- **内核所有设备子系统都是"框架层 + 驱动实现层"同构** ^[inferred]：PCI 是 pci_driver+pci_ops、SCSI 是 host_template+scsi_host、Block 是 blk_mq_ops.queue_rq、网络是 net_device_ops、IOMMU 是 iommu_ops——注册回调、框架统一调度
- **blk-mq 是双层队列**：软件队列 `mq_ctx`（每 CPU 一份，避免锁争用）+ 硬件队列 `hw_ctx`（对应设备队列），`blk_mq_tag_set` 分配 tag、`blk_mq_ops.queue_rq` 是驱动唯一必填回调，完成走 `blk_mq_end_request`
- **SCSI 三层是"协议栈式"抽象**：较高层（sd/sr/st，懂块语义）→ 中间层（把 bio/request 翻成 CDB）→ 较低层（HBA 驱动发命令），CDB 长度决定命令族（6/10/16 字节，opcode 0x28 READ10 / 0x2A WRITE10 / 0x25 READ CAPACITY）
- **网络收包是"中断 + 轮询"混合**：硬中断只唤醒 NAPI，`napi_struct` 在软中断上下文按 budget 轮询收包，兼顾低延迟与高吞吐；`sk_buff` 用 head/data/tail/end 四个指针在单块 buffer 内做各层头部的增删
- **USB 驱动匹配的是接口而非设备**：`usb_interface` 才是绑定单元，所以一个复合设备可被多个驱动分治；数据面统一走 URB（分配→fill→submit→回调→重提），HID 键盘不主动报释放，必须比对前后两帧差分判定
- **IOMMU API 四步**：`iommu_domain_alloc` → `iommu_map` → `iommu_attach_device`（映射才对设备生效）→ 解绑释放；改完映射必须 `iommu_flush_iotlb_all`
- **驱动域的三类设备模型**：PCI（内存读写式，靠 BAR+MMIO）/ 字符设备（流式字节）/ 块设备（按扇区随机寻址，走 bio→request→blk-mq），三者驱动写法完全不同但共享 LDM 的 bus-device-driver 与 sysfs/devtmpfs/udev 基础设施
- **MESI 四态演进都在解 Invalid 延迟** ^[inferred]：MESIF 加 F 态（唯一转发者）、MOESI 加 O 态（脏数据直接转发免写回）
- **内存屏障两层根源**：编译器重排（`barrier()`）与 CPU 乱序（体系结构屏障）；x86-TSO 只允许 StoreLoad 重排，故 x86 全屏障=StoreLoad 屏障
- **IOMMU 本质是 DMA 地址翻译环节**：无 IOMMU 时 32-bit 设备够不到高地址→SWIOTLB 用预留 bounce 池 memcpy 中转；Intel VT-d 用 I/O 页表做硬件重映射后 DMA 地址=IOVA
- **IO Bypass≠关闭 SMMU**：SMMU 上电即工作，把设备对应 STE 配成 Bypass 才令该 SID 直通 PA（不经 S1/S2、不查 IOTLB 与页表权限）；BIOS 关闭才是硬件不工作
- **SMMU 三条通道分工是一条分界线** ^[inferred]：配置走内存表（STE/CD/页表，软件写硬件读）、控制走 MMIO 寄存器（开关、基址、队列指针）、异步事件走环（CMDQ 下行、EVENTQ/PRIQ 上行）。表是静态数据、环是动态命令流、MMIO 只负责指路与开门（[[summaries/linux-smmu-hw-sw-interaction]]）
- **两把钥匙：SID 认设备、SSID 认地址空间**：SID（PCIe 下即 BDF）索引 STE，决定该设备走 S1/S2/Bypass；SSID/PASID 索引 CD，指向具体地址空间（进程），只有 SVA 场景才真正用到（[[concepts/linux-iommu-subsystem]]）
- **失效命令只是"请求"，`CMD_SYNC` 才是屏障**：`CMD_CFGI_STE`/`CMD_TLBI_*` 发出后硬件何时落地不确定，必须靠 `CMD_SYNC` 等齐；少了它会陷入"STE 已改、硬件仍用旧配置"的错觉，症状是时序随机、压测更易复现（[[concepts/iommu-command-event-queue]]）
- **改映射不够，还得失效 TLB**：TLB 项自带权限位，所以权限变更同样必须失效；这条约束统一解释了 `iommu_flush_iotlb_all`、SMMU 的 `CMD_TLBI_*` 与 VT-d QI 的存在理由
- **"内存环 + MMIO 门铃"是跨领域同一范式** ^[inferred]：环放系统内存、双指针各持一端、门铃只表达"新条目就位"；由此命令流向下、事件流向上，EVENTQ/PRIQ 可视为"设备侧的 CMDQ"。同构物：VT-d Queued Invalidation、NVMe SQ/CQ、virtio vring、io_uring 的 SQ/CQ
- **BAR 大小是探测出来的**：向 BAR 写全 1 再读回，最低非零位定 2^n，按对齐分配后基址写入高位
- **Group 是隔离粒度、Domain 是地址空间粒度**：同 group 设备共享 domain 页表，必须整体直通同一 VM
- **能否让出 CPU 是 Spinlock 与 Mutex 的分水岭**：spinlock 取锁失败原地重试、隐含 `preempt_disable`，CPU 所有权永不转移（`WFE` 只降功耗、MCS 只解缓存争用、普通 `spin_lock` 也不关中断）；mutex 先 `osq_lock` 乐观自旋、owner 离开 CPU 就挂 `wait_list` 置 `TASK_UNINTERRUPTIBLE` 并 `schedule()`。例外：PREEMPT_RT 下不带 `raw_` 的 spinlock 可睡（[[concepts/linux-lock-mechanisms]]）
- **Lockup 的分界线是中断能否进入**：softlockup 时 tick 仍跑、watchdog 线程被饿死（2×`watchdog_thresh`=20s 报警）；hardlockup 时本地 IRQ 关闭、tick 停摆，只有 PMU 触发的 NMI 能探查（10s 报警）；判定对象是 tick 是否推进，不是 hrtimer 计数（[[concepts/kernel-lockup-detection]]）
- **上下文切换是"两层保存 + 两件事"**：`pt_regs`（进程**内核栈**，中断入口压全寄存器）服务"回到用户态现场"，`cpu_context`（`task_struct.thread`，仅 callee-saved + sp + pc）服务"回到内核栈与执行流"，两者互不替代；切换只做**地址空间**（`ttbr0_el1` ← `virt_to_phys(pgd)`，`ttbr1_el1` 永不切换）与**处理器状态**（`cpu_switch_to` 换 sp/pc + `msr sp_el0` 存 task_struct）两件事（[[summaries/linux-process-context-switch]]）
- **地址空间切不切只看 mm**：比较的是 `prev->active_mm` 与 `next->mm`，不是 `prev->mm`——内核线程 `mm==NULL` 会借用前一个任务的 `mm` 填 `active_mm`，所以 `Kb→Ub`（内核线程切回它借用的进程）也不用切地址空间；同线程组共享 `mm` 同样不切。**处理器状态则所有切换都要切**
- **ASID 把 TLB 刷新从"每次切换"降到"每次耗尽"**：软件 ASID 64 位 = 低 8 位硬件号 + 高 56 位版本号，配 `asid_generation` 批次号与 `asid_map` 位图；`asid_map` 满则批次 +1、刷全系统 TLB、清位图重分配（版本 800→801），其余切换靠 ASID 让不同进程表项共存（[[summaries/linux-tlb-management]]）

## Flagged Contradictions

- **NO_HZ 配置名与启动参数** ^[ambiguous]：源文写 `NO_HZ_MODE_LOWRES/HIGHRES` 与 `nohz=on`，真实内核配置是 `CONFIG_NO_HZ_IDLE` / `CONFIG_NO_HZ_FULL`、启动参数 `nohz_full=<cpulist>`，见 [[concepts/linux-tick-and-hz]]
- **`scheduler_tick` 示例的调度器代际** ^[ambiguous]：源文用 `time_slice` 递减（O(1) 调度器时代），同一节又讲 CFS 的 vruntime，两者不是同一版本，见 [[summaries/linux-tick-timer]]
- **`watchdog_thresh=0` 语义** ^[ambiguous]：是关闭检测、关闭 watchdog 线程还是回落默认值，不同内核版本文档说法不一，见 [[concepts/kernel-lockup-detection]]

- **swappiness 取值口径 0–100 vs 0–200** ^[ambiguous]：sysctl 文档口径为 0–100，`shrink_zone` 内 memcg 的 swappiness 语义为 0–200（100 为平衡点），同一来源两处并存，见 [[summaries/linux-memory-reclaim-triggers]]
- **"直接内存回收"术语混用** ^[ambiguous]：来源 1.1 节把用户态 free/GC 与内核分配慢路径的 direct reclaim 并列为同一概念，内核语境以后者为准
- **DMA 内存分类：教材三类 vs x86 两类** ^[ambiguous]：野火教材分一致性/流式/散射聚集，x86 资料分 Coherent/Streaming（SG 是 Streaming 的 `dma_map_sg` 变体）——已在 [[concepts/linux-dma-mapping]] 并列对照标注
- **Deadline 调度器读 FIFO 超时 500ms vs 5ms** ^[ambiguous]：不同来源数值相差 100 倍，两处并存标注
- **sendfile 提升 50% 吞吐** ^[ambiguous]：源文自述"未亲测"，仅作量级参考
- **Page Cache 组织结构 radix tree vs xarray** ^[ambiguous]：内核版本口径差异（4.x 起 xarray 替代 radix tree）
