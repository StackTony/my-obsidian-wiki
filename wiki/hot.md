---
title: Hot Cache
updated: 2026-12-11
---

# Hot Cache

*近期活动的语义快照。每次重大写入操作后更新——**替换**而非追加。目标是下次 session 不遍历全 vault 即可恢复上下文；完整流水与体量记账见 `log.md`。*

## Recent Activity

- [2026-12-11] INGEST — **红黑树补上「几何来源」**：`红黑树前传—234树` 入库（新源 1，2 新建 / 2 更新）。新建 [[summaries/234-tree-predecessor]] 与 [[concepts/234-tree]]（三类结点 + 插入分裂 / 删除借调的全部情形 + 结点级映射表）；[[concepts/red-black-tree]] 的「与4阶B树的等价性」由 3 条泛述扩成 4 行映射表并挂 `derived_from`；[[concepts/b-tree-bplus-tree]] 新增「234树 = 4阶B树」特例小节。来源 1021→**1022**，页 271→**273**（concepts 121→122）。**顺带发现**：`红黑树讲解.md` 实测漂移（磁盘 36,407 B / `27d036c9` vs 账本 37,075 B / `bc295760`，mtime 17:25:20），不在本次请求范围内，已挂 `DRIFT-FLAG` 待裁。
- [2026-12-11] DAILY-UPDATE — 维护轮（无内容变更）：来源 **fresh 972 / stale 43 / missing 6**（43 条实测 37 条纯 CRLF 行尾漂移、**6 条真实内容变化**；6 条缺失中 3 条是改名：`OK【NO.560】`、`OK【NO.586】` 两份为纯改名，`Deepseek Harness/DSH几个插件推荐.md` → `Deepseek/` 为改名并**真删 5842→882 B**；另 3 条真消失，仅 `Linux 缓存IO和直接IO.md` 曾产页）。索引 271 条、悬空 0、漏收 0，**无需增删**。本轮触发周度 `wiki-lint`（距上次 10 天）。
- [2026-12-10] INGEST — **SCSI 从「架构」补到「失败路径」**：Linux SCSI 系统三件套收口（新源 2，2 新建 / 4 更新）。新建 [[skills/scsi-error-code-diagnosis]]（hostbyte→driverbyte→Sense Key→ASC/ASCQ 四级查表 + `sg_sense` 取证）与 [[concepts/scsi-error-handling]]（`scsi_decide_disposition` 五种处置 + EH 触发条件 + LIBSAS 的 LUN→I_T nexus→port→HA 四级升级）；[[summaries/linux-scsi-subsystem]] 由单源升为三源并挂上两条失败路径指针。来源 1019→**1021**，页 270→**272**（concepts 120→121，skills 25→26）。
- [2026-12-10] RENAME — 摘要页改名，消除与 concepts 的 basename 冲突：`dram-physical-hierarchy`→`memory-physical-structure`、`memory-interleaving`→`interleaving-four-levels`（6 处链接、2 条索引、3 条账本）。
- [2026-12-10] INGEST — **物理侧补骨**：Linux Numa架构 + 物理硬件/内存（两树六源，5 新建 / 6 更新）。[[concepts/linux-memory-management]] 首次从 zone/LRU 向下接到 NUMA 与交织，[[concepts/cpu-cache-coherence]] 补上「64B 行 → 交织粒度」的耦合。
- [2026-12-09] INGEST — 用户态驱动IO（SPDK/DPDK）补账轮：0 字节占位补齐，来源数不变；新建 [[concepts/userspace-io-spdk-dpdk]]（判据页），[[concepts/linux-device-passthrough]] 补上 `unbind → driver_override → bind vfio-pci` 三行 sysfs 序列。
- [2026-12-09] INGEST — PCIe AER 详解：1 新建（[[concepts/pcie-aer-architecture]]）/ 4 更新。
- 再往前（11-24→12-08，择要）：设备直通键迁移、Linux 时钟系统（tick/hrtimer/vDSO 三源）、SMMU 软硬件交互、上下文切换、算子成篇、中断软件处理主线、任务类型三分、Golden Set 门禁、Agent 训练沙盒、协程原理、OverlayFS。

## Active Threads

- **驱动管理的四根支柱只剩「错误路径」这一根刚立起来**：SCSI 已有架构页 + 错误码页 + EH 页三层；PCI 有子系统页 + AER 页两层；Block 有子系统页一层，**USB / 网络设备仍是单层架构页**，无失败路径。缺口的共性：`USB` 与 `网络设备` 都没有对应的 Sense/错误码解码文档，短期内无法复制 SCSI 的三层结构。 ^[inferred]
- **物理内存这条轴刚接通，还差三层**：已打通 NUMA 节点 → 通道 → Rank → Die 的地址位下放，以及「位宽逼出层级」的账本。**缺口**：① 页表/MMU 这一侧（`Linux MMU（内存管理单元）.md`、`Linux 缺页异常.md`、`Linux 虚拟地址和物理地址.md` 三源仍是 0 字节）——虚拟地址到物理地址再到 node 的完整路径没有一页讲透；② HBM / CXL 内存池化对这套层级的改写；③ `numastat` 只有定性判据，缺量化阈值。
- **空占位补齐 13→12（本轮未动）**：仍余 **12** 个 0 字节源（内存管理 3、文件系统 3、AI 2、IO 栈 1、网络 1、锁机制 1、数据结构 1）。其中内存管理那 3 条正好是上一条线程的缺口。原第 13 条「算子」已不在磁盘，manifest 留孤儿账待裁。
- **IO 栈长出「用户态旁路」第三支**：与「同步/异步」「接口位置」并列——数据面根本不进内核。缺口：`spdk_nvme` 如何绕过内核 `nvme` 的复位/超时语义；DPDK 独占核数与 NUMA 约束无量化（现可由 [[concepts/memory-interleaving]] 给一半答案）。
- **硬件层调试全景补上第四个观察平面：固件**：firmware-first 属「带内但带外于 OS」，判据换成「谁被授权去看」（`_OSC` 协商）。
- **待入库积压（两个口径，别混用）**：账本侧 **748** 条 manifest 条目无产出页（**711** `Self learn/` + **37** 非 `Self learn`；后者拆开是 12 条磁盘 0 字节、24 条非空却零产出、1 条键在磁盘已不存在）。磁盘侧 **32** 个 `.md` 未登账 / **483,228 B**——含 `物理硬件/芯片/CPLD和FPGA.md`、`物理硬件/磁盘/Raid卡缓存策略.md`（这两条在 manifest 里**连键都没有**，已实测确认）、`Self learn/ACP协议/` 6 篇、`Self learn/Agent沙箱/` 9 篇。属既有欠账，非回归。**查账提示**：manifest 的键是相对 `raw/sources/` 且**不带前缀**的，别自己加 `raw/sources/` 去查——加了就会误判「整棵树没登账」，这个坑踩过一次。

## Key Takeaways

- **红黑树的旋转与变色不是调参技巧，是 234树 分裂/借调的几何投影** ^[inferred]：红黑树是 234树（4阶B树）的二叉化表示，一个黑结点 + 其红子结点共同对应 234树 的一个多关键字结点。四个规则的投影是——父与叔伯变黑、祖父变红 = 4结点分裂；兄弟染红、父染黑 = 2结点借调。由此红黑树五条性质里的「黑高相等」等价于「234树 所有叶子在同一层」。记规则不如记这张映射表。
- **「读错误」和「处理错误」是两个不同的消费场景** ^[inferred]：前者是查表（`hostbyte → driverbyte → Sense Key → ASC/ASCQ` 四级，越往后越具体），后者是状态机（五种处置 + 四级升级复位）。合成一页会让架构页长出查表附录，所以拆成 skills + concepts 两页。
- **EH 的升级顺序是按「影响半径」排的** ^[inferred]：LUN → I_T nexus → port → HA，每一步只是把更多设备卷进复位。判据是「能不能只牺牲一个 LUN」，所以先问 `TASK_IS_AT_LUN`，不能才往上走。
- **内存层级不是设计出来的，是被位宽逼出来的** ^[inferred]：CPU 内存接口 64 bit，单颗 DRAM 只有 4/8/16 bit，所以必须并联多颗凑够位宽——那个并联单位就是 Rank。`64 / 8 = 8` 颗 x8 颗粒构成一个 64 bit Rank。每一层（Bank→Chip→Rank→DIMM→Channel）都在回答同一个问题。
- **「交织」不是一种技术，是同一抽象的四次实例化** ^[inferred]：NUMA 节点 / 通道 / Rank / Die 各有独立开关，共同含义都是「用地址的哪几个 bit 选哪条通路」；地址位自顶向下逐级下放，交织就是决定 bit 段归谁。**开关方向相反**：节点级默认关（否则所有访存都挤互联总线），其余三级默认开。
- **一致性粒度给交织粒度划了下界** ^[inferred]：MESI 只管 64B 行，所以交织粒度必须是 64B 的整数倍——否则一条 cache line 横跨两条通路，一致性协议无法维持。两个看似无关的子系统在这里硬耦合。
- **用户态驱动买到的不是「更快的内核」，是「把内核从数据面上删掉」** ^[inferred]：省掉整条中断/软中断/协议栈；代价是核被独占轮询、内核网络栈功能失效。它与设备直通**共用一个机制**——同一套三行 sysfs，区别只在接管者是用户态进程还是 VM。
- **「OS 看不见」推不出「没发生」** ^[inferred]：firmware-first 下固件可先于 OS 吞掉一条 AER，`dmesg` 一行都没有。
- **只有「等故障」的手册是不完整的** ^[inferred]：aer-inject 能按类型注入 CE/NFE/FE，价值不在复现而在**证伪自己的恢复模型**。
- **虚拟化损耗的唯一自变量是数据面过几层转发** ^[inferred]：全虚拟化 30–50% / Virtio 5–15% / VFIO <1%（原来源未给基准条件，只作量级）。
- **MoE 的代价不是「少算」，是把全局一致性交给了一个局部函数** ^[inferred]：路由只看当前 token，长程依赖上打折最狠。
- **协程是 reactor 的用户态封装，不是替代品** ^[inferred]：判据是「谁掌握调度权」——买到便宜切换，买不到并行。
- **概率性输出不能断言相等，只能校验契约** ^[inferred]：`must_not_include` 是性价比最高的字段。
- 时钟域四条：**tick 是三个子系统的公共分母**；**clocksource 报数、clockevent 报时**；**timer_list 执行在软中断，`del_timer_sync` 才等回调**；**hrtimer 换的是排序键+触发源，不是数据结构**。

## Flagged Contradictions

- **Sense Key 表缺两键**：`SCSI协议 Sense Key错误码.md` 的 Sense Key 表从 0x08 直跳 0x0a，0x09（VENDOR_SPECIFIC）与 0x0c（EQUAL）未收录；同源 0x08 `BLANK_CHECK` 的描述在原文本身即被截断（原文速查表自注「原文描述不完整」）。^[ambiguous]
- **源文笔误未静默纠正**：`SCSI错误处理 代码分析.md` 写作 `scsi_decisde_disposition`（内核真名 `scsi_decide_disposition`），页面用 blockquote 标注而非改字，以便反查原文。 ^[ambiguous]
- **FP8 精度损失同篇 1%–3% vs 0.25%** ^[ambiguous]——差一个数量级，三页保留双口径，**不要单独引用任一数字**。
- **Chatterbox**「23 种以上」vs 正文恰好 23 个；「近 100% 水印检测率」无测试条件；全篇零个 ms 级时延。 ^[ambiguous]
- **PixelRAG 两篇拼合口径差**：CLIP vs Qwen3-VL-Embedding-2B、Puppeteer vs Playwright/CDP——按第二篇具体实现引用。 ^[ambiguous]
- **LEANN 全部存储数字（97%、6GB vs 201GB、arXiv 号）均无外部验证** ^[ambiguous]——引用须带「源文宣称」。
- **时钟域代际混用**：`NO_HZ_MODE_*` / `nohz=on` 非真实配置名；hrtimer 长文未标版本却混用新旧符号。OverlayFS 的 st_ino 判据两篇口径不一。 ^[ambiguous]
- **NUMA 源文自相矛盾**：`Linux Numa架构.md` §1 一处按 4 socket × 2 node × 8 thread = 64 推算，另一处 `lscpu` 是 4 socket × **1** node × 6 core × 2 thread = 48——显然是两台机器，原文从未说明。**只取术语口径，不引具体数字**。另：`内存交织 memory interleaving.md` §3「NOC实现内存交织」是**空标题**（只有标题无正文）。 ^[ambiguous]
- **待老板裁定（10）**：① `credibility` 按目录还是按内容形态（已按目录落地：仅低可信侧写了 `credibility: low` 字段，共 **713** 条 = `Self learn/` 712 条 + 误标的 `AI Agent/向量数据库/LEANN…` 1 条；`Self learn/` 另有 **3** 条漏标——`面试经验/DeepSeek.md`、`佳琪投资.md`、`阿里云.md`；其余 **305** 条非 `Self learn` 条目**根本没有该字段**，缺省即高可信。未决的是「能否按内容覆盖」，以及「高可信是否需要显式写 `high`」）；② summary 页是否强制；③ `pcie-aer-architecture` 入链 7 仍 `supporting`（本轮实测已 **18**）；④ 单值 `source_dir` 无法表达跨树多源（本轮再添一例：`concepts/cpu-cache-coherence` 想并列两个 `物理硬件/内存/` 源）；⑤ `virtio整体介绍.md` 磁盘 15,493 B vs manifest 15,651 B，需点头才重蒸；⑥ 孤儿算子条目删还是 `archived`；⑦ SPDK 页三行 `echo` 是否加风险警示；⑧ `SCSI协议 Sense Key错误码.md` 在本次 ingest 进行中于磁盘被改（12,599→12,597 B，mtime 21:40:33）——是例行重存，还是老板当时正在编辑？已按**当前** hash 记账、已重读全文确认页面未失配，但若属编辑中途，可能下一次还得重蒸；⑨ 本轮为控 `hot.md` 体量，删掉了两条旧 Key Takeaways（「AER 的『发现』与『决策』是两个驱动角色」「两条都叫『四步演进』，跨的不是同一个边界」），需要可随时恢复；⑩ `hot.md` 现约 9 KB，远超 CLAUDE.md 规定的 ~500 字快照，是否要压缩成真正的 500 字。
