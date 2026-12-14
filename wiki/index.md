---
title: Wiki Index
updated: 2026-12-10
---

# Wiki Index

*自动维护。上次更新：2026-12-10 INGEST（Linux Numa架构 + 物理硬件/内存）：新建 summaries/linux-numa-architecture + summaries/memory-physical-structure + summaries/interleaving-four-levels + concepts/dram-physical-hierarchy + concepts/memory-interleaving（位宽账本、四级交织、节点开关相反）；同日 RENAME：摘要页由 `summaries/dram-physical-hierarchy`→`summaries/memory-physical-structure`、`summaries/memory-interleaving`→`summaries/interleaving-four-levels`，消除与同名 concepts 页的 basename 冲突；同步更新 linux-memory-management（补「物理内存的层级」）、cpu-cache-coherence（补 64B 行之后的那一层）、memory-spd-xmp-ecc（补 SPD 住在哪一层）、memory-spd-xmp、linux-vm-debugging（numastat 三例）、synthesis/hardware-layer-debugging-landscape（五条规律→六条，新增「并联而非加宽」）。*

*同日上一轮 INGEST（Linux 进程管理）：新建 summaries/coroutine-principles + concepts/coroutine-implementation（协程三原语、switch 三实现、底层仍是 epoll 的 reactor 上限）；同时完成来源目录改名 `Linux 进程调度`→`Linux 进程管理` 的 manifest 键迁移（8 条，SHA-256 全等、无需重蒸馏）与 9 个既有页面的 source_dir/source_files 路径修正。*

*同日更早一轮 INGEST（OverlayFS 可叠加文件系统）：新建 summaries/linux-overlayfs-stacked-fs + concepts/overlayfs-internals，为 Linux 文件系统域补上「机制层」；同步更新 overlayfs-container-images（补 Overlay/Overlay2 驱动差异与 128≠500 三层归位，并修正「删除目录建 opaque」的事实错误）、copy-on-write（文件级 COW 6 类触发与 reflink）、linux-fs-mount（无设备挂载 mount_nodev 与 4KB 上限）、composable-environment-layers（环境层 ≠ lowerdir，三级层数约束）。*

*同日更早一轮 INGEST（Agent 训练的沙盒基础设施）：新建 summaries/dsec-sandbox-infrastructure + concepts/agent-training-sandbox-infrastructure + concepts/composable-environment-layers + concepts/sandbox-density-oversubscription + entities/dsec，把「Agent 训练的沙盒基础设施」这一层接入 AI 域；同步更新 llm-infra-landscape/llm-training-pipeline/rlhf-alignment-pipeline/agent-architecture-landscape/agent-security/linux-virtio-architecture/synthesis llm-infra-evolution/overlayfs-container-images/container-vs-microvm/dsh-plugin-ecosystem。*

## Summaries (数据结构与算法)

- [binary-tree-basics](summaries/binary-tree-basics.md) — 二叉树核心概念、三种形态、五个性质、四种遍历、链式/顺序存储与高频面试题原文摘要 — `数据结构` `二叉树` `遍历` `BST`
- [red-black-tree-detail](summaries/red-black-tree-detail.md) — 红黑树五大性质、与4阶B树等价、12种插入情况、5类删除修复、AVL vs红黑树完整对比原文摘要 — `数据结构` `红黑树` `AVL` `平衡树`
- [avl-redblack-btree-intro](summaries/avl-redblack-btree-intro.md) — BST→AVL→红黑树→B/B+树演进路线、各树特性对比、B+树更适合数据库索引的两大原因 — `数据结构` `AVL` `红黑树` `B树` `B+树`
- [234-tree-predecessor](summaries/234-tree-predecessor.md) — 234树三类结点与红黑树的三组对应、插入分裂与删除借调的全部情形、四结点插入的变色逻辑 — `数据结构` `234树` `红黑树` `B树` `平衡树`
- [graph-algorithms-overview](summaries/graph-algorithms-overview.md) — 图论算法学习路线全景图：BFS/DFS→并查集→最短路→拓扑→MST→强连通→二分图→网络流 — `数据结构` `图论` `BFS` `DFS` `最短路`

## Summaries (Linux)

- [linux-interrupt-context-vs-process-context](summaries/linux-interrupt-context-vs-process-context.md) — 进程/中断上下文的判定标准与 API 白名单：有 task_struct 可睡眠、不属于任何进程只能自旋；softirq/tasklet 属中断上下文而 workqueue 属进程上下文 — `linux` `内核` `中断` `上下文` `锁`
- [linux-thread-five-states-java](summaries/linux-thread-five-states-java.md) — 文件名写 Linux 进程五态、正文实为 Java 线程五态教学模型（新建/就绪/运行/阻塞/死亡）；标注其不可用于 Linux TASK_* 状态，纯术语勘误留档 — `java` `线程` `状态机` `术语勘误`
- [linux-softirq-detail](summaries/linux-softirq-detail.md) — Linux软中断完整实现：注册与raise触发、__do_softirq预算控制、ksoftirqd兜底、tasklet串行保证与临界区保护选择 — `linux` `kernel` `softirq` `interrupt` `ksoftirqd`
- [linux-overlayfs-stacked-fs](summaries/linux-overlayfs-stacked-fs.md) — CSDN szembed 两篇连排（4.13.y/4.14）：四目录与三条合并规则、Overlay/Overlay2 驱动对比、挂载选项与 fs 准入、删除创建三场景、copy-up 六类触发、redirect/workdir 原子性/五个 xattr/index、版本时间线 — `linux` `文件系统` `OverlayFS` `容器` `Copy-on-Write`
- [linux-fs-mount-process](summaries/linux-fs-mount-process.md) — mount系统调用逐函数分析：mountpoint/mount/vfsmount三结构体、do_mount五分支、vfs_kern_mount+do_add_mount两步挂载 — `linux` `内核` `mount` `VFS` `文件系统`
- [linux-meminfo-params](summaries/linux-meminfo-params.md) — /proc/meminfo 40+字段全景：MemAvailable三因子估算、内存黑洞、LRU五类、HugePages与THP、Slab/SReclaimable、Bounce/SwapCached语义 — `linux` `kernel` `memory` `meminfo` `page-cache`
- [linux-page-cache](summaries/linux-page-cache.md) — Page Cache机制：基数树/XArray组织、预读窗口算法、Write Back一致性、Dirty page回写与丢失问题、Buffered/Direct IO选择 — `linux` `kernel` `page-cache` `file-io` `memory`
- [linux-network-protocol-stack-impl](summaries/linux-network-protocol-stack-impl.md) — Linux网络协议栈收发路径、sk_buff零拷贝机制与NAPI接收模型 — `linux` `kernel` `network` `tcp` `ip` `sk_buff` `protocol-stack`
- [linux-rcu-lock](summaries/linux-rcu-lock.md) — RCU读零开销哲学：宽限期机制、Tree RCU分层检测、五种变体(含Tasks RCU)与链表RCU操作、R/W比适用条件 — `linux` `kernel` `rcu` `lock` `synchronization`
- [gdb-common-commands](summaries/gdb-common-commands.md) — hellogcc/100-gdb-tips整理的GDB常用命令速查：断点/观察点/执行控制/内存查看/多线程/多进程/TUI — `linux` `gdb` `调试` `命令速查`
- [linux-task-struct-mm-struct](summaries/linux-task-struct-mm-struct.md) — task→mm→VMA→pgd四级链式结构、多线程共享mm、内核线程active_mm借用机制 — `linux` `内核` `task_struct` `mm_struct` `进程` `内存`
- [crash-vmcore-analysis](summaries/crash-vmcore-analysis.md) — crash工具分析vmcore的基本操作：bt/struct/dis/rd/kmem常用命令、时间戳转换 — `linux` `vmcore` `crash` `崩溃分析`
- [crash-register-address](summaries/crash-register-address.md) — x86_64和ARM64寄存器体系、函数调用约定、栈回溯原理、常见崩溃场景分析 — `linux` `寄存器` `x86` `ARM64` `崩溃分析` `调用约定`
- [linux-interrupt-monitoring-script](summaries/linux-interrupt-monitoring-script.md) — 不依赖额外模块的bash脚本：基于/proc/interrupts两次采样的每秒中断增量观测 — `linux` `中断` `监控脚本` `/proc/interrupts`
- [linux-interrupt-classification](summaries/linux-interrupt-classification.md) — 中断分类四维框架：同步/异步主轴、"软中断"歧义、上下半部阶段、功能×机制映射；SPI/PPI/LPI/MSI-X/IPI/NMI/LVT与Fault/Trap/Abort术语速查、典型例子速查表与10种softirq清单 — `linux` `中断` `分类` `IRQ` `架构`
- [linux-interrupt-lifecycle](summaries/linux-interrupt-lifecycle.md) — ARM GICv3中断全链路：三组件分工、中断号段、irq_domain映射hwirq→virq、request_irq注册与线程化中断、ARM64异常向量处理、workqueue五元组 — `linux` `中断` `GIC` `ARM` `irq_domain`
- [linux-ftrace-kprobe-overview](summaries/linux-ftrace-kprobe-overview.md) — ftrace(静态/开销大) vs kprobe(动态/灵活) vs bpftrace(eBPF)三大追踪框架概览 — `linux` `tracing` `ftrace` `kprobe` `bpftrace`
- [kernel-bonding-debug-log](summaries/kernel-bonding-debug-log.md) — 内核网络Bonding调试日志开启：printk级别调整+dynamic debug开启bond_3ad/bond_main源码打印 — `linux` `内核` `网络` `bonding` `dynamic-debug`
- [virtio-io-notification-mechanism](summaries/virtio-io-notification-mechanism.md) — Virtio前后端双向零拷贝通知：ioeventfd(Guest→Host)和irqfd(Host→Guest) — `linux` `虚拟化` `virtio` `ioeventfd` `irqfd`
- [virtio-vring-data-sharing](summaries/virtio-vring-data-sharing.md) — vring三大表(desc/avail/used)组成的生产者-消费者数据共享机制 — `linux` `虚拟化` `virtio` `vring` `数据共享`
- [linux-live-migration-flow](summaries/linux-live-migration-flow.md) — 虚拟机热迁移三阶段流程：内存迭代拷贝、停机拷贝、网络恢复与关键参数 — `linux` `虚拟化` `热迁移` `QEMU` `libvirt`
- [linux-memory-cpu-relationship](summaries/linux-memory-cpu-relationship.md) — 教材式虚拟内存原理：地址空间→空闲内存五种适配算法→分页与页表项→TLB→多级/倒排页表→九种页面置换算法(最优为老化+WSClock) — `linux` `内存` `虚拟内存` `分页` `页面置换`
- [linux-tlb-management](summaries/linux-tlb-management.md) — TLB作为MMU内的页表缓存：表项结构、ARM Cortex-A72两级TLB、global/local刷新策略、多核TLB shootdown与PCID(4.15全面启用)/ASID(8-16位与回绕回收) — `linux` `内核` `TLB` `分页` `PCID`
- [linux-zero-copy-impl](summaries/linux-zero-copy-impl.md) — 零拷贝机制推导：CPU COPY vs DMA COPY分工、read+send四次拷贝/四次上下文切换、sendfile(2.1)三次拷贝、sendfile+SG-DMA(2.4)零CPU拷贝 — `linux` `零拷贝` `sendfile` `DMA` `性能优化`
- [linux-cfs-scheduler-impl](summaries/linux-cfs-scheduler-impl.md) — CFS实现细节：vruntime换算公式、调度周期/粒度(6ms与0.75ms、多核×(1+log2(ncpus)))、rq/cfs_rq/sched_entity结构、五个调度类优先级与六种策略枚举 — `linux` `内核` `调度器` `CFS` `vruntime`
- [kernel-devmem-register-access](summaries/kernel-devmem-register-access.md) — devmem命令用法与/dev/mem依赖、内核配置项、open+mmap映射物理地址的实现原理——无需写驱动即可验证寄存器行为 — `linux` `内核调试` `devmem` `寄存器` `物理地址`
- [pci-bar-dma-space](summaries/pci-bar-dma-space.md) — PCIe驱动四大支柱：设备枚举(BIOS扫描配置空间)、BAR空间映射(ioremap)、DMA传输、MSI-X中断；BAR大小写全1读回探测+对齐分配，BAR配错是驱动故障最常见根因 — `linux` `pcie` `bar` `dma` `驱动`
- [linux-iommu-deep-dive](summaries/linux-iommu-deep-dive.md) — IOMMU六部曲：SWIOTLB软件bounce(memcpy)与Intel VT-d硬件I/O页表重映射互斥、初始化流程、DMA Coherent Mapping实践(Linux 5.5.4/x86-64) — `linux` `iommu` `vt-d` `swiotlb` `dma`
- [linux-iommu-smmu-illustrated](summaries/linux-iommu-smmu-illustrated.md) — IOMMU/SMMU图解综述：IOMMU与MMU对偶、内核框架五层、ARM SMMU、SVA共享页表、Group/Domain、VFIO MAP_DMA、GPA/HVA/HPA地址链与透传一致性 — `linux` `IOMMU` `SMMU` `虚拟化` `ARM`
- [linux-smmu-io-bypass](summaries/linux-smmu-io-bypass.md) — SMMU的STE级旁路：硬件照常开启，仅该SID的DMA直通PA(不经S1/S2、不查IOTLB、不查权限)；与BIOS关闭SMMU的区别、三模式对比、iommu.passthrough/smmu.bypassdev/disable_bypass — `linux` `smmu` `iommu` `arm` `dma`
- [linux-smmu-hw-sw-interaction](summaries/linux-smmu-hw-sw-interaction.md) — SMMU软硬件交互三通道与四阶段：MMIO寄存器/STE-CD-页表/CMDQ-EVENTQ-PRIQ三环；初始化→绑定建映射→DMA翻译→异常上报与刷新；SID定位STE、SSID/PASID定位CD — `linux` `SMMU` `IOMMU` `ARM` `命令队列`
- [linux-pci-subsystem](summaries/linux-pci-subsystem.md) — PCIe子系统四层架构与pci_dev/pci_driver/pci_bus三结构体；BDF三元组寻址、ACPI根节点→pci_scan_child_bus递归枚举、配置空间256B→4096B、6个BAR、MSI 32 vs MSI-X 2048、ASPM/CLKREQ/DBI/AER/TLP与Root Complex拓扑 — `linux` `pcie` `内核` `驱动` `总线`
- [linux-scsi-subsystem](summaries/linux-scsi-subsystem.md) — SCSI三层架构(较高层/中间层/较低层)与Initiator-Target-LUN模型；CDB 6/10/16字节命令族及READ_10(0x28)/WRITE_10(0x2A)/SYNCHRONIZE_CACHE(0x35)等操作码；Sense Data四级解读与EH逐级恢复 — `linux` `scsi` `内核` `存储` `驱动`
- [linux-block-subsystem](summaries/linux-block-subsystem.md) — 块设备子系统：扇区/块/bio/request/调度器五概念、blk-mq软队列(每CPU)+硬队列双层模型、gendisk/blk_mq_ops.queue_rq/bio_vec结构体链与submit_bio到blk_mq_end_request骨架 — `linux` `block` `内核` `blk-mq` `存储`
- [linux-network-device-subsystem](summaries/linux-network-device-subsystem.md) — 网卡驱动视角的网络子系统：net_device/net_device_ops/napi_struct设备抽象层、sk_buff与sk_buff_head内存布局、NAPI API组、MAC-PHY分层与DTS解析 — `linux` `网络` `网卡驱动` `NAPI` `sk_buff`
- [linux-dma-iommu-subsystem](summaries/linux-dma-iommu-subsystem.md) — SoC驱动视角的DMA/IOMMU：三类DMA内存+三类传输方向+四步工作流；IOMMU五大功能与裸DMA四缺陷；dma_alloc_coherent/iommu_map/iommu_attach_device API与RK3588实验 — `linux` `dma` `iommu` `驱动` `SoC`
- [linux-usb-subsystem](summaries/linux-usb-subsystem.md) — USB子系统：主从拓扑(≤127设备)/端点/管道/四种传输模式、三层架构(HCD/USB Core/设备驱动)、usb_driver/usb_device/usb_interface/urb结构体与URB API、HID引导协议键鼠8/4字节报文 — `linux` `usb` `内核` `驱动` `HID`
- [linux-char-device-driver](summaries/linux-char-device-driver.md) — 字符设备驱动全链路：dev_t 12+20位设备号、cdev/cdev_map(major%255)散列表、file_operations-file-inode三角、设备号申请→cdev_init→cdev_add→device_create五步框架与open→def_chr_fops→chrdev_open→replace_fops路径 — `linux` `内核` `驱动` `字符设备` `cdev`
- [linux-system-bus](summaries/linux-system-bus.md) — 系统总线全景：主板/芯片组与南北桥、按位置/用途/传输方式/位宽四维分类、带宽=频率×位宽/8、ISA→PCI→AGP→PCIe标准演进与历代带宽数字、规范三类(电气/机械/协议) — `硬件` `总线` `pcie` `主板` `接口`
- [linux-copy-on-write](summaries/linux-copy-on-write.md) — fork写时复制内核实现：copy_page_range复制页表并把父子私有可写PTE置只读、handle_pte_fault写保护缺页、do_wp_page复用/复制分流与四步流程 — `linux` `内核` `内存` `COW` `fork`
- [linux-buddy-slab-allocator](summaries/linux-buddy-slab-allocator.md) — 物理内存两级分配：伙伴系统按2^n页管理、分裂/合并与伙伴地址异或公式、内部碎片量化；SLAB从伙伴取页切对象、kmem_cache工作流与buddyinfo/pagetypeinfo/slabinfo读法 — `linux` `内核` `内存` `伙伴系统` `slab`
- [linux-memory-reclaim-triggers](summaries/linux-memory-reclaim-triggers.md) — 内存回收全景：zone 三水位与分配慢路径、文件页/匿名页/页表回收、swap cache 与 page cache 对偶、shrink_zone→lruvec→list→page_list 执行链，以及快速/直接/kswapd 三种回收差异与 swappiness/zone_reclaim_mode 调参 — `linux` `内核` `内存` `回收` `kswapd`
- [linux-softlockup-hardlockup](summaries/linux-softlockup-hardlockup.md) — 软锁与硬锁对比：软锁=中断可响应但调度器切不走（watchdog 线程 + tick，2×watchdog_thresh=20s）、硬锁=关中断死循环只有 NMI 能探（watchdog_thresh=10s）、检测链路与 panic 旋钮 — `linux` `内核` `死锁` `watchdog` `NMI`
- [linux-tick-timer](summaries/linux-tick-timer.md) — tick 定时器全景：HZ/节拍定义、tick 与用户态定时器的边界、clocksource/clockevent 硬件抽象与 rating 选型、timer_list 五级时间轮注册-触发-销毁链路、NO_HZ 与 HZ 取舍 — `linux` `内核` `定时器` `tick` `中断`
- [linux-hrtimer](summaries/linux-hrtimer.md) — hrtimer 源码级拆解：per-CPU 红黑树按 ktime_t 排序、clockevent 单次编程、__run_hrtimer 三段解锁回调、reprogram 与 hang 检测、hrtimer_active 的 seqlock 无锁判定、八种 base 与低分辨率回退 — `linux` `内核` `定时器` `hrtimer` `红黑树`
- [linux-timers](summaries/linux-timers.md) — 单篇长文的跨层蒸馏：2.6.16 分水岭与 hrtimer 仍靠 tick_sched_timer 模拟节拍、clocksource/clockevent 两抽象、用户态 sleep→alarm→__setitimer→hrtimer 全链与 SIGALRM 互斥、itimer 三种时间域与已知丢信号 BUG、POSIX timer 的 SIGEV_THREAD 由 glibc 辅助线程伪造、应用层小根堆与多级时间轮的级联尖峰 — `linux` `内核` `定时器` `posix` `时间轮`
- [linux-process-context-switch](summaries/linux-process-context-switch.md) — arm64/linux-5.0 源码拆解进程切换：pt_regs（内核栈）与 cpu_context（task_struct）两层保存、switch_mm_irqs_off 写 ttbr0_el1、cpu_switch_to 换内核栈与执行流、三条 mm 切换规则、ASID 四条分配策略与版本号回绕回收 — `linux` `内核` `进程` `上下文切换` `ARM64`
- [linux-process-thread-kernel-thread](summaries/linux-process-thread-kernel-thread.md) — 进程/线程/内核线程是同一个 task_struct 的三种资源共享取值：mm==NULL 判内核线程、clone 四个共享标志定义线程、kthreadd 派生与 futex 用户态同步兜底 — `linux` `内核` `进程` `线程` `调度`
- [linux-numa-architecture](summaries/linux-numa-architecture.md) — NUMA 术语层级：Socket/Core/Thread 三级硬件包含，Node 在其上再叠一层分组且各有独立总线与内存；OneNumaPerSocket 决定节点交织，虚拟化下 vCPU 必须与 pCPU 同 Node — `硬件` `内存` `NUMA` `Linux` `性能`
- [coroutine-principles](summaries/coroutine-principles.md) — 手写协程调度器教程蒸馏：create/yield/resume 三原语、switch 三实现（setjmp/ucontext/汇编 __switch）与 X86-64 寄存器偏移布局、struct coroutine + nty_schedule 字段、结论「底层仍是 epoll，性能只能趋近 reactor」 — `协程` `用户态` `上下文切换` `epoll` `并发`

## Entities (Linux)

- [libvirt-virsh](entities/libvirt-virsh.md) — libvirt命令行管理工具，覆盖VM全生命周期运维操作 — `linux` `虚拟化` `libvirt` `virsh` `工具`
- [perf-tool](entities/perf-tool.md) — Linux原生性能分析工具perf：基于事件采样，stat/top/record/report/kmem覆盖CPU/内存/调度/IO分析 — `linux` `perf` `性能分析` `CPU` `采样`
- [crash-tool](entities/crash-tool.md) — crash vmcore崩溃转储分析核心工具：bt/struct/kmem/dis命令回溯崩溃内核状态 — `linux` `vmcore` `crash` `崩溃分析` `内核调试`
- [gdb-tool](entities/gdb-tool.md) — GNU Debugger：断点/观察点/多线程/多进程/Core Dump/汇编/TUI，可调试QEMU初始化流程 — `linux` `gdb` `调试` `开发工具`
- [flamegraph-tool](entities/flamegraph-tool.md) — 火焰图(FlameGraph)：CPU调用栈可视化SVG，平顶=性能瓶颈，基于perf record数据生成 — `linux` `火焰图` `FlameGraph` `性能分析` `CPU可视化`

## Concepts (Linux 操作系统)

- [linux-os-virtualization-landscape](concepts/linux-os-virtualization-landscape.md) — OS+虚拟化+DFX导航枢纽：11个OS子领域+4个虚拟化子领域+7条OS→虚拟化映射+4个核心矛盾 — `linux` `虚拟化` `全景图` `内核` `DFX`
- [linux-interrupt-system](concepts/linux-interrupt-system.md) — Linux中断全景：同步/异步四维分类、IRQ/softirq两阶段设计、三种延迟机制、GIC组件与irq_domain映射、ksoftirqd、SMP IRQ Affinity、NMI 硬死锁检测 — `linux` `kernel` `interrupt` `irq` `softirq`
- [linux-interrupt-handling-path](concepts/linux-interrupt-handling-path.md) — 中断来临后的软件处理主线：el0_irq/el1_irq 向量入口 → handle_domain_irq(irq_enter) → generic_handle_irq → 流控 handler → action->handler → irq_exit → __do_softirq → kernel_exit，含 preempt_count 两次记账、进程视角时序表与线程化/NMI/IPI 变体 — `linux` `内核` `中断` `irq` `上下文`
- [kernel-lockup-detection](concepts/kernel-lockup-detection.md) — 内核 lockup 检测：softlockup 靠 per-CPU watchdog 线程 + tick（2×watchdog_thresh=20s）、hardlockup 靠 PMU 触发 NMI 查 tick（10s），含阈值/panic/追踪旋钮与 hung_task、RCU stall 的边界 — `linux` `内核` `死锁` `watchdog` `NMI`
- [linux-tick-and-hz](concepts/linux-tick-and-hz.md) — tick 与 HZ：jiffies 计数、tick 承担调度/时间/定时三职责、HZ 取值与代价、NO_HZ_IDLE/FULL 的 tickless 形态、getconf CLK_TCK≠CONFIG_HZ 的常见混淆、jiffies 回绕与 hrtimer 时代的剩余职责 — `linux` `内核` `定时器` `tick` `hz`
- [clocksource-and-clockevent](concepts/clocksource-and-clockevent.md) — 硬件定时器的两分抽象：clocksource 读计数算时间、clockevent 到点产生中断，rating 择优 + tick_device 每CPU包装，ARM Generic/Global/Local 定时器家族，tick 与 hrtimer 两个消费者 — `linux` `内核` `定时器` `clocksource` `clockevent`
- [hrtimer](concepts/hrtimer.md) — hrtimer：per-CPU 红黑树 + ktime_t 纳秒精度取代 jiffies 粒度，直接 one-shot 编程 clockevent；与时间轮的结构对比、三种时间基座与 _SOFT 变体、timer_list/hrtimer 选择判据 — `linux` `内核` `定时器` `hrtimer` `红黑树`
- [user-space-clocks-and-vdso](concepts/user-space-clocks-and-vdso.md) — 用户态 clock_gettime 到纳秒不靠 tick：vDSO 把 clocksource(TSC) 换算参数映射进进程地址空间，读时间变成一次内存读加乘法；含三条时间路径对比与 HZ 为什么不能靠调高解决 — `linux` `内核` `定时器` `vdso` `tsc`
- [kernel-timer-wheel](concepts/kernel-timer-wheel.md) — timer_list 时间轮：per-CPU 五级分槽按 expires-jiffies 入链、TIMER_SOFTIRQ 中 __run_timers→expire_timers 执行、del_timer_sync 的进程上下文与不可持锁约束、五级位宽 8/6/6/6/6 与 2^32 tick≈497 天跨度、级联成本尖峰、4.15 后 8 级 timer_base 演进 — `linux` `内核` `定时器` `softirq` `时间轮`
- [posix-timers-and-itimer](concepts/posix-timers-and-itimer.md) — 用户态定时器四代 API：alarm 只是 setitimer(ITIMER_REAL) 的薄壳、sleep 是 alarm 加 SIGALRM handler、usleep 两条实现、SIGALRM 导致的互斥、itimer 三种时间域与丢信号 BUG、POSIX timer 的多实例/线程通知/纳秒三项改进、timer_getoverrun 与 glibc 伪造 SIGEV_THREAD — `linux` `用户态` `定时器` `posix` `信号`
- [timer-implementation-structures](concepts/timer-implementation-structures.md) — 应用层定时器容器的两种正统结构：小根堆（堆顶即最早到期、插入 O(lg n)、批量到期 O(n lg n)）与多级时间轮（水表式分级、平均 O(1)、级联尖峰），含 ACE 哈希槽变体与 Netty/libevent 场景判据 — `linux` `定时器` `数据结构` `时间轮` `堆`
- [linux-memory-management](concepts/linux-memory-management.md) — Linux内存管理：meminfo参数、Page Cache架构、内存黑洞、伙伴系统/SLAB两级分配、zone三水位与三种回收、LRU双链表与swap cache、写时复制COW，并向下承接分页/页表/TLB与物理内存层级（NUMA/交织/位宽账本） — `linux` `kernel` `memory` `meminfo` `page-cache` `lru`
- [zone-watermark](concepts/zone-watermark.md) — zone 三水位(min/low/high)：各自触发动作、分配后剩余>水位+保留页框的判定、min_free_kbytes 推导 low/high、快速/直接/kswapd 的水位差异 — `linux` `内核` `内存` `水位线` `watermark`
- [lru-page-reclaim](concepts/lru-page-reclaim.md) — LRU 双链表回收：五个链表只回收非活动页、PTE Accessed 与 PG_referenced 决定升降级、page->_count 归零与 _count==2 判定、priority/swappiness 扫描预算 — `linux` `内核` `内存` `LRU` `页面回收`
- [swap-cache-mechanism](concepts/swap-cache-mechanism.md) — swap 分区页槽与 swap cache(address_space)：匿名页换出8步/换入6步、PTE 改写为 swap 页表项、与 page cache 的对偶及5点差异 — `linux` `内核` `内存` `swap` `匿名页`
- [virtual-memory-and-paging](concepts/virtual-memory-and-paging.md) — 虚拟内存的抽象与实现链：地址空间→分页与页表项→TLB(PCID/ASID与shootdown)→多级/倒排页表→九种页面置换算法(WSClock与老化最优)→写保护缺页/COW — `linux` `内存` `虚拟内存` `分页` `页面置换`
- [linux-io-stack](concepts/linux-io-stack.md) — Linux IO栈全景：VFS→Block→SCSI五层架构、IO生命周期与下发流程、四大IO调度器、Page/Buffer Cache缓存层次、hctx tags busy阻塞确认，向下衔接SSD介质语义与PCIe链路 — `linux` `kernel` `io` `block` `scheduler`
- [linux-fs-mount](concepts/linux-fs-mount.md) — 文件系统与Mount机制：mount/mountpoint/vfsmount三大结构+sys_mount五分支+do_new_mount两步挂载+lookup_mnt穿越挂载点；无设备文件系统(overlayfs)走mount_nodev，配置全在4KB的-o参数里 — `linux` `内核` `mount` `VFS` `文件系统`
- [overlayfs-internals](concepts/overlayfs-internals.md) — OverlayFS 机制层：whiteout(0:0 字符设备)与 opaque/redirect/origin/impure/nlink 五个 xattr、6 类 copy-up 触发、workdir 四场景原子化、redirect_dir(4.10)与 index(4.13) 修复目录 rename 与硬链接断链、逐项限制的修复内核版本 — `linux` `文件系统` `OverlayFS` `容器` `Copy-on-Write`
- [linux-boot-shutdown](concepts/linux-boot-shutdown.md) — Linux启动与关机：10步启动流程、关机多子系统协调、systemd与架构差异 — `linux` `kernel` `boot` `shutdown` `systemd`
- [linux-network-stack](concepts/linux-network-stack.md) — Linux网络栈：TCP/IP四层模型、ARP/MAC/路由三张表与MAC老化、IP分片与PMTU、sk_buff零拷贝、NAPI混合模式 — `linux` `kernel` `network` `tcp` `ip` `sk_buff`
- [linux-lock-mechanisms](concepts/linux-lock-mechanisms.md) — Linux内核13种同步机制全景：qspinlock/Mutex/信号量/读写锁/WW Mutex/seqlock/RCU等演进与选择指南，含 Spinlock 与 Mutex 是否让出 CPU 的边界 — `linux` `kernel` `synchronization` `lock` `spinlock` `mutex` `rcu`
- [linux-namespace-cgroups](concepts/linux-namespace-cgroups.md) — Linux内核资源隔离双引擎：Namespace实现视图隔离，Cgroups实现资源限制 — `linux` `kernel` `namespace` `cgroups` `container` `isolation`
- [linux-process-scheduling](concepts/linux-process-scheduling.md) — Linux内核进程调度核心：CFS的vruntime红黑树机制、五个调度类优先级体系(stop>dl>rt>fair>idle)与六种调度策略；上下文切换的pt_regs/cpu_context两层保存与三条mm切换规则 — `linux` `kernel` `scheduler` `CFS` `process` `scheduling`
- [coroutine-implementation](concepts/coroutine-implementation.md) — 协程是用户态并发机制而非内核对象：与内核线程在「谁掌握调度权」上分野，切换成本低一个量级但买不到并行；与内核调度是分层而非替代，底层仍是 epoll，故性能上限是 reactor — `协程` `用户态` `上下文切换` `epoll` `并发`
- [linux-system-v-ipc](concepts/linux-system-v-ipc.md) — System V IPC三大机制：信号量集合、共享内存、消息队列的原理与API — `linux` `ipc` `semaphore` `shared-memory` `message-queue` `system-v`
- [linux-tracing-frameworks](concepts/linux-tracing-frameworks.md) — 内核追踪框架对比：ftrace(静态)/kprobe(动态)/perf(采样)/bpftrace(eBPF)/dynamic debug(源码级调试打印) — `linux` `内核` `tracing` `ftrace` `kprobe` `perf`
- [linux-cpu-performance-analysis](concepts/linux-cpu-performance-analysis.md) — CPU性能分析三大场景：perf采样/kvmtop VM-Exit/%ST抢占率 — `linux` `cpu` `性能分析` `虚拟化` `perf`
- [linux-vmcore-analysis](concepts/linux-vmcore-analysis.md) — vmcore崩溃转储分析：crash工具、x86/ARM64寄存器、task/mm结构体、栈回溯，辅以devmem在线读写寄存器 — `linux` `vmcore` `crash` `崩溃分析` `寄存器`
- [linux-io-performance-analysis](concepts/linux-io-performance-analysis.md) — IO性能分析：iostat监控/fio压测/dd测速/blktrace追踪/block_dump日志 — `linux` `io` `性能分析` `iostat` `fio`
- [cpu-cache-coherence](concepts/cpu-cache-coherence.md) — CPU读写内存完整路径(寄存器→L1/L2/L3→内存)、cache line与局部性原理、MESI/MESIF/MOESI协议演进、伪共享与缓存友好编程；一致性粒度只有64B行，不管这行落在哪条内存通路 — `linux` `cpu` `cache` `mesi` `缓存一致性`
- [memory-barriers](concepts/memory-barriers.md) — 内存屏障：编译器重排与CPU乱序执行、Store Buffer/Invalid Queue引入弱缓存一致性、读/写/全屏障精细控制、x86-TSO仅需StoreLoad屏障 — `linux` `内存屏障` `x86-tso` `store-buffer` `乱序执行`
- [linux-io-models](concepts/linux-io-models.md) — 五种IO模型、select/poll/epoll对比(epoll红黑树+就绪链表O(1))、缓存IO vs 直接IO(O_DIRECT绕过Page Cache) — `linux` `io` `epoll` `多路复用` `direct-io`
- [page-cache-vs-buffer-cache](concepts/page-cache-vs-buffer-cache.md) — Page Cache(页/逻辑层)与Buffer Cache(块/物理层)：2.4前双重缓存问题、统一后buffer_head的b_page指向Page Cache页、Buffer Cache成为子集 — `linux` `page-cache` `buffer-cache` `缓存` `内核`
- [linux-dma-mapping](concepts/linux-dma-mapping.md) — DMA映射两类：Coherent(一致性/长期映射)与Streaming(流式/按需map，可触发SWIOTLB bounce)；Intel IOMMU启用后DMA地址为IOVA经I/O页表翻译；IOMMU可把分散物理页聚合为连续IOVA — `linux` `dma` `iommu` `iova` `内存`
- [linux-iommu-subsystem](concepts/linux-iommu-subsystem.md) — Linux内核统一IOMMU抽象层：屏蔽Intel VT-d/AMD/ARM SMMU差异；框架五层(DMA-MAP API/IOVA+RCACHE/IO页表/驱动回调/VFIO接口)；SVA让CPU与设备共享页表；SMMU三通道与四阶段交互 — `linux` `IOMMU` `SMMU` `ARM` `内核`
- [iommu-command-event-queue](concepts/iommu-command-event-queue.md) — 硬件"内存环+MMIO门铃"通用接口模型：环/双指针/门铃三要素、方向决定生产者、同步命令作屏障；SMMU CMDQ/EVENTQ/PRIQ与VT-d QI、NVMe SQ/CQ、virtio vring同构 — `linux` `IOMMU` `SMMU` `队列` `硬件接口`
- [linux-driver-model](concepts/linux-driver-model.md) — Linux驱动总纲：字符/块/网络三类访问模型、LDM的bus-device-driver三角与probe匹配、platform/PCI/I2C/SPI/USB/AMBA总线框架、DTS与六大基础设施、devm托管范式 — `linux` `内核` `驱动` `设备模型` `设备树`
- [copy-on-write](concepts/copy-on-write.md) — COW延迟复制策略：fork页级共享+写保护缺页、do_wp_page复用/复制判定，以及与mmap私有映射/OverlayFS copy-up的粒度差异（文件级6类触发、reflink 才能免去数据拷贝） — `linux` `内存` `COW` `fork` `虚拟内存`
- [linux-task-types](concepts/linux-task-types.md) — 任务类型身份判据：mm 三个取值区分进程/线程/内核线程、active_mm 借用、线程组共享的四个结构、内核线程家族（ksoftirqd/kworker/kswapd）、线程化中断属进程上下文、futex 在用户态同步中的位置 — `linux` `内核` `进程` `线程` `内核线程`
- [userspace-io-spdk-dpdk](concepts/userspace-io-spdk-dpdk.md) — 用户态驱动IO：DPDK管网络数据面、SPDK管存储I/O并复用其大页/绑核/VFIO底座；解绑→driver_override→vfio-pci三行命令、SQ/CQ与RX/TX轮询队列差异 — `linux` `IO` `DPDK` `SPDK` `VFIO`
- [scsi-error-handling](concepts/scsi-error-handling.md) — SCSI IO完成的五种处置与scsi_decide_disposition判决逻辑、EH线程触发条件(超时或异常返回)与策略选择，LIBSAS从LUN→I_T nexus→port→HA四级逐级升级恢复 — `linux` `scsi` `内核` `存储` `错误处理`

## Concepts (Linux 虚拟化)

- [linux-virtio-architecture](concepts/linux-virtio-architecture.md) — Virtio半虚拟化IO框架：前后端分离+四种架构演进(传统→vhost→vhost-user→vDPA)；损耗5%-15%(全虚拟化30%-50%、VFIO<1%) — `linux` `虚拟化` `virtio` `IO虚拟化` `半虚拟化`
- [linux-interrupt-virtualization](concepts/linux-interrupt-virtualization.md) — 中断虚拟化三种场景：物理设备中断→vCPU、虚拟外设中断→vCPU、Guest IPI — `linux` `虚拟化` `中断` `VGIC` `KVM`
- [linux-device-passthrough](concepts/linux-device-passthrough.md) — 设备直通三大技术：IOMMU(Intel VT-d DMA重映射+隔离，PCIe TLP以BDF标记设备)、SR-IOV(PF/VF)、VFIO(用户态驱动，Group/Container)；透通要求EPT与IOMMU映射一致；损耗梯度：全虚拟化30%-50%、Virtio 5%-15%、VFIO<1% — `linux` `虚拟化` `IOMMU` `SR-IOV` `VFIO`
- [iommu-group-domain-isolation](concepts/iommu-group-domain-isolation.md) — IOMMU Group是DMA隔离最小硬件单元(同组共享domain页表PGD，须整体直通)；PCIe-PCI桥下游共享Source Identifier被迫同组；VFIO_IOMMU_MAP_DMA四步映射流程 — `linux` `IOMMU` `VFIO` `隔离` `虚拟化`
- [vm-address-translation-chain](concepts/vm-address-translation-chain.md) — 虚拟化四层地址空间：GVA→GPA(虚机页表，遍历本身经EPT)→HPA(EPT)；HVA由Qemu mmap+KVM_SET_USER_MEMORY_REGION桥接；设备透传要求HPA1(EPT)==HPA2(IOMMU) — `linux` `虚拟化` `EPT` `KVM` `内存`

## Skills (Linux 操作系统)

- [linux-kernel-debugging](skills/linux-kernel-debugging.md) — 内核各子系统监控命令与排查路径：softirq/meminfo(RSS≥PSS≥USS)/Page Cache/IO/关机/cgroup/IPC — `linux` `内核` `调试` `监控` `性能分析`
- [swiotlb-troubleshooting](skills/swiotlb-troubleshooting.md) — swiotlb buffer is full排查：slots统计分流根因+修复矩阵（扩池/q35/dma_debug），meminfo Bounce字段观测与IOMMU互斥关系 — `linux` `kernel` `DMA` `swiotlb` `调试`
- [linux-ipc-programming](skills/linux-ipc-programming.md) — System V IPC三大机制C编程实操：信号量集合+共享内存+消息队列的API速查与demo — `linux` `ipc` `编程` `信号量` `共享内存` `消息队列`
- [linux-lock-selection](skills/linux-lock-selection.md) — 内核锁类型选择决策树与API速查：Spinlock/Mutex/RCU等10种锁的适用场景与常见陷阱 — `linux` `内核` `锁` `spinlock` `mutex` `rcu` `同步`
- [linux-kernel-tracing](skills/linux-kernel-tracing.md) — 内核追踪实操手册：ftrace函数追踪→kprobe动态探针→perf事件采样→火焰图可视化四类场景 — `linux` `内核` `tracing` `ftrace` `kprobe` `perf` `火焰图`
- [linux-vmcore-debugging](skills/linux-vmcore-debugging.md) — vmcore崩溃分析实操：crash加载→堆栈回溯→寄存器解读→结构体分析→崩溃类型识别 — `linux` `vmcore` `crash` `崩溃分析` `寄存器` `内核调试`
- [linux-io-debugging](skills/linux-io-debugging.md) — IO性能排查与压测实操：iostat→fio→dd→blktrace→block_dump四步流程+SSD TRIM确认+IO调度器查看切换 — `linux` `io` `iostat` `fio` `blktrace` `dd` `性能分析`
- [scsi-error-code-diagnosis](skills/scsi-error-code-diagnosis.md) — SCSI错误四级排查阶梯hostbyte→driverbyte→Sense Key→ASC/ASCQ：10个hostbyte、15个driverbyte(含6个建议动作位)、13个Sense Key、20组ASC/ASCQ速查，附sg_sense取证与逐级定位法 — `linux` `scsi` `存储` `排障` `错误处理`
- [linux-network-debugging](skills/linux-network-debugging.md) — 网络调试实操：tcpdump抓包+iperf打流+Bonding调试日志+ARP/路由三张表排查 — `linux` `网络` `tcpdump` `iperf` `bonding`
- [gdb-debugging-guide](skills/gdb-debugging-guide.md) — GDB调试实操速查：断点/观察点/执行控制/内存查看/多线程/多进程/Core Dump/QEMU调试 — `linux` `gdb` `调试` `QEMU` `断点` `观察点`
- [linux-char-device-driver-template](skills/linux-char-device-driver-template.md) — 字符设备驱动六步骨架：定义dev_t/cdev→alloc_chrdev_region申请设备号→实现file_operations→cdev_init/cdev_add→class_create/device_create或mknod→逆序注销，含读写回调与注册注销代码片段 — `linux` `驱动` `字符设备` `内核模块` `实操`
- [linux-kernel-timer-template](skills/linux-kernel-timer-template.md) — 内核定时器模块六步骨架：timer_setup/setup_timer→mod_timer注册→回调里续期→del_timer_sync注销，附卸载竞态、软中断上下文、jiffies回绕等六个高频坑 — `linux` `内核` `定时器` `模块` `实操`
- [hrtimer-usage-patterns](skills/hrtimer-usage-patterns.md) — hrtimer 使用与取消规范：init/setup→start→回调→cancel 骨架，上下文选择、cancel 返回值三态、重编程丢失、同刻到期风暴等五个高频坑 — `linux` `内核` `定时器` `hrtimer` `实操`
- [sre-interview-question-map](skills/sre-interview-question-map.md) — 三份面试记录的问题地图：按虚拟化/文件系统/网络/内存/调度分组，逐题标注 wiki 已有覆盖页与补源缺口 — `面试` `SRE` `运维` `知识地图` `复盘`

## Skills (Linux 虚拟化)

- [virsh-vm-management](skills/virsh-vm-management.md) — virsh管理KVM虚拟机的实操指南：生命周期、热迁移、CPU绑定等常用命令组合 — `linux` `虚拟化` `virsh` `运维` `操作手册`
- [linux-vm-debugging](skills/linux-vm-debugging.md) — 虚拟化调试实操八大场景：kvmtop EXT/%ST抢占/D状态vcpu/核上进程/中断观测/NUMA布局/QEMU gdb/OS预占内存 — `linux` `虚拟化` `调试` `kvmtop` `NUMA`

## Skills (知识管理与维护)

- [raw-source-link-sanitization](skills/raw-source-link-sanitization.md) — 中文技术站导入源追踪链接清洗：三类跳转链识别、perl正则替换、计数闭合验证、manifest哈希同步（不重蒸馏）、单文件回滚 — `obsidian` `wiki` `维护` `正则` `来源清洗`
- [ingest-integrity-verification](skills/ingest-integrity-verification.md) — ingest前后源文件对账三步法：磁盘大小+SHA-256 vs manifest账本，识别伪已入库、0字节占位、编辑器并发重存、目录重组四类症状 — `obsidian` `wiki` `维护` `manifest` `校验`

## Synthesis (Linux)

- [linux-kernel-subsystem-interactions](synthesis/linux-kernel-subsystem-interactions.md) — Linux内核六大子系统交互机制：preempt_count统一上下文追踪、softirq跨子系统分发、Page Cache交汇点、锁跨上下文协调 — `linux` `内核` `子系统交互` `preempt_count` `softirq` `page-cache` `锁`
- [linux-dfx-tool-landscape](synthesis/linux-dfx-tool-landscape.md) — DFX调试工具全景图：六大领域(CPU/IO/内存/网络/追踪/vmcore)+代码调试+硬件层×三种模式(监控/追踪/事后)的工具矩阵与互补关系 — `linux` `DFX` `调试` `工具全景` `性能分析`
- [virtio-architecture-evolution](synthesis/virtio-architecture-evolution.md) — Virtio四种架构演进分析：数据面从软件模拟到硬件直通，性能与灵活性的核心矛盾；并区分「virtio内部offload阶梯」与「全虚拟化→Virtio→VFIO」两条演进轴 — `linux` `虚拟化` `virtio` `vDPA` `性能优化`

## Summaries (物理硬件)

- [pcie-error-nvme-drive-loss-guide](summaries/pcie-error-nvme-drive-loss-guide.md) — PCIe三级错误(CE/NFE/FE)与NVMe掉盘根因：掉盘是链路静默失败而非盘坏，链路层错误不写入SMART；四步定位法+四类高频场景+PRS监控 — `硬件` `PCIe` `NVMe` `AER` `故障诊断`
- [ssd-trim-command](summaries/ssd-trim-command.md) — TRIM指令原理：SSD页读块擦不对称→写放大，TRIM把无效页信息下推给SSD；三方支持检测与三种启用方法(fstrim.timer推荐) — `硬件` `SSD` `TRIM` `写放大` `NAND`
- [nic-smp-irq-affinity](summaries/nic-smp-irq-affinity.md) — SMP IRQ Affinity：APIC把硬中断绑定到指定CPU，smp_affinity位掩码配置，RPS/RFS补单队列网卡软中断均衡 — `硬件` `网卡` `中断` `affinity` `irqbalance`
- [bmc-intro](summaries/bmc-intro.md) — BMC带外管理控制器入门：与BIOS经IPMI/SMBus通信，IPMI/SOL/KVM-over-IP/SNMP/Redfish五大管理接口一览 — `硬件` `BMC` `IPMI` `带外管理` `服务器`
- [ipmi-sol-usage](summaries/ipmi-sol-usage.md) — IPMI SOL串口重定向：BMC把OS/BIOS串口输出转IPMI协议送LAN，远程操控控制台；grub/ESXi重定向配置+ipmitool sol activate — `硬件` `IPMI` `SOL` `串口` `远程管理`
- [optical-module-basics](summaries/optical-module-basics.md) — 光模块入门：TOSA/ROSA/BOSA三大器件、PIN vs APD探测器、TIA/CDR功能电路、SFP封装与收发两个方向的信号链 — `硬件` `光模块` `光纤` `SFP` `光电转换`
- [memory-spd-xmp](summaries/memory-spd-xmp.md) — 内存SPD与XMP：SPD是DIMM 上那颗8针EEPROM的自描述参数，供BIOS在POST阶段自动配置；XMP是写入SPD特定区域的官方超频预设 — `硬件` `内存` `SPD` `XMP` `DDR`
- [memory-physical-structure](summaries/memory-physical-structure.md) — DRAM 物理层次：Bank(Row/Column)→Chip→Rank→DIMM→Channel，整条层级由一条位宽约束驱动——CPU 接口 64bit 而单颗粒仅 4/8/16bit，必须并联成 Rank — `硬件` `内存` `DRAM` `Rank` `服务器`
- [interleaving-four-levels](summaries/interleaving-four-levels.md) — 内存交织四级：NUMA 节点/通道/Rank/Die，动因是 DDR 时序而非带宽；前一级默认关（否则全走互联总线），后三级默认开 — `硬件` `内存` `交织` `NUMA` `带宽`

## Entities (物理硬件)

- [bmc-baseboard-management-controller](entities/bmc-baseboard-management-controller.md) — BMC服务器带外管理微控制器：独立于主机OS，IPMI/SOL/KVM-over-IP/SNMP/Redfish五接口生态 — `硬件` `BMC` `IPMI` `带外管理`
- [optical-transceiver-module](entities/optical-transceiver-module.md) — 光模块：电↔光双向转换的可插拔器件，TOSA/ROSA/BOSA+PIN/APD+TIA/CDR构成收发链 — `硬件` `光模块` `TOSA` `ROSA` `光电转换`

## Concepts (物理硬件)

- [pcie-error-aer-nvme-drive-loss](concepts/pcie-error-aer-nvme-drive-loss.md) — PCIe错误体系与NVMe掉盘机理：CE/NFE/FE三级错误对应协议栈容错层级，链路错误不进SMART形成观测盲区，错误累积触发控制器复位 — `硬件` `PCIe` `AER` `NVMe` `可靠性`
- [pcie-aer-architecture](concepts/pcie-aer-architecture.md) — PCIe AER 协议与内核软件栈：CE/NFE/FE 三级分类、状态/掩码/级别寄存器组、MSI 与固件双上报路径、pcie_port_service_driver 的 Root Port/RCEC 绑定、pci_error_handlers 恢复状态机、firmware-first 经 ACPI APEI 交 OS — `硬件` `PCIe` `AER` `内核` `固件`
- [ssd-trim-write-amplification](concepts/ssd-trim-write-amplification.md) — SSD介质语义：NAND页读块擦不对称→read-modify-write与写放大，TRIM缝合文件系统删除语义与介质知情断层 — `硬件` `SSD` `TRIM` `NAND` `写放大`
- [memory-spd-xmp-ecc](concepts/memory-spd-xmp-ecc.md) — 内存硬件基础：SPD自描述EEPROM+XMP超频预设、SPD 住在 DRAM 层级哪一层；ECC纠错从冗余到汉明码——纠1bit检2bit — `硬件` `内存` `SPD` `XMP` `ECC`
- [dram-physical-hierarchy](concepts/dram-physical-hierarchy.md) — 内存从 Bank 矩阵叠到 Channel，每一层都在回答同一个问题：怎么把 CPU 的 64bit 接口对接一颗 4/8/16bit 的颗粒；层级不是设计出来的，是被位宽逼出来的 — `硬件` `内存` `DRAM` `Rank` `服务器`
- [memory-interleaving](concepts/memory-interleaving.md) — 交织不是单开关而是四层独立开关（NUMA/通道/Rank/Die），每层都是"用哪几个地址位选哪条路"的实例化；开关策略恰好相反——NUMA 关，其余开 — `硬件` `内存` `交织` `NUMA` `带宽`

## Skills (物理硬件)

- [nvme-pcie-drop-troubleshooting](skills/nvme-pcie-drop-troubleshooting.md) — NVMe掉盘PCIe根因排查实操：lspci链路初筛→AER+dmesg时间戳对齐→nvme-cli设备层深挖→最小系统隔离四步法 — `硬件` `PCIe` `NVMe` `故障诊断` `AER`
- [ipmi-sol-remote-console](skills/ipmi-sol-remote-console.md) — IPMI SOL远程串口控制台配置：BMC启IPMI over LAN→UEFI串口重定向→grub/ESXi console重定向→ipmitool sol activate — `硬件` `IPMI` `SOL` `串口` `远程运维`

## Synthesis (物理硬件)

- [hardware-layer-debugging-landscape](synthesis/hardware-layer-debugging-landscape.md) — 硬件层调试全景：硬件问题在软件指标中显形的六条规律——静默失败链、信息断层下推、亲和性杠杆、带外观察平面、功耗换时延、并联而非加宽 — `硬件` `调试` `全景图` `物理层` `性能分析`

## Concepts (数据结构与算法)

- [binary-tree-basics](concepts/binary-tree-basics.md) — 二叉树核心概念：三种形态、五个性质、链式/顺序存储、四种遍历方式与高频面试题型 — `数据结构` `二叉树` `遍历` `递归` `BST`
- [red-black-tree](concepts/red-black-tree.md) — 红黑树五大性质、与4阶B树等价性、12种插入+5类删除修复策略、AVL vs红黑树选型指南 — `数据结构` `红黑树` `AVL` `平衡树` `B树`
- [b-tree-bplus-tree](concepts/b-tree-bplus-tree.md) — B树与B+树的多路搜索结构、B+树更适合数据库索引的两大原因、B树vsB+树关键差异 — `数据结构` `B树` `B+树` `数据库索引` `磁盘IO`
- [234-tree](concepts/234-tree.md) — 234树三类结点的结构与命名由来、插入分裂与删除借调的全部情形，以及与红黑树的结点级映射 — `数据结构` `234树` `B树` `红黑树` `平衡树`
- [graph-algorithms](concepts/graph-algorithms.md) — 图论核心算法全景：BFS/DFS遍历、最短路(Dijkstra/SPFA/Floyd)、拓扑排序、MST、并查集、Tarjan SCC、二分图匹配、网络流 — `数据结构` `图论` `BFS` `DFS` `最短路` `拓扑排序`

## Concepts (消息队列 & IO优化)

- [kafka-architecture](concepts/kafka-architecture.md) — Kafka分布式消息队列完整架构：ISR/HW/LEO可靠性+PageCache+零拷贝+顺序追加高性能三板斧 — `消息队列` `Kafka` `分布式` `高性能` `零拷贝`
- [mq-selection-comparison](concepts/mq-selection-comparison.md) — 三大MQ选型对比：Kafka(高吞吐低可靠)/RocketMQ(高可靠事务)/RabbitMQ(低延迟灵活路由) — `消息队列` `Kafka` `RocketMQ` `RabbitMQ` `选型`
- [zero-copy-memory-mapping](concepts/zero-copy-memory-mapping.md) — 零拷贝工具组：sendfile/splice/mmap/io_uring/DPDK各自解决不同瓶颈，选型先分清 CPU COPY / DMA COPY 再选工具 — `零拷贝` `sendfile` `mmap` `io_uring` `DPDK` `性能优化`

## Concepts (软件工程)

- [ood-principles-and-patterns](concepts/ood-principles-and-patterns.md) — 软件设计是对"变化"的辩证处理——六大设计原则（面向接口/依赖倒置/组合优于继承/SRP/OCP/LSP）+9种架构模式+23种GoF设计模式 — `软件工程` `设计原则` `设计模式` `OOP` `架构`

## Skills (数据结构与算法)

- [graph-algorithm-learning-path](skills/graph-algorithm-learning-path.md) — 图论算法从入门到进阶的学习路线、代码模板清单和经典模型映射 — `数据结构` `图论` `学习路线` `算法`

## Synthesis (数据结构与算法)

- [balanced-tree-evolution](synthesis/balanced-tree-evolution.md) — BST→AVL→红黑树→B/B+树平衡策略演进：严格平衡→弱平衡→多路矮胖，每种放松换取不同场景的性能收益 — `数据结构` `平衡树` `BST` `AVL` `红黑树`

## Concepts (AI)

### LLM基础设施 (训练/推理/服务化/Agent 沙盒)  — 20条

- [llm-infra-landscape](concepts/llm-infra-landscape.md) — 大模型基础设施五层工程栈：硬件、系统软件、框架、应用、运营的系统化视角；Agent 任务下多出一层未命名的「沙盒编排」（2026-12 补） — `AI` `LLM` `基础设施` `训练` `推理` `Agent`
- [gpu-computing-architecture](concepts/gpu-computing-architecture.md) — GPU与CPU架构差异：海量弱核+延迟隐藏，Roofline模型解释Prefill/Decode瓶颈 — `AI` `GPU` `CUDA` `HBM` `NVLink`
- [gpu-interconnect-networks](concepts/gpu-interconnect-networks.md) — GPU互联两层架构：Scale-up(NVLink/NVSwitch/NVL72)+Scale-out(IB/RoCEv2)；NVLink5达1.8TB/s；GPUDirect RDMA带宽增30-50% — `AI` `GPU` `NVLink` `InfiniBand` `RoCE` `网络`
- [cuda-software-stack](concepts/cuda-software-stack.md) — CUDA栈分工：cuBLAS/cuDNN/NCCL/Triton/CUTLASS，上层框架性能最终落到kernel和算子库；含算子层视图（图节点→算子→kernel） — `AI` `CUDA` `GPU` `cuBLAS` `cuDNN` `NCCL`
- [ai-operator](concepts/ai-operator.md) — 算子（AI Operator）：最小可执行计算单元+抽象与硬件的桥梁，五段式链路（剧本→计算图→映射→kernel→硬件），"xxx 算子不支持"=目标硬件缺实现而非 bug — `AI` `算子` `kernel` `GPU` `编译`
- [llm-training-pipeline](concepts/llm-training-pipeline.md) — LLM四阶段训练栈：Pre-train→中训→SFT→对齐，数据是第一生产力；Agent 任务的对齐段外挂 rollout 环境层（2026-12 补） — `AI` `LLM` `训练` `Pre-train` `SFT` `RLHF`
- [llm-parallelism-strategies](concepts/llm-parallelism-strategies.md) — 3D并行策略组合：DP/TP/PP/SP/EP/ZeRO按瓶颈组合——内存、计算、通信三个约束 — `AI` `LLM` `并行` `3D并行` `ZeRO` `训练`
- [llm-inference-engine](concepts/llm-inference-engine.md) — 推理两阶段(Prefill+Decode)心智模型：推理优化首先是资源调度问题 — `AI` `LLM` `推理` `KV cache` `batching`
- [speculative-decoding-mtp](concepts/speculative-decoding-mtp.md) — 推测解码：draft生成K候选+target单次验证；EAGLE-3达3.5-6.5x加速；batch增大加速递减；MTP训练范式变革 — `AI` `LLM` `推理` `推测解码` `MTP`
- [paged-attention-continuous-batching](concepts/paged-attention-continuous-batching.md) — PagedAttention+Continuous Batching：OS式内存管理+请求级动态调度，vLLM核心设计 — `AI` `LLM` `推理` `PagedAttention` `vLLM`
- [llm-quantization-engineering](concepts/llm-quantization-engineering.md) — LLM量化：精度/指令能力/服务成本三方博弈，FP8/INT8/AWQ/GPTQ方案对比 — `AI` `LLM` `量化` `FP8` `AWQ` `GPTQ`
- [moe-training-engineering](concepts/moe-training-engineering.md) — MoE稀疏激活：路由微观机制+辅助损失之毒+Expert Parallel+All-to-All/DualPipe/DeepEP才是工程难点；V2/V3 参数口径已校正（2026-12 补） — `AI` `LLM` `MoE` `稀疏激活` `专家混合`
- [moe-routing-limits](concepts/moe-routing-limits.md) — MoE路由的局部性困境：路由逐token无状态不可回溯，用这一条机制假设统一解释长文召回衰减/跨段语义断裂/置信度漂移——目前只有论证没有对照实验 — `MoE` `路由` `长上下文` `稀疏激活` `一致性`
- [rlhf-alignment-pipeline](concepts/rlhf-alignment-pipeline.md) — 对齐流水线：PPO/DPO/GRPO在数据/奖励/采样/稳定性间做工程取舍；Agent 场景下"生成多个回答"不再免费，采样层多出 rollout 环境（2026-12 补） — `AI` `LLM` `RLHF` `DPO` `对齐` `PPO`
- [agent-training-sandbox-infrastructure](concepts/agent-training-sandbox-infrastructure.md) — Agent训练沙盒基础设施：训练目标从"答对题"变成"跑完任务"后长出的独立一层——四后端分档(FnCall/容器/MicroVM/整机VM)、三层可组合环境、轨迹分叉、50× CPU 超卖、rollout 与 GPU 池解耦 — `AI` `Agent` `沙盒` `强化学习` `基础设施`
- [llm-serving-infrastructure](concepts/llm-serving-infrastructure.md) — 推理服务化：Triton/Ray Serve/PD分离，围绕SLO/资源隔离/弹性伸缩组织系统 — `AI` `LLM` `服务化` `Triton` `PD分离`
- [llm-gateway](concepts/llm-gateway.md) — 大模型网关：多供应商路由/配额/计费/语义缓存/Guardrails/可观测的统一入口 — `AI` `LLM` `网关` `LiteLLM` `路由`
- [llm-observability](concepts/llm-observability.md) — LLM可观测性：性能/语义质量/成本三维观测，Langfuse/OpenLLMetry — `AI` `LLM` `可观测` `Langfuse` `OpenTelemetry`
- [composable-environment-layers](concepts/composable-environment-layers.md) — 可组合环境层：base image/workspace/toolkit 三层独立版本，EROFS 只读镜像+OverlayFS 运行时装配；按需加载只拉 4.2%–13.3%，8192 容器启动 60→35 分钟 — `云原生` `容器` `EROFS` `OverlayFS` `存储`
- [sandbox-density-oversubscription](concepts/sandbox-density-oversubscription.md) — 高密度资源管理与超卖：50× CPU 超卖下用 virtio-pmem+DAX 共享页缓存（−40.2% 峰值内存）、DAMON+balloon 回收闲置页（−21.2% 时间累计内存）、核心调度把超线程干扰从 45.2% 压到 17.3% — `虚拟化` `资源管理` `内存回收` `调度` `超卖`

### RAG (检索增强生成)  — 8条（传统RAG 4条 + 高级RAG/GraphRAG 1条 + SAG 1条 + 向量库选型1条 + 视觉RAG 1条）
<!-- 注：另有一篇 RAG 相关 summary（leann-low-storage-vector-index）归在「## Summaries (AI)」下，未计入本组条数 -->

- [rag-engineering](concepts/rag-engineering.md) — RAG工程全景：从文档解析到答案评估的完整流水线+下一代演进方向(GraphRAG/HyDE/Self-RAG/Code-RAG/行业黑话/多模态RAG/SAG)，数据质量决定上限；文档解析+Chunking+Embedding(m3e)+混合检索+Rerank+5种高级范式+评估+三阶段落地路径+避坑清单 — `AI` `RAG` `检索` `向量库` `知识图谱`
- [rag-chunking-strategies](concepts/rag-chunking-strategies.md) — 21种RAG分块策略：基础→结构感知→语义驱动，分块决定检索质量 — `AI` `RAG` `Chunking` `分块` `文本分割`
- [rag-storage-technology](concepts/rag-storage-technology.md) — RAG存储四层架构：原始文件→元数据→切片(ES)→向量(Milvus/Qdrant/pgvector)，缺一层则功能失能；向量层三条降存储路线（量化/下盘/不存重算）判据不同 — `AI` `RAG` `存储` `向量库` `Elasticsearch`
- [rag-tools-landscape](concepts/rag-tools-landscape.md) — RAG工具链全景：7类解析工具+第0类「不解析」的渲染路线+分块策略+Embedding选型+向量库+重排序+7个RAG开源框架对比——选型先确认瓶颈再选工具 — `AI` `RAG` `工具` `解析` `向量模型`
- [graphrag-engineering](concepts/graphrag-engineering.md) — GraphRAG用知识图谱解决全局型问题：实体→关系→Leiden社区摘要→全局/局部/DRIFT三种搜索，代价是LLM调用量大 — `AI` `RAG` `知识图谱` `GraphRAG` `社区检测`
- [sag-sql-retrieval-augmented-generation](concepts/sag-sql-retrieval-augmented-generation.md) — SAG用SQL+向量混合检索替代GraphRAG全局图构建——查询时用SQL join临时激活局部Hyperedge结构，多跳Recall@5达80% — `AI` `RAG` `SAG` `SQL` `Hyperedge`
- [vector-database-comparison](entities/vector-database-comparison.md) — 向量库选型：HNSW原理实践+四大局限+灵积DashScope全栈；DiskANN 10B+解+RaBitQ 32x压缩；三条降存储路线(压小/下盘/不存重算)；Milvus/Qdrant/pgvector三强；向量库非银弹，混合检索是务实标配 — `AI` `RAG` `向量库` `Milvus` `Qdrant` `HNSW`
- [visual-rag-pixel-native-retrieval](concepts/visual-rag-pixel-native-retrieval.md) — 视觉RAG：把「文档先解析成文本」这一步换掉，渲染成截图对像素做嵌入检索；判据是信息是否由布局承载；成本从解析翻转到渲染+视觉嵌入+存储，且失去 BM25 关键词兜底 — `RAG` `视觉检索` `多模态` `信息损失` `嵌入`

### Agent框架 (智能体/工具调用)  — 14条（含landscape导航页面+Harness Engineering+Multi-Agent编排+OMO+系统架构设计+通信协议三层）

- [agent-architecture-landscape](concepts/agent-architecture-landscape.md) — Agent架构10个子领域导航枢纽：树状拓扑+5个核心矛盾+子领域连接+LLM基础设施边界；2026-12 新增「训练与执行基础设施」分支（4页） — `AI` `Agent` `RAG` `知识图谱` `全景图`
- [agent-paradigm-selection](concepts/agent-paradigm-selection.md) — Agent行为范式选型：ReAct(TAO循环)/Plan-Exec/ReWOO(计划前置省80% token)/Reflect/Ralph Loop(无限循环+Stop Hook)/Harness，按任务结构/成本/延迟/可控性四维选型 — `AI` `Agent` `ReAct` `范式` `选型`
- [agent-reliability-engineering](concepts/agent-reliability-engineering.md) — Agent可靠性工程：幂等键由编排器派生、重试90.8%浪费于幻觉工具名(需错误分类+熔断+确定性路由)、高级工具调用三技术与HITL动态中断 — `AI` `Agent` `可靠性` `幂等性` `工具调用`
- [loop-engineering](concepts/loop-engineering.md) — Loop Engineering用系统替代人肉提示Agent：六原语+四层循环栈(Agent/验证/事件驱动/爬山)+四次范式跃迁(Prompt→Context→Harness→Loop)+企业级治理 — `AI` `Agent` `Loop` `自动化` `范式演进`
- [agent-framework-engineering](concepts/agent-framework-engineering.md) — Agent五大支柱：工作流/状态/记忆/工具/协议，可靠Agent=可观测状态机 — `AI` `Agent` `LangGraph` `MCP` `工具调用`
- [agent-system-architecture](concepts/agent-system-architecture.md) — Agent系统架构设计：执行循环+消息总线+Skill vs Tool+三层Memory+Sub-agent+声明式设计 — `AI` `Agent` `架构设计` `执行循环` `消息总线`
- [harness-engineering](concepts/harness-engineering.md) — Harness Engineering（驾驭工程）：围绕AI Agent构建约束、反馈回路与执行控制——模型负责推理，Harness负责一切外围工程 — `AI` `Agent架构` `Harness` `约束系统` `工程范式`
- [tool-calling-mcp](concepts/tool-calling-mcp.md) — 工具调用与MCP：JSON Schema+结构化输出+MCP统一工具生态，协议与安全边界；含三大协议栈定位（MCP工具驱动层/ACP协作通信层/A2A公共发现层） — `AI` `Agent` `MCP` `Function Call` `工具调用`
- [agent-communication-protocols](concepts/agent-communication-protocols.md) — Agent通信协议三大分类：MCP（工具驱动层Agent↔Resource）+ACP（协作通信层Agent↔Agent企业内）+A2A（公共发现层跨厂商）——像网络协议栈一样各司其职，开源中间件将"翻译"成统一接口 — `AI` `Agent` `MCP` `ACP` `A2A`
- [multi-agent-framework-comparison](concepts/multi-agent-framework-comparison.md) — 四大Multi-Agent框架对比：LangGraph(可靠)/CrewAI(简单)/AutoGen(灵活)/AgentX(安全) — `AI` `Agent` `LangGraph` `CrewAI` `AutoGen`
- [multi-agent-orchestration](concepts/multi-agent-orchestration.md) — Multi-Agent协同编排7个设计模式：角色分化+工具隔离、主编排+子执行、双轨主Agent、证据完成、并发防递归、completion_promise续跑、AgentPromptMetadata自描述 — `AI` `Agent` `Multi-Agent` `编排` `协同`
- [agent-development-platforms-landscape](concepts/agent-development-platforms-landscape.md) — Agent开发平台全景图：10+主流平台按定位分5类（自主任务执行/可视化编排/通用LLM框架/多Agent协作/有状态Agent）——AutoGPT/Dify/LangChain/MetaGPT/CrewAI/Letta等 — `AI` `Agent` `平台` `全景图` `开源`
- [llm-wiki-methodology](concepts/llm-wiki-methodology.md) — Karpathy LLM Wiki方法论：编译式知识库（vs RAG检索式）、Raw/Wiki/Schema三层、Ingest/Query/Lint三操作、渐进式披露——本vault的方法论根基 — `AI` `LLM` `知识管理` `Obsidian` `知识库`
- [obsidian-ai-toolchain](concepts/obsidian-ai-toolchain.md) — Obsidian AI工具链：Claudian/OpenCode/Copilot接入层+Clipper/Terminal插件层+Start My Day技能层+qmd/Tavily检索层 — `AI` `Obsidian` `工具链` `插件` `知识管理`

### 评估系统 (评测/指标)  — 3条

- [evaluation-metrics](concepts/evaluation-metrics.md) — 分类评估指标核心：混淆矩阵→准确率/精确率/召回率/F1；类别不平衡时准确率失效；7个RAG检索排序指标(P@K/MRR/MAP/nDCG)；LLM另需按契约而非分数判定 — `AI` `评估` `混淆矩阵` `准确率` `精确率` `召回率`
- [llm-benchmarks](concepts/llm-benchmarks.md) — LLM评测基准六大维度：知识(MMLU/ARC)、推理(GSM8K/DROP/BBH)、对话(MT-bench)、抽取(MS-MARCO)、安全(TruthfulQA/HHH)、编程(HumanEval/MBPP)；公开基准与业务Golden Set不可互替 — `AI` `LLM` `评测` `Benchmark` `基准`
- [llm-eval-gated-release](concepts/llm-eval-gated-release.md) — LLM评测契约与发布门禁：概率性输出改校验契约(必含/禁含/格式/长度)，版本化Golden Set做变化检测，规则→语义→人工三层管线，CI红灯分业务断言/调用/评测程序三类归因 — `AI` `评估` `Golden Set` `CI` `质量门禁`

### 安全 (对抗攻击/训练期威胁)  — 1条

- [agent-security](concepts/agent-security.md) — 两种威胁模型并列：外部用户绕过安全分类器（4类手法）+ 被训练的模型在沙盒里找"奖励捷径"（读残留答案/伪造RPC/覆盖bash/ioctl越权）；防御 AppArmor+eBPF，内核缺陷级破坏无通用解 — `AI` `安全` `Agent` `对抗攻击`

### 数据飞轮 (正反馈循环)  — 1条

- [data-flywheel](concepts/data-flywheel.md) — 数据飞轮：数据和业务间的正反馈循环——AI辅助决策产出更多数据，更多数据强化AI决策，飞轮越转越快 — `AI` `数据飞轮` `数据要素` `知识管理` `企业数字化`

### AIGC (语音/多模态生成)  — 1条（前沿页，单来源）

- [tts-engineering](concepts/tts-engineering.md) — TTS 的四个正交控制轴：音色(零样本条件而非训练)、表达(参数耦合，`exaggeration`×`cfg_weight` 反向作用)、延迟(解码步数而非参数量)、溯源(输出水印——本 vault 此前只有输入侧溯源)；骨架由一个产品家族反推，非领域标准分类 — `TTS` `语音合成` `语音克隆` `延迟` `水印`

## Summaries (AI)

- [dsec-sandbox-infrastructure](summaries/dsec-sandbox-infrastructure.md) — DSec（DeepSeek 弹性计算）技术博客蒸馏：Agent 训练沙盒的负载画像、四后端统一接入、三层可组合环境+EROFS 按需加载、50× 超卖下的内存密度、rollout 与 GPU 池解耦、沙盒安全边界与单分片 300 万沙盒/日生产数据 — `AI` `Agent` `沙盒` `虚拟化` `基础设施`
- [ai-operator-explained](summaries/ai-operator-explained.md) — 算子＝最小可执行计算单元＋抽象与硬件的桥梁；torch.relu(x) 只是点菜，真正执行的是硬件 kernel；含 Attention/MLP 的算子→kernel 膨胀与 FlashAttention＝算子融合 — `AI` `算子` `kernel` `编译` `GPU`
- [agent-system-architecture-design](summaries/agent-system-architecture-design.md) — Agent执行循环Observe-Think-Act架构+Skill vs Tool+三层Memory+Sub-agent+声明式设计 — `AI` `Agent` `执行循环` `Skill` `Memory`
- [agent-message-bus-architecture](summaries/agent-message-bus-architecture.md) — 消息总线解耦Channel-Agent+四层架构+同Session串行不同并发+LLM Provider统一接口 — `AI` `Agent` `消息总线` `多渠道` `解耦`
- [a2a-protocol](summaries/a2a-protocol.md) — A2A协议：Google推出的Agent间开放协议——Agent Card+Task+Message/Part+Artifact，HTTP/JSON-RPC/SSE，异步+模态无关 — `AI` `Agent` `A2A` `协议` `互操作性`
- [acp-protocol](summaries/acp-protocol.md) — ACP协议：IBM/LinuxFoundation的Agent协作协议——REST+Agent/Run两阶段+离线发现，企业防火墙内多Agent协作 — `AI` `Agent` `ACP` `协议` `协作`
- [ai-protocols-comparison](summaries/ai-protocols-comparison.md) — 三大AI协议对比：MCP(外接大脑/工具)+ACP(本地对讲机/企业内Agent协作)+A2A(国际通用语/跨厂商发现) — `AI` `Agent` `MCP` `ACP` `A2A`
- [agent-development-platforms-top10](summaries/agent-development-platforms-top10.md) — 10个Agent开发平台：AutoGPT/Dify/LangChain/MetaGPT/AutoGen/Flowise/CrewAI/ChatDev/SuperAGI/Letta定位对比 — `AI` `Agent` `平台` `AutoGPT` `Dify`
- [llm-golden-set-evaluation](summaries/llm-golden-set-evaluation.md) — 大模型Golden Set评测：把"好结果"写可检查契约+JSONL版本化样本+确定性规则先筛+CI失败样本阈值门禁，回答"哪些样本变差了"而非"这次有没有报错" — `AI` `评估` `Golden Set` `CI` `质量门禁`
- [moe-architecture-deep-dive](summaries/moe-architecture-deep-dive.md) — 知乎专栏蒸馏（低可信度）：MoE 稀疏激活与 Dense 的机制差异、成本结构的带宽化、路由局部性三重困境、FP8 降智与六项优化、H100/昇腾商业权衡；作者自述未部署验证，数字作量级参考 — `MoE` `DeepSeek` `稀疏激活` `路由` `推理优化`
- [pixelrag-visual-rag](summaries/pixelrag-visual-rag.md) — 两篇 CSDN 拼合蒸馏（低可信度）：PixelRAG 把文档渲染成截图块做视觉嵌入检索，pixelshot+Qwen3-VL-Embedding-2B/LoRA+FAISS/Qdrant；含平台坑与「CLIP vs Qwen3-VL」等原文自相矛盾处（未调和） — `RAG` `视觉检索` `PixelRAG` `多模态` `工具链`
- [leann-low-storage-vector-index](summaries/leann-low-storage-vector-index.md) — 微信公众号搬运文蒸馏（低可信度）：LEANN 做端侧私有 RAG，只存原文与高程度保留剪枝图、embedding 检索时现算；宣称 60M 切片 6GB vs 传统 201GB（97% 节省），后端可选 HNSW/DiskANN，三条降存储路线中独属「用算力换存储」 — `RAG` `向量库` `存储优化` `HNSW` `本地部署`
- [chatterbox-tts](summaries/chatterbox-tts.md) — CSDN 项目速览文蒸馏（低可信度）：Resemble AI 的 Chatterbox 家族三模型（Turbo 350M 靠梅尔解码 10→1 步换延迟 / Multilingual 500M 换 23 语种 / 原版 500M 换 CFG+夸张度控制），共用零样本克隆与 Perth 水印；全篇无任何时延数字，语种数与「23 种以上」自相矛盾 — `TTS` `语音合成` `语音克隆` `开源模型` `水印`

## Entities (AI)

### LLM基础设施  — 3条

- [vllm-sglang-tensorrt](entities/vllm-sglang-tensorrt.md) — 推理引擎四强对比：vLLM生态最强/SGLang延迟最优/TensorRT吞吐最高/TGI最稳 — `AI` `vLLM` `SGLang` `TensorRT-LLM` `推理引擎`
- [megatron-deepspeed](entities/megatron-deepspeed.md) — Megatron偏高性能内核/DeepSpeed偏显存优化易用性，选型取决于规模拓扑维护能力 — `AI` `Megatron` `DeepSpeed` `训练框架`
- [dsec](entities/dsec.md) — DSec（DeepSeek 弹性计算）：承载 DeepSeek-V4 全部训练/评测/数据预处理沙盒的编排平台，四种后端统一到一个 Python SDK；单分片 160 台机/3 万核/250TB 内存日产约 300 万沙盒 — `AI` `DeepSeek` `沙盒` `基础设施` `Agent`

### Agent框架  — 6条

- [langchain-framework](entities/langchain-framework.md) — LangChain框架：Runnable+LCEL统一可执行单元，六大包分离架构 — `AI` `LangChain` `LCEL` `框架`
- [langgraph-framework](entities/langgraph-framework.md) — LangGraph工作流编排：有向图+状态持久化+循环支持+完整Memory架构(短期Checkpoint+长期Store)，Agent从自由聊天升级为可观测状态机 — `AI` `LangGraph` `工作流` `状态机` `Agent`
- [claude-code](entities/claude-code.md) — Claude Code：Anthropic的AI编程Agent——极简while循环架构+六层记忆系统+子代理上下文隔离+Hook自动化 — `AI` `Claude` `Agent工具` `代码助手` `Anthropic`
- [oh-my-opencode](entities/oh-my-opencode.md) — Oh My OpenCode：OpenCode超级插件——11个希腊神话命名agent编排+Ralph Loop自动续跑+Hashline Edit防幻觉+三级并发+Claude Code兼容层 — `AI` `Agent` `Multi-Agent` `OpenCode` `编排`
- [headroom-tool](entities/headroom-tool.md) — Headroom上下文压缩中间件：ContentRouter+5策略(SmartCrusher/CodeCompressor/Kompress-base/CacheAligner/CCR)，SRE日志92%Token节省，MCP server模式跨Agent共享记忆 — `AI` `Agent` `Token压缩` `上下文压缩` `中间件`
- [dsh-plugin-ecosystem](entities/dsh-plugin-ecosystem.md) — DeepSeek Harness插件生态Top10：web-ui全家桶⭐1312、modlens纯文本模型看图、better-sidebar工作台、dsh_workflow多Agent编排治理；在 DSec 里是 toolkit 层的一个组件（2026-12 补） — `AI` `Agent` `DeepSeek` `插件` `工具`

### RAG  — 1条

- [ragas-framework](entities/ragas-framework.md) — RAGAS RAG量化评估框架：Context Precision/Recall检索层+Faithfulness/Answer Relevancy生成层，把"感觉对"变成"数据证明对" — `AI` `RAG` `评估` `RAGAS` `量化评估`

### 知识图谱  — 1条

- [graphify-gitnexus](entities/graphify-gitnexus.md) — Graphify偏认知整合/GitNexus偏工程执行，两种知识图谱工具的设计哲学差异 — `AI` `知识图谱` `Graphify` `GitNexus` `MCP`

### 语音合成 (AIGC)  — 1条

- [chatterbox](entities/chatterbox.md) — Resemble AI 开源 TTS 家族：Turbo 350M(梅尔解码 10→1 步)/Multilingual 500M(23 语种)/原版 500M(CFG+夸张度)，三者共用零样本克隆+副语言标签+Perth 水印；「低延迟」与「多语种」在家族里没有交集 — `TTS` `Chatterbox` `Resemble AI` `开源模型` `语音克隆`

## Skills (AI)

- [llm-golden-set-ci-pipeline](skills/llm-golden-set-ci-pipeline.md) — 五步搭LLM回归门禁：写契约→攒golden.jsonl→调用落盘→离线评分(退出码即判定)→接GitHub Actions，外加失败归因与失败回流两闭环 — `AI` `评估` `Golden Set` `CI` `GitHub Actions`
- [pixelrag-local-index](skills/pixelrag-local-index.md) — 从零跑通 PixelRAG：pixelrag.yaml 三段配置→index build→serve→curl 查询；外加 PATH、headless_shell、CHROME_PATH、poppler 四个高频坑和 pixelbrowse 插件装法 — `RAG` `视觉检索` `工具链` `本地部署` `ClaudeCode`

## Synthesis (AI)

- [llm-infra-evolution-2022-2026](synthesis/llm-infra-evolution-2022-2026.md) — 大模型基础设施四轮范式转移：推理确立→开源爆发→引擎革命→成本革命，并新增第五轮候选「Agent 训练基础设施」（优化单位 rollout 成本，主资源从 GPU 换成 CPU 密度与镜像供给） — `AI` `LLM` `基础设施` `演进` `DeepSeek`

## Concepts (云原生)

### K8s 核心（编排+网络+安全）  — 6条（含landscape导航页面）

- [k8s-cloud-native-landscape](concepts/k8s-cloud-native-landscape.md) — 云原生5个子领域导航枢纽：树状拓扑+4条Linux→云原生映射+3个核心矛盾+与Linux/AI边界 — `云原生` `Kubernetes` `全景图` `导航`
- [k8s-architecture](concepts/k8s-architecture.md) — K8s声明式API+协调循环驱动自愈/弹性/滚动更新；控制面+数据面核心组件；Pod/Deployment/Service核心抽象 — `云原生` `Kubernetes` `容器编排` `分布式系统` `声明式API`
- [k8s-networking](concepts/k8s-networking.md) — K8s网络四层模型：容器内localhost→Pod间CNI→Service ClusterIP+CoreDNS→Ingress L7路由 — `云原生` `Kubernetes` `网络` `CNI` `Service`
- [k8s-security](concepts/k8s-security.md) — K8s安全五维度加固：RBAC+NetworkPolicy+PSS restricted+Secret加密+API Server管控 — `云原生` `Kubernetes` `安全` `RBAC` `NetworkPolicy`
- [k8s-cni-comparison](concepts/k8s-cni-comparison.md) — 五大CNI对比：Flannel VXLAN/Calico BGP/Cilium eBPF/Weave Net/Kube-router；iptables O(n)→IPVS→eBPF三代演进 — `云原生` `Kubernetes` `CNI` `网络` `eBPF`
- [helm-package-management](concepts/helm-package-management.md) — Helm是K8s的包管理器("apt-get/yum of K8s")：Chart打包+Values多环境分离+Release全生命周期；Helm 3移除Tiller转纯CLI — `云原生` `Kubernetes` `Helm` `包管理` `CI/CD`

### 容器运行时（隔离+存储+安全+性能）  — 6条

- [container-runtime-deep-dive](concepts/container-runtime-deep-dive.md) — 容器=Namespace+Cgroup+pivot_root+OverlayFS+Seccomp拼装；8种Namespace+PID1陷阱+chroot逃逸+OCI规范 — `云原生` `容器` `运行时` `Linux内核` `OCI`
- [cgroups-v2-deep-dive](concepts/cgroups-v2-deep-dive.md) — Cgroups v2统一层级：cpu.max/weight+memory low/high/max三道防线+writeback-aware IO+PSI压力指标 — `云原生` `Linux` `Cgroups` `容器` `资源限制`
- [overlayfs-container-images](concepts/overlayfs-container-images.md) — OverlayFS联合挂载+Copy-on-Write(100MB文件首次写慢263倍)+overlay2 Docker默认驱动(多lower层省inode)+层数上限128(Docker)≠500(内核)；十万级环境下 overlay 从"版本栈"变成"装配台"（EROFS 层按需装配，2026-12 补） — `云原生` `OverlayFS` `容器` `存储` `Copy-on-Write`
- [seccomp-capabilities](concepts/seccomp-capabilities.md) — Seccomp-BPF syscall拦截+Capabilities权限拆分=容器安全纵深防御两道防线；Docker --privileged拆掉两道防线 — `云原生` `Linux` `安全` `Seccomp` `Capabilities` `容器安全`
- [container-vs-microvm](concepts/container-vs-microvm.md) — 容器共享内核vs microVM独立内核；Firecracker 125ms启动与容器同量级；Kata Containers=OCI接口+microVM隔离；生产实例：四种后端按信任边界分档并存（2026-12 补） — `云原生` `容器` `microVM` `Firecracker` `KVM` `安全`
- [container-network-benchmarking](concepts/container-network-benchmarking.md) — 容器网络实测：veth+bridge吞吐-20%/P99 4.4x；macvlan近裸机；Cilium eBPF不受iptables规则影响 — `云原生` `容器` `网络` `性能` `eBPF`

### 可观测  — 1条

- [prometheus-architecture](concepts/prometheus-architecture.md) — Prometheus Pull模型+ServiceDiscovery+PromQL；每样本~3.5字节；Histogram可聚合Summary不可；ServiceMonitor CRD — `云原生` `Prometheus` `监控` `TSDB` `可观测性`

## Entities (云原生)

- [containerd-runtime](entities/containerd-runtime.md) — containerd容器生命周期管理器：K8s≈Nova/containerd≈libvirtd/runc≈QEMU三层类比；CRI内置+shim解耦 — `云原生` `containerd` `容器运行时` `CRI` `Kubernetes`
- [runc-oci-reference](entities/runc-oci-reference.md) — OCI Runtime Spec参考实现(~15000行Go+C)；nsenter C代码+三次clone+两阶段init+exec FIFO同步 — `云原生` `runc` `OCI` `容器运行时` `Go`

## Summaries (云原生)

- [k8s-terminology-cheatsheet](summaries/k8s-terminology-cheatsheet.md) — K8s集群13类核心术语中文速查：声明式API/协调循环/控制面/数据面/etcd/Raft/Pod/Deployment/Service/CNI/RBAC — `云原生` `Kubernetes` `术语` `速查表`
- [k8s-official-architecture](summaries/k8s-official-architecture.md) — K8s官方文档架构蒸馏：控制面+数据面+四种架构变体+kube-proxy可选 — `云原生` `Kubernetes` `架构` `官方文档`
- [k8s-alibaba-cloud-principles](summaries/k8s-alibaba-cloud-principles.md) — 阿里云K8S技术原理深度解读：声明式API+协调循环+网络三铁律+CNI三强+Service Mesh+GitOps+Operator — `云原生` `Kubernetes` `技术原理` `阿里云`

## Skills (云原生)

- [k8s-security-hardening](skills/k8s-security-hardening.md) — K8s安全五维度实操：RBAC+NetworkPolicy默认拒绝+PSS restricted+Secret加密+API Server匿名禁用 — `云原生` `Kubernetes` `安全` `RBAC` `NetworkPolicy`
- [k8s-network-troubleshooting](skills/k8s-network-troubleshooting.md) — K8s网络故障排查：三类真实故障复盘(网段冲突NAT/主节点DNS断服/容器网络抖动KubeSkoop)+通用五步排查法+命令速查 — `云原生` `Kubernetes` `网络` `排错` `Cilium`
- [container-network-benchmarking-skill](skills/container-network-benchmarking-skill.md) — 容器网络性能测试方法论：iperf3测吞吐+sockperf测P99+关闭TCP offload；六种方案实测数据 — `云原生` `容器` `网络` `性能测试` `iperf3`

## Synthesis (云原生)

- [cloud-native-infrastructure-landscape](synthesis/cloud-native-infrastructure-landscape.md) — 云原生三层架构全景：底层Linux内核特性→中间containerd/shim/runc→上层K8s编排+Service Mesh+GitOps+可观测 — `云原生` `Kubernetes` `容器` `全景图` `架构`

## Recommendations (学习推荐)

- [2026-12-01](recommendations/2026-12-01.md) — Agent 底座 / 沙箱 学习推荐：10 篇博客下载（隔离光谱三档 + Sandbox CRD 预热池 + egress default-deny + 长任务快照）+ 2 个延伸方向 + 五组核心术语表；关键缺口：全库 0 次 gVisor、0 次 warm pool、0 次 Landlock — `学习推荐` `每日报告` `Agent沙箱` `隔离运行时` `Firecracker`
- [2026-11-12](recommendations/2026-11-12.md) — Harness + ACP 学习推荐：8篇官方文档下载+8项深度推荐+协议术语表；关键纠偏：IBM ACP 已并入 A2A，Zed ACP 是编辑器↔Agent 的另一个协议 — `Harness` `ACP协议` `Agent协议` `可观测性` `评测`
- [2026-06-25](recommendations/2026-06-25.md) — Loop Engineering 学习推荐：12篇深度推荐+3篇博客下载+五要素/四代演进/Loopcraft/Salty Lesson/验证器瓶颈/Hill Climbing Loop — `Loop Engineering` `循环工程` `Agent架构` `验证器瓶颈` `Loopcraft`
- [2026-06-15](recommendations/2026-06-15.md) — Harness Engineering 第二次推荐：9篇新博客+Meta-Harness/Loop Engineering/CDLC/Context Flywheel/Ralph Loop实践 — `Harness Engineering` `Agent架构` `Meta-Harness` `Loop Engineering` `上下文工程`
- [2026-06-13](recommendations/2026-06-13.md) — Harness Engineering 首次推荐：15篇博客+9章节报告+核心术语表 — `Harness Engineering` `Agent架构` `约束系统` `反馈回路` `可靠性`
- [2026-06-12](recommendations/2026-06-12.md) — LangGraph + GraphRAG 学习推荐
- [2026-05-27](recommendations/2026-05-27.md) — 消息队列 学习推荐
- [2026-05-26](recommendations/2026-05-26.md) — 消息队列（Kafka/RabbitMQ）
- [2026-05-22](recommendations/2026-05-22.md) — Linux/Agent 学习推荐
- [2026-05-21](recommendations/2026-05-21.md) — Agent范式 学习推荐
- [2026-05-20](recommendations/2026-05-20.md) — Agent范式（ReAct/Human-in-the-loop/幂等性）
- [2026-05-19](recommendations/2026-05-19.md) — Agent范式 学习推荐
- [2026-05-18](recommendations/2026-05-18.md) — LangChain/LangGraph 学习推荐
- [2026-05-16](recommendations/2026-05-16.md) — 云原生 学习推荐
- [2026-05-15](recommendations/2026-05-15.md) — 大模型基础设施 学习推荐

## Projects

- [my-obsidian-wiki](projects/my-obsidian-wiki.md) — 本 vault 自身的项目知识枢纽：三层架构、架构决策索引、运营模式（重叠合并/稀薄折叠/backup 流/链接清洗/键迁移/源文件对账）、1015来源265页快照、知识域扩张史与待办 — `obsidian` `wiki` `知识管理` `llm`

## Journal
