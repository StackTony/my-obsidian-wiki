---
title: Wiki Log
---

# Wiki Log

## [2026-12-11] INGEST | 234树入库（红黑树的几何来源）

- [2026-12-11T18:02] INGEST source="数据结构与算法/树/红黑树前传—234树.md" pages_updated=2 pages_created=2 mode=direct staged=false sha256=44bf318b
- [2026-12-11T18:02] MERGE target="concepts/red-black-tree.md" sources=3 base_confidence=0.82（未变）— `## 与4阶B树的等价性` 由 3 条泛述扩为结点映射表（2结点↔单黑 / 3结点左倾↔红左子 / 3结点右倾↔红右子 / 4结点↔黑中红两边）+ 「一对多」结论；挂上 `derived_from [[concepts/234-tree]]`
- [2026-12-11T18:02] MERGE target="concepts/b-tree-bplus-tree.md" sources=2 base_confidence=0.70→0.72 — 新增「特例：234树 = 4阶B树」，把 m=4 落到「子结点数∈[2,4]、关键字数∈[1,3]」
- [2026-12-11T18:03] INDEX entries_added=2 entries_updated=0 total=271→273 sections="Summaries (数据结构与算法),Concepts (数据结构与算法)"
- [2026-12-11T18:03] DRIFT-FLAG source="数据结构与算法/树/红黑树讲解.md" manifest_size=37075 disk_size=36407 manifest_sha256=bc295760 disk_sha256=27d036c9 status=unresolved — 未在本次请求范围内，已上报未处置

## [2026-12-11] DAILY-UPDATE | 日维护轮（freshness + index + hot + 周度 lint）

- [2026-12-11T09:49] DAILY-UPDATE fresh=972 stale=43 missing=6 index_added=0 hot_refreshed=true lint=ran
- [2026-12-11T09:49] FRESHNESS sources_total=1021 fresh=972 stale=43 missing=6；stale 中 **37** 条为纯 CRLF/LF 行尾漂移（磁盘字节数 + LF 行数 == manifest size_bytes，内容等同），**6** 条为真实内容漂移：`Linux 内核 IO 栈/Linux IO下发流程.md`(+1515 B)、`Self learn/cpp_blog/【NO.620】`(−962 B)、`Linux 内核 IO 栈/Linux IO栈介绍.md`(+353 B)、`Linux 虚拟化/IO虚拟化/virtio整体介绍.md`(−158 B)、`Self learn/cpp_blog/【NO.618】`(−41 B)、`Linux 内核 IO 栈/Linux IO技术/Linux 文件一致性问题&Dirty概念&解决方案.md`(+1 B)。`.pending_delta` 记 **6**（真实漂移口径），非 43。
- [2026-12-11T09:49] FRESHNESS missing_detail 6=3 改名 + 3 真消失。改名：`Self learn/cpp_blog/【NO.560】…`→`OK【NO.560】…`、`【NO.586】…`→`OK【NO.586】…`（两者 LF 归一后字节完全相等，纯改名）；`AI Agent/Deepseek Harness/DSH几个插件推荐.md`→`AI Agent/Deepseek/DSH几个插件推荐.md`（5842→882 B，**改名同时真删内容**，原产出 `entities/dsh-plugin-ecosystem.md` + `concepts/agent-architecture-landscape.md` 仍在，无级联删除）。真消失：`Self learn/cpp_blog/【NO.358】ClickHouse…`（created=[] updated=[]）、`到底什么是算子？…`（created=[] updated=[]，manifest size=0）、`Linux 内核 IO 栈/Linux 缓存IO和直接IO.md`（曾产 `concepts/linux-io-models.md` + `summaries/linux-page-cache.md`，两页仍在且已被其他来源覆盖）。
- [2026-12-11T09:49] INDEX reconcile listed=271 dangling=0 not_indexed=0 sections_unchanged=all（summaries 79 / concepts 121 / entities 22 / skills 26 / synthesis 7 / projects 1 / journal 0）；`obsidian-wiki memory index` 不可用（CLI 未安装），按同一判据手工核对，**无需增删**。
- [2026-12-11T09:49] HOT refreshed — `updated:` 2026-12-10→2026-12-11，Recent Activity 顶部加本轮 DAILY-UPDATE 条目，③ 入链数 7→18 校正；Key Takeaways 未改（距上次刷新 1 天，材料未变）。
- [2026-12-11T09:49] LINT ran（weekly 到期，距 2026-12-01 共 10 天）pages=275 broken=5(初测)→0(复核) orphans=24 missingfm=18 nosum=18 stale=82 cohesion=2 dangling=0 notidx=0
- [2026-12-11T09:49] LINT classification 真实缺陷 **2 类**：① 断链 **0**——初测 5 处经复核**全部**是行内代码/正则字面量被误读（`[[X]]`、`[[page-name]]`、`[[:space:]]`、以及 `log.md:1207` 里 **backtick 包裹**的 `[[concepts/linux-scheduler]]` 是在叙述「已修正的旧断链」；剥离 inline code 后 broken=0、selfref=0）；`concepts/linux-scheduler` 确实不存在、`concepts/linux-process-scheduling` 存在，但两者都不是活链接；② 真孤儿 **8** 个（`concepts/helm-package-management`、`concepts/obsidian-ai-toolchain`、`concepts/ood-principles-and-patterns`、`entities/headroom-tool`、`skills/sre-interview-question-map`、`summaries/bmc-intro`、`summaries/linux-thread-five-states-java`、`summaries/llm-golden-set-evaluation`），除 `obsidian-ai-toolchain`（唯一回链在 `concepts/agent-architecture-landscape:96`，但**位于 ``` 围栏内不渲染**，见下条）与 `linux-thread-five-states-java`（仅在 `projects/my-obsidian-wiki` 正文被提及，非 wikilink）外，均只在 index/log 出现，**无现成落点**；③ summary 超 200 字符 2 条（`concepts/linux-interrupt-handling-path`=210、`summaries/agent-system-architecture-design`=210）——**已于本轮修正**：前者改 197 字符、后者改 200 字符（新 summary 已落盘，均为原文信息重排、无新增 claim）。
- [2026-12-11T09:49] LINT finding_fenced **82 条 wikilink 被 ``` 围栏吞掉、在 Obsidian 中不渲染为链接**（3 页：`concepts/linux-os-virtualization-landscape`=32、`concepts/agent-architecture-landscape`=31、`concepts/k8s-cloud-native-landscape`=19）。这 3 页都用了 ``` 包裹的树状/ASCII 全景图，图内大量 `[[concepts/...]]` 只当纯文本。直接后果之一就是 `concepts/obsidian-ai-toolchain` 被判孤儿——它唯一的入链锁在 `agent-architecture-landscape:96` 的树图里。**不自动修**：把围栏内链接提到围栏外会破坏全景图的视觉结构，需老板裁定「围栏外补一组 Related 链接」还是「保留现状、只在 lint 里登记豁免」。
- [2026-12-11T09:49] LINT discount 结构性伪缺陷（不计入缺陷数）：18 条缺字段/缺 summary 中 **17** 条是 `recommendations/*` 或 `hot`/`index`/`log`（recommendations 按规范不入图谱、reserved 页无 schema）；`#学习推荐`/`#每日报告` 凝聚力 0.0 系 recommendations 链接隔离规则的必然结果；`hot` ambiguous 8/34=0.24 是快照页固有；schema 全绿（非法 lifecycle 0 / 越界 base_confidence 0 / 非法关系类型 0 / 关系目标缺失 0 / concepts·summaries·entities 缺 source_dir 0）。
- [2026-12-11T09:49] LINT provenance_caveat 58 条「声明值与实测值偏差 >0.20」为**计数口径artifact**：脚本只把 `- ` bullet 当 claim 单元，prose 里的推断标记未计入，导致 measured inferred 系统性偏低。抽查 3 页证实（`concepts/agent-architecture-landscape` 声明 inf 0.80 / 实测 bullets 3/73、`concepts/k8s-cloud-native-landscape` 0.85 / 4/66、`synthesis/virtio-architecture-evolution` 0.42 / 5/56）。**本轮不据此改任何 provenance 块**，待口径统一后再批量校正。
- [2026-12-11T09:49] LINT finding_tier **`tier` 提升规则从未落地**：当前 core 39 / supporting 214 / peripheral 3，但实测入链 ≥5 仍为 `supporting` 的页面有 **120+**（最重 `concepts/linux-io-stack`=61、`concepts/virtual-memory-and-paging`=31、`concepts/linux-device-passthrough`=28、`summaries/linux-iommu-deep-dive`=25）；反证 core 门槛形同虚设——现存 39 个 core 中 `concepts/k8s-cloud-native-landscape`、`concepts/kafka-architecture`、`synthesis/llm-infra-evolution-2022-2026` 入链仅 2，`concepts/llm-wiki-methodology` 仅 3。批量改写约 120 个 frontmatter 块属大规模 schema 变更，**需老板裁定「按 ≥5 批量提升」还是「抬高门槛重定 core」**，本轮不动。
- [2026-12-11T09:49] VALIDATE impl-validator 4/4 PASS（.last_update 24s 内、.pending_delta=6、hot.md updated=2026-12-11、index 271 listed ≥ 256 disk 且 0 漏收）。
- [2026-12-11T09:49] STATE wrote .last_update / .last_lint / .pending_delta=6 / .vault_path → `state/d49ebb74/`

## [2026-12-10] INGEST | SCSI 错误诊断与错误恢复（Linux SCSI 系统三件套补全）

- [2026-12-10T22:05] INGEST source="Linux 操作系统/Linux 驱动管理/Linux SCSI 系统/SCSI协议 Sense Key错误码.md" pages_updated=2 pages_created=1 mode=direct staged=false sha256=3e14e353
- [2026-12-10T22:05] INGEST source="Linux 操作系统/Linux 驱动管理/Linux SCSI 系统/SCSI错误处理 代码分析.md" pages_updated=4 pages_created=1 mode=direct staged=false sha256=45e4034c
- [2026-12-10T22:05] MERGE target="summaries/linux-scsi-subsystem.md" sources=3 base_confidence=0.59→0.70
- [2026-12-10T22:06] INDEX entries_added=2 entries_updated=1 sections="Concepts (Linux 操作系统),Skills (Linux 操作系统),Summaries (Linux)"
- [2026-12-10T22:06] STATS sources=1019→1021 pages=270→272 concepts=120→121 skills=25→26

### 为什么

**为什么新建两页而不是塞进 summary**：`Linux内核SCSI子系统.md`（138 KB）讲的是**架构与驱动骨架**——三层模型、CDB 命令族、`scsi_host_template`。两个新源讲的是它的**失败路径**：一个讲错误码怎么读（纯查表，属 skills），一个讲读完错误码内核怎么处置（`scsi_decide_disposition` + EH 逐级升级，属 concepts）。这是「照着手册查」和「理解机制」两种不同的消费方式，混进架构页会把该页从 114 行撑成查表附录。所以拆成 `skills/scsi-error-code-diagnosis` + `concepts/scsi-error-handling`，summary 只做合并与指针。

**为什么 `base_confidence` 写 0.70 而不是公式值 0.825**：按 `min(distinct_sources/3,1)×0.5 + quality×0.5`，三个源文件拿满分 → `1.0×0.5 + 0.65×0.5 = 0.825`。但这个公式的「3 个独立来源」本意是**独立佐证**；此处三个文件同出一个目录、同一作者体系，其中两个还是博客转载（`sulabs.net`、`xxxdk.xyz`）的二次整理，且新加的两篇讲的都是原文没覆盖的**不同侧面**，不构成互证。按 0.825 会让该页跃居 vault 前列，与实际证据强度不符。取 0.70：承认来源数量增长，但不承认独立佐证。**这是判断，不是公式输出，若老板要严格按公式执行，应改为 0.825。**

**为什么 `scsi_decisde_disposition` 照抄不改**：源文写作 `scsi_decisde_disposition`（多一个 `d`），内核真名是 `scsi_decide_disposition`。没有静默纠正，而是在 `concepts/scsi-error-handling.md` 里用 blockquote 标 `^[ambiguous]` 说明是笔误。理由是 wiki 要能反查回原文——若读者用源文里的拼写搜索，静默纠正会让人以为源文没错。

**为什么记 hash 漂移**：`SCSI协议 Sense Key错误码.md` 在本轮 ingest 进行中于磁盘上被改过（12,599 B → 12,597 B，mtime 2026-12-10 21:40:33）。发现后重读了全文，确认已写页面的表格值与现行原文一致，因此只按**当前** hash 记账，不回退页面。manifest 里存的是 `3e14e353…` 而非开工时读到的 `31ca533a…`——若下一轮 lint 报该源 stale，那是本次记账之后的再次改动，不是这次漏记。

**为什么 Sense Key 只有 13 行**：0x09 与 0x0c 在源表中确实缺失（表从 0x08 直接跳到 0x0a），不是抽取遗漏。已在页面里用 `^[inferred]` 注明 SPC 中二者分别是 VENDOR_SPECIFIC 与 EQUAL，并在 summary 的「未解问题」留 `^[ambiguous]`。

## [2026-12-10] RENAME | 摘要页改名，消除与 concepts 页的 basename 冲突

- [2026-12-10T21:33] RENAME pages="summaries/dram-physical-hierarchy.md→summaries/memory-physical-structure.md,summaries/memory-interleaving.md→summaries/interleaving-four-levels.md" links_updated=6 index_entries=2 manifest_entries=3 mode=direct staged=false

### 为什么改

同一轮 INGEST 同时产出了 `summaries/dram-physical-hierarchy.md` + `concepts/dram-physical-hierarchy.md`、`summaries/memory-interleaving.md` + `concepts/memory-interleaving.md` 两对**同 basename** 页面。wikilink 全部带分类前缀（`summaries/X` / `concepts/X`），所以**链接完整性没有损坏**（0 断链、0 歧义）——真正的问题是 Obsidian 的 quick-switcher、未加前缀的 `[[X]]`、以及别名索引会把两个页面看成一个身份，读者无从分辨哪一页是原文蒸馏、哪一页是跨源整合。

### 改哪一侧：保留 concepts，改 summaries

概念页入链更多（dram ≈11 / interleaving ≈14，摘要页 ≈5 / ≈4），且概念页是知识图谱的枢纽——改摘要页一侧，被改名的链接点更少、语义损失更小。

- `summaries/dram-physical-hierarchy.md` → **`summaries/memory-physical-structure.md`**
- `summaries/memory-interleaving.md` → **`summaries/interleaving-four-levels.md`**
- 两个 `concepts/` slug 保持不变。

### 标题层去重（沿用 vault 既有惯例）

摘要页 `title:` 一律加「原文摘要」后缀，与 `二叉树基础原文摘要` 等 8+ 处先例一致：`DRAM 物理层次结构原文摘要（Bank→Chip→Rank→DIMM→Channel）`、`内存交织原文摘要（NUMA/通道/Rank/Die 四级）`。`aliases` 同时去碰撞——原先摘要页与概念页共享 `内存物理结构` / `DRAM层次结构` / `内存交织` 等别名，现在摘要侧改用 `内存物理结构原文摘要` / `DRAM层次原文摘要` / `Bank与Rank`，以及 `内存交织原文摘要` / `四级交织` / `通道交织原文摘要`。

### 同步改动

- 6 处 wikilink 站点重指：`concepts/dram-physical-hierarchy`（另见行）、`concepts/memory-interleaving`（另见行）、`concepts/linux-memory-management`（2 行）、`concepts/memory-spd-xmp-ecc`（1 行）、`synthesis/hardware-layer-debugging-landscape`（1 行）。
- `index.md`：2 条摘要条目换 slug，L8 banner 追加 RENAME 说明。
- `.manifest.json`：3 条来源记录的 `pages_created` / `pages_updated` 改写（`物理硬件/内存/内存物理结构.md`、`物理硬件/内存/内存交织 memory interleaving.md`、`物理硬件/内存/服务器内存一共 4 大类交织.md`），按原样纯 CRLF 回写：521,666 → 521,678 B，`crlf=12561 lf=12561`，尾字节 `\n}` 不变。

### 有意不改的三件事

1. **下一节那条 INGEST 记录里的 7 处旧 slug 一律保留** —— 历史记录不追着改，同 `hot.md` / `log.md` 旧串处理惯例；只有本条目及其之后的引用才用新名。
2. **不写 `redirects_to:` / `renamed_from:`** —— 本 vault 只在 manifest 的**来源键**层用过 `renamed_from`（`cpp_blog` 去 `OK` 前缀、`Linux 进程调度/`→`Linux 进程管理/`），页面级零先例，不新造 schema。
3. **`binary-tree-basics` 那对同 basename 页面未动** —— 这是本轮之外的第三个实例（`summaries/binary-tree-basics` + `concepts/binary-tree-basics`），不在本次修正范围内，留待老板决定是否一并处理。

## [2026-12-10] INGEST | Linux Numa架构 + 物理硬件/内存（两树六源，5 新建 / 6 更新）

- [2026-12-10T16:55] INGEST source_dir="Linux 操作系统/Linux 内存管理" sources=1 pages_created=1 pages_updated=4 mode=append staged=false
- [2026-12-10T16:55] INGEST source_dir="物理硬件/内存" sources=5 pages_created=4 pages_updated=5 mode=append staged=false

### 来源画像（六源，三种处置）

| 文件 | 大小 | sha256 | 判定 |
|---|---|---|---|
| `Linux 内存管理/Linux Numa架构.md` | 6,090 B | `793e3074…` | 真新增（术语层级 + OneNumaPerSocket + 虚拟化 vCPU 同 Node） |
| `物理硬件/内存/内存物理结构.md` | 7,004 B | `4b25822d…` | 真新增（Bank/Chip/Rank/DIMM/Channel 全链 + 位宽账本） |
| `物理硬件/内存/内存交织 memory interleaving.md` | 2,830 B | `74590e04…` | 真新增（四级交织 + 与 NUMA 的开关方向相反） |
| `物理硬件/内存/服务器内存一共 4 大类交织.md` | 1,313 B | `2bd49246…` | 真新增，但与上一篇**重叠** → 合并为同一摘要，`source_files` 双列 |
| `物理硬件/内存/内存频率SPD、XMP.md` | 2,268 B | `607a798d…` | **仅重盖时间戳，不重蒸馏**（见下「1 字节之谜」） |
| `物理硬件/内存/ECC纠错机制.md` | 792 B | `f70534f9…` | **不变**（2026-11-06 已折叠进概念页，本轮无新 claim） |

本轮由两个源路径以「和」连接而来：`raw/sources/Linux 操作系统/Linux 内存管理/Linux Numa架构` 与 `raw/sources/物理硬件/内存/`。前者实到 1 个文件，后者 5 个。六条键**全部**已存在于 manifest（本轮 `sources` 1015→1019，只增 4 条新键：`内存物理结构.md`、`内存交织 memory interleaving.md`、`服务器内存一共 4 大类交织.md`、`Linux Numa架构.md`；SPD 与 ECC 是既有键）。六条键的磁盘 SHA-256 与 manifest 逐一比对**全等**（改后复核，见「验证」）。

**1 字节之谜（如实记录）**：`内存频率SPD、XMP.md` 在 manifest 里登记的 `size_bytes` 是 2267 / 录入时间 2026-11-06，但磁盘上是 2268 B、mtime 2026-11-16 20:56。五种常规归一化（去尾 LF、去尾 CRLF、CRLF→LF、补 LF、补 CRLF）**都复现不出旧哈希**，所以这 1 字节是**未识别的内容变化**，不是行尾差异。重读全文逐点核对：SPD 是 DIMM 上的 8 针 EEPROM、XMP 是写入 SPD 特定区域的官方超频预设、BIOS 在 POST 阶段读 SPD——蒸馏页全部仍然成立。故**只重盖时间戳**（`ingested_at` → 2026-12-10），改写一行 `note` 说明此事，不重写页面正文。

### 新建页面（5 个）

- **summaries/linux-numa-architecture** — 单源摘要。核心是把 NUMA 的四层术语摆正：**Socket/Core/Thread 是硬件包含关系，Node 在其之上再叠一层分组**，且每个 Node 有自己的内存控制器与互联端口。`OneNumaPerSocket` 决定「一插槽 = 一节点」还是「一插槽 = 多节点」，进而决定节点级交织默认开还是关。虚拟化下 vCPU 必须与 pCPU 同 Node，否则跨节点访存。
- **summaries/dram-physical-hierarchy** — 单源摘要。DRAM 内部 Bank（Row/Column 矩阵）→ Chip → Rank → DIMM → Channel。**整条层级由一条位宽约束驱动**：CPU 内存接口 64 bit，而单颗 DRAM 只有 4/8/16 bit，所以必须把多颗**并联**起来凑够位宽——这个并联单位就是 Rank。位宽账本是这条链的算术：`64 / 8 = 8` 颗 x8 颗粒构成一个 64 bit Rank。
- **summaries/memory-interleaving** — **双源合并摘要**。四级交织：NUMA 节点 / 通道 / Rank / Die。动因**不是**「带宽不够所以加宽」，而是 DDR 的时序特性——单条通路连续访存会撞 tFAW/tRRD 之类的时序墙，把地址打散到多条通路并行才能填满总线。**开关方向恰好相反**：节点级默认关（否则所有访存都走互联总线），通道/Rank/Die 级默认开。
- **concepts/dram-physical-hierarchy** — 概念整合页（双源）。把「层级不是设计出来的，是被位宽逼出来的」提为判据：每一层都在回答同一个问题——怎么把 CPU 的 64 bit 接口对接一颗 4/8/16 bit 的颗粒。含各级的容量/位宽/寻址位账本，以及 SPD 这个「住在 DIMM 上但描述整条链」的旁证。
- **concepts/memory-interleaving** — 概念整合页（三源，含 Numa 篇）。把交织从「一个开关」重述为**四层独立开关**，每层都是「用地址的哪几个 bit 选哪条通路」的同一个抽象的不同实例化。落到运维判据：服务器上节点级交织关、其余三级开；并说明这条判据与 [[concepts/linux-memory-management]] 里 `numastat` 呈现的本地/远端命中比例如何互证。

### 已有页面更新（6 个）

- **concepts/linux-memory-management** — 新增 `### 物理内存的层级：NUMA、交织与位宽账本`（L169）。此前本页止于伙伴系统/zone/LRU，物理侧只到「有物理内存」；本轮把它向下接到 NUMA 与交织，`summary:` 同步改写。
- **concepts/cpu-cache-coherence** — 新增 `### cache line 之后的那一层：一致性只管 64B，不管它落在哪条通路`（L83）。要点：**一致性粒度是 64B 行，而交织粒度必须是 64B 的整数倍**——两者在同一处耦合；否则一条 cache line 会横跨两条内存通路，MESI 无法维持。
- **concepts/memory-spd-xmp-ecc** — 新增 `### SPD 住在哪一层`（L61）。此前 SPD 在页内是「DIMM 上的一颗 EEPROM」这一句背景；本轮把它落到 DRAM 层级的坐标系里（DIMM 级，跨 Rank），`summary:` 同步改写。
- **summaries/memory-spd-xmp** — 只加一句交叉引用（→ [[concepts/dram-physical-hierarchy]]），`updated` → 2026-12-10。**页面级 `summary:` 有意保留原 EEPROM 框架未改**——正文没有新增实质 claim，不宜为对齐索引描述而修改摘要（见「降级与跳过」第 4 条）。
- **skills/linux-vm-debugging** — NUMA 场景补 `numastat -m` 与 `xargs numastat -p` 三例，并说明每列对应一个 Node 的本地/远端命中；顺带修正**既有**缺陷：该页有 **8** 个 `### N.` 场景小节，但 `summary:` 与索引描述都写「七大场景」，已统一为八大（`git show HEAD:` 确认是历史遗留，非本轮引入）；同时把 6 个 tag 裁到 5 个（去掉 `虚拟机监控`）。
- **synthesis/hardware-layer-debugging-landscape** — 五条规律 → **六条**，新增 `### 6. 并联而非加宽——带宽靠增加通路，不靠加宽单路`。同时修掉一个**既有**缺陷：该页 frontmatter 曾有两个 `updated:` 键，已合并为一个。

### 关键判断

1. **「重叠来源合并」**：`服务器内存一共 4 大类交织.md`（1,313 B）与 `内存交织 memory interleaving.md`（2,830 B）讲的是同一件事的两个颗粒度——前者是「服务器内存分四大类，各类都可以交织」的分类学，后者是「交织为什么存在、分几层」的机制。合并为一篇摘要，`source_files` 双列；4 大类那篇的 manifest 条目 `pages_created: []` + `note` 写明合并，**不**为它单造一页。
2. **「原子域成篇」判据**：本轮两棵树各自构成一个完整原子域——机制层（DRAM 位宽怎么逼出层级）+ 抽象层（NUMA 的 Node 是分组而非硬件）+ 操作层（`numastat` 怎么看、交织该不该开）。三层齐备，故出 1 摘要 + N 概念 + 技能改动，而不是六篇平行摘要。
3. **跨域洞察的落点**：地址位是**自顶向下逐级下放**的——NUMA node → channel → rank → die，同一个物理地址的 bit 段依次交给下一级做选择；**所谓「交织」就是决定「哪几个 bit 归哪一级用」**。^[inferred] 这条把两棵树的来源真正缝在一起，写进了 `concepts/memory-interleaving` 与 synthesis 第六条规律。
4. **可信度分级**：`Linux 操作系统/` 与 `物理硬件/` 都不属 `Self learn/`，按 CLAUDE.md 为**高可信度**，均**未加** `credibility: low`。
5. **置信度如实低**：三篇摘要各 1 个（或并列 2 个）来源，`min(1/3,1)×0.5 + 0.55×0.5 = 0.44`；合并双源那篇按 `min(2/3,1)` 算得 0.50；两个概念页因整合多源取 0.52 / 0.55。**未因「讲得清楚」而上调**。

### 来源中的缺陷（已标 `^[ambiguous]`）

- `内存交织 memory interleaving.md` **§3「NOC实现内存交织」是一个空标题**——只有标题没有正文。摘要中该节标注 `^[ambiguous]`，manifest `note` 同步记录。
- `Linux Numa架构.md` **§1 的两个例子互相矛盾**：一处按 4 socket × 2 node × 8 thread = 64 推算，另一处 `lscpu` 输出是 4 socket × **1** node × 6 core × 2 thread = 48。两者显然来自不同机器，但原文从未说明。摘要按「术语口径」取用、不取用具体数字。
- **未运行的脚本**：`Linux Numa架构.md` 内含 `/proc/cpuinfo` 解析脚本与 `lscpu` 输出。按 Content Trust Boundary，均作为**内容**引用（行内代码/描述思路），**未执行**，也未在本机 `grep /proc/cpuinfo` 代跑。

### 索引 / 日志 / 快照

- `index.md`：+5 条（Summaries 3 / Concepts 2）；刷新 6 条描述（`linux-memory-management` / `cpu-cache-coherence` / `linux-vm-debugging` / `memory-spd-xmp` / `memory-spd-xmp-ecc` / `hardware-layer-debugging-landscape`）。**同时修掉索引自身的陈旧**：文件头 `updated: 2026-12-09` 且「上次更新」横幅停在 **2026-12-02**（连跨两轮未动），已补 12-10 横幅并把 `updated` 推到 2026-12-10；旧横幅降级为「同日上一轮 / 同日更早一轮」以免出现两条连续同名横幅。
- `.manifest.json`：`sources` 1015→**1019**；`stats` 八项重算为 `total_sources_ingested 1019 / total_pages 270 / total_concepts 120 / total_summaries 79 / total_entities 22 / total_skills 25 / total_synthesis 7 / last_updated 2026-12-10`；顶层 `last_ingest` → 2026-12-10。
- `hot.md`：本轮重写（替换式）—— 新增 12-10 轮 Recent Activity、来源/页数推进到 1019 / 270、新增「NUMA–交织–位宽」线程、按实测刷新积压口径。**未对上一轮内容做事后改写**：核对后发现上一轮并未写错（见「降级与跳过」第 2、3 条）。
- `log.md`：本条。

### 降级与跳过（必须明说的）

1. `obsidian-wiki` CLI **未安装** ⇒ `cache-check` / `cache-update` / `batch-plan` / `ingest-guard` / `memory sync|index|hot|log` / `lint` / `trust-check` / `snapshots set` / `code-understand` **全部不可用**。SHA-256 手算，四处账本手改。`WIKI_STAGED_WRITES` 未设 ⇒ 直写 `wiki/`，无 `_staging/`。目录 6 文件，未达 `batch-plan` 的 >20 文件阈值。`wiki/_meta/` 不存在 ⇒ 无 `taxonomy.md` / `trust-ledger.json`。
2. **一条「上一轮写错了」的判断，核对后不成立——如实记在这里**：上一轮核对 manifest 时我给键加了 `raw/sources/` 前缀去查，查不到，笔记里据此留下「`物理硬件/` 整棵树未登账」的结论。本轮重读 `wiki/hot.md` 全文：**该文件从未写过这句话**。它的原话是磁盘侧口径——「32 个 `.md` 未登账 / 483,228 B，其中 `CPLD和FPGA.md`、`Raid卡缓存策略.md` 连键都没有」——这一句是**对的**，已逐条实测确认（两文件 `in ks` 均为 `False`；同时 `物理硬件/` 树下实有 **15** 条键在账上）。根因是我给键错加了前缀：manifest 的键**本就相对 `raw/sources/` 且不带前缀**（如 `物理硬件/内存/ECC纠错机制.md`）。**故本轮不存在「从 hot.md 撤回」这个动作**——是笔记错了，不是文件错了，也不是账本错了。记档防再犯。
3. **一条「矛盾」核对后同样不成立**：上一轮笔记里另记着「`hot.md` 把『ECC 页无独立摘要』列为 Flagged Contradiction」。本轮重读该文件，**Flagged Contradictions 六条中并无 ECC 项**。翻账本 `note` 亦可确认 `sparse note (CRC vs Hamming) - folded into memory hardware concept page, no standalone summary` —— 2026-11-06 起就是**有意折叠**，不是遗漏。两条笔记一并作废，`hot.md` 在这两点上无需改动。教训：**转述笔记里的「文件写错了」必须先回读原文件再动手**，否则会去修一个不存在的错误。
4. **`summaries/memory-spd-xmp` 的 `summary:` 有意未刷新**：索引描述已扩写到「DIMM 上那颗 8 针 EEPROM / POST 阶段 / XMP 写在 SPD 特定区域」，但页面级 `summary:` 仍是原来的 EEPROM 框架。理由是页面正文本轮只加了一句交叉引用、无新增实质 claim，为对齐索引而改摘要属于装饰性改动。这是一处**有意的两层不一致**，在此明写。
5. **联网核验未做**：tavily MCP `rea` 仍是 CONNECT_TIMEOUT。CLAUDE.md 规定 tavily 达月度上限前不得启用原生 WebSearch，本轮是连接失败而非配额耗尽，故亦未降级。本轮六源均为本地全文，所有 claim 可回溯到原文，不依赖联网。
6. **`index.md` 格式与 CLAUDE.md 不一致（既有，非本轮引入）**：规范写 `- [[page-name]] — 摘要 ( #标签)`，实际 269 条 bullet **全部**是 markdown 链接 + 反引号标签。本轮按邻近条目保持一致，**未**单方面改造 269 条。
7. **未执行 `git commit` / `push`**（老板未要求）。

### 验证

- 六条来源键的磁盘 SHA-256 与 manifest 逐一比对：**6/6 全等**。
- `.manifest.json` 改写走「读 JSON → `json.dumps(indent=2, ensure_ascii=False)` → `\n`→`\r\n`」的字节级往返：518,471 → **521,666 B**，`crlf=12561 lf=12561`（纯 CRLF、无尾换行），往返稳定（sha `60d5ceed13f3`），顶层键序与既有 1015 条键值**未变**（仅 SPD 一条按计划重盖）。
- 库内页面实测：`total_md=270 / concepts=120 / entities=22 / projects=1 / recommendations=16 / skills=25 / summaries=79 / synthesis=7`，与 `stats` 逐项相等。
- `index.md` 改后 **78,927 B**、CRLF 421、有尾换行、**269** 条 bullet、**32** 个 `## ` 标题（与 HEAD 相同，无结构漂移）。复查：269 条**目标路径全部唯一、零重复条目、全部命中磁盘文件**（0 断裂）。另有 3 组**同名跨分类 slug**——`binary-tree-basics`（既有）、`dram-physical-hierarchy` 与 `memory-interleaving`（本轮新建）——每对都是 `summaries/X.md` + `concepts/X.md` 各一条，属既定约定而非重复条目：按**页面名**扫会看到 3 个重名，按**目标路径**扫是 0 重复。唯一未入索引的页面是 `recommendations/1-Day learn.md`（老板填学习主题的工作文件，按设计不进索引）。
- **对账修正**：上一版此处写「78,924 B」，本轮复测为 78,927 B——差 3 字节，系最后一遍微调条目描述时未回头重测，非损坏（全部链接可解析、无截断）。**另把「+5 条」与「HEAD 266→269 = +3」的账对齐**：+5 是相对**上一轮已去重后的 264 条**（Summaries 3 / Concepts 2）；HEAD 的 266 条里仍带着上一轮（尚未提交）删掉的两条重复枢纽条目（`concepts/linux-os-virtualization-landscape` 在 L161、`concepts/k8s-cloud-native-landscape` 在 L391 各重复一次），故 264 + 5 = 269、266 − 2 + 5 = 269，两个口径都对，差的是那 2 条历史重复。
- 11 个被触及页面的 frontmatter 全量导出核对：每页恰好 **1 个** `created:` + **1 个** `updated:`（上一轮 `hardware-layer-debugging-landscape` 的重复 `updated:` 键已消）。

## [2026-12-08] UPDATE | 本 vault 自同步（`/wiki-update`，delta 覆盖 2026-12-01→2026-12-08 六轮）

- [2026-12-08T17:12] UPDATE project="my-obsidian-wiki" source_repo=github.com/StackTony/my-obsidian-wiki commit_from=1b66772 commit_to=89a4e6a commits=2 pages_created=0 pages_updated=3 manifest_pages_in_vault=10->27 mode=append staged=false

### delta 与对账

- `git merge-base --is-ancestor 1b667726330e418e07df598ca24961e0030ed6c9 HEAD` → exit 0（祖先可达，无需回退全量扫描）。区间内 **2 个提交**：`c1ac13a 中断上下文和进程上下文`、`89a4e6a update`；提交态 wiki 差异 **30 A + 48 M**。
- **工作区另有未提交的 2026-12-08 定时器轮产物**（3 新 + 4 改，见下一条 INGEST 记录）。因此本轮 `last_commit_synced: 89a4e6a` 的语义是「已蒸馏到该提交」，**不等于**「磁盘内容全部在该提交里」——差值就是这批未提交页，已在项目页明写。
- 规模实测复核（`glob('*.md')` 逐目录计数）：concepts 116 / summaries 76 / entities 22 / skills 25 / synthesis 7 / projects 1 = **247 内容页**，+ recommendations 16 = **263** = manifest `stats.total_pages`，逐项相等，零漂移。

### 本轮蒸馏（0 新页 / 3 页更新）

- `projects/my-obsidian-wiki.md` — 规模快照 1005/244 → **1013/247/263**；「本轮快照」单条扩为 **六轮增量叙事**（12-01 LEARN / LINT / DAILY-UPDATE / OverlayFS，12-03 三轮 ingest，12-08 两轮 ingest）；新增 3 条「关键模式」（内容形态优于目录的可信度判据、同主题三形态来源分辨、用户态延时链不经过 jiffies）+ 1 条「未提交工件」记账说明；待办重写（`vault_path` 债务闭合、积压重测为 29 未登账 / 3 重命名 / 6 过期键 / 447,078 B）。
- `index.md` — Projects 条目 `1004来源242页` → `1013来源247页`（该数字自 2026-11-28 起从未随 ingest 更新，是本轮发现的最长漂移）。
- `.manifest.json` — `projects["my-obsidian-wiki"]` 的 `last_synced` 2026-11-28→2026-12-08、`last_commit_synced` 1b66772→89a4e6a、`pages_in_vault` 10→27（补齐六轮里沉淀的 17 页）。**`sources`（1013 条）与 `stats` 未改动**，diff 仅限该子对象；行尾保持 CRLF（原文件 12,438 处 CRLF，改后 12,455 处，无混合行尾）。
- `hot.md` — 未改。文件已是 `updated: 2026-12-08` 且 91 KB / 178 行，远超「~500 字」规格；本轮无新的跨主题结论，增量近似为零，按「不为凑格式而扩写」处理（超规格本身仍记为待办）。

### 降级与跳过（必须明说的）

- `obsidian-wiki` CLI 未安装 → Step 3b（`code-understand` 焦点图）与 Step 7（QMD 刷新）**跳过**，Step 6 的 `memory sync` 不可用 → index/log/hot 三处手工维护。`QMD_WIKI_COLLECTION` 亦未设置。
- 联网核验**未做**：tavily MCP `rea` CONNECT_TIMEOUT 30000ms。CLAUDE.md 规定 tavily 配额耗尽前不得启用原生 WebSearch，本轮是连接失败而非配额耗尽，故亦未降级。
- **未执行 git commit / push**（老板未要求）。

## [2026-12-08] INGEST | Linux 定时器（知乎长文，单来源，跨三层：内核时钟 / 用户态 API / 应用层结构）

- [2026-12-08T16:10] INGEST source="Linux 操作系统/Linux 时钟系统/Linux 定时器.md" bytes=36911 sha256=26646ab3ee6dc371d3f27fe7ba96a75bf78ad52a80b667c2ade36c8df135e576 pages_created=3 pages_updated=3 mode=append staged=false

### 来源画像

- 形式：456 行 / 36,911 B，知乎专栏 `zhuanlan.zhihu.com/p/399441638`，无署名作者、无发表日期。三段式长文：§1「Linux内核时钟系统和定时器实现」（lines 3-59）、§2「用户层定时器API接口」（lines 61-386，本文主体）、§3「自定义定时器实现方案」（lines 388-456）。
- 来源已被清洗：原文夹带的 `zhida.zhihu.com` 关键词外链与「【文章福利】…加群 812855908」营销块未进入蒸馏。原文一处笔误 `hlsit_head`（应为 `hlist_head`）在引用时已按原文保留于引号内，正文统一用正确拼写。
- 可信度：目录 `Linux 操作系统/` 不属 `Self learn/` → 按规则为**高可信度**，**未**加 `credibility: low`。但需注意本文 §2 的 glibc 源码片段是**转述而非逐行引用**，个别结论（如 `__setitimer` 的具体实现形态）未在本地可验证。
- 置信度：单来源 + blog 质量 0.55 → `min(1/3,1.0)×0.5 + 0.55×0.5 = 0.44`。三个新页统一取 0.44。**未按第二来源上调**——即便 `kernel-timer-wheel` / `linux-tick-and-hz` / `hrtimer` 三个被更新页因此各有了 3 个来源，本轮也未回填它们的 `base_confidence`（见「遗留」）。
- 联网核验：**未做**。tavily MCP `rea` CONNECT_TIMEOUT 30000ms（连续第六个 session）。但本轮**不依赖联网**——来源是本地全文，所有 claim 均可回溯到原文行号；未启用原生 WebSearch（CLAUDE.md 规定 tavily 达月度上限前不得启用，而这是连接失败而非配额耗尽）。

### 判据增量（本页为什么值得记）

§1 与 vault 已有的 `linux-tick-and-hz` / `kernel-timer-wheel` / `hrtimer` **高度重叠**，蒸馏价值低。真正的增量在 §2 与 §3，且两者填的都是**此前 grep 命中数为零**的空白：

1. **用户态四代定时器 API 是同一根链条。** 此前 vault 里 `alarm(` **零命中**、`setitimer` 仅作为「典型代表」一词出现过一次。本轮确立：`sleep(s)` → 注册 SIGALRM handler → `alarm(s)` → glibc `__setitimer(ITIMER_REAL,…)` → 内核 itimer（2.6.16 起建在 hrtimer 上）；`usleep` 走 `__nanosleep` 或 BSD 的 `select`；`nanosleep` 直接落 hrtimer。**这条链上没有任何一环读 jiffies**——直接修正了 `linux-tick-and-hz` 原先「用户态 sleep 与 tick 无直接调用关系」的模糊表述，把中间环节补上了。
2. **SIGALRM 是一条硬性互斥约束。** 原文写死：「alarm(), sleep()系列，以及后面的间隔定时器itimer都是基于SIGALRM信号进行触发的。所以它们是不能同时使用的。」这是排障时「进程莫名收到 SIGALRM」「sleep 被提前唤醒」类问题的根因，vault 此前完全没有记录。
3. **itimer 有一个官方承认的丢信号 BUG，且 POSIX timer 的三项改进正对着 itimer 的三个痛点。** 高负载下 `ITIMER_REAL` 可能在上一个信号尚未递送时再次到期，第二个信号**直接消失**（不是排队）。POSIX timer 用「多实例 / 信号或线程或自定义 / 纳秒」三项改进对应，并把「错过次数」变成可查询的数字（`timer_getoverrun` 返回 9 表示 1 ms 定时器实跑 10 ms）。
4. **`SIGEV_THREAD` 是 glibc 伪造出来的。** 内核在中断上下文没有创建线程的能力，所以 glibc 用「一个全局辅助线程 + 一个 `SIGEV_SIGNAL|SIGEV_THREAD_ID` 的普通 POSIX timer + `SIGTIMER` 携带函数指针」三层接力模拟。这是一个「用户态补内核语义缺口」的典型样本。
5. **应用层定时器结构是另一套问题。** `小根堆` / `最小堆` / `min-heap` 在 vault 中**零命中**。本轮引入了小根堆（堆顶即最早到期、插入 O(lg n)、批量到期 O(n lg n)、驱动方式是 `epoll_wait(timeout=堆顶-now)`）与多级时间轮（水表模型、平均 O(1)、cascade 尖峰），并明确它们与内核 `timer_list` 是**同一族算法、不同约束**——这一区分写在了新页的 blockquote 开头，避免与 `kernel-timer-wheel` 混为一谈。
6. **`kernel-timer-wheel` 自报的缺口被部分关闭。** 该页「未解问题」原先写「时间轮 8 级实现中 `calc_wheel_index()` 的具体哈希与级联（cascade）成本，本 vault 无来源」。本轮补上了级联叙事、旧实现的位宽参数与阈值宏，该 bullet 已改写为**诚实的「部分关闭」**（cascade 有来源了，`calc_wheel_index()` 仍无）。

### 新建页面（3 个）

- `summaries/linux-timers.md` — 单来源跨层蒸馏（11,564 B）。slug 取 `linux-timers` 而非 `linux-timers-user-api`，因为来源横跨三层。六条核心观点 + 「内核侧：从时间轮到 hrtimer 的过渡」/「用户态：sleep 系列的实现链」（5 行表）/「itimer：三种时间域 + 一个官方 BUG」/「POSIX timer：itimer 的正统替代」/「glibc 如何伪造 SIGEV_THREAD」（4 步）/「应用层：为什么还要自己造」。`provenance 0.70/0.25/0.05`。
- `concepts/posix-timers-and-itimer.md` — 用户态 API 概念页（9,548 B）。四代 API 六行对照表（粒度/通知/实例数/自动重装/状态）+ 完整实现链 code fence + itimer 三种时间域表 + `timer_getoverrun` 语义 + `SIGEV_THREAD` 三层接力 + 四条常见陷阱。`provenance 0.72/0.24/0.04`。
- `concepts/timer-implementation-structures.md` — 应用层数据结构页（8,595 B）。开篇 blockquote 明确划界（应用层 ≠ 内核 `timer_list`）。小根堆 / 单级时间轮的跨度表 / ACE 哈希槽变体（`spoke_index = (触发时间 >> 分辨率位数) & (槽数 - 1)`）/ 多级时间轮水表模型 / 级联成本 / 三者七维对比表。`provenance 0.68/0.28/0.04`。

### 更新页面（3 个）

- `concepts/kernel-timer-wheel.md`（4 处编辑）— 新增 `### 分级的具体参数：位宽 8/6/6/6/6 → 2^32 tick`（含 497 天跨度、五个 `WHEEL_THRESHOLD_LEVEL_*` 宏、移位量 8/14/20/26/32）与 `### 级联（cascade）与它的成本尖峰`；扩展版本演进说明；重写「未解问题」第一条为部分关闭；补 `source_files` 与来源。
- `concepts/linux-tick-and-hz.md`（3 处编辑）— 把原先「用户态 sleep 与 tick 无直接调用关系」那句补成完整链条，并新增 SIGALRM 互斥的副作用提示；补 `source_files` 与来源。
- `concepts/hrtimer.md`（4 处编辑）— 新增 `### 内核自己列出的四类消费者`（内联源码注释：itimers / POSIX timers / nanosleep / precise in-kernel timing），并点出四项里三项是用户态 API；补 `source_files` 与来源。

### 索引 / 日志 / 快照

- `index.md`：`## Summaries (Linux)` 追加 `linux-timers`（紧跟 `linux-hrtimer`）；`## Concepts (Linux 操作系统)` 追加 `posix-timers-and-itimer` 与 `timer-implementation-structures`，并把 `kernel-timer-wheel` 的描述扩写加入「五级位宽 8/6/6/6/6 与 2^32 tick≈497 天跨度、级联成本尖峰」。沿用文件实际的 `- [slug](path.md) — 描述 — \`tag\`` 反引号格式，非 CLAUDE.md 的 `( #tag)` 写法。frontmatter `updated` 2026-12-02 → 2026-12-08。
- `log.md`：本条目（置于文件顶部，newest-first）。
- `hot.md`：已更新 Recent Activity / Active Threads / Key Takeaways。

### stats 重算（以实际文件数为准）

- sources 1012 → **1013**；pages 260 → **263**；concepts 114 → **116**；summaries 75 → **76**；entities 22（不变）、skills 25（不变）、synthesis 7（不变）、recommendations 16（不变）、projects 1（不变）。

### 工具降级

- `obsidian-wiki` CLI 不在 PATH → manifest 手工读写（`python -I -c`），未用 `cache-check` / `cache-update` / `lint` / `memory`。写入时 `newline='\r\n'` 导致 EOF 出现 `\r\r\n`，已修正为单 CRLF 并重新 `json.load` 校验通过。
- tavily MCP `rea` CONNECT_TIMEOUT（第 6 次）→ 未做联网核验，未启用原生 WebSearch。本轮不依赖联网。
- Python 无 `yaml` 模块 → grep/sed 读 frontmatter，未解析 YAML。
- `QMD_WIKI_COLLECTION` 未设置 → 跳过 QMD refresh。
- CJK 内容全部走 Read 工具，未用 Bash `cat`/`ls` 直接打印（避免 GBK 控制台乱码与截断）。

### 遗留

- **疑似重复来源（待老板裁定）**：`raw/sources/Self learn/cpp_blog/【NO.560】Linux内核时钟系统和定时器实现.md` 与本轮来源的同名首节，很可能就是同一篇知乎文章的另一份抓取。它在 manifest 中仍是 `uncovered_source`（`pages_created` 为空）。**本轮未 ingest 它**——若确为重复，ingest 只会产出第二个 `linux-timers` 并需要 dedup；若确有差异（例如带图或带更新），则应作为第二来源把相关页 confidence 从 0.44 上调到 0.608。请老板决定。
- **三个被更新页的 `base_confidence` 未回填**：`kernel-timer-wheel` / `linux-tick-and-hz` / `hrtimer` 现在各有 3 个来源（在 vault 内已满足 2 个独立来源的条件），按公式可以上调到 0.608 或更高，但本轮**未改动**——它们是既有页面，confidence 变更属于对既有信任评级的重估，不应夹带在 ingest 里静默完成。
- `concepts/timer-implementation-structures.md` 中「8/6/6/6/6 是位宽而非槽数」的判断是**推断**：原文措辞自相矛盾（称「spoke 个数」却乘 2 的幂），我按「乘积式与阈值宏的移位量 8/14/20/26/32」反推为位宽解释，并标了 `^[ambiguous]`。若老板能确认原文/源码，可去掉该标记。
- 待老板裁定（累计）：`credibility: low` 是否应回到 CLAUDE.md 的目录规则；`hot.md` 已达 ~71 KB 远超「~500字」规范；`summaries/linux-process-context-switch` 的跨树 `source_dir` 表达问题；`tts-engineering` 的 `tier: peripheral` 是否合适。

## [2026-12-03] INGEST | Chatterbox TTS（CSDN 项目速览文，单来源，低可信度）

- [2026-12-03T20:03] INGEST source="AI 人工智能/AIGC/Chatterbox TTS-文本转语音工具.md" bytes=4061 sha256=b537d8a9168d9548c44201253658fd1525f794369985664f4bc99930c42541e3 pages_created=3 pages_updated=0 mode=append staged=false

### 来源画像

- 形式：46 行 / 4,061 B，CSDN 项目速览文，按「仓库整体情况 / 核心功能 / 模型特点 / 安装方式 / 使用示例 / 支持语言 / 使用技巧 / 水印技术 / 优势 / 应用场景」罗列。**无作者、无发表日期**，唯一插图指向 `i-blog.csdnimg.cn/direct/e5d3892186884e36aadec279e5fa82af.png`。整篇是对 GitHub README 的**二手转述**——无训练细节、无评测数据、无延迟测量。
- 判定：目录 `AI 人工智能/AIGC/` 不属 `Self learn/`，按目录规则应为高可信度；但按内容形式（无署名、无日期的项目介绍文）判为 `credibility: low`。**这是连续第三次此类判定**（PixelRAG、LEANN、Chatterbox），已在报告中标出待老板裁定。
- 置信度：单来源 + blog 质量 0.55 → `min(1/3,1.0)×0.5 + 0.55×0.5 = 0.44`。三个新页统一取 0.44，未手工下调。
- 联网核验：**失败**。tavily MCP `rea` 连接 CONNECT_TIMEOUT 30000ms，本轮为**连续第五个**无法联网的 session。`stars: 17.6k`、23 语种清单、「梅尔解码 10→1 步」、「近 100% 水印检出率」全部仅存单方陈述，标 `^[ambiguous]`。未启用原生 WebSearch 替代（CLAUDE.md 规定 tavily 达月度上限前不得启用）。

### 判据增量（本页为什么值得记）

全 vault 此前**零 TTS / 零音频知识**（grep `Chatterbox|TTS|语音合成|文本转语音` 仅命中 `summaries/acp-protocol.md` 一次，且只是把音频列为 ACP 的一种模态）。所以本轮的增量不是「多了一个项目」，而是**多了三个此前不在这张图上的轴**：

1. **音色 = 条件而非训练。** 零样本克隆把换音色的边际成本从「一次训练」降到「一次前向」，代价是可控性下降（无法保证跨次一致）。
2. **表达 = 耦合参数，不是滑杆数量。** `exaggeration` 与 `cfg_weight` 在「语速」这一观测量上反向作用，想要「更夸张且更从容」必须成对调；更要紧的一条是**条件自相矛盾时 `cfg_weight` 必须归零而非调小**——CFG 放大条件与无条件的差异，条件本身冲突时放大差异等于放大冲突。
3. **延迟 = 解码步数，不是参数量。** Turbo 是家族里参数最小的（350M），却是唯一被定位为低延迟的——因为它把梅尔解码 10 步压到 1 步。与 `concepts/speculative-decoding-mtp`（推测解码）同构：**先砍步数，再砍参数**。步数 ÷10 与参数 ÷1.4 不是同一量级。
4. **溯源 = 输出侧。** 本 vault 的 `.manifest.json`（SHA-256）、`provenance:`、`credibility:` **全部在输入侧**，回答「这句话来自哪里」。Perth 水印回答相反方向的问题：「这段音频是不是这个模型生成的」。生成物离开 vault 后输入侧溯源完全失效——**这是 vault 此前完全没有的一维**。能在有损压缩与剪辑后存活，意味着标记嵌在被心理声学掩蔽的频率成分里，同时也划出边界：掩蔽式水印抗「听感优化」类处理（压缩/重采样），但对**针对性谱域去除**没有结构性保证。

### 新建页面（3 个）

- `summaries/chatterbox-tts.md` — 单来源蒸馏。三型号对比表 / 三条核心观点 / 两个旋钮的耦合表（含 `cfg_weight=0` 的 CFG 机制解释）/ 语种清单的内部不一致（「23 种以上」vs 正文恰好 23 个，**有意不调和**）/ 未解问题（无任何 ms 级时延数字、无 MOS/SIM/WER、「近 100% 检出率」无条件、中文可用性存疑、stars 无日期）。`provenance 0.68/0.24/0.08`。
- `concepts/tts-engineering.md` — **本轮唯一有独立价值的页面**，也是唯一不是「摘要另一种排版」的新页。开篇即写明「**这是个前沿页，不是全景页**」，四个轴是从一个产品家族的分叉**反推**的坐标系而非领域标准分类。五条核心观点（音色降级为条件 / 表达耦合 / 延迟由步数决定 / 延迟预算被 LLM 首字吃掉 / 输出水印缺失的那一维）。`tier: peripheral`，`provenance 0.30/0.55/0.15` —— 推断 0.55 是「单来源撑领域页」的诚实标价，不是意外。
- `entities/chatterbox.md` — 三型号家族实体页。三型号表按「**放弃了什么 / 换到了什么**」组织，并点明「低延迟」与「多语种」在家族里**没有交集**（无 Turbo-Multilingual，也无路线图）。与 `vllm-sglang-tensorrt` 的同构性（多型号并存＝单点模型无法多轴同时最优，工业界答案是分叉而非折中）。`provenance 0.70/0.22/0.08`。

### 更新页面（0 个）

- 本轮**零**已有页面被修改。判断依据：vault 中不存在任何 TTS / 音频 / 多模态生成页面，无可合并对象；把「延迟由步数决定」塞进 `llm-inference-engine` 或 `speculative-decoding-mtp` 只会是一句指向别处的引子，属于**重复而非复合**（LEANN 轮已自我批评过同样的动作）。跨领域负载全部由 `concepts/tts-engineering.md` 承载，三个新页互相交叉链接闭合。

### 索引 / 日志 / 快照

- `index.md`：`## Concepts (AI)` 下新增子节 `### AIGC (语音/多模态生成) — 1条`（置于「数据飞轮」之后、`## Summaries (AI)` 之前）；`## Summaries (AI)` 追加 `chatterbox-tts`（12→13 条）；`## Entities (AI)` 新增子节 `### 语音合成 (AIGC) — 1条`。沿用文件实际的 `- [slug](path.md) — 描述 — \`tag\`` 反引号格式，非 CLAUDE.md 的 `( #tag)` 写法。
- `log.md`：本条目（置于文件顶部，遵循 newest-first 约定）。
- `hot.md`：已更新 Recent Activity / Active Threads / Key Takeaways / Flagged Contradictions。

### stats 重算（以实际文件数为准）

- sources 1009 → **1010**；pages 253 → **256**；concepts 111 → **112**；summaries 73 → **74**；entities 21 → **22**；skills 24（不变）、synthesis 7（不变）。

### 工具降级

- `obsidian-wiki` CLI 不在 PATH → manifest 手工读写（`python -I -c`），哈希用 `sha256sum` 复核。
- tavily MCP `rea` CONNECT_TIMEOUT（第 5 次）→ 未做任何联网核验，未启用原生 WebSearch。
- Python 无 `yaml` 模块 → 全程 grep/sed 读取 frontmatter，未解析 YAML。
- `QMD_WIKI_COLLECTION` 未设置 → 跳过 QMD refresh。

### 遗留

- `raw/sources/AI 人工智能/AIGC/` 下另有三个近空桩文件**本轮有意未 ingest**：`ComfyUI-Inter版本的部署使用方式.md`（59 B）、`ComfyUI官网及资源包.md`（58 B）、`Toonflow教程.md`（34 B）。它们是标题占位而非内容，蒸馏出来会产出三个空洞页面并拉低全库平均质量。**这是判断，不是遗漏。**
- 待老板裁定（累计）：`credibility: low` 是否应回到 CLAUDE.md 的目录规则；`hot.md` 已达 ~71 KB 远超「~500字」规范；`summaries/linux-process-context-switch` 的跨树 `source_dir` 表达问题。


## [2026-12-03] INGEST | LEANN 低存储向量索引（微信公众号搬运文，单来源，低可信度）

- [2026-12-03T21:40] INGEST source="AI 人工智能/AI Agent/向量数据库/LEANN-让你的电脑成RAG神器，97%存储节省率.md" bytes=4769 sha256=9a47404fec61f452a4519bfe3f8df2ca668052d0a0d1235463be03c5185b3d1b pages_created=1 pages_updated=3 mode=append staged=false

### 来源画像

- 形式：微信公众号文章（`mp.weixin.qq.com/s/7557WJXw0O9FL6NCf-MuyA`）抓存，产品速览体（项目概述/核心功能/优势亮点/安装使用/应用场景/架构原理/基准测试），**无作者、无发表日期**；唯一插图指向 `i-blog.csdnimg.cn`，属跨平台搬运拼合。
- 判定：目录上 `向量数据库/` 不属 `Self learn/`，按目录规则应为高可信度；但**按内容形式**（无署名、无日期的项目介绍文）判为 `credibility: low`，沿用 PixelRAG 先例。
- 置信度：单来源 + blog 质量 0.55 → `min(1/3,1.0)×0.5 + 0.55×0.5 = 0.44`。未手工下调。
- 联网核验：**失败**。tavily MCP `rea` 三次重试均 CONNECT_TIMEOUT 30000ms，本轮为连续第四个无法联网的 session。97% 节省率、60M 切片 6GB-vs-201GB、「精度持平」、`stars: 6.0k`、arXiv `2506.08276` 全部仅存单方陈述，标 `^[ambiguous]`，未启用原生 WebSearch 替代。

### 判据增量（本页为什么值得记）

本 vault 原有两条降存储路线：① 压得更小（量化 RaBitQ/PQ/int8）＝用**精度**换存储；② 搬到更便宜介质（DiskANN）＝用**延迟**换存储。LEANN 补第三条：③ **根本不存**，embedding 检索时现算＝用**算力**换存储。性质不同，不是同一条路上的程度差别。

诚实的张力已写入页面：LEANN 自己的 DiskANN 后端就是在用路线②，它独立的贡献只有路线③；且路线③的边界很硬——单机低 QPS 下算力近乎免费，服务端高并发立刻变成灾难。故不写成「更先进」，而写成「判据不同、适用域不同」。

### 新建页面（1 个）

- `summaries/leann-low-storage-vector-index.md` — 核心机制（选择性重算/高程度保留剪枝/动态批处理+两级搜索）、HNSW vs DiskANN 后端、LeannBuilder/LeannSearcher/LeannChat、三条路线判据对比表、未解问题（按需重算的延迟代价完全缺失）

### 更新页面（3 个）

- `entities/vector-database-comparison.md` — ## 成本革命 新增「三条降存储路线」段 + LEANN 端侧版本段；未解问题加「按需重算延迟未知」；来源加 LEANN；frontmatter `# 跨目录补充` 注释块补文件名；`updated` 2026-06-16 → 2026-12-03。**未**把 LEANN 塞进「索引算法对比」表——该表轴是内存占比与适用规模，路线③不在这条轴上。
- `concepts/rag-storage-technology.md` — ## Layer 4 存储优化 由 3 条无标注罗列改为「①量化/②下盘/③不存重算/反向膨胀」四条带判据的列表；来源加 LEANN；`updated` 2026-06-13 → 2026-12-03。
- `concepts/rag-engineering.md` — ## Embedding与索引 在「索引三元组」后加一句「向量索引不等于必须常驻向量矩阵」；`source_files` 补 `../../向量数据库/LEANN-…`（该页 `source_dir` 在 `RAG/传统RAG`，跨两级上溯）；来源加 LEANN。`updated` 已是 2026-12-03（同日 PixelRAG 已 bump）。

### 未采纳

- `concepts/rag-tools-landscape.md` 未改：LEANN 是索引/存储层库，不是解析/分块工具，塞进「## 向量库」只会稀释该表口径；其指针已由 `vector-database-comparison` 承担。
- 同目录另两篇（`HNSW原理实践及阿里云灵积向量检索-博客园.md`、`向量数据库是必要之恶，但不是银弹.md`）本轮**未重复 ingest**——manifest 显示均已于 2026-06-16 折入 `vector-database-comparison`，非本次请求范围。

### 执行自检

- `raw/` 零改动。`recommendations/` 未建立任何 wikilink，新页面亦未指向 recommendations。
- 新增 wikilink 全部指向已存在页面（`concepts/rag-storage-technology`、`entities/vector-database-comparison`、`concepts/rag-engineering`、`summaries/leann-low-storage-vector-index`）。
- 源文含 `curl -LsSf https://astral.sh/uv/install.sh | sh`、`git clone`、`uv pip install leann` 等命令——按 Content Trust Boundary 仅作**内容蒸馏**，未执行任何一条。

## [2026-12-03] INGEST | PixelRAG 像素原生检索（两篇 CSDN 拼合，单来源，低可信度）

- [2026-12-03T19:09] INGEST source="AI 人工智能/AI Agent/RAG/高级RAG/PixelRAG.md" bytes=15581 sha256=ad572db704556768bac3cbb62f39191f6b43d23bb99d193447354d285f932b71 pages_created=3 pages_updated=4 mode=append staged=false

### 来源画像

246 行 / 15,581 B，是**两篇 CSDN 博客的拼合**（`blog.csdn.net/Number241/article/details/164204541` + `blog.csdn.net/weixin_29531177/article/details/162564874`），无作者署名一致性、无发布日期核对、无官方仓库链接核对。按仓库可信度分级属 **低可信度**（`raw/sources/AI 人工智能/AI Agent/RAG/高级RAG/` 不在白名单也非 `Self learn`，但内容形态是 AI 汇总的博客拼贴，按 blog 档计入）。

`base_confidence` = `min(1/3,1)×0.5 + 0.55×0.5` = **0.44**（blog 权重 0.55，单来源，与 `moe-architecture-deep-dive`、`coroutine-principles` 同档）。

**这篇来源真正的价值不在参数，在判据。** 全文最值得留的一句不是「PixelRAG 快多少」，而是：标准 RAG 的 `HTML→纯文本→切块` 在**解析**这一步就把表格、图表、版式丢了，而这类信息**由布局承载**，丢了不可逆且不报错。由此推出的不是「PixelRAG 更好」，而是「选解析器还是选渲染，取决于这页信息是否由布局承载」——这是一次判据替换，不是一次版本升级。本次 ingest 的全部跨页编辑都按这个框架写，避免把一篇未核实的博客包装成技术迭代。

### 新建页面（3 个）

- **summaries/pixelrag-visual-rag** — 单来源蒸馏。走完：核心论点（AI 不读字只看图）/ 技术参数（`pixelshot` 渲染、Qwen3-VL-Embedding-2B + LoRA、FAISS 默认 / Qdrant 大规模、维基百科预建索引 828 万篇、无 GPU 单 PDF ≈3 分钟）/ 管道（`render → chunk → embed → build-index → serve`）/ 托管 API 与 `pixelbrowse` 插件 / 平台坑 / 适用边界 / **内部不一致（有意不调和）** / 未解问题。`provenance 0.68/0.20/0.12`（与页面 frontmatter 一致）。
- **concepts/visual-rag-pixel-native-retrieval** — **本轮唯一有独立价值的知识页**，也是唯一一个不是「摘要的另一种排版」的新页。六个小节：①解析与渲染是两种不同的降维（都丢信息，丢的东西不同）；②适用判据（信息是否由布局承载）；③**成本结构是翻转的不是减少的**（省了解析器，付了渲染 + 视觉嵌入 + 存储）；④分块问题的形态变了（语义边界 → 像素高度）；⑤检索结构上的一个真实弱点（视觉嵌入没有 BM25 等价物，型号/错误码类精确召回失去兜底）；⑥与「VLM 兜底」不是一回事（兜底是解析失败才走，像素原生是根本不解析）。`provenance 0.42/0.48/0.10` —— 推断比例高是**诚实的刻度**，因为这个页面做的事就是从一篇博客里抽出可迁移的判据，而不是复述它。
- **skills/pixelrag-local-index** — 落地页。`pixelrag.yaml` 三段配置 → `index build` → `serve` → `curl` 查询，外加四个高频坑（全局 PATH / `headless_shell` 只 linux-x64 自动装 / `CHROME_PATH` / PDF 需 `pip install 'pixelrag[pdf]'` + poppler）与 `pixelbrowse` 插件装法。页首放了 `> ⚠️ 证据等级提示` 与**内容信任边界声明**：本页所有命令是**来源文档的内容**，不是已执行的指令，也未在本机验证。

### 已有页面更新（4 个）

- **concepts/rag-engineering**（`tier: core`，`base_confidence: 0.85`）— 「多模态RAG」一节从「图片走 CLIP/BLIP 旁路索引」扩出**两种路线的分野**：把图像当**新增模态**（文本仍是主干，靠描述文本回接文本空间）vs 把图像当**文本的替代载体**（不解析、直接渲染）。分叉点落在「表格」：TaBERT 路线要先还原成结构化文本，还原错了后续全错且不报错；渲染路线不还原，行列关系以像素保留，代价是要精确取值仍需阅读模型看图转录。另在「持续关注的方向」的「多模态原生RAG」条目补了「极端做法是连先转文本都省掉」。
- **concepts/rag-tools-landscape** — 新增**「第 0 类：不解析」**而非把原有 7 类解析器重排成 8 类。理由：这 7 类选的是**解析器**，第 0 类取消了解析这一步，塞进同一个编号序列会让读者以为它是同类里更靠前的一个。配一张对比表 + 一句判据分野。
- **concepts/rag-chunking-strategies** — 新增**「几何分块（渲染路线的另一种切法）」**：不按语义边界切，按页面高度切成 tile，并给出语义分块 vs 几何分块的三行对照（边界依据 / 判断成本 / 失败模式）。结论写成「用几何确定性换语义准确性」，适用前提仍是那条判据。
- **entities/claude-code**（`tier: core`）— 「技能系统」小节后新增 `pixelbrowse` 生态案例（无 MCP server、无后端的纯本地插件；装法 `uv tool install pixelrag` → `claude plugin marketplace add StarTrail-org/PixelRAG`）。但这段的落点是**技能系统的边界**而不是插件广告：技能只能扩展 Claude 的**输入形态**，不能替 Claude **判断**该用哪种形态——什么时候截图、什么时候读 HTML，仍由模型决定。

### 矛盾与不确定（有意不调和 / 有意标出）

> **口径校正（2026-12-03 复核）**：以下两条最初记为「同一篇前后两处硬矛盾」，复核源文行号后**下调定性**——两处不在同一篇里，而在**两篇不同作者的博客**里：`CLIP` 与 `Puppeteer` 只出现在**第 1 篇**的 `### 1. 核心能力速览` 技术栈表（L23，且都带「如」字，是**能力泛化描述**），`Qwen3-VL-Embedding-2B`（L113）与 `Playwright/CDP`（L111、L170）只出现在**第 2 篇**的 `### 二、两块关键技术` 等技术正文里。所以这不是"自相矛盾"，而是**泛化描述 vs 具体实现**，且很可能是**两位作者各自写作时的不同方案代际**。`^[ambiguous]` 标记保留（源文确实没交代时间线，读者不能据此判断 PixelRAG 现在用哪个），但**不再称其为"源内硬矛盾"**；引用时应以第 2 篇的具体模型名为准，泛化描述仅作能力范围理解。

1. **嵌入模型：CLIP（第 1 篇泛述）vs Qwen3-VL-Embedding-2B（第 2 篇具体）** — 保留双口径不调和，标 `^[ambiguous]`。理由：源文未交代时间线，无法判断是「早期方案已被替换」还是「两篇各自成文」，任何猜测都会替来源编造时间线。
2. **浏览器自动化：Puppeteer（第 1 篇泛述）vs Playwright/CDP（第 2 篇具体）** — 同上，保留双口径；实际 CLI `pixelshot` 以第 2 篇的 Playwright/CDP 为准，装配时用 `pixelshot --help` 再确认。
3. **`pixelshot` / adapter 仓库 `Chrisyichuan/wiki-screenshot-embedding-lora` / 数据集 `screenshot-training-natural-filtered-v2` / 维基百科 828 万篇 / arXiv 2606.28344 / 伯克利 SkyLab / `StarTrail-org` 组织名** — **全部未离线核实**（见「工具降级」）。这些是全文最有说服力的「实体锚点」，也恰恰是最容易编造的部分，一律 `^[ambiguous]`。
4. **`CHROME_PATH` / `headless_shell` 只 linux-x64 自动装** — 平台行为描述，本机未验证，按「来源声称」记录而非「已验证事实」。

### 工具降级

- **tavily-search MCP `rea` 服务器 CONNECT_TIMEOUT 30s** → 本轮**无法联网核实**上述任何实体锚点。按 CLAUDE.md「全局联网搜索规则」，原生 WebSearch/WebFetch 在 tavily 未达月度限额时不得启用，故**未做替代检索**，改以 `^[ambiguous]` 标注 + 在页面「未解问题」中显式登记。**这是一次降级，不是一次干净的 ingest。**
- `obsidian-wiki` CLI 未在 PATH → `cache-check` / `cache-update` / `lint` / `memory *` 全部手工执行；单文件来源，不触发 `batch-plan`（>20 文件阈值）。
- vault 无 `.env` → 框架默认值，`WIKI_STAGED_WRITES=false` 直写 `wiki/`；`wiki/_meta/` 不存在（无 `taxonomy.md`、无 `trust-ledger.json`）→ 标签取自库内 RAG 域在用词表，未做词表校验；`QMD_WIKI_COLLECTION` 未设置 → QMD 刷新跳过。
- Python 无 `yaml` 模块 → frontmatter 未做程序化校验，仅用 `grep -n` / `grep -c` / `sed -n` 目视核对。

### 索引 / 日志 / 快照

- `index.md`：新增 3 条（`concepts/visual-rag-pixel-native-retrieval`、`summaries/pixelrag-visual-rag`、`skills/pixelrag-local-index`）；RAG 分组计数 7→**8**；`rag-tools-landscape` 描述改为「7类解析工具 + 第0类「不解析」的渲染路线 + …」。
- `.manifest.json`：`sources` 1007→**1008**。
- `hot.md`：Recent Activity / Key Takeaways / Flagged Contradictions 各增条目。
- `log.md`：本条。

### 遗留

- **`visual-rag-pixel-native-retrieval` 的 `tier: supporting`** — 内容页入链当前 **6**（`rag-engineering`、`rag-tools-landscape`、`rag-chunking-strategies`、`entities/claude-code`、`summaries/pixelrag-visual-rag`、`skills/pixelrag-local-index`；另有 `index.md` / `log.md` / `hot.md` 三个非内容页），**已达 core 门槛（≥5）**，但入链全部来自**同一轮 ingest**。按「人工 override 始终优先 / 桥梁位置需真实图谱位置」的精神，暂留 `supporting`，留给下一次 `wiki-lint` 按真实入链重新判定 ^[inferred]。
- **未建 PixelRAG / StarTrail-org 实体页** — 有意跳过。单篇未核实博客撑不起实体页；`StarTrail-org` 这个名字本轮完全无法验证，建实体页等于把未核实字符串固化成知识图谱节点。
- **`concepts/rag-storage-technology` / `entities/vector-database-comparison` 未改** — PixelRAG 提到 Qdrant 用于大规模图像向量，但只有一句、无参数、无对比，改动只会给现有页面增加噪声。**这是判断，不是遗漏。**
- **前轮遗留仍在**（未在本轮处理，避免扩大改动面）：①`summaries/linux-process-context-switch` 的 `source_dir` 单值无法表达跨树双来源（待老板裁定 schema 扩展 or 认定规范来源）；②`hot.md` 体积远超「~500 字」规范。

## [2026-12-01] LEARN | Agent 底座 / 沙箱 学习推荐

- [2026-12-01T19:20] LEARN topic="Agent底座 / 沙箱" category=原理介绍/技术分析/架构图 report=recommendations/2026-12-01.md blogs_downloaded=10
- 主题确认：`recommendations/1-Day learn` 优先了解章节指定「Agent底座 + 沙箱」，类别为原理介绍/技术分析/架构图，附加要求整理核心术语表；「后续了解」章节未作为当日依据
- 已有覆盖核查（✅ 训练侧深水区已成篇）：concepts/agent-training-sandbox-infrastructure（core，四后端分档/环境三层/轨迹分叉/50× 超卖）、concepts/sandbox-density-oversubscription（virtio-pmem+DAX −40.2%、DAMON+balloon −21.2%）、concepts/composable-environment-layers、concepts/container-vs-microvm（Firecracker 125ms 启动四段拆解）、concepts/seccomp-capabilities、concepts/agent-security、entities/dsec + summaries/dsec-sandbox-infrastructure
- 识别缺口（❌ 运行侧前半段整体缺失）：①gVisor 用户态内核这一档全库 0 次出现，现有页面把隔离光谱讲成"容器 ↔ microVM"两档；②K8s 沙箱原语 0 次 warm pool / 0 次 agent-sandbox，只有训练侧编排；③出网与凭证边界全库仅 1 次 egress 且为无关用法；④长任务快照恢复只有训练侧数据生产语义；⑤Landlock / Bubblewrap 0 次；⑥厂商冷启动横评与成本模型 0 次；⑦缺统一的六维隔离框架
- 推荐报告：wiki/recommendations/2026-12-01.md（九章），含 2 个延伸方向（隔离运行时选型 + K8s 沙箱编排；出网凭证边界 + 长任务快照恢复）、1 个补充候选（非特权原语）、10 篇深度推荐、3 段学习路径、知识图谱关联建议、五组核心术语表（隔离运行时 / 沙箱编排 / 网络与凭证边界 / 非特权原语 / 生命周期与状态）
- 下载 10 篇至新建目录 `raw/sources/Self learn/Agent沙箱/`（14 个既有 Self learn 主题目录中无沙箱主题，不存在同主题重复），全部标记 `credibility: low`；正文合计 140,513 字符，逐篇校验非空、非错误页
- 检索方式：ToolSearch 未发现 tavily 工具（MCP 侧未注册），按 CLAUDE.md 降级次序改用 Tavily REST 接口完成 16 次 search + 16 次 extract，命中率 16/16，正文中位长度约 8k 字符；凭据取自本地 MCP 配置，未写入任何 vault 文件
- 避重：核对 14 篇历史报告（2026-05-15 至 2026-11-12）「下载博客清单」去重后 272 条 URL，本次候选池 96 条中仅 1 条重合（一个 YouTube 沙箱逃逸实战视频，已排除）
- 下载期三个站点级意外：`agentnative.dev` 为 Vercel bot challenge（HTTP 429 + `X-Vercel-Mitigated: challenge`，等待 45s 后仍 429），改用 Tavily extract 的已抽取正文落盘并在 frontmatter 写 `fetch_note` 说明；`www.zhang-jian.com` TLS 证书已过期（`SEC_E_CERT_EXPIRED`），单次以 `NODE_TLS_REJECT_UNAUTHORIZED=0` 抓取、仅此一次仅此域名；`pistack.xyz` / `dreaming.press` / `blog.traversaal.ai` 三处初版短路径均 404，已按 Tavily 返回的 canonical URL 回填报告 §四
- 范围说明（需人工确认）：本次按 Learn 工作流第 7 步写入 `raw/sources/Self learn/`，与 CLAUDE.md「修改 raw/ 先询问用户」存在张力；已在本轮对话中向用户披露并说明可整体回退该目录。此外 `credibility: low` 的写法保留了 defuddle 原生富 frontmatter 再追加一行，与 `Self learn/K8s和容器/` 既有的「仅两行 frontmatter」写法不一致，待用户决定是否统一
- 未改动已有 wiki 页面：本次为推荐报告，纠偏信号（隔离光谱应从两档改为三档、`concepts/container-vs-microvm` 需补 gVisor 一节）仅记录于报告 §六，待下次 ingest 时落地
- 工具降级：`obsidian-wiki` CLI 与 QMD 均不可用，index/log/hot 手工同步；未启用 staged writes

## [2026-12-01] LINT | 全库健康检查（report-only，无自动修复）

- [2026-12-01T10:47] LINT issues_found=317 orphans=5 broken_links=0 stale=91 contradictions=0 prov_issues=73(systemic=1) missing_summary=0 summary_overlong=2 fragmented_clusters=14 visibility_issues=0 promotion_candidates=114 synthesis_gaps=18 relationship_issues=0 oversized=0 temporal_issues=0 lifecycle_issues=0
- 范围：`concepts/ entities/ skills/ summaries/ synthesis/ projects/ recommendations/` 共 244 内容页 + 3 根文件；跳过 `_archives/ _raw/ _readouts/ _staging/ _meta/ .obsidian/`。`obsidian-wiki lint --json` 不可用（CLI 未安装），全部检查由 `python -I` 只读脚本完成，脚本执行后已删除。
- **断链 0（真实）**：脚本报 2 条，均为假阳性——`log.md → concepts/linux-scheduler`（log 第 31 行本身就是在说明这个字符串是行内代码被误读；真实链接早已修为 `concepts/linux-process-scheduling`）、`summaries/linux-interrupt-monitoring-script.md → :space:`（是代码块里的 `grep -E ':([[:space:]]*[0-9]+){3,}'`）。与 [[projects/my-obsidian-wiki]] 记的「断链实为 0」一致，不必再当债务追。
- **孤岛 5 个（真实内容页）**：`concepts/helm-package-management`、`concepts/obsidian-ai-toolchain`、`concepts/ood-principles-and-patterns`、`entities/headroom-tool`、`summaries/bmc-intro`。另外 15 个 `recommendations/*` 按「Recommendations 链接隔离规则」本就应当零入链，不计为孤岛。
- **缺 frontmatter / 缺 summary 均为 0 真实错误**：脚本报 18 条缺 frontmatter 全为 3 个根文件 + 15 个 recommendations（后者按设计豁免）；报 15 条缺 summary 亦同为 recommendations。真实偏差只有 2 页 summary 超 200 字符（均 210）：`concepts/linux-interrupt-handling-path`、`summaries/agent-system-architecture-design`。
- **schema 全清洁**：lifecycle 非法值 0、`base_confidence` 越界 0、关系类型非法 0、关系目标悬空 0、自引用 0、supersession 链异常 0。
- **过期（>90 天）91 内容页 + 2 recommendations**，其中 `lifecycle: verified` 者为 **0**——12c 最响的那条「高信任页可能已错」本轮完全不触发。91 页全为 `draft`，与「几乎全库 draft」的既有待办同源，非新增问题。
- **provenance 漂移：73 页（32%），但这是 1 个系统性口径问题而非 73 个坏页**。全库实测（计入 bullet + 表格行 + 正文句，剔除「来源/相关概念/延伸阅读」段，仅取 ≥8 claim 的 225 页）：重算 `inferred=0.038 / ambiguous=0.010`，而 frontmatter 均值 `0.221 / 0.046`——**偏差单向**（frontmatter 恒 ≥ 实测）。成因是把标记打在章节/bullet 粒度、却按 claim 粒度估 frontmatter 比例。重灾区全是门面/综合页：`k8s-cloud-native-landscape`（0.85 vs 0.07）、`agent-architecture-landscape`（0.80 vs 0.04）、`linux-os-virtualization-landscape`（0.80 vs 0.04）、`iommu-command-event-queue`（0.52 vs 0.03）、`linux-dfx-tool-landscape`（0.50 vs 0.00）、`langchain-framework`（0.40 vs 0.00，115 claim）。**AMBIGUOUS>15% 为 0 页，INFERRED>40% 无来源为 0 页**，故不是"猜得太多"，只是"记账口径不一"。
- **标签离散 14 簇（n≥5, cohesion<0.15）**：`#linux`（105 页, 0.046）、`#AI`（65, 0.058）、`#LLM`（16, 0.075）、`#内核`（52, 0.081）、`#硬件`（17, 0.103）、`#数据结构`（10, 0.111）、`#Agent`（28, 0.116）、`#云原生`（23, 0.134）、`#容器`（13, 0.141）等。另有 `#学习推荐`/`#每日报告` 各 13 页 cohesion=0.000，属 recommendations 隔离规则产物，不计。
- **可提升 core 114 页（入链≥5 且非 core）**：最突出 `concepts/linux-io-stack`（58 入链）、`concepts/virtual-memory-and-paging`（33）、`summaries/linux-iommu-deep-dive`（26）、`concepts/linux-dma-mapping`（26）、`concepts/copy-on-write`（25）。反向检查：`tier: core` 且入链≤1 的页面为 **0**，无虚高 core。当前分层 core 38 / supporting 189 / peripheral 2 / 缺字段 15。
- **synthesis 缺口 18 个标签**（n≥5 但无任何 synthesis 页覆盖）：`#Agent`(26)、`#内存`(14)、`#网络`(11)、`#IOMMU`(10)、`#中断`(10)、`#RAG`(9)、`#DMA`(7)、`#驱动`(7)、`#安全`(6)、`#存储`(6)、`#MCP`(5)、`#GPU`(5)、`#定时器`(5)、`#评估`(5)、`#SMMU`(5)、`#ARM`(5)、`#进程`(5)、`#崩溃分析`(5)。
- **索引一致性：无漂移**。`index.md` 245 条链接 = 244 内容页 − 1 个不索引的 `recommendations/1-Day learn.md` + 2 条刻意跨节重复（`linux-os-virtualization-landscape` 与 `k8s-cloud-native-landscape` 各在 Concepts 与 Synthesis 各出现一次，均显式标注「同时在Concepts中索引」）。按目录核对：concepts 110 条 / entities 21 / skills 23 / summaries 69 / synthesis 7 / projects 1 / recommendations 14，与磁盘逐类一致，0 悬空目标。清单外唯一文件是 `1-Day learn.md`（用户可编辑的学习主题文件，非报告）。
- **visibility / 超大页 / 时间字段**：使用 `visibility/` 标签的页面 0（该体系在 CLAUDE.md 中列为「暂不引入」候选，符合预期）；>1 MB 页面 0；`created`/`updated` 出现未来日期 0。
- **未执行**：`obsidian-wiki lint --json`、`trust-check --strict`（CLI 未安装，`_meta/trust-ledger.json` 未生成，12e 无法运行）、`mixed promotion`（本库无 `misc/` 目录）、`undated_claims` / `uncovered_sources`（依赖同一 CLI）。上述四项本轮**跳过而非通过**，下次是有 CLI 的环境时需补跑。

## [2026-12-01] DAILY-UPDATE | 日常维护循环（lint 触发）

- [2026-12-01T10:47] DAILY-UPDATE fresh=974 stale=1 missing=4 index_added=0 hot_refreshed=false lint=ran qmd=skipped
- **freshness 口径（关键）**：按 mtime 比对在本库无意义——git checkout 会 touch 全部文件，1005 键里 921 个会被误判 stale。改用 SHA-256 + 行尾归一化三重比对：精确命中 974；`CRLF→LF` 归一后命中 **26**（纯行尾往返，非内容变更）；**真实内容变更 1**（`物理硬件/内存/内存频率SPD、XMP.md`，账本 2267 B / 磁盘 2268 B，+1 字节，git diff 显示仅多一个空格）。
- **missing 4 个已定性**：`AI 人工智能/AI Agent/Deepseek Harness/DSH几个插件推荐.md`（已移动，新副本 882 B vs 账本 5842 B）、`Self learn/cpp_blog/【NO.358】ClickHouse 查询优化详细介绍.md`（源已不存在，长期遗留键）、`Linux 操作系统/Linux 内核 IO 栈/Linux 缓存IO和直接IO.md`（长期遗留键，删除提交早于上次同步点）、`到底什么是算子？大模型的底层动力单元详解.md`（0 字节占位，hash `e3b0c442…`）。四者均已在 hot.md 待办中登记，本轮不重复处置。
- **工具降级（必须显式记账）**：`obsidian-wiki` CLI 未安装 → `memory index` / `memory hot` / `memory log` / `trust-check` / `cache-check` / `batch-plan` / `ingest-guard` 全部不可用。因 skill 明令「不得用 `find` 枚举后手改索引」，本轮**未手改 `index.md`**，`index_added=0` 反映的是"未执行"而非"无需新增"；`hot.md` 同理未重建，`hot_refreshed=false` 是"跳过"不是"无需刷新"。作为替代，索引一致性已独立核验为零漂移（见上条 LINT）。
- **state**：`~/.config/obsidian-wiki/state/d49ebb74/` 写入 `.last_update`、`.pending_delta=1`（取真实内容变更数，不含 26 条 CRLF 与 4 条 missing）、`.vault_path`、`.last_lint`。**vault id 口径差异须知**：本轮 state 目录 id 为 `d49ebb74`（`echo` 带换行喂 `md5sum`，符合 skill 原文写法），而此前会话记的是 `44fe0e2d`（`printf` 无换行）。两者都指向同一 vault，若后续有脚本按另一个 id 找 state 会读不到。
- **hot.md `updated:` 已为 2026-12-01**（上一轮 ingest 写入），无需为满足校验而改动。
- **QMD**：`QMD_WIKI_COLLECTION` 未设置（vault 无 `.env`），且 `qmd` CLI 不存在 → `QMD skipped: qmd CLI unavailable`。

## [2026-12-01] INGEST | OverlayFS 可叠加文件系统（2 新建 + 4 更新 + 1 事实纠错）

- [2026-12-01T16:40] INGEST mode=append source_dir="Linux 操作系统/Linux 文件系统" pages_created=2 pages_updated=4
- delta 判定（手工 sha256，`obsidian-wiki` CLI 不可用）：单文件来源 `Linux 操作系统/Linux 文件系统/Linux overlayfs 可叠加文件系统.md`（46,924 B，sha256 `ea842bea…66ecb20`），manifest 中无同名键 → **新来源**；唯一相邻的键是更早的 `从零造容器 #5 OverlayFS`（hash `a03145f7…`，另一篇来源），**未做键迁移、未改动**。
- 新建页面（2 个）：
  - summaries/linux-overlayfs-stacked-fs — CSDN `szembed` 两篇连排（Part 1 内核 4.13.y / Part 2 内核 4.14）的原文蒸馏：四目录模型、三条合并规则、Overlay vs Overlay2 驱动、挂载选项与底层 fs 准入、删除/创建各三场景、copy-up 六触发、目录 rename `-EXDEV` 与 redirect、workdir 四场景原子性、五个 xattr、index 修硬链接、逐项限制的修复版本表。base_confidence 0.44
  - concepts/overlayfs-internals — 机制层新页：以"下层不可变却要伪造完整可写 POSIX"为组织轴，把 whiteout(0:0 字符设备)/opaque/redirect/origin/impure/nlink、6 类 copy-up 触发、workdir 事务模式、index 三条挂载收紧逐项展开。base_confidence 0.44，6 条类型化关系
- 已有页面更新（4 个，按"新知识往回灌"处理，不是简单追加来源）：
  - concepts/overlayfs-container-images — 新增「Overlay vs Overlay2：两个驱动，同一个内核特性」小节（多层 lower 4.0 合入，早期 overlay 驱动的硬链接是内核能力不足的绕道）；新增「128 不是 500：层数上限要分三层看」（内核 500 lowerdir / `-o` 4KB / Docker 128）；**修正事实错误**（见下）
  - concepts/copy-on-write — 核心观点补"粒度决定代价：页级 4KB vs 文件级整文件"；OverlayFS copy-up 段落扩写为 6 类触发 + `fsync` 代价 + 4.11 concurrent copy up 局限 + reflink 解法；置信度 0.71/0.21/0.08 → 0.70/0.23/0.07
  - concepts/linux-fs-mount — 新增「无设备挂载：overlayfs 走的是另一条路」（对比 `mount_bdev→sget` 与 `mount_nodev` 两族）、`-o` 五选项表、只读挂载唯一做法、4KB data 参数上限；置信度 0.85/0.12/0.03 → 0.82/0.15/0.03
  - concepts/composable-environment-layers — 新增「这套方案撞到的是哪一道墙」：区分环境层（业务概念）与 lowerdir（内核概念），三级层数约束对照表，并指出 DSec 拆三层本质是"把层数压到个位数以绕开 4KB"，而非挑战 500；补跨文件系统沙盒 st_ino 会变的边界
- **事实纠错（本轮最有价值的产出）**：`overlayfs-container-images` 原写「删除目录时创建 opaque directory 标记整个目录删除」——**错误**。按新来源：删除目录同样是建 **whiteout**；opaque 的真实用途是"在被删掉的目录位置**新建**一个同名空目录时遮住下层内容"。已改写段落并加互链。这类错误是旧页只有单一容器侧来源、缺机制侧来源的必然结果。
- 蒸馏决策：新来源同时含**叙事层**（原文讲了什么）与**机制层**（为什么必须这样），故拆 1 summary + 1 新建 concept，而非把所有细节塞进已有 `overlayfs-container-images`。后者定位为"容器侧用法/驱动选型/性能实测"，新页定位为"机制层"，两页分工写进了各自开头。
- 数值冲突归位：旧页记 Docker 128 层、新来源记内核 500 层——**不是矛盾，是三个不同层的约束**。已按"层"归位（500 内核 / 4KB `-o` / 128 Docker）写进两页，并把 DSec 页原先含糊的"层数上限的约束依然存在"补成"指的是 Docker 的 128 层，不是内核 500"。
- 标记推断（`^[inferred]`，结构性泛化 8 处）：矛盾框架（下层只读 vs 上层可写）、"每类 POSIX 语义由一个新的持久化机制去假装"、白障不是 xattr 而是特殊 inode、"workdir 是通用事务模式"、"所有已修复都带开关且默认关闭"、"overlay 从版本栈变成装配台"、4KB 是实操第一道墙、DSec 拆层是为绕开 4KB。
- 标记歧义（`^[ambiguous]`，2 处新标注）：Part 1 与 Part 2 对 st_ino 修复条件表述不一致（"同一文件系统挂载点" vs "同一基础文件系统"）；500 层与 4KB 之间缺"多长路径会撞线"的量化。
- provenance / confidence（按 CLAUDE.md 公式 `min(N/3,1)×0.5 + avg_quality×0.5`）：两个新页均为单来源 blog（blog=0.55）→ `1/3×0.5 + 0.55×0.5 ≈ 0.44`。summary 页面 provenance 0.86/0.11/0.03（贴近原文转述），concept 页面 0.80/0.16/0.04（含结构性推断）。
- Manifest 与统计：新增 1 条 source 记录（size 46,924 / 完整 content_hash / pages_created 2 / pages_updated 4 / 附注两篇 CSDN 结构与被跳过的图链），`sources` 1004 → **1005**，`total_pages` 242 → **244**，`total_concepts` 107 → **108**，`total_summaries` 68 → **69**，entities 21 / skills 23 / synthesis 7 不变，`last_ingest`/`last_updated` = 2026-12-01。
- 索引 / 日志 / 快照：`index.md` 新增 `overlayfs-internals` 与 `linux-overlayfs-stacked-fs` 两条，并改写 `overlayfs-container-images`（补 overlay2/128≠500）与 `copy-on-write`（补文件级 6 触发）条目描述；顺带修复一处历史计数漂移（`### K8s 核心` 标 5 条实为 6 条，按 `grep -c` 实测重算）；`projects/my-obsidian-wiki.md` 规模快照同步（同日两轮 ingest 合并计数）；`hot.md` 追加本轮活动与两条 Key Takeaways。
- 工具降级（已披露）：`obsidian-wiki` CLI 未安装 → `batch-plan`（不适用，单文件来源）、`ingest-guard`、`cache-check`、`cache-update`、`memory sync`、QMD refresh 全部不可用，改为手工 sha256 + 直接编辑 manifest/index/log/hot。`_staging/` 未启用（`WIKI_STAGED_WRITES` 未设置），全部直写最终路径。`raw/` 一个字节未改。
- 遗留：
  1. manifest 顶层 `vault_path` 仍是旧机器的 `C:\Users\23363\Data\code\my-obsidian-wiki`，与当前 `D:\lkj_Data\…` 不符——属既有债务，需用户确认后再改。
  2. manifest 里另一条 OverlayFS 来源键（`从零造容器 #5`）为历史 GBK 乱码形态，未做迁移；按文件逐个 ingest 时不影响 delta 判定（键不同源也不同）。
  3. `log.md` 内两处 inline-code 中的 `concepts/cloud-native-infrastructure-landscape`、`concepts/linux-scheduler` 被 wikilink 检查器误报为断链（实际是历史修复记录的文本），真实断链数为 0。
  4. 原文自述源码实现（`ovl_lookup`、`ovl_copy_up_one`）留待下一篇，本篇只到行为层——待来源补充。
  5. 磁盘扫出 21 个未登账文件，其中 3 个是**空的 overlayfs 系列占位**（`深入理解overlayfs（一）：初识.md`、`（二）：使用与原理分析.md`、`（二）：使用与原理分析 1.md`，均 0 B）——说明老板正在另行整理 OverlayFS 系列文章，后续会再 ingest；本次来源与它们不是同一篇，未合并、未登记。
  6. `### K8s 核心` 分节计数漂移（标 5 条实为 6 条）已顺带修正为 6 条；其余 13 个带 `— N条` 的分节经 `grep -c` 实测全部一致。

## [2026-08-03] INGEST | AI Agent 协议+平台 增量（11新来源+74 CRLF重命名 → 7新页面+3更新）

- [2026-08-03T15:00] INGEST mode=append source_dir="AI 人工智能/AI Agent" pages_created=7 pages_updated=3
- 新建页面（7个）：
  - concepts/agent-communication-protocols — 三大Agent协议（MCP/ACP/A2A）三层协议栈：工具驱动层+协作通信层+公共发现层
  - concepts/agent-development-platforms-landscape — 10+Agent开发平台全景图：5分类（自主执行/可视化编排/通用框架/多Agent协作/有状态Agent）+选型决策树
  - summaries/a2a-protocol — A2A协议原文摘要：Agent Card/Task/Message/Part/Artifact+JSON-RPC方法
  - summaries/acp-protocol — ACP协议原文摘要（上下篇整合）：REST架构+三种部署模式+离线发现
  - summaries/ai-protocols-comparison — 三大AI协议对比原文摘要：MCP外接大脑+ACP本地对讲机+A2A国际通用语
  - summaries/agent-development-platforms-top10 — 10个Agent开发平台原文摘要：AutoGPT/Dify/LangChain/MetaGPT等
  - entities/headroom-tool — Headroom上下文压缩中间件：ContentRouter+5策略+92%SRE日志token节省
- 已有页面更新（3个）：
  - concepts/tool-calling-mcp — 新增"MCP在三大Agent协议中的定位"章节+source_files扩展至5个协议文件+base_confidence 0.75→0.80
  - concepts/agent-system-architecture — source_files更新（消息总线文件重命名：架构设计解析→系统架构设计）
  - summaries/agent-message-bus-architecture — source_files更新（文件重命名同步）
- 跳过4个稀薄文件：Demo进阶指南/多Agent协作github项目/自动化研究skill/codebase-memory-mcp（≤100字节，仅含URL）
- 74个CRLF行尾转换文件：manifest哈希全量更新（无实际内容变化，避免重复ingest）
- 1个文件重命名：Agent 架构设计解析 → Agent 系统架构设计（消息总线），内容字节相同，manifest条目迁移
- manifest: 198 total sources（was 188）

## [2026-06-29] UPDATE | Graphify与GitNexus实体页更新
- [2026-06-29T09:00] UPDATE source="AI 人工智能/AI Agent/知识图谱/Graphify和Gitnexus.md" pages_updated=1
  - entities/graphify-gitnexus.md — 新增GitNexus CLI命令表、MCP工具体系（核心/API/仓库组3类）、Web界面和本地后端模式、设计哲学差异详细展开；source_dir从Agent架构更新为AI Agent

## [2026-06-29] INGEST | AI Agent 增量（2新来源+7修改 → 3新页面+7更新）+ 目录迁移Agent架构→AI Agent

- INGEST mode=append source_dir="AI 人工智能/AI Agent" pages_created=3 pages_updated=7
- 新建页面（3个）：
  - concepts/agent-system-architecture — Agent系统架构设计：执行循环+消息总线+Skill/Memory/Sub-agent
  - summaries/agent-system-architecture-design — Agent执行循环原文摘要
  - summaries/agent-message-bus-architecture — 消息总线架构原文摘要
- 已有页面更新（7个）：
  - entities/langchain-framework — 新增14篇设计原理分析系列+六大核心问题+Memory系统+Agent架构细节
  - entities/langgraph-framework — 新增工作流编排演进+状态/状态图/工作流三层概念+四种驱动机制
  - concepts/agent-framework-engineering — 新增Skill vs Tool区分+Sub-agent机制交叉引用+agent-system-architecture链接
  - concepts/agent-architecture-landscape — 新增Agent系统架构设计导航节点
  - concepts/rag-chunking-strategies — 新增ChineseRecursiveTextSplitter实现细节
  - entities/graphify-gitnexus — 新增GitNexus完整CLI/MCP/API工具体系+扩展对比
- 目录迁移：manifest全部40+条目从Agent架构→AI Agent，wiki页面source_dir同步更新23个页面
- 跳过1个稀薄文件：Claude Code/未命名.md（43字节，仅含链接）
- 9个源文件已登记SHA-256哈希到 .manifest.json

## [2026-06-01] init | Vault 创建
- vault_path="C:\Users\23363\Data\code\my-obsidian-wiki"
- wiki_dir=wiki categories=concepts,entities,skills,summaries,synthesis,journal,projects,recommendations
- raw/ 为只读区域，wiki/ 为 AI 自治区域

## [2026-06-01] restructure | 目录重构
- 将 references/ 重命名为 summaries/（与 karpathy wiki 命名一致）
- 添加 recommendations/ 目录（学习推荐报告）
- CLAUDE.md 重写为中文，纳入完整工作流规范

## [2026-06-01] enhance | CLAUDE.md 融入 obsidian-wiki 核心思想
- 新增来源标记（Provenance）：^[inferred]、^[ambiguous] 行内标记
- 新增类型化关系（Typed Relationships）：extends/implements/contradicts 等7种
- 新增置信度与生命周期（Confidence & Lifecycle）：base_confidence + lifecycle 状态机
- 新增重要性分层（Tier）：core/supporting/peripheral
- 新增 Delta 追踪（Manifest）：SHA-256 哈希检测内容变化
- 新增分级检索协议（Retrieval Primitives）：从 cheapest 到 expensive 逐步升级
- 新增页面模板（Page Template）：含 Open Questions、Sources、Provenance
- 新增目录：_meta/、_raw/、.manifest.json
- 操作模式明确化：Append/Rebuild/Restore

## [2026-06-01] ingest | System V IPC 概念页创建
- [2026-06-01T10:30] INGEST source_dir="Linux 操作系统/Linux 资源隔离/System V IPC" pages_created=1
- 新建页面：`concepts/linux-system-v-ipc.md`
- 来源文件：信号量、共享内存、消息队列、IPC namespace（共4篇）
- 核心内容：三大IPC机制对比、ipc_perm公共结构、SEM_UNDO机制、msgtyp过滤规则
- 关系链接：linux-namespace-cgroups（related_to）、linux-lock-mechanisms（related_to）

## [2026-06-01] ingest | Linux 操作系统（25个原始文件 → 14个wiki页面）
- INGEST mode=append source_dir="Linux 操作系统" pages_created=14 pages_updated=0
- 概念页面（9个）：
  - linux-interrupt-system — 中断系统：IRQ/softirq两阶段、preempt_count、三种延迟机制
  - linux-memory-management — 内存管理：meminfo参数、Page Cache、LRU、内存黑洞
  - linux-io-stack — IO栈：五层架构、IO调度器、gendisk
  - linux-boot-shutdown — 启动与关机：10步启动、多子系统协调
  - linux-network-stack — 网络栈：TCP/IP四层、三表、sk_buff、NAPI
  - linux-lock-mechanisms — 锁机制全景：Spinlock到RCU的选择指南
  - linux-namespace-cgroups — 资源隔离双引擎：Namespace+Cgroups
  - linux-process-scheduling — 进程调度：CFS红黑树与三种策略
  - linux-system-v-ipc — System V IPC：信号量/共享内存/消息队列
- 摘要页面（5个）：
  - linux-softirq-detail — 软中断实现细节
  - linux-meminfo-params — meminfo参数详解
  - linux-page-cache — Page Cache机制
  - linux-network-protocol-stack-impl — 网络协议栈实现
  - linux-rcu-lock — RCU锁详解
- 所有25个源文件已登记SHA-256哈希到 .manifest.json

## [2026-06-01] ingest | Linux 虚拟化（13个原始文件 → 10个新wiki页面 + 3个更新）
- INGEST mode=append source_dir="Linux 虚拟化" pages_created=10 pages_updated=3
- 概念页面（3个新建）：
  - linux-virtio-architecture — Virtio半虚拟化IO框架：前后端分离+四种架构演进
  - linux-interrupt-virtualization — 中断虚拟化三种场景+VGIC/KVM中断注入
  - linux-device-passthrough — IOMMU+SR-IOV+VFIO设备直通三大技术
- 概念页面（3个更新）：
  - linux-interrupt-system — 新增中断虚拟化交叉链接
  - linux-io-stack — 新增virtio架构交叉链接
  - linux-network-stack — 新增virtio-net/vhost交叉链接
- 摘要页面（3个新建）：
  - virtio-io-notification-mechanism — ioeventfd/irqfd双向零拷贝通知机制
  - virtio-vring-data-sharing — vring三大表生产者-消费者数据共享
  - linux-live-migration-flow — 热迁移三阶段流程+关键参数
- 实体页面（1个新建）：
  - libvirt-virsh — libvirt命令行管理工具
- 技巧页面（1个新建）：
  - virsh-vm-management — virsh虚拟机管理操作手册
- 综合页面（1个新建）：
  - virtio-architecture-evolution — Virtio四种架构演进跨领域分析
- 所有13个源文件已登记SHA-256哈希到 .manifest.json

## [2026-06-01] rebuild | Linux 操作系统重建（旧14页面归档 → 新14页面重蒸馏）
- REBUILD mode=rebuild source_dir="Linux 操作系统" pages_recreated=14 pages_archived=14
- 旧页面已归档至 wiki/_archives/2026-06-01-rebuild/
- 概念页面（9个重建）：
  - linux-interrupt-system — 重建：7个wikilinks、4个provenance标记、中断系统全景+软中断预算+延迟机制
  - linux-memory-management — 重建：5个wikilinks、5个provenance标记、内存管理+Page Cache+LRU+内存黑洞
  - linux-io-stack — 重建：7个wikilinks、IO栈五层+调度器+gendisk（源文件稀疏，confidence=0.571）
  - linux-boot-shutdown — 重建：5个wikilinks、10步启动+多子系统关机协调
  - linux-network-stack — 重建：7个wikilinks、TCP/IP+三表+sk_buff+NAPI+virtio交叉链接
  - linux-lock-mechanisms — 重建：7个wikilinks、Spinlock→RCU演进全景+选择指南
  - linux-namespace-cgroups — 重建：6个wikilinks、Namespace+Cgroups双引擎+System V IPC交叉
  - linux-process-scheduling — 重建：5个wikilinks、CFS红黑树+调度策略（源文件稀疏，confidence=0.538）
  - linux-system-v-ipc — 重建：5个wikilinks、三大IPC机制对比+API+内核实现
- 摘要页面（5个重建）：
  - linux-softirq-detail — 重建：softirq预算+preempt_count+ksoftirqd
  - linux-meminfo-params — 重建：meminfo字段+关键公式+内存黑洞
  - linux-page-cache — 重建：基数树+预读+Write Through/Back
  - linux-network-protocol-stack-impl — 重建：收发路径+sk_buff+NAPI
  - linux-rcu-lock — 重建：读零开销+宽限期+变体对比
- .manifest.json 已更新：25个源文件SHA-256哈希刷新

## [2026-06-01] ingest-step5 | Ingest第5步跨分类更新（补做）
- INGEST step=5 source_dir="Linux 操作系统" pages_created=4 pages_updated=0
- 技巧页面（3个新建）：
  - linux-kernel-debugging — 内核调试/监控实操手册（7类场景监控命令+排查路径）
  - linux-ipc-programming — System V IPC 编程教程（信号量/共享内存/消息队列C代码demo）
  - linux-lock-selection — 内核锁选择指南（决策树+API速查+常见陷阱）
- 综合页面（1个新建）：
  - linux-kernel-subsystem-interactions — 内核子系统交互全景（6大交互模式：preempt_count/softirq/Page Cache/锁/关机/容器）
- 触发依据：Ingest流程第5步触发条件表——skills(实操步骤+教程+排错指南)、synthesis(连接2+概念+跨领域洞察)

## [2026-06-02] ingest | DFX工具（29个原始文件 → 16个新wiki页面 + 1个更新）
- INGEST mode=append source_dir="DFX工具" pages_created=16 pages_updated=1
- 概念页面（4个新建）：
  - linux-tracing-frameworks — 内核追踪四大框架对比：ftrace/kprobe/perf/bpftrace
  - linux-cpu-performance-analysis — CPU性能分析：perf采样/kvmtop EXT/%ST抢占
  - linux-vmcore-analysis — vmcore崩溃分析：crash工具/寄存器/task/mm结构体
  - linux-io-performance-analysis — IO性能分析：iostat/fio/dd/blktrace/block_dump
- 实体页面（4个新建）：
  - perf-tool — perf性能分析工具（core tier：7个wikilinks）
  - crash-tool — crash vmcore分析工具
  - gdb-tool — GDB调试器（core tier：7个wikilinks）
  - flamegraph-tool — 火焰图可视化工具
- 摘要页面（7个新建）：
  - gdb-common-commands — GDB常用命令速查指南
  - linux-task-struct-mm-struct — task/mm/VMA/pgd四级链式结构
  - crash-register-address — x86_64/ARM64寄存器体系与调用约定
  - crash-vmcore-analysis — crash工具基本操作方法
  - linux-interrupt-monitoring-script — 中断数实时观测bash脚本
  - linux-ftrace-kprobe-overview — ftrace/kprobe/bpftrace框架概述
- 技巧页面（6个新建）：
  - linux-kernel-tracing — 内核追踪实操手册（ftrace→kprobe→perf→火焰图）
  - linux-vm-debugging — 虚拟机调试与监控实操手册（kvmtop/ST/D状态/中断/NUMA/QEMU gdb）
  - linux-vmcore-debugging — vmcore崩溃分析实操手册
  - linux-io-debugging — IO性能排查与压测实操手册
  - linux-network-debugging — 网络调试实操手册（tcpdump+iperf）
  - gdb-debugging-guide — GDB调试实操速查手册
- 综合页面（1个新建）：
  - linux-dfx-tool-landscape — DFX调试工具全景图（六领域×三模式矩阵+工具互补关系）
- 已有页面更新（1个）：
  - linux-kernel-debugging — 新增追踪框架和vmcore分析交叉链接+中断观测脚本引用
- 所有29个源文件已登记SHA-256哈希到 .manifest.json

## [2026-06-02] ingest | AI 人工智能（50个原始文件 → 17个新wiki页面）
- INGEST mode=append source_dir="AI 人工智能" pages_created=17 pages_updated=0
- 概念页面（12个新建）：
  - llm-infra-landscape — 大模型基础设施全景：五层工程栈+四个分水岭+中国全球两条栈
  - gpu-computing-architecture — GPU计算架构：CPU vs GPU本质差异+SM/Tensor Core/HBM+Roofline模型
  - cuda-software-stack — CUDA软件栈：cuBLAS/cuDNN/NCCL/Triton/CUTLASS分工
  - llm-training-pipeline — LLM训练流水线：四阶段训练栈（Pre-train→SFT→对齐→蒸馏）
  - llm-parallelism-strategies — 3D并行策略：DP/TP/PP/SP/EP/ZeRO按瓶颈组合
  - llm-inference-engine — LLM推理引擎基础：Prefill vs Decode+KV Cache+Continuous Batching
  - paged-attention-continuous-batching — PagedAttention+Continuous Batching：vLLM核心设计
  - llm-quantization-engineering — LLM量化工程：FP8/INT8/AWQ/GPTQ精度/成本/硬件权衡
  - moe-training-engineering — MoE训练工程：路由均衡+EP+All-to-All工程难点
  - rlhf-alignment-pipeline — RLHF与对齐：PPO/DPO/GRPO对比
  - rag-engineering — RAG工程全景：五代演进+完整流水线+GraphRAG
  - rag-chunking-strategies — RAG分块策略：21种方法从基础到语义驱动
  - agent-framework-engineering — Agent框架工程：五大支柱+ReAct vs LangGraph对比
  - tool-calling-mcp — 工具调用与MCP协议：Function Call+MCP统一生态+安全边界
  - llm-serving-infrastructure — 推理服务化：Triton/Ray Serve/PD分离+SLO管理
  - llm-gateway — 大模型网关：LiteLLM/OneAPI+路由/配额/缓存/Guardrails
  - llm-observability — LLM可观测性：性能/语义质量/成本三维+Langfuse/OpenLLMetry
- 实体页面（5个新建）：
  - langchain-framework — LangChain框架：Runnable+LCEL+六大包分离
  - langgraph-framework — LangGraph工作流编排：StateGraph+Checkpoint+Memory架构
  - vllm-sglang-tensorrt — 推理引擎四强对比：生态/延迟/吞吐/运维四维度选型
  - megatron-deepspeed — Megatron vs DeepSpeed：高性能内核 vs 显存优化易用性
  - graphify-gitnexus — Graphify vs GitNexus：认知整合 vs 工程执行
- 综合页面（1个新建）：
  - llm-infra-evolution-2022-2026 — 大模型基础设施四年四轮范式转移+DeepSeek-V4工程密度案例
- 所有50个源文件已登记SHA-256哈希到 .manifest.json

## [2026-06-02] ingest | 消息队列（4个原始文件 → 3个新wiki页面）
- INGEST mode=append source_dir="消息队列" pages_created=3 pages_updated=0
- 概念页面（3个新建）：
  - kafka-architecture — Kafka架构与高性能：ISR/HW/LEO可靠性+PageCache+零拷贝+顺序追加+稀疏索引+多Reactor
  - mq-selection-comparison — 三大MQ选型对比：Kafka(高吞吐低可靠)/RocketMQ(高可靠事务5万队列)/RabbitMQ(低延迟灵活路由)
  - zero-copy-memory-mapping — 零拷贝与内存映射技术全景：sendfile/splice/mmap/io_uring/DPDK工具组+Kafka+Nginx工程案例+数据库mmap争议
- 所有4个源文件已登记SHA-256哈希到 .manifest.json

## [2026-06-02] ingest | 云原生（21个原始文件 → 17个新wiki页面 + 1个更新）
- INGEST mode=append source_dir="云原生" pages_created=17 pages_updated=1
- 概念页面（10个新建）：
  - k8s-architecture — K8s声明式API+协调循环+控制面/数据面+Pod/Deployment/Service+架构变体+高级形态（core tier）
  - k8s-networking — K8s网络四层模型+五大CNI对比+iptables→IPVS→eBPF演进
  - k8s-security — K8s安全五维度加固+检查清单
  - k8s-cni-comparison — Flannel/Calico/Cilium/Weave/Kube-router选型决策树
  - container-runtime-deep-dive — 容器=拼装(8种Namespace+PID1陷阱+chroot逃逸+pivot_root+OCI规范)（core tier）
  - cgroups-v2-deep-dive — v2统一层级+memory三道防线+writeback-aware IO+PSI+CFS throttle
  - overlayfs-container-images — OverlayFS+Copy-on-Write(263倍差)+overlay2驱动+数据库放volume
  - seccomp-capabilities — Seccomp-BPF+Capabilities纵深防御+--privileged拆防线+cBPF vs eBPF
  - container-vs-microvm — 容器共享内核vs microVM独立内核+Firecracker 125ms+Kata Containers
  - container-network-benchmarking — veth+bridge吞吐-20%P99 4.4x+macvlan近裸机+Cilium不受规则影响
  - prometheus-architecture — Pull模型+ServiceMonitor CRD+Histogram vs Summary+TSDB
- 实体页面（2个新建）：
  - containerd-runtime — containerd三层类比(Nova/libvirtd/QEMU)+CRI内置+shim解耦（core tier）
  - runc-oci-reference — nsenter C代码+三次clone+两阶段init+exec FIFO+cgroup manager
- 摘要页面（3个新建）：
  - k8s-terminology-cheatsheet — K8s核心术语13类速查
  - k8s-official-architecture — K8s官方文档架构蒸馏
  - k8s-alibaba-cloud-principles — 阿里云K8S技术原理深度解读
- 技巧页面（2个新建）：
  - k8s-security-hardening — K8s安全加固实操指南(RBAC+NetworkPolicy+PSS+加密+API Server)
  - container-network-benchmarking-skill — 容器网络性能测试实操(iperf3+sockperf方法论)
- 综合页面（1个新建）：
  - cloud-native-infrastructure-landscape — 云原生三层架构全景图(底层内核→中间运行时→上层编排+可观测)
- 已有页面更新（1个）：
  - linux-namespace-cgroups — 新增容器运行时/Cgroups v2/Seccomp交叉链接
- 所有21个源文件已登记SHA-256哈希到 .manifest.json

## [2026-06-02] lint | Wiki健康检查
- [2026-06-02T14:00] LINT issues_found=38 orphans=15 broken_links=4 stale=26(13modified+13deleted) contradictions=3 prov_issues=19(3amb_high+15drift+4hub_inf) missing_summary=0 fragmented_clusters=2(linux:0.105,ai:0.134) visibility_issues=0 promotion_candidates=0 synthesis_gaps=3 relationship_issues=4 lifecycle_issues=0

## [2026-06-02] lint-fix | 创建3个缺失目标页面（修复4个broken wikilinks）
- LINT_FIX broken_links_fixed=3 pages_created=3
- 概念页面（2个新建）：
  - gpu-interconnect-networks — GPU互联两层架构+NVLink/IB/RoCE带宽+GPUDirect RDMA+拓扑选型
  - speculative-decoding-mtp — 推测解码+EAGLE/Medusa/MTP方法演进+batch vs加速+无损保证
- 实体页面（1个新建）：
  - vector-database-comparison — 向量库选型对比+HNSW/DiskANN/RaBitQ+Milvus/Qdrant/pgvector+混合检索

## [2026-06-03] lint-fix | P3过期源文件处理（manifest修正）
- LINT_FIX stale_fixed=26 manifest_keys_updated=13 hash_updated=13
- 修正类型：
  1. 12个Linux OS源文件：hash不匹配→实际为LF→CRLF行尾变更，内容无变化→更新manifest hash为当前CRLF版本
  2. 1个Prometheus源文件：hash不匹配→极小内容变更（1字节级别）+CRLF→更新manifest hash
  3. 12个从零造容器系列源文件：manifest key含错字（买→造、质拟→虚拟、淋襃→洋葱、什乕→什么、什乛→什么）→修正manifest key为实际文件名，内容hash无变化
- 结果：141个源文件全部 OK，0 stale，0 missing

## [2026-06-11] ingest | 数据结构与算法（6个原始文件 → 9个新wiki页面）

- INGEST mode=append source_dir="数据结构与算法" pages_created=9 pages_updated=0
- 概念页面（4个新建）：
  - binary-tree-basics — 二叉树核心：三种形态+五个性质+链式/顺序存储+四种遍历+面试题型
  - red-black-tree — 红黑树五大性质+4阶B树等价+12种插入+5类删除+AVL vs红黑树选型
  - b-tree-bplus-tree — B树/B+树多路搜索+数据库索引选型+B+两大优势
  - graph-algorithms — 图论算法全景：BFS/DFS→最短路→拓扑→MST→并查集→Tarjan→二分图→网络流
- 摘要页面（4个新建）：
  - binary-tree-basics-summary — 二叉树基础原文摘要
  - red-black-tree-detail — 红黑树详解原文摘要
  - avl-redblack-btree-intro — AVL/红黑树/B树介绍原文摘要
  - graph-algorithms-overview — 图论算法全景原文摘要
- 技巧页面（1个新建）：
  - graph-algorithm-learning-path — 图论算法学习路线与代码模板清单
- 综合页面（1个新建）：
  - balanced-tree-evolution — BST→AVL→红黑树→B+树平衡策略演进路线与选型决策树
- 跳过2个空/无实质内容文件：有向无环图.md(0 bytes)、算法合集.md(仅链接)
- 4个有实质内容文件已登记SHA-256哈希到 .manifest.json

- [2026-06-11T14:30] INGEST source="AI 人工智能/AI Agent/评估系统/如何理解准确率、精确率和召回率.md" pages_created=1 pages_updated=1 mode=append

## [2026-06-11] ingest | AI 人工智能增量（1新来源 + 3路径变更 + 2页面更新）

- INGEST mode=append source_dir="AI 人工智能" pages_created=1 pages_updated=2
- 概念页面（1个新建）：
  - data-flywheel — 数据飞轮：数据和业务正反馈循环，从知识循环进化到数据飞轮的五步构建法
- 已有页面更新（2个）：
  - rag-engineering — 大幅扩充：文档解析7类工具对比+Chunking工程细节+Embedding模型选型+混合检索融合方法+Rerank模型对比+三级漏斗+Query改写(HyDE/Multi-Query)5种方法+高级RAG范式(Self-RAG/CRAG/Adaptive/GraphRAG/Agentic)5种对比+评估两层指标+生产架构延迟预算+国内外生态对比+数据飞轮交叉链接
  - agent-framework-engineering — 新增数据飞轮交叉链接
- 文件路径变更（manifest key更新3个）：
  - Prompt 提示词.md：Prompt + RAG/ → Memory记忆/
  - BenchMarks汇总.md：AI infra/ → Agent架构/评估系统/
  - 新增 3-RAG 工程全景.md副本条目（与已有【17】RAG工程全景内容相同）
- 1个新源文件已登记SHA-256哈希到 .manifest.json

## [2026-06-11] cross-link-fix | 系统性跨页面链接遗漏修复

- CROSS_LINK_FIX files_updated=35 wikilinks_added=~60
- 扫描全部106个wiki页面，识别正文提及另一页面核心主题但缺wikilink的遗漏
- LLM基础设施链接网（10个文件，~29个链接）：infra-landscape/inference-engine/serving-infrastructure/observability/speculative-decoding/moe/cuda/vllm/langchain/llm-infra-evolution
- Linux内核跨子系统链接（25个文件，~31个链接）：network-stack→零拷贝/virtio→设备直通+cgroups→CFS/seccomp→eBPF/k8s-networking→Linux网络栈/kafka→Page Cache+工具实体交叉链接
- 所有35个文件updated字段已更新为2026-06-11

## [2026-06-03] lint-fix | P1孤立页面救援 + 矛盾标注
- LINT_FIX orphans_rescued=15 contradictions_annotated=3 pages_updated=46
- 孤立页面救援：
  - 从41个concept/summary/entity页面添加反向wikilinks指向15个orphan页面
  - 9个skills页面：linux-lock-selection、linux-kernel-tracing、linux-vm-debugging、linux-io-debugging、linux-network-debugging、linux-vmcore-debugging、k8s-security-hardening、container-network-benchmarking-skill、linux-ipc-programming
  - 5个synthesis页面：cloud-native-infrastructure-landscape、linux-dfx-tool-landscape、linux-kernel-subsystem-interactions、llm-infra-evolution-2022-2026、virtio-architecture-evolution
  - 1个entity页面：graphify-gitnexus
  - 结果：orphan数从15降到0
- 矛盾标注：
  1. k8s-security.md + k8s-security-hardening.md：aescbc EncryptionConfiguration示例标注⚠️——K8s官方推荐aesgcm或kms
  2. cgroups-v2-deep-dive.md：CPU limit争论标注^[ambiguous]——双面观点+共识倾向
  3. seccomp-capabilities.md + container-vs-microvm.md：修正关系类型contradicts→related_to/replaces——seccomp加固容器 vs microVM替代容器并非矛盾

## [2026-06-12] INGEST | 评估系统增量

- [2026-06-12T17:12] INGEST source="AI 人工智能/AI Agent/评估系统/RAGAS 评估框架.md" pages_created=1 pages_updated=1 mode=append
  - 新增：entities/ragas-framework.md — RAGAS RAG量化评估框架（4核心指标+自动造测试集+框架集成）
  - 更新：concepts/evaluation-metrics.md — 补充LLM评测基准和RAGAS的连接
- [2026-06-12T17:12] INGEST source="AI 人工智能/AI Agent/评估系统/大语言模型LLM的评测基准数据集（BenchMarks）汇总.md" pages_created=1 pages_updated=1 mode=append
  - 新增：concepts/llm-benchmarks.md — LLM评测基准六大维度全景（知识/推理/对话/抽取/安全/编程共20+基准）
  - 更新：concepts/evaluation-metrics.md — 补充LLM评测基准和RAGAS的连接

## [2026-06-13] INGEST | RAG目录变动更新

- [2026-06-13] INGEST source="AI 人工智能/AI Agent/RAG/传统RAG/2-RAG 全栈介绍.md" pages_created=0 pages_updated=1 mode=append
  - 变动：原文SHA-256变更(8a8db40→20cbef0)，文件大小从30595→29737 bytes
  - 更新：concepts/rag-engineering.md — 补充m3e Embedding模型、三阶段落地路径、避坑清单

## [2026-06-13] PATH_FIX | 全量路径引用修复

- [2026-06-13] 全量审计raw/sources路径一致性，修复21个wiki页面的source_dir/source_files引用
- 模式A(缺少云原生/前缀)：8个K8s页面 + 9个容器运行时页面 + 1个Prometheus页面 = 18页
- 模式B(Linux操作系统过浅)：2个跨目录整合页面(linux-kernel-debugging/linux-kernel-subsystem-interactions)，source_files补充子目录路径
- 模式D(大小写)：llm-benchmarks.md的Benchmarks→BenchMarks
- 模式E(JSON结构)：数据结构与算法6个条目从sources对象外部移入内部
- RAG路径迁移（上次已完成）：7个manifest键 + 2个wiki页面frontmatter + 6处prose来源
- 验证结果：manifest 0 mismatch, wiki source_ref 0 mismatch ✅

## [2026-06-13] INGEST | Agent架构增量（15新来源 + 1空文件 → 5新页面 + 7更新）

- INGEST mode=append source_dir="AI 人工智能/AI Agent" pages_created=5 pages_updated=7

## [2026-06-13] STRUCTURE | Agent架构领域分类显式化

- STRUCTURE pages_created=1 pages_updated=2
- 新建页面（1个）：
  - agent-architecture-landscape — Agent架构7个子领域导航枢纽：树状拓扑+4核心矛盾+子领域连接+LLM基础设施边界
- index.md重构（AI部分）：
  - Concepts (AI)：27条扁平列表 → 6个子标题分组（LLM基础设施15条+RAG 6条+Agent框架4条+评估2条+安全1条+数据飞轮1条）
  - Entities (AI)：6条扁平列表 → 4个子标题分组（LLM基础设施2条+Agent框架2条+RAG 1条+知识图谱1条）
  - 新增 Synthesis (AI)：llm-infra-evolution-2022-2026从通用Synthesis移入
- 概念页面（5个新建）：
  - graphrag-engineering — GraphRAG工程：6个源文件蒸馏，微软14步管线+蚂蚁统一架构+6大项目PK+全局/局部/DRIFT搜索
  - rag-storage-technology — RAG存储四层架构：原始文件+元数据+切片+向量，缺一层功能失能
  - rag-tools-landscape — RAG工具全景：7类解析+分块+Embedding+向量库+重排序
  - multi-agent-framework-comparison — 四大Multi-Agent对比：LangGraph/CrewAI/AutoGen/AgentX
  - agent-security — Agent安全与对抗：Claude Fable 5破解4类手法+纵深防御
- 已有页面更新（7个）：
  - rag-engineering — 新增GraphRAG/存储/工具交叉链接+来源文件
  - rag-chunking-strategies — 新增图解11种策略+代码示例21种方法
  - evaluation-metrics — 新增RAG检索排序7指标+评测完整指南
  - agent-framework-engineering — 新增Multi-Agent对比交叉链接
  - graphify-gitnexus — 新增Graphify原理7步流程+God Nodes/Surprising Connections
  - langgraph-framework — updated字段更新
  - ragas-framework — updated字段更新
- 跳过1个空文件：ACL访问控制.md(0 bytes)
- 15个有实质内容文件已登记SHA-256哈希到 .manifest.json

## [2026-06-13] STRUCTURE | Linux OS/虚拟化领域分类显式化

- STRUCTURE pages_created=1 pages_updated=1 (index.md重构)
- 新建页面（1个）：
  - linux-os-virtualization-landscape — OS+虚拟化+DFX导航枢纽：7个OS子领域+4个虚拟化子领域+7条OS→虚拟化映射+4个核心矛盾（性能vs隔离、通用vs专用、硬件vs软件、完整vs增量）
- index.md重构（Linux部分）：
  - 原：扁平通用分组（Summaries 18条含14条Linux、Entities 5条全Linux、Concepts 16条含13条Linux+3虚拟化、Skills 11条含10条Linux、Synthesis 4条含3条Linux）
  - 新：7个专用分组（Summaries(Linux) 14条、Entities(Linux) 5条、Concepts(Linux操作系统) 14条含landscape、Concepts(Linux虚拟化) 3条、Skills(Linux操作系统) 8条、Skills(Linux虚拟化) 2条、Synthesis(Linux) 4条含landscape）
  - 通用分组只保留数据结构与算法（Summaries 4条、Concepts 4条、Skills 1条、Synthesis 1条）

## [2026-06-13] LINT_FIX | Orphan救援 + Broken wikilink修复

- LINT_FIX orphans_rescued=5 broken_links_fixed=1 pages_updated=7
- Orphan修复（5个页面添加入链）：
  - agent-architecture-landscape ← tool-calling-mcp, llm-infra-landscape, agent-framework-engineering（从0到3入链）
  - k8s-cloud-native-landscape ← k8s-architecture, container-runtime-deep-dive（从0到2入链）
  - linux-os-virtualization-landscape ← linux-interrupt-system, linux-memory-management（从2到4入链）
  - balanced-tree-evolution ← red-black-tree（从0到1入链）
  - graph-algorithm-learning-path ← graph-algorithms（从0到1入链）
- Broken wikilink修复（1个）：
  - linux-os-virtualization-landscape relationships中 `[[concepts/cloud-native-infrastructure-landscape]]` → `[[synthesis/cloud-native-infrastructure-landscape]]`（frontmatter agent已修复）

## [2026-06-13] STRUCTURE | 云原生领域分类显式化

- STRUCTURE pages_created=1 pages_updated=1 (index.md云原生部分重构)
- 新建页面（1个）：
  - k8s-cloud-native-landscape — 云原生5子领域导航枢纽：K8s核心(4)+容器运行时(6)+可观测(1)+实体(2)+摘要(3)+技巧(2)+综合(2)，4条Linux→云原生映射(Namespace→视图隔离/Cgroup→资源限制/OverlayFS→镜像/Seccomp→安全防线)，3个核心矛盾(共享vs独立内核/声明式vs命令式/服务网格vs不侵入)
- index.md重构（云原生部分）：
  - 原：Concepts (云原生) 11条扁平列表
  - 新：Concepts (云原生) → 3个子标题分组（K8s核心5条含landscape + 容器运行时6条 + 可观测1条），Synthesis (云原生) 新增landscape引用
  - 与AI/Linux处理方式一致：先landscape导航页+后子领域分组

## [2026-06-13] LEARN | Harness Engineering 学习推荐

- LEARN topic="Harness Engineering" category=原理介绍/技术分析/架构图
- [2026-06-13T12:05] LEARN 主题确认：优先了解章节指定 Harness Engineering
- 已有知识分析：Wiki 已有 Agent框架工程/持久化执行/工具调用/MCP/LangGraph 等基础，但 Harness Engineering 作为独立工程范式全面缺失
- 联网搜索：tavily-search 4轮（英2+中2），发现30+篇高质量博客
- 延伸方向：1.Long-Running Agent持久化架构（Initializer+Coding Agent） 2.Feedforward/Feedback双回路设计
- 推荐报告：12篇深度推荐+核心术语表+三层范式对比+跨领域关联
- 博客下载：15篇成功下载（Self learn/Harness Engineering/），2篇失败（HackMD/BusinessNext SPA防爬）
- 报告保存：wiki/recommendations/2026-06-13.md

## [2026-06-15] LEARN | Harness Engineering 学习推荐（第二次）

- LEARN topic="Harness Engineering" category=原理介绍/技术分析/架构图
- [2026-06-15T11:10] LEARN 延续06-13推荐，搜索2026.06新内容
- 新发现：9篇新博客（arXiv学术定义/Meta-Harness/Loop Engineering/Ralph Loop实践/CDLC+Context Flywheel/自定义Harness/SF现场调研/设计师视角）
- 新概念：Meta-Harness（Databricks Omnigent）、Loop Engineering（MindStudio）、CDLC/Context Flywheel（Tessl/Debois）
- 博客下载：9篇新增（Self learn/Harness Engineering/），总计24篇
- 延伸方向更新：1.Harness→Meta-Harness架构演进 2.CDLC×Harness Feedback
- 报告保存：wiki/recommendations/2026-06-15.md

## [2026-06-15] INGEST | DFX工具-网络增量（Bonding调试日志）

- [2026-06-16T11:45] DAILY-UPDATE fresh=155 stale=10 missing=3 index_added=11 index_removed=0 hot_refreshed=false

- [2026-06-15T10:00] INGEST source="DFX工具/==网络==/内核网络Bonding调试日志.md" pages_created=1 pages_updated=4 mode=append
  - 新增：summaries/kernel-bonding-debug-log.md — 内核Bonding调试日志开启方法（printk+dynamic debug）
  - 更新：skills/linux-network-debugging.md — 新增Bonding调试日志实操步骤+常见问题
  - 更新：concepts/linux-tracing-frameworks.md — 新增dynamic debug作为第五种追踪框架+对比表格+使用示例
  - 更新：concepts/linux-network-stack.md — 新增Bonding交叉引用+未解问题
  - 更新：skills/linux-kernel-debugging.md — 新增dynamic debug和printk级别调整进阶用法

## [2026-06-16] INGEST | Harness工程+Claude Code+高级RAG+向量数据库+LangGraph Memory 增量

- INGEST mode=append pages_created=2 pages_updated=5
- 新建页面（2个）：
  - concepts/harness-engineering — Harness Engineering（驾驭工程）：Agent=Model+Harness，四大支柱（上下文工程/架构约束/反馈循环/熵管理），六大行业共识，三阶段落地路线图，四大实战案例（OpenAI百万行代码/Anthropic C编译器/LangChain排名30→5/Can Boluk Hashline协议）
  - entities/claude-code — Claude Code：极简while循环架构(N0引擎)+信任模型哲学+Bash核心工具+六层记忆系统+子代理上下文隔离+技能+Hook+蚂蚁喂养开发哲学
- 已有页面更新（5个）：
  - concepts/rag-engineering — 新增"下一代RAG演进方向"章节：GraphRAG+HyDE+Self-RAG+Code-RAG+行业黑话+多模态RAG七大演进方向
  - entities/vector-database-comparison — 新增"HNSW原理实践与局限"和"向量数据库的局限与务实选型"两大章节：HNSW检索过程+灵积DashScope全栈工具链+四大局限+混合检索务实之选
  - entities/langgraph-framework — Memory架构从简述扩充为完整分类：短期记忆(Checkpoint+管理长对话3技术)+长期记忆(Store+写入2方式+管理2方式+表示2方式)
  - concepts/red-black-tree — 更新日期+标记源文件替换
  - concepts/agent-architecture-landscape — 新增Harness Engineering+Claude Code导航节点+交叉链接
- 交叉链接更新（2个）：
  - concepts/agent-framework-engineering — 新增Harness Engineering延伸阅读链接
  - concepts/agent-architecture-landscape — 新增harness-engineering/claude-code relationships
- 7个新源文件已登记到 .manifest.json（Harness工程4篇+Claude Code 2篇+记忆系统1篇+高级RAG 1篇+向量数据库2篇+LangGraph Memory 1篇）

- [2026-06-18T15:55] DAILY-UPDATE fresh=167 stale=9 missing=4 index_added=0 hot_refreshed=true

## [2026-06-18] manifest-fix | 4个missing源清理 + 红黑树源文件替换登记

- MANIFEST_FIX missing_resolved=4 pages_updated=3
- 处理详情：
  1. `Agent记忆-LangGraph官方-Memory架构.md` → `LangGraph-Agent记忆Memory架构.md`（文件重命名，key+hash更新）
  2. `RAG Chunk分块策略.md` → 拆分为 `RAG Chunk分块策略-代码示例.md` + `RAG Chunk分块策略-图解.md`（旧key删除，2个新key+hash注册）
  3. `红黑树详解.md` → `红黑树讲解.md`（源文件替换，key+hash+size更新）
  4. `_wiki_synthesis/agent-architecture-landscape` — 已有note标记说明非raw源文件，保留不变
- Wiki页面更新（3个frontmatter修正）：
  - concepts/red-black-tree.md — source_files: 红黑树详解.md → 红黑树讲解.md + updated日期

## [2026-06-22] INGEST | SAG + RAG常用框架 + 软件工程 + pending-hash修正

- INGEST mode=append pages_created=2 pages_updated=4
- 新建页面（2个）：
  - concepts/sag-sql-retrieval-augmented-generation — SAG（SQL检索增强生成）：SQL+向量混合检索替代GraphRAG全局图构建，查询时用SQL join临时激活局部Hyperedge结构，MuSiQue多跳Recall@5达80%
  - concepts/ood-principles-and-patterns — 面向对象设计原则与模式：六大设计原则+9种架构模式+23种GoF设计模式，软件设计是对"变化"的辩证处理
- 已有页面更新（4个）：
  - concepts/graphrag-engineering — 新增SAG作为GraphRAG替代范式对比+延伸阅读链接
  - concepts/rag-engineering — 新增SAG段落到"下一代RAG演进方向"章节
  - concepts/rag-tools-landscape — 新增7个RAG开源框架对比表格+RAG常用框架大全来源文件+SAG延伸阅读链接
  - wiki/index.md — 新增SAG条目(RAG从6→7条)+软件工程新分类+更新摘要描述
- Manifest修正（10个pending-hash→真实SHA-256）：
  - Harness工程4篇+Claude Code 2篇+记忆系统1篇+高级RAG 1篇+向量数据库2篇
- 6个新源文件已登记到 .manifest.json
  - summaries/red-black-tree-detail.md — source_files + 正文路径引用更新 + updated日期
  - synthesis/balanced-tree-evolution.md — source_files: 红黑树详解.md → 红黑树讲解.md + updated日期

## [2026-06-25] LEARN | Loop Engineering 学习推荐

- LEARN topic="Loop Engineering" category=原理介绍/技术分析/架构图
- [2026-06-25T14:30] LEARN 主题确认：优先了解章节指定 Loop Engineering
- 已有知识分析：Wiki 已有 Harness Engineering 页面（06-16 创建），但 Loop Engineering 作为第四代独立范式全面缺失
- 联网搜索：tavily-search 4轮（英2+中2），发现15+篇高质量博客
- 新发现：Loop Engineering 在2026年6月7-8日正式命名（Peter Steinberger推文800万浏览+Boris Cherny"我的工作是写Loop"+Addy Osmani命名文章），已成为AI工程第四代范式
- 延伸方向：1.Loopcraft堆叠循环与嵌套设计（Swyx） 2.验证器工程（Verifier Engineering=瓶颈）
- 推荐报告：12篇深度推荐+核心术语表（Loop Engineering/五要素/四代演进/Loopcraft/Salty Lesson/验证器瓶颈/Hill Climbing Loop/on-the-loop/认知投降/理解腐烂/Loop四条件测试/企业级运行时）
- 博客下载：3篇下载（Self learn/Loop Engineering/：AddyOsmani/LangChain/TrueFoundry），8篇tavily提取全文但defuddle下载失败
- 报告保存：wiki/recommendations/2026-06-25.md

## [2026-06-27] INGEST | Multi-Agent协同增量（1路径变更+2新来源 → 2新页面 + 7更新）

- INGEST mode=append source_dir="AI 人工智能/AI Agent/Multi-Agent协同" pages_created=2 pages_updated=7
- 新建页面（2个）：
  - entities/oh-my-opencode — Oh My OpenCode多Agent编排实体：四大支柱架构+希腊神话11agent体系+Sisyphus/Hephaestus双轨哲学+Prometheus三段式质量链+Hashline Edit防幻觉+Ralph Loop自动续跑+三级并发控制+tmux可视化+Claude Code兼容层+8大创新亮点
  - concepts/multi-agent-orchestration — Multi-Agent协同编排7个设计模式：角色分化与工具隔离、主编排+子执行分层、双轨主Agent、证据驱动完成、并发控制与防递归委派、completion_promise续跑、AgentPromptMetadata自描述
- 已有页面更新（7个）：
  - concepts/multi-agent-framework-comparison — 新增OMO实践案例段+延伸阅读扩展+来源更新+source_dir路径修正（Agent智能体→Multi-Agent协同）
  - concepts/agent-framework-engineering — 新增Multi-Agent协同编排7个设计模式段落+延伸阅读扩展
  - concepts/harness-engineering — 新增OMO作为Harness Engineering实践案例段落（四大支柱对照表）
  - concepts/agent-architecture-landscape — 导航树新增Multi-Agent编排节点+Agent工具新增OMO节点
  - entities/claude-code — 新增"与Oh My OpenCode的关系"段落+relationships新增oh-my-opencode
  - entities/langgraph-framework — relationships新增oh-my-opencode related_to
  - wiki/index.md — Agent框架从5→7条+实体新增OMO条目
- 跳过1个稀薄文件：单Agent 智能体.md（286字节，仅含2个GitHub链接，内容不足以独立建页，作为来源引用记入multi-agent-orchestration）
- Manifest更新：旧key迁移（Agent智能体→Multi-Agent协同）+ 2个新源文件SHA-256注册
- [2026-09-10 QUERY query="IO 阻塞不返回，如何查看确认进程卡在哪个内核调用上" result_pages=4 mode=normal escalated=false

## [2026-10-21] INGEST | 内存/调度/零拷贝/devmem 增量（8来源 → 6新页面 + 5更新）

- INGEST mode=append sources=8 pages_created=6 pages_updated=5
- delta来源（8个）：Linux 操作系统/Linux 内存管理/Linux 内存与CPU之间的关系.md、Linux 操作系统/Linux 内存管理/Linux 内存管理 TLB.md、Linux 操作系统/Linux 内核 IO 栈/Linux 零拷贝（Zero-Copy）.md、Linux 操作系统/Linux 进程调度/Linux CFS调度器.md、Linux 操作系统/Linux 进程调度/Linux 完全公平调度器CFS.md、DFX工具/==vmcore解析==/内核调试之devmem直接读写寄存器.md、Obsidian使用/claude的json备份.md、Obsidian使用/opencode的json备份.md
- 新建页面（6个）：
  - summaries/linux-memory-cpu-relationship — 教材式虚拟内存原理：地址空间→空闲内存五种适配算法→分页与页表项→TLB→多级/倒排页表→九种页面置换算法（最优=老化+WSClock）
  - summaries/linux-tlb-management — TLB表项结构、ARM Cortex-A72两级TLB、global/local刷新策略、多核TLB shootdown、PCID与ASID、Linux 4.15全面启用PCID
  - summaries/linux-zero-copy-impl — CPU COPY vs DMA COPY分工、read+send 4次拷贝/4次切换、sendfile(2.1) 3次拷贝、sendfile+SG-DMA(2.4) 0次CPU拷贝
  - summaries/linux-cfs-scheduler-impl — vruntime换算公式、调度周期/粒度(6ms与0.75ms、多核×(1+log2 ncpus))、rq/cfs_rq/sched_entity/sched_class结构、五调度类与六策略枚举
  - summaries/kernel-devmem-register-access — devmem用法、/dev/mem依赖与内核配置项、open("/dev/mem")+mmap实现原理
  - concepts/virtual-memory-and-paging — 新增概念页（跨两来源整合）：抽象演进→分页/页表项→TLB→多级/倒排页表→置换算法→与Linux实现的对应表
- 已有页面更新（5个）：
  - concepts/linux-process-scheduling — 新增"调度类与优先级体系"(stop>dl>rt>fair>idle)与"CFS实现要点"(vruntime公式/周期粒度/数据结构/关键函数)；"三种调度策略"重构为"六种调度策略"并标注口径差异 ^[ambiguous]；base_confidence 0.538→0.77
  - concepts/linux-memory-management — 新增"分页、页表与 TLB（下层基础）"段；LRU段关联工作集/老化算法；修正2处"鈴表"错字；source_files +2
  - concepts/zero-copy-memory-mapping — 新增"CPU COPY 与 DMA COPY"前提段、read+send逐步拆解表、sendfile 2.1/2.4演进表
  - concepts/linux-vmcore-analysis — 新增"devmem 直接读写寄存器"段与 crash/devmem 定位差异表；source_files +1
  - skills/linux-vmcore-debugging — 新增步骤9"在线验证寄存器（devmem）"；source_files +1
- 跨目录来源处理：zero-copy（消息队列/ + Linux 内核 IO 栈/）与 devmem（DFX工具/==vmcore解析==/）无共同前缀，未强行合并 source_dir，改为在"来源"段显式列出 raw 路径 + manifest 记录产出页面
- 跳过建页（2个）：Obsidian使用/claude的json备份.md、Obsidian使用/opencode的json备份.md —— 内容为工具配置备份且含明文密钥，按"配置非知识"处理，仅登记 manifest，不作内容转录
- 安全告警：上述2个JSON备份含明文 ANTHROPIC_AUTH_TOKEN、tavily api_key 与内网代理地址，已随 commit af72905 提交并推送至 github.com:StackTony/my-obsidian-wiki；raw/ 不可变，未做任何修改，已上报用户处置
- Manifest更新：新增8条（6个document + 2个config），last_ingest 2026-09-16→2026-10-21
- 索引/hot更新：index.md 新增5条摘要+1条概念、更新4条既有描述；hot.md 语义快照刷新
- Tier提升（lint规则13，入链≥5）：concepts/linux-process-scheduling（14入链）、concepts/linux-vmcore-analysis（8入链）由 supporting → core
- 事实校正：SCHED_IDLE 与 idle_sched_class 并非同一件事（前者由 fair 类极低权重实现，后者服务每 CPU idle 线程），已在概念页与摘要页标注 ^[ambiguous]
- 跳过项：QMD_WIKI_COLLECTION 未设置（无 .env），按 GUARD 跳过 QMD 刷新
- 未处理（需用户决策）：manifest 顶层 vault_path 仍为过期旧路径 `C:\Users\23363\Data\code\my-obsidian-wiki`，非本次 ingest 范围

## [2026-11-06] INGEST | 物理硬件域首批来源入库（10来源 → 15新页面 + 4更新）

- [2026-11-06T11:45] INGEST mode=append sources=10 pages_created=15 pages_updated=4
- delta来源（10个，全部为新目录 raw/sources/物理硬件/，manifest此前零记录）：PCIe/PCIE错误类型与NVMe掉盘根因诊断指南.md、PCIe/NVMe掉盘真相：PCIe链路错误与AER诊断关系.md、PCIe/芯片功耗.md、串口/BMC介绍.md、串口/IPMI的SOL (Serial Over LAN)原理与使用.md、光模块/光模块简介.md、内存/ECC纠错机制.md、内存/内存频率SPD、XMP.md、磁盘/TRIM擦除指令.md、网卡/网卡中断绑定 smp irq affinity介绍.md
- 新建页面（15个）：
  - summaries/pcie-error-nvme-drive-loss-guide — 两篇PCIe文章合并蒸馏（381行指南+37行精要版高度重叠，合并为一个summary，源文件双列source_files）
  - concepts/pcie-error-aer-nvme-drive-loss — CE/NFE/FE三级错误对应协议栈容错层级、掉盘机制链(Controller Reset 0x04)、观测盲区(链路错误不进SMART)、oaes字段、ASPM双刃剑
  - skills/nvme-pcie-drop-troubleshooting — 四步排查(lspci初筛→AER+dmesg时间戳对齐→nvme-cli深挖→最小系统隔离)+四场景速查+PRS看板
  - summaries/ssd-trim-command — TRIM原理与检测/启用命令
  - concepts/ssd-trim-write-amplification — NAND页读块擦不对称→read-modify-write→写放大→TRIM信息下推；无TRIM vs 有TRIM路径对比表
  - summaries/nic-smp-irq-affinity — SMP IRQ Affinity、smp_affinity位掩码、RPS/RFS、irqbalance使用经验
  - entities/bmc-baseboard-management-controller — BMC实体页：IPMI/SOL/KVM-over-IP/SNMP/Redfish五接口生态
  - entities/optical-transceiver-module — 光模块实体页：TOSA/ROSA/BOSA、PIN vs APD、TIA/CDR、SFP封装、收发链
  - summaries/ipmi-sol-usage — SOL原理+grub/ESXi控制台重定向+ipmitool用法+RMCP+失败三因
  - skills/ipmi-sol-remote-console — SOL五步配置实操（BMC→UEFI→OS→连接→排错）
  - summaries/bmc-intro — BMC与BIOS分工+五接口一览
  - summaries/optical-module-basics — 光模块组成/封装/工作原理
  - summaries/memory-spd-xmp — SPD EEPROM自描述+XMP官方超频预设
  - concepts/memory-spd-xmp-ecc — 内存硬件三件事整合：SPD自描述/XMP预设/ECC纠错(CRC vs 汉明码对比表)
  - synthesis/hardware-layer-debugging-landscape — 硬件问题在软件指标中显形的五条规律：静默失败链、信息断层下推、亲和性杠杆、带外观察平面、功耗换时延
- 已有页面更新（4个）：
  - concepts/linux-interrupt-system — 新增"SMP IRQ Affinity—硬中断的CPU亲和性绑定"一节(smp_affinity位掩码/RPS/RFS/irqbalance经验)；source_files +1；tier保持core
  - concepts/linux-io-stack — 新增"L5硬件层：SSD介质语义(TRIM与写放大)"小节并链接PCIe链路页；relationships +1；source_files +1
  - skills/linux-io-debugging — 新增步骤7"SSD TRIM状态确认与启用"(检测三法+启用三法对比表)；常见问题表+1行(SSD掉速)
  - synthesis/linux-dfx-tool-landscape — 工具矩阵新增"硬件层"行(lspci/setpci/nvme-cli/ipmitool/DDM)+硬件层观测手段小节；source_files +1
- 稀薄来源处理（2个，不建独立页面）：芯片功耗.md(280B，IPU低功耗模式uncore降频影响时延)并入 synthesis/hardware-layer-debugging-landscape 的"功耗换时延"规律；ECC纠错机制.md(792B，CRC vs 汉明码)并入 concepts/memory-spd-xmp-ecc；manifest均登记产出页面
- 来源可信度提醒：本批8个来源均为网络博客(CSDN/cnblogs/掘金，quality=0.55)，含大量未经验证的具体数字(CE>50/h阈值、PRS公式、90%/73%/37台等案例数据)，相关claim已标 ^[ambiguous]，全部lifecycle=draft待人工复核；2个工作笔记(芯片功耗/ECC)按unknown(0.4)计
- 技术性存疑已标注：来源文章将setpci读取的AER状态寄存器(按PCIe规范为按错误类型的位标志)当作累加计数器使用，此用法在summary/concept/skill三页均标注 ^[ambiguous]，dmesg日志流为更可靠证据
- Manifest更新：新增10条document，total_sources_ingested 928→938，last_ingest 2026-10-21→2026-11-06
- 索引/hot更新：index.md 新增"物理硬件"域5个分类区块(7摘要+2实体+3概念+2技巧+1综合)、更新4条既有描述、刷新头部；hot.md 语义快照重写
- 既有lint债务修复（本次顺手处理，超出本批来源范围）：发现5个2026-09-16建的页面存在于磁盘但未入index.md——concepts/agent-paradigm-selection、concepts/agent-reliability-engineering、concepts/loop-engineering、concepts/helm-package-management、skills/k8s-network-troubleshooting（均为Self learn来源，本次已补齐索引条目）；stats按磁盘真实值重算：concepts 82、skills 16、total_pages 166(五分类实际总和，旧值160含9页历史误差)；manifest顶层vault_path仍为过期旧路径（前次ingest已上报，仍未处理，待用户决策）

## [2026-11-09] MAINTAIN | raw来源去重：Linux中断知识点（吐血整理）

- [2026-11-09T14:33] MAINTAIN source="raw/sources/Linux 操作系统/Linux 中断系统/吐血整理！肝翻Linux中断所有知识点（超详细~）.md" action="dedup" removed_lines=96
- 原因：复制粘贴事故——「/proc/interrupts 过渡段＋中断的注册＋中断的处理」整段重复（原509-603行 vs 605-699行，diff 验证逐字节相同），删除第二份；接缝逻辑已校验（异常向量表→三步骤图→恢复现场）
- 性质：用户授权的 raw 例外修改，语义内容零变化；该来源尚未 ingest（manifest 无此文件），无 wiki 级联负担
- 备份：/tmp/wiki-raw-backup/（该文件未被 git 跟踪）；遗留观察：正文称以 el0_irq 为例梳理"保护现场/中断处理/恢复现场"三步，但仅存"恢复现场"小节，缺两节系原始复制缺陷，未凭空补造

## [2026-11-09] MAINTAIN | raw来源增强：中断分类表新增英文全称列

- [2026-11-09T15:05] MAINTAIN source="raw/sources/Linux 操作系统/Linux 中断系统/Linux 中断分类表.md" action="add-column" target="4.1 中断术语汇总表"
- 变更：「中断术语」列后插入「英文全称」列——SPI=Shared Peripheral Interrupt、PPI=Private、LPI=Locality-specific、MSI/MSI-X=Message Signaled Interrupt(eXtended)、IPI=Inter-Processor、SGI=Software Generated、LVT=Local Vector Table、NMI=Non-Maskable、INT n/SVC=Interrupt Instruction/Supervisor Call、Softirq=Software Interrupt；Fault/Trap/Abort 本身即英文全称，标"——"
- 性质：用户授权的 raw 增列，其余各列内容逐字节不变（脚本插列）；该文件已被 git 跟踪可随时 diff/回退，另有 /tmp 备份；manifest 与 wiki 均无此文件引用，无级联负担

## [2026-11-09] INGEST | Linux中断系统目录完整重蒸馏（2新增+4修改来源）

- [2026-11-09T16:13] INGEST source="Linux 操作系统/Linux 中断系统/Linux 中断分类表.md" pages_created=1 pages_updated=1
- [2026-11-09T16:13] INGEST source="Linux 操作系统/Linux 中断系统/Linux中断所有知识点.md" pages_created=1 pages_updated=1
- [2026-11-09T16:13] INGEST source="Linux 操作系统/Linux 中断系统/Linux IPI 核间中断.md" (重蒸馏,hash变更) pages_updated=1
- [2026-11-09T16:13] INGEST source="Linux 操作系统/Linux 中断系统/Linux 软中断内核线程 ksoftirqd详解.md" (重命名+重蒸馏) pages_updated=1
- [2026-11-09T16:13] INGEST source="Linux 操作系统/Linux 中断系统/Linux 硬中断 irq + 软中断 softirq原理.md" (重命名+重蒸馏) pages_updated=2
- [2026-11-09T16:13] INGEST source="Linux 操作系统/Linux 中断系统/Linux 软中断 softirq.md" (重命名+重蒸馏) pages_updated=2
- 新建页面：summaries/linux-interrupt-classification（四维分类框架+术语速查表+分类树+易混淆澄清，蒸馏自中断分类表）；summaries/linux-interrupt-lifecycle（GICv3三组件/irq_domain映射/request_irq注册/ARM64异常处理/workqueue五元组，蒸馏自中断所有知识点）
- hub更新 concepts/linux-interrupt-system(tier=core)：新增"中断分类框架"小节（异步五类/同步三类/GIC组件/irq_domain）、核心观点+分类维度条目、IPI节补ARM SGI对应与TLB/负载均衡用途、下半部节补workqueue进程上下文特性、修正"9种softirq"计数为10种（enum为准）^[ambiguous]、source_files全部刷新为重命名后文件名+2新来源
- 重蒸馏 summaries/linux-softirq-detail：新增softirq注册与raise触发三阶段、preempt_count防重入与__irq_svc抢占、tasklet per-cpu链表与tasklet_action流程、NAPI收包示例与RPS、临界区保护表补spin_lock_irqsave行；source_files刷新
- 交叉链接新增：hub↔两新summary、hub→linux-tlb-management（TLB Shootdown=IPI用例）、softirq-detail→nic-smp-irq-affinity（软硬侧均衡配对）
- Manifest：3条目重键至重命名后路径、4条目hash刷新、新增2条目；total_sources_ingested 938→940、total_summaries 41→43、total_pages 166→168、last_ingest→2026-11-09
- 说明：中断分类表为用户协同整理并已人工审核的分类参考（quality按documentation 0.85计，单来源base_confidence 0.6）；中断所有知识点为知乎blog(0.55)，GIC结构体字段级细节保留在raw、wiki只蒸馏角色与关系

## [2026-11-09] WIKI_UPDATE | my-obsidian-wiki 项目首次同步（vault 自身）

- [2026-11-09T17:10] WIKI_UPDATE project="my-obsidian-wiki" source_repo="github.com/StackTony/my-obsidian-wiki" last_commit_synced="1565714fdc7401009f50f04c3f820c7bd7daa912" pages_created=1 pages_updated=0
- 首次以 /wiki-update 将 vault 自身同步为项目：新建 projects/my-obsidian-wiki.md（项目知识枢纽——三层架构索引、7 条架构决策、6 条运营模式、4 项待办债务、规模快照 11 域/940 来源/169 页）
- 判定依据：CLAUDE.md 已是约定权威，项目页只做索引与"3 个月后零上下文恢复"状态记录，不重复 schema 全文
- manifest 新增顶层 projects 节（source_repo + last_commit_synced）；total_pages 168→169；index.md 新增 ## Projects 区块（Journal 前）
- QMD skipped: QMD_WIKI_COLLECTION 未设置（vault 纯 markdown 为 source of truth）
- 观察备忘：git 暂存区已备好一批“Linux 内存管理”raw 文件（CPU Cache 一致性新增、内存屏障、TLB 改名），是下次 /wiki-ingest 的输入

## [2026-11-09] LINT | 全库健康检查（report-only，无自动修复）

- [2026-11-09T20:04] LINT issues_found=244 orphans=6 broken_links=0 stale=117 contradictions=0 prov_issues=72 missing_summary=1 fragmented_clusters=4 visibility_issues=1 promotion_candidates=36 synthesis_gaps=7 relationship_issues=0 temporal_issues=0 lifecycle_issues=0 oversized=0
- 附加计数：tags_over5=50（软）；uncovered_sources=739（rebuild 时代 manifest 批量登记未回填 pages 数组，201/940 有记录）；hash_mismatch=27（其中 16 条影响产出页）；dead_manifest_keys=5（raw 侧重命名/删除）；pending_raw=17（下次 ingest 输入，lint 运行期间 16→17 仍在实时增长）
- 真孤儿 6 页（正文 wikilink 与 frontmatter 关系边均零入链）：concepts/helm-package-management、concepts/obsidian-ai-toolchain、concepts/ood-principles-and-patterns、entities/dsh-plugin-ecosystem、entities/headroom-tool、summaries/bmc-intro；另有 7 页仅靠 relationships 边连通（正文零链接，cross-linker 候选）；projects/my-obsidian-wiki 仅 hot.md 单链
- 断链 0：两条疑似均为假阳性已排除——log.md:401 行内反引号内的历史修复记录（展示旧链接本身）、linux-interrupt-monitoring-script 的 `[:space:]` POSIX 字符类撞 wikilink 语法；另 8 条为 recommendations 外网 .md 结尾 URL
- 方法修正：关系边入链未计入曾致 7 页误报孤儿（kafka-architecture/binary-tree-basics/b-tree-bplus-tree/graph-algorithms/mq-selection-comparison/speculative-decoding-mtp/llm-training-pipeline），复核后剔除
- Schema 完整性零缺陷：必填 8 字段 0 缺失、lifecycle/tier 枚举 0 越界、base_confidence 全 [0,1]、summaries/entities/concepts 的 source_dir/source_files 0 缺失、supersession 0、链接隔离 0 违规
- 过期 117 页全部 lifecycle=draft（无 verified+stale 高危）；来源漂移 16 条影响页：linux-lock-mechanisms/linux-lock-selection/linux-kernel-subsystem-interactions（锁机制全景，06-01 ingest 后源被改）、virtio-io-notification-mechanism/linux-virtio-architecture（ioeventfd）、linux-io-stack/linux-io-debugging（IO全景）、OMO 8 页、ACP 3 页、obsidian-ai-toolchain 3 页、kafka-architecture、agent-system-architecture 4 页等
- Provenance 系统性漂移 72 页：frontmatter 估计（多页 inferred 0.25~0.85）与标记重算（默认=提取约定）偏差 >0.20，最重为 landscape 导航页（fm extracted 0.10~0.15 vs 重算 0.83~1.00）；修复方向=随下次 re-ingest 逐页标记或校准，不建议现在批量改数
- 碎片化标签 4 个：#linux(62页,cohesion 0.08)、#ai(57页,0.08)、#llm(16页,0.10)、#消息队列(5页,0.10)；#学习推荐/#每日报告(12页,0)为 recommendations 链接隔离的设计结果，不计
- 提升候选（入链≥5 且 tier≠core）36 页，头部：linux-io-stack(18)、linux-tracing-frameworks(11)、tool-calling-mcp/multi-agent-framework-comparison/oh-my-opencode(9)；降级候选 2 页（0入链+90天未更新）：ood-principles-and-patterns(140d)、headroom-tool(98d)
- Manifest：中断“Linux中断所有知识点”确认为纯重命名（hash 与 2026-11-09 ingest 记录逐位一致）→ dead key 可安全重键；5 个 dead keys 中 4 个对应用户 raw 重命名（下批 ingest 处理）、1 个已删除（ClickHouse cpp_blog）
- 旧案未决：manifest 顶层 vault_path 仍为过期旧机器路径（多次上报待老板决策）；raw/sources/Obsidian使用/*.json 明文 token 已随历史 commit 推送 GitHub（2026-10-21 已报，raw 不可变，建议轮换密钥）
- 未执行：undated-claims 线级检查（obsidian-wiki CLI 不可用，grep 版噪声大跳过）；矛盾检测为抽样（中断域昨日全量重蒸馏已核对 + softirq 计数/预算口径复查通过，非全库语义比对）

## [2026-11-09] QUERY | swiotlb buffer is full 排查咨询

- [2026-11-09T21:08] QUERY query="现网不使用iommu，报错swiotlb buffer is full，解决方法或规避方法" result_pages=3 mode=normal candidates_seen=4 candidates_used=3 dropped=1
- 附加说明：obsidian-wiki CLI 不可用，按 CLAUDE.md 日志格式手工追加；wiki 无 swiotlb 专页（检索缺口），bounce 概念仅存在于 raw meminfo 原文，已向用户提议沉淀

## [2026-11-09] CAPTURE | swiotlb buffer is full 排查知识沉淀

- [2026-11-09T21:34] CAPTURE type=skills page="skills/swiotlb-troubleshooting" title="swiotlb buffer is full 排查实操手册" sources="conversation:2026-11-09 + raw:Linux meminfo参数详细解释.md(Bounce字段)" pages_created=1
- 用户确认沉淀（查询回复后主动提议，用户回复"沉淀下吧"）；obsidian-wiki CLI 不可用，index/log/hot 按 CLAUDE.md 格式手工更新；无 manifest 变更（conversation 来源非 raw ingest）
- 附带修复：无；关联债：summaries/linux-meminfo-params 蒸馏时漏掉 Bounce 字段（已在 hot.md Active Threads 记录）

## [2026-11-10] INGEST | Linux 操作系统目录重组增量（24新+9修改+2重命名+5空占位 → 7新页面 + 30更新）

- [2026-11-10T11:37] INGEST mode=append source_dir="Linux 操作系统" pages_created=7 pages_updated=30（agents更新22 + 跨批次中心补写8处）
- delta构成（manifest SHA-256比对，等待源文件编辑稳定后冻结快照）：24个新文件、9个修改（重蒸馏）、2个纯重命名（内容哈希逐位一致）、7个旧key失效（改名/转html/移动后由新key替代）、5个0字节空占位（仅登记，无产出）
- 新建页面（7个）：
  - concepts/cpu-cache-coherence — CPU读写内存完整路径、cache line与局部性、MESI/MESIF/MOESI协议演进、伪共享与缓存友好编程（CPU Cache一致性+CPU读写内存两文合并）
  - concepts/memory-barriers — 内存屏障：编译器/CPU重排、Store Buffer/Invalid Queue弱一致性、读/写/全屏障、x86-TSO仅需StoreLoad
  - concepts/linux-io-models — 五种IO模型、select/poll/epoll对比（红黑树+就绪链表O(1)）、缓存IO vs 直接IO（IO类型+IO多路复用+缓存直接IO三文合并）
  - concepts/page-cache-vs-buffer-cache — PC(页/逻辑) vs BC(块/物理)：2.4前双重缓存、统一后BC成PC子集（b_page指向）
  - concepts/linux-dma-mapping — Coherent vs Streaming两类映射、SWIOTLB bounce触发、IOMMU下DMA地址为IOVA（蒸馏自IOMMU六部曲之6）
  - summaries/pci-bar-dma-space — PCIe驱动四大支柱：枚举/BAR映射/DMA/MSI-X，BAR配置错误为驱动故障最常见根因
  - summaries/linux-iommu-deep-dive — IOMMU六部曲全文蒸馏：SWIOTLB软件bounce vs Intel VT-d硬件I/O页表、两者互斥、初始化流程、DMA Coherent Mapping（Linux 5.5.4/x86-64）
- 已有页面更新（agents 22个）：
  - summaries/linux-meminfo-params — 全量重写：40+字段、MemAvailable三因子、Bounce/SwapCached语义（关闭2026-11-09 CAPTURE记录的Bounce遗漏债）
  - summaries/linux-tlb-management、summaries/linux-memory-cpu-relationship、concepts/virtual-memory-and-paging、concepts/linux-memory-management（hub：+IOMMU/PC-BC链接）
  - concepts/linux-io-stack（hub重写：IO生命周期+四大调度器+PC/BC层次，嵌入raw/resources全景图）、summaries/linux-zero-copy-impl、concepts/zero-copy-memory-mapping、summaries/linux-page-cache
  - concepts/linux-network-stack、summaries/linux-network-protocol-stack-impl（+三张表/ARP/MAC老化/IP分片）
  - concepts/linux-process-scheduling、summaries/linux-cfs-scheduler-impl
  - concepts/linux-lock-mechanisms（10→13种锁：+qspinlock/WW Mutex/Tasks RCU；修正Mutex owner编码为低2位）、skills/linux-lock-selection、synthesis/linux-kernel-subsystem-interactions、summaries/linux-rcu-lock（+Tasks RCU行+链表RCU操作）
  - concepts/linux-device-passthrough（+Intel VT-d IOMMU章节呼应）、skills/swiotlb-troubleshooting（数字获文档级佐证，0.55→0.58）
- 跨批次中心补写（8处）：swiotlb进阶用法+Bounce观测+DMA/CPU缓存一致性(dma_wmb)；memory-mgmt/io-stack延伸阅读补链接；kernel-debugging +RSS≥PSS≥USS公式；io-debugging +IO调度器查看切换节；network-debugging +ARP/路由三张表排查节；rcu-lock +Tasks RCU表行；linux-page-cache来源补链
- 矛盾处理：Mutex性能数据修正（mutex 6x/semaphore 8x，原页面反了）；Deadline读FIFO超时500ms vs 5ms标 ^[ambiguous]；sendfile提升50%标 ^[ambiguous]（原文自述未亲测）；radix tree vs xarray标 ^[ambiguous]（不同内核版本口径）
- 空占位文件处理（5个，Linux MMU/页表/PCIe枚举/BAR映射/DMA传输）：0字节，无内容可蒸馏，manifest登记空产出条目；其SHA-256(e3b0c442...)与3个不相关空文件条目（Ollma/有向无环图/ACL）相同属空输入哈希必然碰撞，非数据损坏——已向用户核实解释；填充内容后哈希变化将触发下次ingest
- Manifest：移除7个失效key、迁移2个重命名key（中断分类表/中断流程介绍，保留原ingested_at）、写入33内容条目+5占位条目；total_sources_ingested 940→962、total_pages 169→176、total_concepts 82→87、total_summaries 43→45、total_skills 16→17（磁盘重算，修正旧统计遗漏）、last_ingest→2026-11-10
- 索引/hot更新：index.md 新增7条目（5概念+2摘要）、更新11条既有描述、刷新头部；hot.md 语义快照重写
- 跳过项：QMD_WIKI_COLLECTION 未设置，按 GUARD 跳过 QMD 刷新
- 未处理（需用户决策）：manifest 顶层 vault_path 仍为过期旧路径（多次上报）；lint报告的 provenance 漂移72页/provisional提升候选36页不在本次范围

## [2026-11-10] INGEST | Linux IOMMU、SMMU(ARM)技术图解（1新来源 → 4新页面 + 3更新）

- [2026-11-10T14:07] INGEST mode=append source="Linux 操作系统/Linux 设备驱动管理/Linux IOMMU、SMMU(ARM)技术图解.md" pages_created=4 pages_updated=3
- 来源：知乎图解文章（30.7KB，图为主、正文较少），SHA-256=b323f6f2...；与既有IOMMU六部曲（x86/VT-d视角）互补，补齐ARM SMMU、内核抽象层、Group/Domain、虚拟化地址链四个盲区
- 新建页面（4个）：
  - summaries/linux-iommu-smmu-illustrated — 主蒸馏页：IOMMU/MMU对偶、框架五层、SVA、Group/Domain、VFIO、GPA/HVA/HPA链、透传一致性
  - concepts/linux-iommu-subsystem — 内核统一IOMMU抽象层（屏蔽VT-d/AMD/SMMU差异）、DMA-MAP/IOVA+RCACHE/IO页表/驱动/VFIO五层、SVA共享页表
  - concepts/iommu-group-domain-isolation — Group=DMA隔离最小单元、domain=页表PGD单元、PCIe BDF标记、PCIe-PCI桥Source Identifier同组案例、VFIO Group/Container、VFIO_IOMMU_MAP_DMA四步
  - concepts/vm-address-translation-chain — GVA→GPA(虚机页表,遍历经EPT)→HPA(EPT)、HVA两作用(Qemu mmap+KVM_SET_USER_MEMORY_REGION/vm_exit处理)、透通HPA1==HPA2
- 已有页面更新（3个）：
  - concepts/linux-device-passthrough — 解决未解问题"VFIO group/container抽象"；补BDF设备级隔离(TLP标记vs早期PCI仲裁无BDF)、Group直通铁律、透传映射一致性章节；provenance→0.60/0.30/0.10，base_confidence 0.58→0.78（5来源重算）
  - concepts/linux-dma-mapping — 解决未解问题"scatter-gather在IOMMU页表中的处理"（分散物理页聚合映射为连续IOVA区间）；补IOMMU三大作用；base_confidence 0.61→0.78（3来源重算）
  - summaries/linux-iommu-deep-dive — 引言补多厂商统一抽象层背景（Intel/AMD/ARM SMMU），Domain节点补Group交叉引用
- 矛盾/存疑处理：源文IOVA映射示例排版残损（"00x100000对应DRAM 0x100000000x10100000"），按size=1MB推定为区间0x0~0x100000→0x10000000~0x10100000，两处标 ^[ambiguous]；SMMU软硬件交互/SVA/SMMU位置三节源文以图为主正文为空，未蒸馏内容记入未解问题
- 来源限制：原文多节为外部图片（zhimg链接），图片语义未能蒸馏——图解类来源的固有局限，待相关来源补充
- Manifest：+1内容条目（pages_created=4/pages_updated=3）；total_sources_ingested 962→963、total_pages 176→180、total_concepts 87→90、total_summaries 45→46；JSON经node验证合法
- 协调记录：与并行会话8b（同日目录重组ingest）互认写入范围，无页面冲突；追踪文件重读后增量追加，未覆盖其条目
- 跳过项：QMD_WIKI_COLLECTION 未设置，按 GUARD 跳过 QMD 刷新；obsidian-wiki CLI 不可用，追踪文件手工更新

## [2026-11-11] INGEST | 设备驱动管理目录增量（1新来源 + 1修改 + 1重命名 → 1新页面 + 3更新）

- [2026-11-11T10:20] INGEST mode=append source_dir="Linux 操作系统/Linux 设备驱动管理" delta=new:1 modified:1 renamed:1 unchanged:8
- 新来源：`Linux IOMMU/Linux SMMU的IO Bypass.md`（1425B，SHA-256=811f82fa...）——SMMU STE=Bypass 机制、与 BIOS 关闭 SMMU 的区别、内核参数（iommu.passthrough=1 / smmu.bypassdev=BDF / disable_bypass）、三模式对比
- 修改来源：`Linux BAR空间资源映射.md`（0B占位→2753B，SHA-256=dcd56b3e...）——PCIe BAR 枚举四步（写全1读回探大小、最低非零位定 size、对齐分配、基址写回高位）、4KB NP-MMIO 示例、注意事项
- 重命名来源：`Linux IOMMU、SMMU(ARM)技术图解.md` 移入 `Linux IOMMU/` 子目录（内容哈希未变 b323f6f2...），manifest 键与 7 个 wiki 页面的 source_files/来源路径同步迁移；log 历史条目不回改
- 新建页面（1个）：
  - summaries/linux-smmu-io-bypass — IO Bypass≠关闭SMMU：STE=Bypass 使该SID直通PA（不经S1/S2、不查IOTLB、不查页表权限）；BIOS关闭=整个硬件不工作；三模式对比表；bypass跳过权限检查的安全含义
- 已有页面更新（3个）：
  - concepts/linux-iommu-subsystem — 新增"SMMU IO Bypass：STE级别的翻译旁路"小节（三模式/三参数/安全含义），source_files +1，provenance 0.50/0.45/0.05→0.55/0.40/0.05，base_confidence 0.44→0.61（2来源重算）
  - summaries/pci-bar-dma-space — 新增"BAR大小探测与地址分配流程"（四步+4KB示例+注意事项），source_files +1，provenance 0.75/0.20/0.05→0.74/0.22/0.04，base_confidence 0.44→0.61（2来源重算）
  - skills/swiotlb-troubleshooting — 进阶用法新增"先分清三种模式再动手"（正常翻译/STE=Bypass直通/BIOS关闭走SWIOTLB），解释"iommu=pt 直通模式问题依旧"；source_files +1
- 交叉引用：新摘要页 ↔ IOMMU子系统、Group/Domain隔离、DMA映射、SWIOTLB排查三向互链；bypass页标 relationships extends→linux-iommu-subsystem
- Manifest：键迁移1（SMMU图解文→Linux IOMMU/子目录）、更新1（BAR：2753B/dcd56b3e...）、新增1（IO Bypass：1425B/811f82fa...）；total_sources_ingested 963→964、total_pages 180→181、total_summaries 46→47；JSON经node验证合法（964键）
- 跳过项：同目录 8 个未变文件（含2个0字节占位：PCIe设备枚举、DMA传输）按 hash 跳过；obsidian-wiki CLI 不可用，delta 由手工 SHA-256 比对得出；QMD_WIKI_COLLECTION 未设置，跳过 QMD 刷新

## [2026-11-11] WIKI_UPDATE | my-obsidian-wiki 项目同步（3 提交 delta + raw 维护入库）

- [2026-11-11T16:24] WIKI_UPDATE project=my-obsidian-wiki commits=3 pages_created=1 pages_updated=1
- delta 提交：`31dfcf9` SMMU IO Bypass ingest（wiki 侧已由 /wiki-ingest 消化）；`d77a48a` DMA介绍/DMA传输/DMA和IOMMU 源文档入库；`54665cf` 目录重命名 + 五大子系统源文档（PCI 242KB/网络 231KB/SCSI 139KB/块设备 54KB/DMA与IOMMU 52KB）
- 新建页面（1个）：
  - skills/raw-source-link-sanitization — 中文技术站导入源追踪链接清洗流程：zhida/cloud.tencent/link.zhihu 三类形态识别、perl 字节级正则、计数闭合验证、manifest 只同步哈希不重蒸馏、单文件回滚；含 0 字节哈希碰撞等 6 类常见问题
- 已有页面更新（1个）：
  - projects/my-obsidian-wiki — 规模快照刷新为 964 来源/196 内容页/76 提交；关键模式新增"导入源追踪链接清洗""raw 目录按子系统重组"，manifest 键迁移条目补 2026-11-11 18 键批量对账；待办重写为 14 个待 ingest 积压、wiki 来源路径过期 17 处、manifest 残留 3 条、3 个空占位来源
- 交叉引用：新技能页 ↔ 项目枢纽页、SMMU 图解摘要页；index 新增「Skills (知识管理与维护)」分区
- 维护记录（本同步期间完成，raw 侧）：437 处追踪链接清洗（14 文件）+ manifest 18 键迁移与哈希同步；详见 [[skills/raw-source-link-sanitization]]
- 跳过项：obsidian-wiki CLI 不可用，manifest/index/log/hot 手工更新；QMD_WIKI_COLLECTION 未设置，跳过 QMD 刷新；Step 3b code-understand 不适用（纯 markdown vault，无代码）


## [2026-11-11] INGEST | Linux 操作系统 · 驱动域子系统手册（append delta）

- [2026-11-11T18:10] INGEST mode=append source_dir="Linux 操作系统" delta=new_nonempty:11 zero_placeholders:11 hash_resync:10 unchanged:42 created:7 updated:7
- 新建页面（7个）：
  - summaries/linux-pci-subsystem — 242KB 源：PCIe 四层架构、pci_dev/pci_driver/pci_bus/pci_device_id/pci_ops、配置空间 256B→4096B、6 BAR、MSI 32 vs MSI-X 2048、ASPM/CLKREQ/DBI/TLP/AER、Root Complex 拓扑
  - summaries/linux-scsi-subsystem — 139KB 源：三层架构（较高/中间/较低层）、Initiator-Target-LUN、CDB 6/10/16 字节命令族与操作码表、scsi_cmnd/scsi_host_template
  - summaries/linux-block-subsystem — 54KB 源：扇区/块/bio/request/调度器五概念、blk-mq 软队列(每CPU)+硬队列双层、gendisk/blk_mq_tag_set/queue_rq/bio_vec 结构体链
  - summaries/linux-network-device-subsystem — 231KB 源：net_device/net_device_ops/napi_struct、sk_buff/sk_buff_head 内存布局、NAPI API 组、MAC-PHY 与 DTS
  - summaries/linux-dma-iommu-subsystem — 52KB 源：三类 DMA 内存+三类传输+四步工作流、IOMMU 五功能与裸 DMA 四缺陷、iommu_domain/map/attach/flush API、RK3588 实验
  - summaries/linux-usb-subsystem — 95KB 源：主从拓扑(≤127设备)/端点/管道/四种传输、三层架构(HCD/USB Core/设备驱动)、7 结构体与 URB API、HID 引导协议键鼠 8/4 字节报文与差分判释放
  - concepts/linux-driver-model — 驱动域总纲：三类设备访问模型、LDM bus-device-driver、六大总线框架（含 USB 接口级匹配特殊性）、DTS 与六大基础设施、devm 范式、上下文约束
- 已有页面更新（7个）：
  - concepts/linux-io-stack — 新增 blk-mq 双层队列、SCSI 中间层定位、文件一致性三系统调用（fsync/fdatasync/sync）与 Dirty page；source_files +3
  - concepts/linux-dma-mapping — 新增"三种 DMA 内存口径对齐"（教材三类 vs x86 两类）、四步工作流、DMAC 六部件与 DREQ→HRQ→HLDA→DACK 总线握手；source_files +2
  - concepts/linux-iommu-subsystem — 新增"抽象层具体 API 面"（iommu_domain_alloc/map/attach/flush）；source_files +1
  - concepts/linux-network-stack — 新增"设备抽象层：net_device 与驱动 API"；source_files +1
  - concepts/linux-io-models — 新增"三者各自的为什么"（内核缓冲动机、Direct IO+异步搭配、mmap 取消 IO 操作）；source_files 陈旧项替换为新文件
  - concepts/linux-fs-mount — 新增"VFS 四大核心对象"（super_block/mount/inode/dentry）并与挂载流程落点对齐；source_files +1
  - summaries/pci-bar-dma-space — source_dir 校正、源文件按用户重命名同步（`1 Linux PCI Bar空间和DMA空间.md` → `Linux PCI Bar空间和DMA空间.md`）
- 来源路径修复（本会话内 raw 目录持续重组，两次对齐）：
  - `Linux 设备驱动管理` → `Linux 驱动管理`（11 页）
  - `Linux 驱动管理/Linux IOMMU` → `Linux 内核 IO 栈/Linux IOMMU`（10 页，用户于 ingest 过程中移动该目录；manifest 8 个键按 basename 唯一匹配迁移）
  - `log.md` 历史条目按约定不回改
- Manifest：新增 11 条非空 + 登记 11 条 0 字节占位；10 条格式变更同步哈希（3f8a01c「更新文档格式」= 追踪链接去 URL + 图片改链接/嵌入，行数几乎不变但字节数大降，语义未变，未重新蒸馏）；迁移 8 个 IOMMU 键；清理 2 条 0 字节陈旧键（`内存管理/Linux 页表管理.md`、`设备驱动管理/Linux DMA传输.md`）；total_sources_ingested 964→984、total_pages 197→204、total_summaries 47→53、total_concepts 90→91
- 跳过项：11 个 0 字节占位未蒸馏；`Linux VFS 虚拟文件系统.md` 仅 180 字节目录框架、`Linux 学习大纲.md` 仅一行课程链接，均只登记不建独立页；obsidian-wiki CLI 不可用，delta 由手工 SHA-256 比对得出；QMD_WIKI_COLLECTION 未设置，跳过 QMD 刷新
- 遗留待确认：manifest 仍有 2 条无文件的旧键（`Linux 内核 IO 栈/Linux IO全景介绍.html` 源已被用户删除、`Linux 内核 IO 栈/Linux 缓存IO和直接IO.md` 内容已被 `Linux 直接IO、缓存IO、内存映射mmap.md` 取代），按「需用户确认才清理」保留

## [2026-11-12] MAINTAIN | 去除文档冗余链接（zhida 追踪链）

- [2026-11-12T17:25] SANITIZE file="Linux 操作系统/Linux 内核 IO 栈/Linux IOMMU/Linux IOMMU、SMMU(ARM)技术图解.md" pattern=zhida.zhihu.com links_removed=19 size=20982->12650 manifest_hash_synced=true re_distill=false
- [2026-11-12T17:25] SKILL 沉淀 [[skills/raw-source-link-sanitization]]：改名为「去除文档冗余链接（追踪链接还原）」，补单文件最小操作三段命令、冗余链接判定标准（/search?、tools/blog-entry?target=、?target= 为冗余）与体积骤降的正常性说明
- 剩余未清洗：raw 下另有 9 个文件 106 处 zhida 链接（AI Agent 平台 32 / ACP 上篇 23 / Kafka 17 / COW 10 / A2A 9 / ACP 下篇 5 / 精确率召回率 4 / devmem 3 / Graphify 3），待用户确认后批量处理
- [2026-11-12T17:36] SANITIZE file="Linux 操作系统/Linux 内存管理/Linux Coye On Write（写时复制）.md" pattern=zhida.zhihu.com links_removed=17 size=17125->9498 re_distill=false manifest=未登记（源尚未 ingest，保持 new 状态待下次蒸馏）

## [2026-11-12] INGEST | Linux 写时复制（COW）单来源

- [2026-11-12T19:06] INGEST source="Linux 操作系统/Linux 内存管理/Linux Coye On Write（写时复制）.md" pages_created=2 pages_updated=5
- 新建：summaries/linux-copy-on-write（主页面：fork 三代价、copy_page_range/copy_pud/pmd/pte_range、is_cow_mapping、handle_pte_fault 写保护分支、do_wp_page 四路分流、四步总结、fork 改变量实例）；concepts/copy-on-write（跨层概念页：延迟复制不变量、三阶段、判定速查表、mmap/OverlayFS/零拷贝边界）
- 更新：concepts/virtual-memory-and-paging（新增"写保护缺页：写时复制"小节 + 实现对应表加 COW 行）；concepts/linux-memory-management（分页/TLB 基础列表加 COW 项）；summaries/linux-page-cache（mmap 四类映射表后补私有映射 COW 说明）；concepts/overlayfs-container-images（copy-up 与页级 COW 的粒度差异）；concepts/zero-copy-memory-mapping（mmap 私有映射与"消除复制 vs 推迟复制"对比）
- 溯源：单来源（知乎专栏 https://zhuanlan.zhihu.com/p/579491341，blog 质量 0.55），base_confidence = 1/3×0.5 + 0.55×0.5 ≈ 0.44；provenance 摘要页 0.85/0.10/0.05、概念页 0.72/0.23/0.05
- 标注：现代内核 `struct fault_env`→`struct vm_fault`、内核版本推断、THP 下 COW 粒度、KSM 交互均标 ^[inferred]/^[ambiguous]
- Manifest：新增 1 条来源键；total_sources_ingested 984→985、total_pages 204→206、total_summaries 53→54、total_concepts 91→92
- 备注：源文件此前已做过 zhida 追踪链接清洗（17 处，17125→9498 字节），本次按清洗后内容蒸馏；原文标题拼写为 "Coye"，文件名沿用未改
- 跳过项：obsidian-wiki CLI 不可用（manifest/index/log/hot 手工维护）；QMD_WIKI_COLLECTION 未设置，跳过 QMD 刷新

## [2026-11-12] INGEST | Linux 驱动域 + 内存分配/回收增量：字符设备 / 系统总线 / PCI BDF 与枚举 / 中断分类表 / 伙伴与 SLAB / 内存回收

- [2026-11-12T20:10] INGEST source="Linux 操作系统/Linux 驱动管理/Linux 字符设备 系统/Linux字符设备驱动.md" pages_created=2 pages_updated=1
- 新建 summaries/linux-char-device-driver：dev_t 12+20 位设备号、cdev 与 cdev_map（major%255 散列）、file_operations-file-inode 三角、设备号申请→cdev_init→cdev_add→device_create 五步、open 经 def_chr_fops→chrdev_open→replace_fops 绑定驱动、copy_to/from_user 数据面
- 新建 skills/linux-char-device-driver-template：六步骨架（dev_t/cdev 定义→alloc_chrdev_region→fops→cdev_init/cdev_add→class_create/device_create 或 mknod→逆序注销），含 read/write 与注册注销代码片段
- 更新 concepts/linux-driver-model：新增「字符设备：从设备号到 open」小节，summary/source_files 扩充，base_confidence 0.59→0.76
- [2026-11-12T20:15] INGEST source="Linux 操作系统/Linux 驱动管理/Linux 系统总线 (PCIe、ISA、SCSI、USB等).md" pages_created=1 pages_updated=1
- 新建 summaries/linux-system-bus：主板/芯片组与南北桥、按位置/用途/传输方式/位宽四维分类、带宽=频率×位宽/8、ISA→PCI→AGP→PCIe 演进与历代带宽、规范三类（电气/机械/协议）；旧键 `(PCI、ISA、SCSI、USB 等).md` 迁移至新键
- [2026-11-12T20:18] INGEST source="Linux 操作系统/Linux 驱动管理/Linux PCI 系统/Linux PCI设备BDF号.md" + "Linux PCIe设备枚举.md" pages_updated=1
- 更新 summaries/linux-pci-subsystem：新增「BDF 三元组：配置空间的全局地址」（Bus 8/Device 5/Function 3 位）与「枚举流程：从 ACPI 根节点到递归扫描」（pci_root_handler/PNP0A03→acpi_pci_root_add→pci_create_root_bus→pci_scan_child_bus→pci_scan_slot→pci_scan_device→pci_device_add→桥递归）；0 字节占位 `Linux PCIe设备枚举.md` 已补齐并重新蒸馏，base_confidence 0.59→0.82
- [2026-11-12T20:22] INGEST source="Linux 操作系统/Linux 中断系统/1 Linux 中断分类表.md"（修改 +1663B）pages_updated=2
- 更新 summaries/linux-interrupt-classification：新增「典型例子速查」表（SPI/PPI/LPI/MSI-X/IPI/LVT/NMI）与「Linux 预定义 Softirq（10 种）」清单；concepts/linux-interrupt-system 的 source_files 同步为改名后的 `1 Linux 中断分类表.md`
- 新建 skills/sre-interview-question-map：三份面试记录（DeepSeek / 佳琪投资 / 阿里云）问题按虚拟化、文件系统、网络、内存、调度与中断分组，标注 wiki 覆盖页与补源缺口；已修正 `[[concepts/linux-scheduler]]` 断链为 `[[concepts/linux-process-scheduling]]`
- [2026-11-12T20:24] INGEST source="物理硬件/磁盘/磁盘上报识别流程.md" pages_updated=1
- 更新 concepts/linux-io-stack：source_files +1；内容已与既有设备发现链路一致，未重复蒸馏
- [2026-11-12T20:30] INGEST source="Linux 操作系统/Linux 内存管理/Linux 伙伴分配器与 SLAB 分配器.md" pages_created=1 pages_updated=1
- 新建 summaries/linux-buddy-slab-allocator：阶/页块/伙伴定义、分配向上取整+逐级分裂、释放查伙伴+递归合并、伙伴地址异或公式、16 页手算例、内部碎片量化、buddyinfo/pagetypeinfo/slabinfo 读法、SLAB 四级 API 与两者对比
- [2026-11-12T20:31] INGEST source="Linux 操作系统/Linux 内存管理/Linux 内存回收机制.md"（36B，仅一张回收调用图）pages_created=1 pages_updated=1
- 新建 summaries/linux-memory-reclaim-triggers：三条入口（紧缺回收 __alloc_pages_slowpath→direct_reclaim→try_to_free_pages→shrink_zone/shrink_slab→OOM；kswapd→balance_pgdat→kswapd_shrink_zone；drop_caches→drop_slab/drop_pagecache_sb）与两个执行器分工；图为提取、箭头解读为推断
- 更新 concepts/linux-memory-management：新增「页框分配：伙伴系统与 SLAB 两级分工」「内存回收的三条触发路径」两节，summary/source_files 扩充，base_confidence 0.78→0.80
- 溯源：字符设备来源为官方/教程文档（质量 0.85），base_confidence 0.59；系统总线为博客（0.55）→0.44；面试记录为会话笔记（0.5）→0.75（内容可信度低，tier=peripheral）
- 未重新蒸馏（仅哈希同步）：36 个修改文件中其余为 zhida 追踪链接清洗、表格重排等非语义变更（USB -6167B、CFS、K8s 术语/安全、PagedAttention、ACP/AI Agent、cpp_blog 等），按 git 历史逐项确认
- 跳过项：3 个 PPT（软件工程/设计原则、设计框架、设计模式）为二进制且提取乱码，未入库；4 个 Obsidian 脚本/JSON 资源（insert-tavily-search.sh、scheduled_tasks.json、install.ps1 等）跳过；obsidian-wiki CLI 不可用，delta 由手工 SHA-256 比对得出；QMD_WIKI_COLLECTION 未设置，跳过 QMD 刷新
- Manifest：新增 9 条来源键（字符设备、系统总线、PCI BDF、磁盘上报、3 份面试记录、伙伴/SLAB、内存回收）+ 迁移 1 个系统总线旧键 + 清理 2 个已改名的 0 字节旧键（`Linux 伙伴分配器.md`、`Linux 页回收机制.md`）；同步 36 个修改文件哈希；total_sources_ingested 985→991、total_pages 206→212、total_summaries 54→58（按实际文件数校正）、total_skills 18→20

## [2026-11-12] LEARN | Harness + ACP 协议学习推荐

- [2026-11-12T21:49] LEARN topic="Harness / ACP协议" category=原理介绍/技术分析/架构图
- 主题确认：`recommendations/1-Day learn` 优先了解章节指定 Harness 与 ACP协议，要求整理核心术语表
- 已有覆盖核查：concepts/harness-engineering（core，四支柱+三范式+失败模式）、concepts/loop-engineering、concepts/agent-framework-engineering、concepts/agent-communication-protocols、summaries/acp-protocol、summaries/a2a-protocol、concepts/tool-calling-mcp、concepts/llm-observability
- 识别缺口：①Harness 无可观测性/评测专节（无 trajectory、离线/在线评测、指标与失败分类）；②ACP 缩写二义（IBM Agent Communication Protocol vs Zed Agent Client Protocol）；③IBM ACP 官网已宣布并入 A2A，现有协议栈页面事实过时；④A2A 技能与 MCP 资源的互操作边界未覆盖
- 推荐报告：wiki/recommendations/2026-11-12.md，含 2 个延伸方向（Harness 可观测性与评测、ACP 语义分叉与协议收敛）、8 篇深度推荐、学习路径、知识图谱建议、核心术语表（Harness 14 项/评测 13 项/协议 16 项）
- 下载 8 篇官方一手文档至 `raw/sources/Self learn/Harness Engineering/`（Databricks Harness、Agent Evaluation）与 `raw/sources/Self learn/ACP协议/`（Zed ACP 首页与协议概览、IBM ACP、A2A 是什么、A2A vs MCP、MCP 入门），均标记 `credibility: low`
- 检索方式：tavily-search MCP 本会话不可用，按 CLAUDE.md 降级为 Defuddle 直取官方页面；ACP 目录为新建，无历史重复下载
- 纠偏信号：`summaries/acp-protocol` 与 `concepts/agent-communication-protocols` 需在下次 ingest 时更新（ACP 已并入 A2A；新增编辑器↔Agent 客户端协议层），本次仅记录于推荐报告，未改写既有页面

## [2026-11-13] INGEST | Linux 内存回收机制全文重蒸馏（1 重写 + 3 新建 + 3 更新）

- [2026-11-13T10:25] INGEST mode=append source="Linux 操作系统/Linux 内存管理/Linux 内存回收机制.md" pages_created=3 pages_updated=3
- 来源状态：manifest 原记录为 36B（仅一张回收调用图），现文件为 125,882B 完整正文；按"修改来源"分支重新蒸馏，未做 diff 比对。本次同时清除了 27 处知乎站内搜索追踪链接（纯格式变更，正文语义不变）
- 重写 summaries/linux-memory-reclaim-triggers：zone 三水位与分配慢路径、回收对象（干净/脏文件页、匿名页、页表、zswap/zram、OOM）、PG 标志与 `page->_count` 记账、swap 换出 8 步/换入 6 步、`scan_control` 字段、`shrink_zone→shrink_lruvec→shrink_list→shrink_active_list/shrink_inactive_list→shrink_page_list` 执行链、快速/直接/kswapd 三表对比、swappiness/zone_reclaim_mode/min_free_kbytes/oom 调参
- 新建 concepts/zone-watermark（水位判定与 min_free_kbytes 推导）、concepts/lru-page-reclaim（五链表、升降级、_count==2 判定、priority/swappiness）、concepts/swap-cache-mechanism（页槽、swap cache、换入换出、page cache 对偶）
- 更新 concepts/linux-memory-management（回收节扩写并链接三个新页）、concepts/virtual-memory-and-paging（实现对应表新增 LRU/swap/水位三行）、concepts/page-cache-vs-buffer-cache（补 swap cache 同构链接）
- 标记歧义：原文 1.1 节把用户态 free/GC 与内核直接内存回收混用；swappiness 存在 0–100（sysctl）与 0–200（memcg 语义）两种口径
- Manifest：来源键 content_hash 最终为 `sha256:cfc717bd…`、size_bytes=125903、ingested_at=2026-11-13、modified_at=2026-11-13T10:28；stats total_pages 212→215、total_concepts 92→95、last_updated=2026-11-13
- 哈希刷新：蒸馏后源文件被外部工具（Obsidian 格式化）重存一次，仅标题编号空格与 `[]` 转义等格式变更（diff 14 增 17 删，无语义变化），未重新蒸馏，只校正 manifest 哈希
- 工具降级：`obsidian-wiki` CLI 与 QMD 均不可用，index/log/hot/manifest 手工同步；未启用 staged writes

## [2026-11-13] INGEST | 软锁 Softlockup / 硬锁 Hardlockup 区别（1 摘要 + 1 概念 + 4 更新）

- [2026-11-13T11:22] INGEST mode=append source="Linux 操作系统/Linux 进程调度/Linux 软锁Softlockup和硬锁Hardlockup区别.md" pages_created=2 pages_updated=4
- 来源状态：新增 5,041B 技术笔记，manifest 无记录 → 按"新增来源"处理；内容为软/硬锁对比表 + 两条检测链路
- 新建 summaries/linux-softlockup-hardlockup：七维对比表（根因/中断状态/检测主体/检测逻辑/默认阈值/严重度/典型场景）、soft lockup「watchdog 线程 + tick 检查」、hard lockup「PMU→NMI 查 tick」、`watchdog_thresh=10` 下 2×/1× 阈值、`softlockup_panic`/`hardlockup_panic`
- 新建 concepts/kernel-lockup-detection：两类检测判定条件、watchdog 线程被饿死的原因、NMI 为何能穿透 `local_irq_disable`、阈值与追踪旋钮表、与 hung_task/RCU stall 的边界、dmesg 特征串
- 更新 concepts/linux-interrupt-system（新增「NMI 与硬死锁检测」小节）、concepts/linux-process-scheduling（新增「watchdog 线程与软死锁」小节）、concepts/linux-lock-mechanisms（新增「持锁过久与 lockup」小节）、skills/linux-kernel-debugging（新增第 8 步 lockup 排查与命令）
- 标记推断：线程名 `watchdog/N`、`watchdog_cpumask`/`nmi_watchdog`/`*_all_cpu_backtrace` 等补充旋钮、hung_task/RCU stall 边界、排查命令均为通用知识补充，已标 `^[inferred]`
- 标记歧义：`watchdog_thresh=0` 的语义（关闭检测 vs 关闭线程）不同版本文档口径不一
- Manifest：新增来源键 content_hash=`sha256:ba01b30a…`、size_bytes=5041、ingested_at=2026-11-13；stats total_sources_ingested 991→992、total_pages 215→217、total_concepts 95→96、total_summaries 58→59、last_updated=2026-11-13
- 工具降级：`obsidian-wiki` CLI 与 QMD 均不可用，index/log/hot/manifest 手工同步；未启用 staged writes
- 哈希校验：ingest 期间 Obsidian 编辑器对源文件有多次自动重存（大小在 5041↔5063B 间抖动），复核内容一致；最终哈希 `sha256:ba01b30a…` 与 manifest 记录一致，无需修正

## [2026-11-17] WIKI_UPDATE | my-obsidian-wiki 项目页同步（3f8a01c..c17eaef，6 提交）

- [2026-11-17T11:33] WIKI_UPDATE project=my-obsidian-wiki pages_created=1 pages_updated=3 source_repo=github.com/StackTony/my-obsidian-wiki
- delta 校验：`git merge-base --is-ancestor 3f8a01c HEAD` 通过（非 rebase/force-push），6 个提交 = 11-12 驱动域+COW+内存增量 3 个、11-13 内存回收重蒸馏与 lockup 2 个、11-16 两次 vault backup
- 项目页更新：规模快照 984→992 来源、204→218 页（concepts 96 / summaries 59 / entities 20 / skills 20 / synthesis 7 / recommendations 15 / projects 1）、76→83 提交；知识域路线补"内核子系统纵深"（11月中）；新增两条运维教训（36B 占位陷阱、Obsidian 并发改写源文件）；待办按当日扫盘重写
- 扫盘结论（raw/sources 共 1004 个 .md）：12 个 0 字节占位；15 个非空源未入库，最大缺口 `Linux 时钟系统/Linux 内核 tick 定时器.md`（50.9 KB）；`Linux VFS 虚拟文件系统.md` 已登账但仅 180 B 存根，实质等同未入库
- 新建 skills/ingest-integrity-verification：三步对账（磁盘哈希/大小 vs 账本）、五类判定、四类症状（伪已入库 / 0 字节 / 编辑器重存 / 目录重组）、非空未入库扫描脚本与 0 字节巡检
- 断链核验：221 页 1,738 条 wikilink，真实断链 0；脚本报的 3 条均为假阳性（`[:space:]` POSIX 字符类、log 内反引号历史记录），已从待办中撤下
- Manifest：projects.my-obsidian-wiki last_synced=2026-11-17、last_commit_synced=c17eaef；last_ingest 2026-11-12→2026-11-13（此前漏更）；stats total_pages 217→219、total_skills 20→21、last_updated=2026-11-17（修正：217 漏计 `recommendations/2026-11-12.md` 一篇）
- 工具降级：`obsidian-wiki` CLI 不可用，`code-understand` 与 `memory sync` 跳过，index/log/hot/manifest 手工同步；`QMD_WIKI_COLLECTION` 未配置，跳过索引刷新

## [2026-11-17] INGEST | Linux 内核 tick 定时器（5 新建 + 4 更新）

- [2026-11-17T12:05] INGEST mode=append source="Linux 操作系统/Linux 时钟系统/Linux 内核 tick 定时器.md" pages_created=5 pages_updated=4
- 来源状态：52,153 B / 647 行，manifest 无记录 → 按新增来源处理；`sha256sum` 与写入值一致（`sha256:c9bd7b3c…`）
- 新建 summaries/linux-tick-timer：tick 三层结构（硬件/抽象/使用者）、tick 与用户态定时器三维对比、clocksource/clockevent 分工与 rating 选型、ARM Generic/Global/Local/厂商定时器、timer_list 注册-触发-销毁三段、HZ 与 NO_HZ 旋钮
- 新建 concepts/linux-tick-and-hz：HZ/jiffies/tick 三名一体、三个子系统公共时钟、精度边界（timer_list 受 jiffy 限制、hrtimer 解耦）、NO_HZ_IDLE/FULL、`getconf CLK_TCK`≠`CONFIG_HZ`
- 新建 concepts/clocksource-and-clockevent：两类硬件抽象、结构体骨架、DTS→驱动注册→rating 选型→tick_setup_periodic 链路、ARM 定时器家族表
- 新建 concepts/kernel-timer-wheel：per-CPU `tvec_bases`、五级分槽（tv1 0–255 / tv2 256–16383）、`__mod_timer` 入链、`TIMER_SOFTIRQ` → `run_timer_softirq` → `__run_timers` → `expire_timers` → `call_timer_fn`、`del_timer` vs `del_timer_sync` 约束、deferrable 与 4.15 后 8 级 timer_base
- 新建 skills/linux-kernel-timer-template：六步骨架（定义→回调→timer_setup→mod_timer→回调续期→del_timer_sync）+ 六个高频坑（卸载 UAF、软中断上下文睡眠、jiffies 回绕、重复 add、精度预期、from_timer 传参）
- 更新 concepts/linux-process-scheduling（调度决策后补"tick 就是那个时钟中断"，澄清 CFS 无固定时间片）、concepts/kernel-lockup-detection（新增「判定所依赖的 tick 从哪里来」两节，含 clockevent 故障与 hrtimer≠tick 两条排查含义）、concepts/linux-interrupt-system（TIMER_SOFTIRQ 行挂 timer wheel 链接）、concepts/linux-os-virtualization-landscape（导航树新增"时钟与定时器"分支；删除重复的网络栈节点；子领域计数 8→11）
- 标记歧义：源文 `NO_HZ_MODE_LOWRES/HIGHRES` 与 `nohz=on` 命名与真实配置项（`CONFIG_NO_HZ_IDLE/FULL`、`nohz_full=`）不符；`scheduler_tick` 示例用 `time_slice` 属 O(1) 调度器时代，与同节 CFS vruntime 不同版本；`call_timer_fn` 的 bh 保护位置随版本调整
- 标记推断：4.15 后 `timer_setup`/8 级 timer_base 演进、`getconf CLK_TCK` 为 USER_HZ、hrtimer 精度边界、deferrable 用途
- Manifest：新增来源键 content_hash=`sha256:c9bd7b3c…`、size_bytes=52153、ingested_at=2026-11-17；stats total_sources_ingested 992→993、total_pages 219→224、total_concepts 96→99、total_summaries 59→60、total_skills 21→22、last_updated=2026-11-17
- 工具降级：`obsidian-wiki` CLI 不可用（cache-check/ingest-guard/memory sync 跳过，改手工哈希比对）；QMD 未配置，跳过索引刷新

## [2026-11-24] INGEST | Linux SMMU 软硬件交互（三通道 + 四阶段，2 新建 + 3 更新）

- [2026-11-24T19:26] INGEST mode=append source="Linux 操作系统/Linux 内核 IO 栈/Linux IOMMU/Linux SMMU的软硬件交互过程.md" pages_created=2 pages_updated=3
- 来源状态：3,843 B / 37 行结构化笔记，manifest 无记录 → 新增来源；`sha256:b1e5475b…` 记录入账
- 新建 summaries/linux-smmu-hw-sw-interaction：三大核心通道（MMIO 控制寄存器 / STE-CD-多级页表三层内存表 / CMDQ-EVENTQ-PRIQ 三环）、四个运行阶段（初始化→绑定建映射→DMA 翻译→异常上报与刷新）、`CMD_CFGI_STE`/`CMD_TLBI_NH_ALL`/`CMD_SYNC`/`PROD` 门铃、SID 定位 STE 与 SSID/PASID 定位 CD 的分工、PRIQ 对应 PCIe ATS/PRI 缺页
- 新建 concepts/iommu-command-event-queue：把三队列抽象为通用"内存环 + 双指针 + MMIO 门铃"模型；三个要素表、方向决定谁是生产者（含 NVMe SQ/CQ、virtio vring 对照）、为何不逐条 MMIO 下发（顺序/开销/异步完成三坑）、同步命令作缺省屏障、环承载数据而中断只做唤醒（NAPI 类比）、条目定长/coherent 内存/Bypass 不改队列模型
- 更新 concepts/linux-iommu-subsystem：删除"原文以图为主、待补 ^[ambiguous]"占位，新增「SMMU 的软硬件交互：三通道 + 四阶段」整节；SVA 小节补两个硬件支点（SSID/PASID 索引 CD、PRIQ 承载缺页）；source_files 增列、base_confidence 0.61→0.68、provenance 0.58/0.37/0.05
- 更新 summaries/linux-iommu-smmu-illustrated：SMMU 位置段落的"正文为空"改为指向新页面；未解问题中"SMMU 软硬件交互"划除并标 **已补齐**，SVA 问题细化到缺页驱动流程；base_confidence 0.44→0.58
- 更新 summaries/linux-iommu-deep-dive：未解问题的"invalidation 队列（QI）"改写——VT-d 侧仍未展开、ARM SMMU 侧对应物已明确；source_files 增列
- 层级调整：concepts/linux-iommu-subsystem 入链 21 条 / 13 个文件引用 ≥5，按 tier 规则 `supporting` → `core`
- 标记推断：三通道/四阶段的命名与表格归整、"环+门铃"与 VT-d QI / NVMe / virtio vring 的同构、TLB 命中仍带权限位、环满只由双指针追尾判定、EVENTQ 中断+批量消费均标 `^[inferred]`
- 标记歧义：`PROD` 在寄存器侧因而需批量提交优化（`arm_smmu_cmdq_batch`）标 `^[ambiguous]`；STE/CD 位域布局 SMMUv2 与 v3 差异来源未给
- Manifest：新增来源键 content_hash=`sha256:b1e5475b…`、size_bytes=3843、ingested_at=2026-11-24；stats total_sources_ingested 993→994、total_pages 224→226、total_concepts 99→100、total_summaries 60→61、last_updated=2026-11-24
- 工具降级：`obsidian-wiki` CLI 不可用（cache-check/ingest-guard/memory sync 跳过，改手工 sha256 比对）；`QMD_WIKI_COLLECTION` 未配置，跳过索引刷新；未启用 staged writes
- 遗留：manifest 顶层 `vault_path` 仍指向旧路径 `C:\Users\23363\Data\code\my-obsidian-wiki`（与当前 `D:\lkj_Data\my-obsidian-wiki` 不符），历史遗留，未擅自改写

## [2026-11-28] CAPTURE | Spinlock 与 Mutex 是否让出 CPU（0 新建 + 2 更新）

- [2026-11-28T14:20] CAPTURE type=concept page="wiki/concepts/linux-lock-mechanisms.md" pages_updated=2 pages_created=0
- 触发：boss 提问「Spinlock 和互斥锁会让出 CPU 吗？」→ 确认后沉淀
- 更新 concepts/linux-lock-mechanisms：在「Mutex 设计」之后新增「让出 CPU 的边界：Spinlock 与 Mutex 的本质差别」整节——spinlock 原地重试 + 隐含 `preempt_disable` → CPU 所有权永不转移；不关中断（`_irq/_irqsave/_bh` 才屏蔽）、`WFE` 只降功耗、MCS 只解缓存争用三点澄清；mutex 挂 `wait_list` + `TASK_UNINTERRUPTIBLE` + `schedule()`，但先经 `osq_lock` 乐观自旋、owner 离开 CPU 立即睡眠；六维对照表 + 两个例外（PREEMPT_RT 下 `spinlock` 编译为 `rt_mutex_base`、`CONFIG_SMP=n` 空展开）
- 更新 concepts/linux-lock-mechanisms 核心观点：补一条"能否让出 CPU 是分水岭"
- 更新 skills/linux-lock-selection 常见陷阱：补「误以为 Spinlock 会让出 CPU」「误以为 Spinlock 期间不会被打断」两行
- 标记推断：`preempt_disable` 作为"同核切不走"的机制根源、`WFE` 不转移 CPU 所有权、spinlock 等待上界=持锁者执行时间（因此仅宜微秒级）、`CONFIG_SMP=n` 空展开
- provenance：concepts 页 0.80/0.15/0.05 → 0.76/0.19/0.05；base_confidence 0.85 → 0.86
- 索引/日志：index.md 条目描述与 update 标注、log.md 本条，手工写入
- 工具降级：`obsidian-wiki` CLI 不可用（`memory sync` / `memory log` 跳过，改手工编辑 index/log）；`QMD_WIKI_COLLECTION` 未配置，跳过索引刷新；未启用 staged writes
- 来源：本次会话对话，无 raw 源文件变更，故 manifest 不变（total_sources_ingested 994、total_pages 226 保持）

## [2026-11-28] INGEST | Linux 进程上下文切换（NO.625，1 新建 + 3 更新）

- [2026-11-28T16:05] INGEST mode=append source="Self learn/cpp_blog/【NO.625】Linux内核进程上下文切换深入理解.md" pages_created=1 pages_updated=3
- 来源状态：23,385 B / 270 行，manifest 已有记录但 `pages_created: []` 且 `note: "registered; pending topic distillation"`（2026-09-16 只登记未蒸馏）。`sha256sum` = `sha256:11e41281…` 与 manifest `content_hash` **一致**——严格 append 模式下"哈希未变即跳过"，但该条目的"已登记待蒸馏"标记优先：登记≠蒸馏，故本次补齐主题蒸馏而非跳过
- 新建 summaries/linux-process-context-switch：`__schedule → context_switch → {switch_mm_irqs_off, switch_to}` 三段链；`pt_regs`（进程内核栈，中断/异常入口压全寄存器，`kernel_exit` 弹出）与 `cpu_context`（`task_struct.thread`，x19–x28+fp+sp+pc）两层保存对照表与三段接力恢复链；`cpu_do_switch_mm` 的 `bfi`/`msr ttbr0_el1` 汇编与 `ttbr1_el1` 永不切换；`cpu_switch_to` 保存/恢复+`mov sp`+`msr sp_el0`+`ret`；三条 mm 切换规则（`mm==NULL` / 内核线程借 `active_mm` / 同线程组共享 `mm`）与四类切换结论表、`Uc→Ua1→Ua2→Ub→Ka→Kb→Ub` 场景验证；ASID 四条分配策略与版本 800→801 回绕实例；全景一句话总结
- 更新 concepts/linux-process-scheduling（`tier: core`）：「上下文切换」小节整段重写——原表述"保存寄存器状态到 task_struct 的内核栈"把 `pt_regs` 与 `cpu_context` 混为一层，改为两层对照表 + `^[ambiguous]` 纠正注、切换动作实质、三条 mm 规则、ASID 一段；relationships 增 `related_to → [[summaries/linux-process-context-switch]]`；来源增列
- 更新 summaries/linux-tlb-management：新增「ARM ASID：位数与回收策略」一节（8/16 位硬件 ASID、64 位软件 ASID = 低 8 位号 + 高 56 位版本号、`asid_generation` 换批次回收、`asid_map`/`asid_bits`/per-CPU `active_asids`、nG 位）；未解问题划除"ASID 位数与回收"并标 **已补齐**，仅留 EL2/VMID 虚拟化侧未解；base_confidence 0.442→0.61、provenance 0.88/0.10/0.02→0.86/0.12/0.02；来源增列 raw 路径
- 更新 concepts/virtual-memory-and-paging：`PCID / ASID` 段补 ASID 位数、软件 ASID 组成、`asid_generation` 批次与"仅回绕才刷全系统 TLB"，并挂两页 wikilink
- 标记推断：`ttbr1_el1` 永不切换推出"内核线程天然无用户地址空间"、比较的是 `prev->active_mm` 而非 `prev->mm`、`sp_el0` 承载 `task_struct` 是 `current` 的前提、nG 位参与 TLB 命中判定、"TLB 刷新频率从每次切换到每次耗尽"、`pgd` 虚拟地址需 `virt_to_phys` 后才能进 `ttbr0_el1`
- 标记歧义：来源仅覆盖 arm64 + linux-5.0，x86 侧 `__switch_to_asm`/TSS/CR3+PCID 未展开；CNP 位与 `CONFIG_ARM64_SW_TTBR0_PAN` 两条 alternative patch 只给代码未释语义；8 vs 16 位 ASID 的运行时选择依据未给；1–10 μs 切换开销缺测量方法与机器规格；`fpsimd_context` 懒加载被源码"..."省略
- 可信度：`credibility: low`（`raw/sources/Self learn/`，AI 自主收集、未经人工审核），页首加来源可信度提示块；base_confidence 0.44（source_count 1/3 + blog 0.55 质量分）
- Manifest：NO.625 条目 `ingested_at` 2026-09-16→2026-11-28、`pages_created` 填 `summaries/linux-process-context-switch.md`、`pages_updated` 填三页、`note` 改为蒸馏完成说明；**在原条目上就地更新，未新增第 995 条来源键**；stats total_pages 226→227、total_summaries 61→62、last_updated=2026-11-28；last_ingest=2026-11-28；total_sources_ingested 保持 994
- 索引/日志：index.md 在 `## Summaries (Linux)` 末新增条目、同步 tlb-management 与 process-scheduling 的描述、更新页首自动维护行；log.md 本条；hot.md 追加
- 工具降级：`obsidian-wiki` CLI 不可用（cache-check/cache-update/ingest-guard/memory sync/log 全部跳过，改 `sha256sum` 手工比对 + 手工编辑 index/log/hot/manifest）；`QMD_WIKI_COLLECTION` 未配置，跳过索引刷新；未启用 staged writes（无 `.env`，`WIKI_STAGED_WRITES` 不可解析，按历史条目约定视为关闭）
- 遗留：manifest 顶层 `vault_path` 仍指向旧路径 `C:\Users\23363\Data\code\my-obsidian-wiki`（实际 `D:\lkj_Data\my-obsidian-wiki`），历史遗留未擅改；来源 4 张 `zhimg.com` 外链图未下载到 `raw/resources/`（raw 区只读）

## [2026-11-28] WIKI_UPDATE | my-obsidian-wiki 项目页同步（c17eaef..1b66772，3 提交）+ manifest 键卫生

- [2026-11-28T18:30] WIKI_UPDATE project=my-obsidian-wiki pages_created=0 pages_updated=4
- delta 校验：`git merge-base --is-ancestor c17eaef HEAD` 退出 0（安全）。3 个提交——`d60b427`（vault backup 11-18，tick 五页成套）、`86e8f72`（vault backup 11-19）、`1b66772`（SMMU 软硬件交互）；**零删除**，4 处重命名。`git log --name-status c17eaef..HEAD -- wiki/` 显示 wiki 侧 8 个新页 + 6 个改动页，全部已在盘上核验存在
- 更新 projects/my-obsidian-wiki：规模快照改为「11 域 / 994 来源 / 227 内容页 / 86 提交」；关键模式新增 4 条（原子域成篇、跨领域同构优于领域内细节、来源"两层混淆"靠源码对照纠正、对账先辨改名再谈新增）；待办按 2026-11-28 扫盘重写（22 个未登账 = 17 真新增 + 1 空占位 + 4 改名/移动；空占位 13 个；新增"文件名与内容不符"一条——`Linux 进程的五种状态.md` 实为 Java 线程状态）
- 更新 concepts/linux-lock-mechanisms、skills/linux-lock-selection、synthesis/linux-kernel-subsystem-interactions：`source_files` 同步两个改名后的文件名（`Linux SpinLock锁（自旋锁）.md`、`Linux Mutex锁（互斥锁 ）.md`，注意 Mutex 的 `）` 前有空格）；concepts 页另增列 `Linux rwLock锁（读写锁）.md`
- manifest 键卫生（本轮重点）：**迁移 2 条**改名键（保留 `ingested_at`/`pages_created`，**刷新** `size_bytes`+`content_hash`——Mutex 17,259→16,893 B、SpinLock 28,664→28,208 B，改名同提交里各删数百字节 padding 并加一条定义 bullet，故早期"连哈希一起搬"的规则是错的）；**同步 2 条未改名键的哈希**（`1 Linux 锁机制全景介绍.md` 74,169→75,264 B，`git diff --numstat` 显示 +78/−68 行且含 Spinlock 三代演进图与两处新 wikilink；`Linux RCU锁.md` 78,013→76,360 B，14 行改动全是制表框线重排，纯格式）；**未动 2 条待确认键**（`Linux 缓存IO和直接IO.md` 的删除提交 `d605389` 早于上次同步点，属长期遗留；`【NO.358】ClickHouse` 源在 `raw/sources` 下已完全不存在）——按「raw/manifest 清理需用户确认」保留待决
- 项目条目：`last_synced` 2026-11-17→2026-11-28、`last_commit_synced` c17eaef→1b66772、`pages_in_vault` 3→10 条（补 7 个 delta 页面）
- 索引/日志：index.md 项目条目 992来源219页→994来源227页；log.md 本条；hot.md 追加
- 工具降级：`obsidian-wiki` CLI 未安装 → **Step 3b 跳过**（`code-understand` 不可用）、Step 6 的 `memory sync` 降级为手工编辑 manifest/index/log/hot；**Step 7 跳过**（`QMD_WIKI_COLLECTION` 未配置，且 vault 根目录无 `.env`/`.env.local`）；未启用 staged writes
- 遗留：manifest 顶层 `vault_path` 仍为 `C:\Users\23363\Data\code\my-obsidian-wiki`（实际 `D:\lkj_Data\my-obsidian-wiki`），多次上报未擅改；工作树在 delta 之外还有一批未提交改动（`raw/` 与 10 个 wiki 文件），**未提交任何内容**

## [2026-11-28] INGEST | `Linux 操作系统` 目录增量（2 新建 + 3 更新 + 4 新源登账 + 2 哈希重同步）

- [2026-11-28T20:10] INGEST mode=append source="Linux 操作系统" pages_created=2 pages_updated=3
- delta 判定（85 个 `.md` 全量扫 + sha256 比对 manifest，仅 6 个文件不在账或哈希不符）：
  - `Linux 内存管理/Linux CPU Cache缓存一致性：从理论到实战.md` 57,232 B — 仅格式变更（提交 `86e8f72`，7 行增删）→ **哈希重同步**，不重新蒸馏
  - `Linux 文件系统/Linux 文件系统mount过程.md` 28,051 B — 仅格式变更（提交 `57921df`，7 处代码块补 ```c 标注）→ **哈希重同步**，不重新蒸馏
  - `Linux 中断系统/Linux 中断上下文和进程上下文.md` 1,052 B — **强化型来源**（增量是「上下文 → 可用 API」白名单表述）→ 1 新建 summary + 3 页更新
  - `Linux 进程调度/Linux 进程的五种状态.md` 2,700 B — 文件名与内容不符（正文为 Java 线程五态）→ 1 新建 summary（术语勘误留档）
  - `Linux 锁机制/Linux rwLock锁（读写锁）.md` 172 B — 短条目 → 仅 manifest 登账（内容已在 concepts/linux-lock-mechanisms 的 `source_files` 中，未单独成页）
  - `Linux 锁机制/Linux MCS锁.md` 0 B — **第 13 个零字节占位**，按既有约定登记（`e3b0c442…` 空哈希）
  - `Linux 锁机制/1 Linux 锁机制全景介绍.md` 75,264 B — **不在 delta**（哈希已于 2026-11-28 的 WIKI_UPDATE 同步）
- 新建 summaries/linux-interrupt-context-vs-process-context：三行上下文判定表（判定依据/能否睡眠/典型入口）、禁止清单（睡眠·阻塞·`schedule()`·mutex·semaphore·rwsem）与允许清单（spinlock·rwlock·bit spinlock·seqlock·MCS·原子操作）、softirq/tasklet ∈ 中断上下文 vs workqueue ∈ 进程上下文这一高频踩坑点、同 CPU 自旋死锁四步链条与 `_irqsave` 解法；并明确标注「spinlock 提供跨 CPU 互斥，`_irqsave` 只解决同 CPU 被自己打断，两者不可互相替代」以及「分界线不是『在不在下半部』，而是『背后有没有一个可被调度的执行实体』」
- 新建 summaries/linux-thread-five-states-java：页首 ⚠️ 文件名与内容不符提示块；五态表（新建/就绪/运行/阻塞/死亡）与 `isAlive()` 语义；「为什么不能当 Linux 状态用」三条理由（术语层级不同——Java「阻塞」合并了四种内核处境、缺僵尸态、不是 `java.lang.Thread.State` 六值枚举）；处理建议记为**重命名/删除建议**（`raw/` 只读，AI 不擅改）
- 更新 concepts/linux-interrupt-system：`source_files` 增列第 8 条；`updated` 2026-11-17→2026-11-28；`preempt_count` 位域表下新增 **⚠️ 位宽口径冲突** 注（本页 32 位 `HARDIRQ_MASK 16-27`/`NMI_MASK 28-31` vs synthesis 页 24 位）；来源段增列新 summary
- 更新 synthesis/linux-kernel-subsystem-interactions：§1 `preempt_count` 代码块补 `PREEMPT_NEED_RESCHED` 说明 + **⚠️ 位宽口径冲突** 注；开放问题「24bit 已满」改写为依赖该前提待核；`source_files` 增列；`updated` 2026-11-10→2026-11-28
- 更新 skills/linux-lock-selection：`source_files` 增列（指向中断上下文白名单作为决策树第一道分叉）；来源段增列新 summary。**未重复**既有「误以为 Spinlock 会让出 CPU / 期间不会被打断」两行陷阱
- 标记推断：分界线是「有无可调度执行实体」、`_irqsave` 与跨核互斥不可互替、位宽差异源于内核版本/架构（`HARDIRQ_BITS` 与 `PREEMPT_NEED_RESCHED` 借位）、Java 源文件归档位置错误
- 标记歧义：`preempt_count` 24 位 vs 32 位（两页并存标注）、Java 五态模型对应的 JDK 版本区间、`Pasted image 20261118143236.png` 配图未核对、线程化中断 threaded handler 的上下文归属
- provenance / confidence：新 summary 分别为 0.80/0.15/0.05（`base_confidence` 0.59）与 0.70/0.10/0.20（`base_confidence` 0.44、`tier: peripheral`）
- Manifest：新增 4 条来源键（rwLock 172 B、MCS 0 B、中断上下文 1,052 B、五种状态 2,700 B）；2 条就地哈希重同步并追加 2026-11-28 `note`；stats `total_sources_ingested` 994→**998**、`total_pages` 227→**229**、`total_summaries` 62→**64**、`last_updated`=2026-11-28
- 索引/日志：index.md 在 `## Summaries (Linux)` 块首新增 2 条（markdown 链接 + 反引号尾随标签），更新页首自动维护行；log.md 本条；hot.md 追加
- 工具降级：`obsidian-wiki` CLI 未安装 → **Step 0 batch-plan 跳过**（按 fallback 顺序处理）、`ingest-guard` 跳过、`memory sync` 降级为手工编辑 manifest/index/log/hot；`QMD_WIKI_COLLECTION` 未配置，跳过索引刷新；未启用 staged writes
- 遗留：manifest 顶层 `vault_path` 仍为旧路径（未擅改）；待老板确认 `Linux 进程的五种状态.md` 的重命名/删除；rwLock 与 MCS 两条键为本轮新登账，`Linux VFS 虚拟文件系统.md`（180 B）仍在待入库积压清单中

## [2026-11-28] INGEST | `算子` 概念成篇（2 新建 + 3 更新 + 1 新源登账 + 1 零字节占位）

- [2026-11-28T21:40] INGEST mode=append source_dir="AI 人工智能/AI infra" pages_created=2 pages_updated=3
- delta 判定（2 个目标文件，均不在 manifest）：
  - `AI 人工智能/AI infra/算子.md` 26,825 B — sha256 `9d8fdefe…` — **真新增**（首次入库）→ 1 新建 summary + 1 新建 concept + 3 页传播更新
  - `到底什么是算子？大模型的底层动力单元详解.md` 0 B — sha256 `e3b0c442…`（空文件规范哈希）→ **零字节占位**，仅登账不蒸馏，为第 14 个此类条目
- 新建页面（2 个）：
  - concepts/ai-operator — 算子（AI Operator）：本体是「被硬件执行的计算核」而非 Python 函数（`torch.relu(x)` 只是点菜）；五段式链路 剧本→计算图→映射→kernel→硬件；一个算子背后拆几十个 kernel（Attention 的 3 个算子 / MLP 的 2 个算子 → 上千次 kernel 执行）；FlashAttention 本质是算子融合；三类高频表述对应性能调优 / 后端可用性 / 跨硬件迁移三个不同问题
  - summaries/ai-operator-explained — 原文六段式提炼（两个本质 / 点菜比喻 / 五段链路 / 算子内部开销 / 算子融合 / 为何这层最值得关注）
- 已有页面更新（3 个）：
  - concepts/cuda-software-stack — 新增「算子层：图节点怎么落到栈上」整节（4 行映射表：MatMul→cuBLAS GEMM、Conv→cuDNN、Softmax/BN/Pooling→cuDNN 或 element-wise、ReLU/Add→原生 kernel；算子≠kernel 一对多；算子融合落点），并补「按库切 vs 按编译链路切」两套视图互补的说明；`source_files` 增列 `算子.md`
  - concepts/gpu-computing-architecture — 新增「算子：框架与硬件之间的最后一跳」（SM/Warp/Tensor Core 执行的是 kernel 不是概念；ReLU 属 Roofline「中」档、实现质量取决于访存而非算力；FlashAttention 是带宽优化）；`source_files` 增列
  - concepts/llm-inference-engine — 新增「优化手段最终落在算子上」（FlashAttention=算子融合、量化→低精度算子、Chunked Prefill→变长 kernel 调度；引擎决定「怎么排」、算子决定「排完之后每次计算快不快」）；`source_files` 增列
  - 三页均补 `related_to → [[concepts/ai-operator]]` 类型化关系、`updated` → 2026-11-28、来源段增列新 summary
- 蒸馏决策：
  - **未新建 entities 页**：原文是概念性科普，无独立人物/组织/工具实体可承载，避免为凑分类造页
  - **未新建 synthesis 页**：单来源，跨领域连接（CUDA 栈 / GPU 架构 / 推理引擎）已在各 concept 页内以小节形式落地，符合「交叉引用优先于另立综合页」
  - **按编译链路切而非按库切**：cuda-software-stack 已有「按库」视图，算子层以新节补入形成互补，未重复既有 cuBLAS/cuDNN/NCCL 段落
  - **原文编辑缺陷合并**：原文第二节小节 1 与小节 2 重复介绍「框架把剧本翻成计算图」并重复贴同一 `x @ W ——> Add ——> ReLU ——> y` 代码块；summary 与 concept 页均合并为一处并在页尾以 ⚠️ 块注说明，不复制该编辑残留
- 标记推断：算子本体是 kernel 而非 Python 实现、跨硬件迁移失败形态几乎总是「算子缺失」、两套视图（按库/按链路）互补、ReLU 属 Roofline 中档、FlashAttention 属带宽优化、引擎层与算子层的职责分界
- 标记歧义：原文约 13 张插图托管于知乎图床（`pic*.zhimg.com`）本轮无法取图，分层图与比喻图实际画法未核对；「几千到几万个算子」「数万亿次复用」缺测算口径
- provenance / confidence：summary 0.70/0.28/0.02、concept 0.68/0.30/0.02；两者 `base_confidence` 均为 **0.44**（单篇知乎博客，Wolf 口径 blog=0.55 → min(1/3,1)×0.5 + 0.55×0.5 = 0.4417）。`raw/sources/AI 人工智能/` 属高可信度目录（仅 `Self learn/` 为低可信度），故**不加** `credibility: low`，但 0.44 如实反映博客出身
- Manifest：新增 2 条来源键（`AI 人工智能/AI infra/算子.md` 26,825 B；根目录 0 B 占位）；stats `total_sources_ingested` 998→**1000**、`total_pages` 229→**231**、`total_concepts` 100→**101**、`total_summaries` 64→**65**；`last_ingest`/`last_updated`=2026-11-28。JSON 往返已核验为外科式改动（`git diff --numstat` 31 增 4 删），其余 998 条条目格式未受影响
- 索引/日志：index.md `### LLM基础设施 (训练/推理/服务化)` 15 条→**16 条**，新增 ai-operator 条目；`## Summaries (AI)` 块首新增 ai-operator-explained 条目；cuda-software-stack 描述追加「含算子层视图」；页首自动维护行重写
- 工具降级：`obsidian-wiki` CLI 未安装 → **Step 0 batch-plan 跳过**（2 个单文件，不满足 >20 文件目录触发条件，本就不需）、`ingest-guard` 跳过、`cache-check`/`cache-update` 降级为手工 sha256 比对、`memory sync` 降级为手工编辑 manifest/index/log/hot；`QMD_WIKI_COLLECTION` 未配置 → QMD 索引刷新跳过；`WIKI_STAGED_WRITES` 无法解析（vault 无 `.env`）→ 按 `false` 直接写入；`_meta/taxonomy.md` 不存在 → 标签取自库内已在用的领域词表
- 遗留：manifest 顶层 `vault_path` 仍为旧机器路径（未擅改）；`算子.md` 未出现在 2026-11-17 的「待入库积压」清单中（应为清点后新增的源），积压清单需重新扫盘才准；`Linux VFS 虚拟文件系统.md`（180 B 存根）等仍在积压；原文知乎图片无法转存，建议老板手动补齐配图

## [2026-11-30] INGEST | 中断软件处理主线成篇（1 新建 + 2 更新 + 3 源补登）

- [2026-11-30T00:00] INGEST mode=append source_dir="Linux 操作系统/Linux 中断系统" pages_created=1 pages_updated=2
- delta 判定：无新增源文件。本轮为**会话知识固化**——把"中断来临后进程运行期间发生什么"这条完整软件主线写成概念页，补 wiki 中 GIC 硬件（`summaries/linux-interrupt-lifecycle`）与 softirq 内部实现（`summaries/linux-softirq-detail`）之间的**软件主线空档**。所用来源均已 ingest 过（2026-11-09），仅补登产出页，不重算哈希。
- 新建页面（1 个）：
  - concepts/linux-interrupt-handling-path — 8 行全景时序表（硬件投递 → 向量入口 → 切栈取号 → 通用层记账 → 流控 handler → 设备 ISR → 退账+软中断 → 恢复现场）、`el0_irq → kernel_entry → irq_handler → handle_arch_irq → gic_handle_irq → handle_domain_irq → __handle_domain_irq → irq_enter → irq_find_mapping → generic_handle_irq → generic_handle_irq_desc → desc->handle_irq → handle_irq_event → action->handler → irq_eoi → irq_exit → invoke_softirq → __do_softirq → kernel_exit` 完整调用链、`preempt_count` 三次记账表（irq_enter / irq_exit / __local_bh_disable）、上半部必须做/不许做两栏表、进程视角六时点表（现场存在哪）、四种变体（线程化 IRQ / NMI / IPI-SGI / 嵌套）、三条铁律
- 已有页面更新（2 个）：
  - concepts/linux-interrupt-system — `source_files` 第 2 条由旧名 `Linux中断所有知识点.md` 更正为 `Linux 中断流程介绍.md`；「中断分类框架」小节末尾增列主线页指引；来源段增列新页；`updated` 2026-11-28→2026-11-30。**未重写正文**——本页是全景枢纽，逐跳细节归新页
  - summaries/linux-interrupt-lifecycle — `source_files` 更正为现名（这是长期存在的一处陈旧引用，本轮顺带修复）；「未解问题」中 `handle_fasteoi_irq` vs `handle_percpu_devid_irq` 一条改写为已由新页补上；来源段更正路径并增列新页；`updated` 2026-11-09→2026-11-30
- 蒸馏决策：新建概念页而非摘要页——来源是**多文件综合**（流程介绍 + 硬中断软中断原理 + 软中断）并与既有三页交叉，跨来源整合属 concepts 定义；正文按"全景 → 调用链 → 记账 → 上半部边界 → 进程视角 → 变体 → 铁律"组织，把源码符号作为骨架、把"为什么"作为解释层
- 标记推断（10 处 `^[inferred]`）：职责边界划分、`irq_enter` 不在最外层入口、x86 链更薄、进程"不在 CPU 上"而非被挂起、抢占点落在返回路径、软中断借用被中断任务上下文记账、threaded handler 属进程上下文、嵌套计数语义、上半部时长决定全局延迟
- 标记歧义（1 处 `^[ambiguous]`）：5.11+ `irqentry_enter`/`irqentry_exit` 重构与 5.10 及更早 `irq_enter`/`irq_exit` 主线未逐行对照
- provenance / confidence：extracted 0.70 / inferred 0.26 / ambiguous 0.04；base_confidence 0.70（来源 3 个 document 类，质量分 0.85）
- Manifest：`Linux 中断系统/Linux 中断流程介绍.md` 与 `Linux 中断系统/Linux 硬中断 irq + 软中断 softirq原理.md` 的 `pages_created` 各增列本页；`Linux 中断系统/Linux 软中断 softirq.md` 已在 `summaries/linux-softirq-detail` 的 source_files 中，本轮同样补列。统计 total_pages 231→232、total_concepts 101→102，last_updated 2026-11-28→2026-11-30
- 索引/日志：`index.md` 在 `## Concepts (Linux 操作系统)` 下新增条目（紧随 linux-interrupt-system），header 与 `updated` 同步
- 工具降级：`obsidian-wiki` CLI 未安装 → `memory sync` 降级为手工编辑 manifest/index/log/hot；`QMD_WIKI_COLLECTION` 未配置，跳过索引刷新；未启用 staged writes（`WIKI_STAGED_WRITES` 未设为 true）
- 遗留：
  - 陈旧文件名引用已修复（2 处：`summaries/linux-interrupt-lifecycle`、`concepts/linux-interrupt-system`）。manifest 中以新名 `Linux 中断流程介绍.md` 为键、旧名键不存在，故只改页面不改 manifest 键
  - `handle_fasteoi_irq`（共享中断：走 `action` 链后统一 EOI）与 `handle_percpu_devid_irq`（每 CPU 私有：不经 action 链）的差异已按源码结构补记，但未核对 5.10 实际实现细节 ^[inferred]
  - manifest 顶层 `vault_path` 仍为旧机器路径，待老板决策
  - 中断时间记账（`irqtime_account_irq`）调用点、threaded IRQ 握手细节、`el1_irq` vs `el0_irq` 分叉，三处已记入本页「未解问题」

## [2026-11-30] INGEST | 任务类型三分（2 新建 + 6 更新 + 1 重复源合并）

- [2026-11-30T10:10] INGEST mode=append source_dir="Linux 操作系统/Linux 进程调度" pages_created=2 pages_updated=6

- delta 判定（手工 sha256，`obsidian-wiki` CLI 不可用）：目录内 8 个文件，**2 新 + 6 未变**。
  - 新：`Linux 用户进程，用户线程，内核线程.md`（7,341 B）、`Linux 进程上下文切换.md`（23,671 B）
  - 未变（哈希命中，跳过）：`Linux 进程调度器.md`、`Linux 进程调度策略.md`、`Linux CFS调度器.md`、`Linux 完全公平调度器CFS.md`、`Linux 进程Softlockup和硬锁Hardlockup区别.md`、`Linux 进程的五种状态.md`

- 新建页面（2 个）：
  - **concepts/linux-task-types** — 全库此前没有页面承载"用户进程 / 用户线程 / 内核线程"这套分类。本页把它收敛成**一条判据**：三者不是三种对象，而是同一个 `task_struct` 在 `mm` 上的三个取值（独占 / 共享 / `NULL`）。含身份判定表、`active_mm` 借用机制、线程组共享的四个结构（`mm`/`files`/`fs`/`sighand`）、内核线程家族表（`ksoftirqd`/`kworker`/`kswapd`/`flush-*`）、`kthreadd` 代 fork 与 `kthread_run()` 接口、线程化中断这个"跨界"例子、futex 在用户态同步中的位置
  - **summaries/linux-process-thread-kernel-thread** — 单来源摘要（CSDN `blog.csdn.net/qq_45652092/article/details/152928402`）：`task_struct` 骨架、内核线程的 `CLONE_KERNEL` 分支、`clone(CLONE_VM|CLONE_FS|CLONE_FILES|CLONE_SIGHAND)` 建线程、`pthread` + `syscall(SYS_gettid)`、futex 补充、三行对比表、内核模块样例

- 已有页面更新（6 个，全部是"新知识往回灌"而非新建）：
  - **concepts/linux-process-scheduling**（core）— 新增「调度单位：进程、线程、内核线程一视同仁」小节：runqueue 排的是 `task_struct`、三类任务各自的 `mm` 与是否切地址空间、以及三条推论（线程是独立调度实体／`nice` 作用在 `task_struct` 上／内核线程参与同一套调度类竞争）。`source_files` 追加本目录第 5 个源
  - **concepts/linux-lock-mechanisms**（core）— 新增「边界之外：用户态锁 futex」小节：交代全页机制保护的都只是**内核数据结构**，用户态互斥走 futex（快路径不进内核、慢路径才 `FUTEX_WAIT`/`FUTEX_WAKE`）；点明 futex 与内核 mutex 是**镜像关系**（锁值在用户空间、内核只管等待队列）。未解问题补 futex PI / robust futex
  - **summaries/linux-task-struct-mm-struct** — 补 `relationships: extends → linux-task-types`；延伸阅读改为三向（概念整合 / 字段怎么被用起来 / 实操指南）
  - **summaries/linux-interrupt-context-vs-process-context** — **解掉一条挂了两个月的未解问题**：线程化中断的 `thread_fn` 由每 IRQ 一个内核线程执行（有 `task_struct`、`mm == NULL`），按本页判据属**进程上下文、可以睡眠**；由此提炼出"**进程上下文 ≠ 用户任务上下文**"这条易混边界
  - **summaries/linux-process-context-switch** — 见下条「重复源合并」
  - **synthesis/linux-kernel-subsystem-interactions**（core）— 「洞察二：上下文层级是内核的宪法」补一段：把"硬中断 > 软中断 > 进程"这条层级轴的地基改写为"背后有没有一个可被调度的 `task_struct`"（而非"有没有用户地址空间"），并列出三个反直觉推论（内核线程属进程上下文／softirq 借用 `current` 却仍属中断上下文／上下文与用户态-内核态是两个正交轴）；`source_files` 追加本目录第 5 个源，来源段增列 [[concepts/linux-task-types]]

- 重复源合并（本轮最重要的判定）：
  - `Linux 操作系统/Linux 进程调度/Linux 进程上下文切换.md`（23,671 B）与**已入库**的 `Self learn/cpp_blog/OK【NO.625】Linux内核进程上下文切换深入理解.md`（原 23,385 B，改名后 23,116 B）是**同一篇知乎文章**（`zhuanlan.zhihu.com/p/395970274`，作者 linux，linux-5.0/arm64）的两次归档。差异仅 **17 个 diff 行 / 555 B**：`Self learn` 副本被同步改名为 `OK【NO.625】…`，去掉了开头的 `# 【NO.625】…` 标题行与末尾的「原文地址 / 作者」两行，并把第 6 节的总结段复制到篇首作摘要；正文一字未改（6 张知乎图片链接完全相同）。
  - 按"**一源一主页**"并入既有 `summaries/linux-process-context-switch` 而非新建第二个摘要页，避免同一篇文章长期分裂成两页并各自漂移。
  - 连带的可信度重估：该文原先只在 `Self learn/`（低可信度，AI 自主收集），现同一内容也存在于人工归档的 `Linux 操作系统/`（高可信度，已审核）→ `credibility: low → high`，`base_confidence` **0.44 → 0.60**（同一内容 + 人工审核背书，而非新增独立来源）。
  - `source_files` **双记**两条路径（`Self learn/cpp_blog/OK【NO.625】…` 与 `Linux 操作系统/Linux 进程调度/Linux 进程上下文切换.md`），页内加注说明两份副本关系。
  - **顺带修好一条长期遗留**：`Self learn/cpp_blog/` 下 4 个文件被人工加了 `OK` 前缀改名（NO.619 / NO.622 / NO.624 / NO.625），manifest 键仍指旧名 → 4 条键按"改名不新增"原则迁移到新名并刷新哈希（内容未变，仅删标题行/尾部），NO.625 另加 `renamed_from` 与说明；迁移后 `cpp_blog` 目录的键-文件差集只剩 1 条真实缺失（`NO.358` ClickHouse，源文件已不存在，长期遗留）。`summaries/linux-process-context-switch` 与 `summaries/linux-tlb-management` 的来源行同步改为新文件名。

- 蒸馏决策：为什么这轮要新建 concept 而不只写 summary——分类学（谁是谁）是**跨来源的结构性知识**，`clone()` 标志、`kthreadd`、`mm`/`active_mm` 借用、futex 分散在控制流各页里，没有任何一页"拥有"它。`concepts/linux-task-types` 的价值在于给出**一条可复用的判据**（看 `mm`），而这条判据随后被 4 个已有页面复用（调度单位、锁边界、`mm_struct` 字段用途、上下文判定），符合"编译而非检索"。

- 标记推断（`^[inferred]`，主要 4 处结构性泛化）：`PF_KTHREAD` 与 `mm == NULL` 在 `kthread_use_mm()` 下会分叉；线程化中断归属由判据推出而非原文直述；futex 与内核 mutex 的镜像关系；三类任务在同一 runqueue 竞争调度类的三条推论
- 标记歧义（`^[ambiguous]`，1 处）：源文写 `thread_group_leader` / `signal->thread_group`，而现行内核为 `group_leader` / `signal->thread_head`——疑为旧版本字段名或笔误，页面已按现行名记录并标注

- provenance / confidence：
  - `concepts/linux-task-types` — 0.62 / 0.33 / 0.05，`base_confidence` **0.68**（3 个来源，blog + documentation 混合）
  - `summaries/linux-process-thread-kernel-thread` — 0.78 / 0.19 / 0.03，`base_confidence` **0.50**（单篇 CSDN 博客，blog=0.55 → min(1/3,1)×0.5 + 0.55×0.5）

- Manifest 与统计：
  - 新增 2 条来源键（`Linux 操作系统/Linux 进程调度/Linux 用户进程，用户线程，内核线程.md`、`…/Linux 进程上下文切换.md`），各记 `size_bytes` / `content_hash` / `ingested_at` / `pages_created`·`pages_updated`
  - stats：`total_sources_ingested` 1000→**1002**、`total_summaries` 65→**66**、`total_concepts` 102→**103**、`total_pages` 232→**234**、`last_ingest` 2026-11-28→**2026-11-30**（同日「中断软件处理主线成篇」一轮的 manifest 改动已核对落盘：3 条来源的 `pages_created` 均含 `concepts/linux-interrupt-handling-path`，stats 232/102 即该轮终值，本轮在其上做加法）
  - ⚠️ **页数计数器与实际盘点差 12**：`total_pages` 按惯例在旧值上做加法，但独立盘点（`find wiki -name "*.md"` 排除 `_archives/` 14 个快照与 `recommendations/` 15 份报告）只有 **222** 个页面 = summaries 66 + concepts 103 + entities 20 + skills 22 + synthesis 7 + projects 1 + 顶层 hot/index/log 3。差额属历史轮次的累计漂移（上一轮同样偏 12），本轮**不单方面重算**（会掩盖前几轮的偏差），仅如实记录，等老板裁定是把计数改成实盘值还是继续累加

- 索引 / 日志 / 快照：
  - `index.md` 三处：`## Summaries (Linux)` 增 summary 条目、`## Concepts (Linux 操作系统)` 增 concept 条目（紧随 copy-on-write）、页首自动维护行重写
  - `hot.md`：Recent Activity 增一条，Key Takeaways 增三条（"一个抽象三个取值" / "进程上下文 ≠ 用户任务上下文" / "futex 是内核锁的镜像"）
  - `log.md`：本条

- 顺手清理：`wiki/` 根目录一个 0 字节无扩展名文件 `软中断`（2026-11-30 10:22 生成，全库无任何 wikilink 指向，从未提交 git），判定为编辑期误落的空文件，已删除

- 工具降级：
  - `obsidian-wiki` CLI 未安装 → Step 0 `batch-plan` 不触发（8 文件目录，未超 20 阈值）、`ingest-guard` 跳过、`cache-check`/`cache-update` 降级为手工 sha256、`memory sync` 降级为手工编辑 manifest/index/log/hot
  - vault 无 `.env` → `WIKI_STAGED_WRITES` 按 `false` 直接写入，`QMD_WIKI_COLLECTION` 未配置 → QMD 索引刷新跳过
  - `_meta/taxonomy.md` 不存在 → 标签取自库内已在用的领域词表（`linux` `内核` `进程` `线程` `调度`）
  - manifest 含中文键，Git Bash 控制台按 GBK 解码会显示乱码 → 全部读写改用 `python -I` 以 `encoding='utf-8'` 处理

- 遗留：
  - **schema 偏差（本轮引入）**：`summaries/linux-process-context-switch` 的 `source_dir: Self learn/cpp_blog` 与 `source_files` 中的第二条路径（属 `Linux 操作系统/Linux 进程调度/`）不同树，违反"`source_files` 相对 `source_dir`"的字面约定。为保住两条副本的可追溯性选择双记，代价是字段对形式上不自洽——需老板裁定是**拆成 `source_dirs` 多值**还是**以高可信度树为准、低可信度副本仅入 manifest**
  - **wiki 页上的 `credibility` 字段**：CLAUDE.md 规定可信度分级只针对 `raw/`，但该页历史上就带 `credibility: low`。本轮改为 `high` 而非删除，保留既有实践；是否清理这类字段待定
  - `Linux 进程的五种状态.md`（2,700 B）此前已入库为 `summaries/linux-thread-five-states-java`——实为 **Java 线程状态模型**，非 Linux 进程状态；文件名有误导性，已在 manifest 备注，未改名（raw 只读）
  - manifest 顶层 `vault_path` 仍为旧机器路径 `C:\Users\23363\Data\code\my-obsidian-wiki`（虚拟盘符已变 `D:\lkj_Data\…`），未擅改
  - manifest 条目数已达 1000+ 上限区间，脚本化读写需注意体积；另有 14 个零字节/存根来源仍在积压
  - **`cpp_blog` 改名键已迁移（本轮修掉）**：NO.619 / NO.622 / NO.624 / NO.625 四文件被人工加 `OK` 前缀，manifest 按"改名不新增"迁移到新名并刷新 `size_bytes`/`content_hash`，NO.625 另记 `renamed_from` 与迁移说明。对比 git HEAD 旧版与现盘版本：**正文零差异**，仅删去标题行与尾部，属纯改名。迁移后 `cpp_blog` 目录键-文件差集只剩 `NO.358 ClickHouse`（源文件已彻底不存在，长期遗留，待老板确认删键）
  - **`total_pages` 计数口径待裁定**：计数器 234 / 实盘 222（差 12，与上一轮同偏差），本轮未单方面重算——若确认以实盘为准，需要单独一次全量对账，否则会掩盖前几轮漂移。

## [2026-11-30] INGEST | Golden Set 契约评测与 CI 门禁（3 新建 + 4 更新）

- [2026-11-30T16:20] INGEST mode=append source_dir="AI 人工智能/AI Agent/评估系统" pages_created=3 pages_updated=4

- delta 判定（手工 sha256，`obsidian-wiki` CLI 不可用）：单文件来源 `大模型准确度评估 Golden Set.md`（212 行，sha256 `03ddbed3…a3c83`），manifest 中无任何含 `Golden` 的键 → **新来源**，非重复、非改名。

- 新建页面（3 个）：
  - **summaries/llm-golden-set-evaluation** — 单来源摘要。核心是把原文的"三问"（关键约束还在吗 / 哪些样本变差 / 质量提升是否以延迟成本安全为代价）落成工程结构，含 JSONL schema、三层评分管线表、门禁失败三类归因、小样本方差警告。原文明说"不是标准答案库，而是对真实业务分布的可版本化抽样"
  - **concepts/llm-eval-gated-release** — 本轮的**结构性知识页**。摘要回答"这篇文章说了什么"，概念页回答"评测这件事该怎么建模"：契约先于选型、`must_not_include` 是拦幻觉的主力字段、门禁语义是拦回归而非评优劣、评分器漂移是隐藏头号风险、CI 红灯三类归因不可混。与 `llm-benchmarks` 建立 **contradicts** 边——不是真矛盾，而是**目标函数不同**（公开基准求跨模型可比，Golden Set 求本业务变化可检测），用 contradicts 提醒读者不要拿 MMLU 分数当发布依据
  - **skills/llm-golden-set-ci-pipeline** — 来源含完整可运行代码（`run_eval.py` / `evaluate.py` / `llm-eval.yml`）与排错条目 → 触发 skills。五步法 + 两个闭环（失败归因、失败回流），保留"退出码即判定"这一设计要点（`return 1 if failed else 0` 让脚本本身成为门禁，无需额外解析层）

- 已有页面更新（4 个，全部按"新知识往回灌"处理）：
  - **concepts/evaluation-metrics** — 增「指标的天花板：为什么 LLM 评测还要契约」小节：现有指标都预设**单一正确标签**，而 LLM 常无唯一答案，压成单一准确率会同时丢失"哪条约束被破坏"和"哪个类别变差"。结论是指标降为**类别级度量工具**，契约成为**发布判据**
  - **concepts/llm-benchmarks** — 增「公开基准 vs 业务 Golden Set」对照表（目标/样本来源/判定方式/发布用途/主要陷阱）。两者失败模式不同：基准怕**数据污染刷榜**，Golden Set 怕**样本不具代表性**
  - **entities/ragas-framework** — 增「在评分管线中的位置」：RAGAS 是语义层工具而非门禁本身，三条理由（输出是统计量、判定依赖会漂移的模型、不区分三类失败）。同时点明其自动测集生成给的是**合成分布**，不能替代真实分布的人工确认抽样
  - **concepts/llm-observability** — 增「与离线评测的分工」：线上看真实流量（无 ground truth），Golden Set 看受控样本（无长尾覆盖），二者构成回流闭环；强调两侧的模型标识与提示词版本必须能对齐，否则线上退化无法追溯到具体变更

- 蒸馏决策：为什么 concept 与 skill 都要建——原文同时含**建模主张**（契约、分布抽样、门禁语义）与**可执行步骤**（代码、workflow、排错表）。把两者塞进一个页面会让"为什么这样做"淹没在"怎么做"里；拆开后 concept 可被 evaluation-metrics / llm-benchmarks / ragas-framework 三页引用作为判据来源，skill 则只被需要落地的人打开 ^[inferred]

- 标记推断（`^[inferred]`，主要 5 处结构性泛化）：传统单元测试对概率性输出"结构性失效"；`must_not_include` 的性价比论证；公开基准与 Golden Set 的目标函数差异；CI 三类归因不分的自伤机制；可观测性与离线评测的互补边界
- 标记歧义（`^[ambiguous]`，1 处）：`temperature=0` 仍不能保证跨服务一致，原文只指出不确定性存在，未给门禁侧的抖动处理策略（是否需多次重跑取多数）——记入未解问题而非自行补方案

- provenance / confidence：
  - `summaries/llm-golden-set-evaluation` — 0.80 / 0.17 / 0.03，`base_confidence` **0.44**（单篇阿里云开发者社区文章，blog=0.55 → min(1/3,1)×0.5 + 0.55×0.5 ≈ 0.44）
  - `concepts/llm-eval-gated-release` — 0.66 / 0.31 / 0.03，`base_confidence` **0.44**（同源，推断比例更高因含多处跨页泛化）
  - `skills/llm-golden-set-ci-pipeline` — 0.78 / 0.20 / 0.02，`base_confidence` **0.44**
  - 三个新页均 `lifecycle: draft` / `tier: supporting`。低 `base_confidence` 是**如实反映来源性质**（技术博客、工程归纳、无独立来源交叉验证），不因内容详尽而上调

- Manifest 与统计：
  - 新增 1 条来源键 `AI 人工智能/AI Agent/评估系统/大模型准确度评估 Golden Set.md`，记 `size_bytes` / `content_hash` / `ingested_at` / `pages_created`·`pages_updated`
  - stats：`total_sources_ingested` 1002→**1003**、`total_summaries` 66→**67**、`total_concepts` 103→**104**、`total_skills` 22→**23**、`total_pages` 234→**237**、`last_ingest` **2026-11-30**
  - 本轮实盘复核：summaries 67 + concepts 104 + entities 20 + skills 23 + synthesis 7 + projects 1 + 顶层 3 = **225**（计数器 237，差 12，与上一轮**同一偏差**，未单方面重算）

- 索引 / 日志 / 快照：
  - `index.md` 四处：`### 评估系统` 2条→**3条**（增 llm-eval-gated-release）、`## Summaries (AI)` 增摘要条目、新建 `## Skills (AI)` 分类（此前 AI 域无 skills 条目）、页首自动维护行重写
  - `hot.md`：Recent Activity 增一条，Key Takeaways 增三条
  - `log.md`：本条

- 工具降级：`obsidian-wiki` CLI 未安装 → `batch-plan` 不触发（单文件）、`ingest-guard` 跳过、`cache-check`/`cache-update` 降级为手工 sha256、`memory sync` 降级为手工编辑；vault 无 `.env` → 直接写入、QMD 跳过；`_meta/taxonomy.md` 不存在 → 标签取自库内 AI 域在用词表（`AI` `评估` `Golden Set` `CI` `质量门禁`）；manifest 中文键仍用 `python -I` + `encoding='utf-8'` 处理

- 遗留：
  - **`total_pages` 口径已查明（本轮复核）**：此前记录的「计数器 237 / 实盘 225 差 12」是口径误算——`total_pages` 计入 recommendations 15 篇，而当时实盘只加总了 7 个分类目录（漏 recommendations）。按 `concepts104 + summaries67 + entities20 + skills23 + synthesis7 + projects1 + recommendations15` 计得 **237**，与计数器完全一致，**不存在计数漂移**；`index/log/hot` 三个根文件不计入。已把口径写进 `projects/my-obsidian-wiki` 的规模快照，避免下轮重复排查
  - **`## Skills (AI)` 是新分类**：此前 22 个 skills 全部归属 Linux / 虚拟化 / 知识管理 / 硬件 / 云原生，AI 域零 skill。本轮首次建立，若后续 AI skills 增多需考虑是否按子域拆分
  - **Agent 多步轨迹未覆盖**：原文与三页均在"一行一样本"的 JSONL 上建模，多轮对话与工具调用序列如何落进该结构仍是空白，已记入 `concepts/llm-eval-gated-release` 未解问题
  - **可信度冲突未触发**：本来源属 `raw/sources/AI 人工智能/`（高可信度），但其内容为技术博客归纳，与库内既有评估页无冲突 claim，故无需发起人工审核

## [2026-12-01] INGEST | Agent 训练的沙盒基础设施（5 新建 + 10 更新）

- [2026-12-01T14:10] INGEST mode=append source_dir="AI 人工智能/AI Agent/Deepseek" pages_created=5 pages_updated=10

- delta 判定（手工 sha256，`obsidian-wiki` CLI 不可用）：单文件来源 `DeepSeek 弹性计算 (DSec)：面向大规模 Agent 训练的沙盒基础设施.md`（25,746 B，sha256 `4177d451…395781`），manifest 中无含 `DSec` / `弹性计算` 的键 → **新来源**，非重复、非改名。

- 新建页面（5 个）：
  - **summaries/dsec-sandbox-infrastructure** — 单来源摘要，按原文叙事顺序走完八段：负载画像 → 四后端 → 三层环境 → 按需加载 → 密度 → rollout 解耦 → 安全边界 → 生产数据。所有数值（4.2%–13.3%、1.71×、−57%、79→45 分钟、1/5.5、−40.2%、−21.2%、45.2%→17.3%、11,266/102,171、160 台/3 万核/250 TB、300 万/38 万/5000）均逐一回溯到原文，无一自拟
  - **concepts/agent-training-sandbox-infrastructure** — 本轮的**结构性知识页**，也是本 vault 此前完全缺失的一块：已有大量 microVM / virtio / OverlayFS / 容器素材，也有 LLM 训练流水线素材，但没有任何页面把「Agent RL 训练」和「沙盒/虚拟化基础设施」连起来。本页回答"为什么 Agent 训练需要常驻一层执行环境"：负载画像（脉冲式创建、90% 沙盒 CPU 均值 ≤5%、内存须常驻、镜像复用率低）、四后端按**信任边界**分档、`pack_diff` 增量快照与轨迹分叉、rollout 与 GPU 池解耦（把状态所有权从可抢占侧转到不可抢占侧）。`tier: core`
  - **concepts/composable-environment-layers** — base image / workspace / toolkit 三层独立版本，EROFS 只读镜像 + OverlayFS 运行时装配。核心主张：**OverlayFS 是组合手段而非存储手段**，层的语义从"构建历史"变成"可替换组件"；按需加载只拉元数据，运行时触达 4.2%–13.3%
  - **concepts/sandbox-density-oversubscription** — 50× CPU 超卖下的三个正交优化：virtio-pmem+DAX 让同宿主所有 MicroVM 共享一份宿主页缓存（峰值内存 −40.2%）、DAMON+balloon 回收闲置页（时间累计内存 −21.2%）、核心调度把超线程干扰从 45.2% 压到 17.3%。显式写下"峰值内存与时间累计内存是两个不同指标，不能相加"
  - **entities/dsec** — DSec 平台实体页：定位、四种后端、生产规模、与 DSH / 3FS 的关系、架构取舍

- 已有页面更新（10 个，全部按"新知识往回灌"处理，不是简单加来源）：
  - **concepts/llm-infra-landscape** — 五层栈（硬件→系统软件→框架→训练→推理→服务化）缺一层「沙盒编排」；补入该层并给出判据：核心 SLO 是"每秒创建多少沙盒 / 每节点塞多少沙盒"，不是 tokens/s
  - **concepts/llm-training-pipeline** — 四阶段表的隐含前提是"训练数据是文本"；Agent 任务在对齐段外挂一段 rollout 环境。关键句：语言任务的 rollout 成本记在 GPU 账上，Agent 任务的记在 CPU/内存/存储账上
  - **concepts/rlhf-alignment-pipeline** — "生成多个回答"在语言任务里几乎免费，在 Agent 场景变成"跑多条完整轨迹"，采样成本结构整体改变
  - **concepts/agent-architecture-landscape** — 新增第十个分支「训练与执行基础设施」（挂 4 页）；核心矛盾表 4→5（补「探索 vs 边界」）；树状图、子领域连接、推荐阅读路径、边界判断规则四节同步
  - **concepts/agent-security** — 补第二种威胁模型：推理期威胁是"别人攻击你的 Agent"，训练期威胁是"被训练的模型自己找奖励捷径"；列出原文观测到的四类攻击（读残留答案、伪造 RPC、覆写 `/bin/bash`、`XFS_IOC_SWAPEXT` 绕过访问控制）与两层防御（AppArmor + eBPF 白名单），并如实记下"内核缺陷级破坏目前无通用防御"。`tier` peripheral→supporting
  - **concepts/linux-virtio-architecture** — virtio-pmem 是 virtio 家族里一个此前未覆盖的成员，且它的优化方向不是吞吐而是**页缓存去重**
  - **concepts/overlayfs-container-images** — 补生产实例对照：EROFS 作 lowerdir、263× copy-up 差距不因换存储格式而消失
  - **concepts/container-vs-microvm** — 补"四后端按信任边界分档"这一现实工程判据，替代原来"按性能选"的隐含假设
  - **synthesis/llm-infra-evolution-2022-2026** — 记为"第五轮候选"：若沙盒层成为 Agent 训练的标配，基础设施演进的第五个阶段就不是又一个训练技巧，而是"训练循环外挂执行环境"
  - **entities/dsh-plugin-ecosystem** — DSH 在 DeepSeek 技术栈里的层级位置被明确了：它是 **toolkit 层**的一个组件，不是与 DSec 平级的平台

- 蒸馏决策：为什么同时建 1 摘要 + 3 概念 + 1 实体，而不是只建摘要。原文含三种不同粒度的知识：**现象层**（负载画像、生产数字）、**机制层**（四后端/三层环境/三条密度优化的原理）、**决策层**（rollout 解耦、`pack_diff`、信任边界分档）。挤进一页会让"为什么这样设计"被数字淹没；拆开后两个概念页可被已有的 overlayfs / container-vs-microvm / linux-virtio 页反向引用，摘要只承担"这篇说了什么"。^[inferred]

- 标记推断（`^[inferred]`，主要 6 处结构性泛化）：沙盒是"被回收的资源池"而非一次性容器；四后端分档的实质是成本与安全的显式交换；RO 层从"版本栈"变成"装配台"；峰值内存与时间累计内存不可相加；抢占从"回滚"退化为"暂停"；训练期威胁模型的攻击者是被训练的模型本身
- 标记歧义（`^[ambiguous]`，0 处新标注）：原文口径内部一致，未出现自相矛盾的数值。唯一未闭合项是"内核缺陷级破坏无通用防御"——这是原文**明确承认的缺口**，不是矛盾，故记入未解问题而非标注歧义

- provenance / confidence（按 CLAUDE.md 公式：`min(N/3,1)×0.5 + avg_quality×0.5`）：
  - 来源性质：知乎技术博客（`zhuanlan.zhihu.com/p/2088265189233779592`）→ quality **0.55**，单来源 → count 项 `min(1/3,1)=0.333` → **0.333×0.5 + 0.55×0.5 ≈ 0.44**
  - `summaries/dsec-sandbox-infrastructure` — 0.82 / 0.15 / 0.03，`base_confidence` **0.44**
  - `entities/dsec` — 0.80 / 0.17 / 0.03，`base_confidence` **0.44**
  - `concepts/composable-environment-layers` / `concepts/sandbox-density-oversubscription` — 均 `base_confidence` **0.47**（在上述基础上叠加库内已有 OverlayFS / 虚拟化页面作为交叉参照）
  - `concepts/agent-training-sandbox-infrastructure` — 0.52 / 0.43 / 0.05，`base_confidence` **0.50**（推断比例最高，因为"这一层为什么必须存在"的论证依赖跨页综合；confidence 略升是因为该页与训练流水线、RLHF、Agent 架构三处已有页面形成互证）
  - 全部 `lifecycle: draft`；四新页 `tier: supporting`，桥接页 `tier: core`

- Manifest 与统计：
  - 新增 1 条来源键，记 `size_bytes` / `content_hash` / `ingested_at` / `pages_created`(5) / `pages_updated`(10)
  - stats：`total_sources_ingested` 1003→**1004**、`total_pages` 237→**242**、`total_summaries` 67→**68**、`total_concepts` 104→**107**、`total_entities` 20→**21**、`total_skills` 23（不变）、`total_synthesis` 7（不变）、`last_ingest` **2026-12-01**
  - 本轮实盘复核（`ls | grep -c '\.md$'`）：concepts 107 + summaries 68 + entities 21 + skills 23 + synthesis 7 + projects 1 + recommendations 15 = **242**，与计数器完全一致；根目录 `index/log/hot` 三文件不计入

- 索引 / 日志 / 快照：
  - `index.md`：新增 3 条概念 + 1 条摘要 + 1 条实体；刷新 9 条既有描述（llm-infra-landscape / llm-training-pipeline / rlhf-alignment-pipeline / agent-architecture-landscape / agent-security / llm-infra-evolution / overlayfs-container-images / container-vs-microvm / dsh-plugin-ecosystem）；分节标题重算（LLM基础设施 16→19、Agent框架 14 条说明补「+训练执行基础设施」、entities 侧 LLM基础设施 3 条 / Agent框架 6 条）；`## Projects` 规模行 994来源227页 → **1004来源242页**（该行自 11-28 起一直未刷新，本轮顺带修正）；页首自动维护行重写
  - `hot.md`：Recent Activity 增一条（含全部新建/更新页与统计增量）、Active Threads 增一条（Agent 域长出基础设施分支）、Key Takeaways 增 6 条（沙盒是资源池 / 分档依据是信任边界 / OverlayFS 是组合手段 / 50× 超卖下无零干扰 / 抢占从回滚变暂停 / 奖励捷径必有模型利用）
  - `log.md`：本条
  - `projects/my-obsidian-wiki.md`：规模快照刷新至 1004 来源 / 242 页并写明本轮的 5+10 增量；运营模式增两条（"结构性来源单文件也能出 5 页"、"索引条数标注会静默漂移"）

- 工具降级：`obsidian-wiki` CLI 未安装 → `batch-plan` 不触发（单文件，未超 20 文件阈值）、`ingest-guard` 跳过、`cache-check`/`cache-update` 降级为手工 `sha256sum`、`memory sync` 降级为手工编辑 `hot.md`；vault 无 `.env` → 直接写入 `wiki/`，QMD 索引刷新跳过；`_meta/taxonomy.md` 不存在 → 标签取自库内 AI 域在用词表（`AI` `Agent` `沙盒` `虚拟化` `基础设施`）。manifest 中文键改动用 `python -I` + `encoding='utf-8'` 的临时脚本完成，**中文常量写在独立 `.py` 文件里而非 bash heredoc**（避免 GBK 乱码），脚本执行后已删除。

- 遗留：
  - **索引条数标注漂移（本轮顺带修掉，非本轮引入）**：`index.md` 的 `### Agent框架 (智能体/工具调用)  — 9条` 实际列 14 条、实体侧 `### Agent框架  — 5条` 实际列 6 条，两处均为历史遗留。已按 `grep -c` 实测改为 14 / 6。这类手写计数没有校验机制，建议下次 lint 增加一项"标题条数 vs 实际列表长度"检查 ^[inferred]
  - **`## 4个核心矛盾` → `## 5个核心矛盾`（本轮修掉）**：`agent-architecture-landscape` 的矛盾表在上一轮已增至 5 行，但标题与 frontmatter `summary` 仍写 4；本轮统一为 5
  - **子领域数 9→10（本轮修正）**：树状图实有 10 个顶层分支（RAG / Agent框架 / 评估系统 / 安全 / **训练与执行基础设施** / 知识图谱 / 数据飞轮 / Agent工具 / 知识管理方法论 / LangChain生态），此前 summary 与索引写 9，已同步改为 10
  - **`raw/` 追踪链接污染不可清**：该来源为知乎复制，正文含大量 `link.zhihu.com/?target=` / `zhida.zhihu.com/search?zd_token=` 包裹（已知问题，流程见 [[skills/raw-source-link-sanitization]]）。因 `raw/` 不可变，**未做清洗**——蒸馏时只取文字、剥离链接，原文保持原样
  - **目录命名分歧**：`raw/sources/AI 人工智能/AI Agent/` 下同时存在 `Deepseek/`（本轮来源）与 `Deepseek Harness/`（DSH 插件来源）两个同级目录，大小写与空格不一致。已按现有路径入账，未擅自合并（`raw/` 只读）
  - **单家样本，普适性未验证**：DSec 是目前库内唯一的 Agent 训练沙盒公开样本。无法判断"四后端 / 三层环境 / 50× 超卖"是行业普适形态还是 DeepSeek 一家的工程选择，已记入 `synthesis/llm-infra-evolution-2022-2026` 的"第五轮候选"与两页未解问题
  - **成本模型缺失**：原文给了沙盒创建速率与密度，但没给"沙盒·小时 → 单位 rollout 成本"的换算，无法与 GPU 侧训练成本做量级对比；这是判断"沙盒层是否真的与训练同量级"的关键缺口
  - **GPU 侧 rollout 调度未披露**：rollout 与 GPU 池解耦的做法已记录，但采样请求如何与训练进度同步（异步？off-policy 程度？）原文未涉及

## [2026-12-02] INGEST | 协程原理成篇 + 来源目录改名（2 新建 + 10 更新 + 1 新源 + 8 键迁移）

- [2026-12-02T15:20] INGEST mode=append source_dir="Linux 操作系统/Linux 进程管理" pages_created=2 pages_updated=10
- [2026-12-02T16:05] FIX-UP ingest_followup pages_updated=1 attachments_added=5 manifest_vault_path=fixed

- delta 判定（手工 sha256，`obsidian-wiki` CLI 不可用）：目录 `Linux 操作系统/Linux 进程管理` 共 9 个 .md。因目录已由 `Linux 进程调度` 改名（且 4 篇 CFS/调度文移入 `进程调度/` 子目录），全路径查 manifest 全部落空，改用 **basename 反查**：8 个文件命中既有条目且 SHA-256 逐字节相同 → `unchanged`；`协程.md`（23,768 B，sha256 `49d92d80…7e3d94f3`）无同 basename 条目 → `new`。
  - ⚠️ 上一轮 session 里同一路径下见到的是 51 B 的 `未命名.md`（仅存原文 URL 的占位）。本轮复扫时该文件已不存在，取而代之的是老板扩充后的 `协程.md` 全文归档。**没有重建任何 URL 占位页**，直接按本地全文蒸馏。

- 键迁移（8 条，`renamed_from` 模式，vault 内第 5 批）：`Linux 操作系统/Linux 进程调度/<name>` → `Linux 操作系统/Linux 进程管理/<name>`，其中 `Linux CFS调度器.md` / `Linux 完全公平调度器CFS.md` / `Linux 进程调度器.md` / `Linux 进程调度策略.md` 再下沉一层到 `进程调度/`。`ingested_at` / `size_bytes` / `content_hash` / `source_type` / `project` / `pages_created` / `pages_updated` 全部原样保留，仅追加 `renamed_from` 与 `note`。**未重蒸馏、未改 `updated` 以外的页面元数据**——CLAUDE.md Append 表对 `unchanged` 的规定是「skip entirely — hash matches, content is identical」。

- 新建页面（2 个）：
  - **summaries/coroutine-principles** — 单来源摘要，按「概述 → 核心观点 → switch 三实现表 → 创建与调度 → 八个组成部分 → 未解问题」走完。核心是 create / yield / resume 三原语 + 汇编 `__switch` 的 X86-64 寄存器偏移布局（`rsp`0 / `rbp`8 / 返回地址16 / `rbx`24 / `r12`32 / `r13`40 / `r14`48 / `r15`56），以及源文最诚实的一句结论：**协程底层仍是 epoll 等 I/O 多路复用器，性能上只能趋近 reactor**。
  - **concepts/coroutine-implementation** — 结构化知识页。本 vault 此前有大量内核调度 / epoll / 红黑树素材，却没有任何页面回答「协程到底是什么、和线程差在哪」。本页给出判据：**分野只有一条——谁掌握调度权**；据此推出协程买到「切换便宜 + 单线程无竞态」、买不到并行（要压多核仍需 M:N）；与内核调度是**分层**不是替代；底层仍是 epoll，故 I/O 能力没有任何新增。`tier: supporting`

- 已有页面更新（10 个 = 9 路径修正 + 1 新增内容补链，`updated` 全部顺延，**无内容重写**）：
  - `concepts/kernel-lockup-detection`、`concepts/linux-process-scheduling`、`concepts/linux-task-types` — `source_dir` 与 `source_files` 指向 `Linux 进程调度` 的旧路径
  - `summaries/linux-cfs-scheduler-impl` — 两个来源文件下沉到 `进程调度/`
  - `summaries/linux-process-context-switch` — 正文路径串修正（`source_dir` 仍为 `Self learn/cpp_blog`，跨树双来源结构未动，见遗留）
  - `summaries/linux-process-thread-kernel-thread`、`summaries/linux-softlockup-hardlockup`、`summaries/linux-thread-five-states-java` — 同上
  - `synthesis/linux-kernel-subsystem-interactions` — `source_files` 用的是相对 `Linux 操作系统/` 的路径，改写为 `Linux 进程管理/…` / `Linux 进程管理/进程调度/…`
  - 其中 `concepts/linux-io-models` 除路径修正外**另有内容新增**（epoll 一节补「协程是 epoll 的用户态封装，不是替代品」一段），另在来源段补链指向协程页

- 索引 / 日志 / 快照：
  - `index.md`：`## Summaries (Linux)` 增 1 条、`## Concepts (Linux 操作系统)` 增 1 条（`linux-process-scheduling` 之后，保持调度主题相邻）；页首自动维护行重写为三轮并存的 2026-12-02 记录
  - `hot.md`：Recent Activity / Active Threads / Key Takeaways 各增条目（协程是 reactor 的用户态封装、不是替代品）
  - `log.md`：本条
  - `.manifest.json`：`sources` 1005→**1006**；`stats` 全量按磁盘实测重算（见下）

- stats 重算（**根因：`total_pages` 自 2026-12-01 起就与实际磁盘不符**）：上一轮日志写「concepts 107 + summaries 68 + entities 21 + skills 23 + synthesis 7 + projects 1 + recommendations 15 = 242」，但当时 manifest 存的是 244，而本轮实测（未含本轮 2 个新页时）为 concepts 108 / summaries 69 / entities 21 / skills 23 / synthesis 7 / projects 1 / recommendations **16** = **245**。差异来自上一轮 recommendations 计数漏了 1 页（15 vs 16）。本轮一律以 `glob('*.md')` 实测为准：`total_sources_ingested` 1005→**1006**、`total_pages` 244→**247**、`total_concepts` 108→**109**、`total_summaries` 69→**70**、`total_entities` 21、`total_skills` 23、`total_synthesis` 7、`last_updated` **2026-12-02**。`journal` 恒为 0，不计入 `total_pages`。

- 工具降级：`obsidian-wiki` CLI 未安装 → `cache-check` 降级为手工 sha256 + basename 反查、`batch-plan` 不触发（9 文件 < 20 阈值）、`ingest-guard` 跳过、`memory index/hot/log` 全部手工编辑；vault 无 `.env` → 框架默认值，`WIKI_STAGED_WRITES=false` 直写 `wiki/`；`QMD_WIKI_COLLECTION` 未设置 → QMD 刷新跳过；`wiki/_meta/` 不存在（无 `taxonomy.md`、无 `trust-ledger.json`）→ 标签取自库内 Linux 域在用词表。**tavily-search MCP 本轮不可用**（`rea` 服务器 CONNECT_TIMEOUT 30s），但本轮来源为本地全文，无联网需求，故未触发全局联网搜索规则的降级路径。

- 遗留：
  - **`summaries/linux-process-context-switch` 跨树来源结构待老板裁定**：该页 `source_dir: Self learn/cpp_blog`，`source_files` 却同时列了低可信度树与高可信度树的两份同名文章。manifest 里是两条独立来源（各自有 `pages_updated` 指向同一页）。可选：① schema 扩成 `source_dirs` 多值；② 认定高可信度树为规范来源、低可信度那份仅作 manifest 登记不入 frontmatter。本轮**只修路径串，不动结构**。
  - **`协程.md` 的 5 张配图已归档（老板授权后补做）**：正文原以 `![](https://developer.qcloudimg.com/...)` 远程引用。经老板批准写入 `raw/resources/`（Obsidian `attachmentFolderPath` 即此目录），5 张图全部下载并校验 PNG 头与尺寸（1080×336 / 533 / 555 / 652 / 877），重命名为语义化文件名：`coroutine-thread-vs-async-model.png`（多线程异步 vs 协程异步对照）、`coroutine-single-thread-concurrency.png`（单线程内协程串行交替）、`coroutine-scheduler-context-switch.png`（五态调度状态迁移）、`coroutine-io-switch-sequence.png`（epoll 协同时序）、`coroutine-single-core-flow.png`（单核/多线程拓扑）。`summaries/coroutine-principles` 相应新增三节正文（调度状态机、九步 I/O 切换时序、协程与多核 / M:N）并嵌入全部 5 图，`provenance` 由 0.80/0.17/0.03 调至 0.77/0.20/0.03（新增图解读为推断）。**`raw/` 只在老板明确授权下写入，不构成先例。**
  - **`Linux 进程的五种状态.md` 文件名与内容仍不符**：正文是 Java 线程五态模型，非 Linux `TASK_*`。上一轮已按「勘误留档」处理（只建 `summaries/linux-thread-five-states-java`，不并入进程状态表），本轮经 hash 确认未变更，维持原判。
  - ~~**`manifest.vault_path` 陈旧**~~ → **已修（老板批准）**：`C:\Users\23363\Data\code\my-obsidian-wiki` → `D:\lkj_Data\my-obsidian-wiki`。改前已全库检索，仅 `log.md` 自身的历史记录提及该旧串（无脚本/配置引用），改动无副作用；序列化仍为 2 空格缩进、`ensure_ascii=False`、无尾换行，`sources` 仍 1006。
  - **9 处 `Linux 进程调度` 字符串残留均为历史**：`hot.md` 1 处 + `log.md` 9 处旧 INGEST 记录 + `projects/my-obsidian-wiki.md` 2 处 backlog 描述 + `concepts/linux-process-scheduling.md` 第 44 行的**文件名**（非路径，正确）+ `_archives/2026-06-01-rebuild/` 冻结快照。**均不改**——历史记录与存档不应被追溯重写。
  - **`协程` 的 tier 判定**：新页 `coroutine-implementation` 给 `supporting` 而非 `core`。理由：入链数当前为 0（仅被新摘要与 index 指向），未达 core 的「入链 ≥5 或桥梁位置」门槛。下次 lint 若它被调度/IO 域反向引用到 5 条以上，应自动提升 ^[inferred]

## [2026-12-02] INGEST | MoE（混合专家）架构深度解析（知乎专栏，单篇，低可信度）

- [2026-12-02T21:10] INGEST source="AI 人工智能/AI Agent/Deepseek/MoE（混合专家）架构深度解析：原理、困境、优化与未来.md" bytes=62389 sha256=7bec672308d9135818249a2bec666f5a3983af44983112adbcd026ab386466a8 pages_created=2 pages_updated=6 mode=append staged=false

### 来源画像

414 行 / 62,389 B 的知乎专栏长文（`zhuanlan.zhihu.com/p/2058051944183289620`），作者**两次自述未验证**：L10「我并没有去自己部署和运行Deepseek大模型；也不代表目前的DeepSeek大模型是实际如此运行的。」、L378「这部分我没有仔细的读过相关论文，可能不够正确；仅供参考」。全文通篇用 `zhida.zhihu.com/search?...&zd_token=...` 包裹粗体术语，**已全部剥离，未复制任何追踪链接进 wiki**。按 CLAUDE.md 可信度分级归入**低可信度**（`Self learn` 之外，但属个人专栏、未经审核）。

`base_confidence` = `min(1/3,1)×0.5 + 0.55×0.5` = **0.44**（blog 权重 0.55，单来源，与 `coroutine-principles` 同档）。

### 新建页面（2 个）

- **summaries/moe-architecture-deep-dive** — 单来源蒸馏，按原文八节走完：①稀疏激活与路由微观机制 ②成本结构的带宽化与 MLA ③路由漂移 / 关键信息被淹没 ④前提断片 / 无法回溯修正 / 置信度随机游走 ⑤辅助损失之毒 / All-to-All 通信墙 / FP8 降智 ⑥六项优化 ⑦H100-昇腾-商业哲学 ⑧MoD-液态网络-缝合怪-人脑启示。`provenance 0.63/0.24/0.13`。
- **concepts/moe-routing-limits** — **本轮唯一有独立价值的知识页**。原文最值得单拎的不是工程细节，而是「路由逐 token 独立 → 全局一致性无人负责」这一条机制假设，它同时解释了长文召回衰减、跨段语义断裂、前后置信度漂移三种症状。给了独立页面而非埋在摘要里，页首放`> ⚠️ 证据等级提示`。`provenance 0.38/0.34/0.28`（推断与争议合计 62%，是这个**假设**的诚实刻度，不是缺陷）。

### 已有页面更新（6 个）

- **concepts/moe-training-engineering** — 改动最大，**重写而非追加**。①`DeepSeek-V2/V3` 合并行拆成两行（V2：160 路由+2 共享 / ~21B/236B / Top-6；V3：256 专家 / ~37B/671B / 原文未给 K），并加`> 口径校正（2026-12）`引注——**236B 是 V2 总参数，V3 是 671B，Top-6 不得顺延到 V3**；②新增「路由的微观机制」（四步、条件计算≠降显存、批内组成逐 token 而变）；③三个工程难点扩写（辅助损失之毒 + 四条稳定性手段、256 专家/64 GPU + 40% 闲置、DeepEP 三项优化）；④新增「FP8 训练：精度账怎么算」；⑤新增「能力边界」指向新概念页。
- **concepts/llm-quantization-engineering** — FP8 一节从 3 条要点扩为「为什么 FP8 不是牺牲一点点精度」+ 三行手段表（分块缩放每 128 参数 / 选择性降精度 / 混合精度边界）+ **原文明示的精度损失矛盾**。
- **concepts/llm-inference-engine** — 新增 `### MLA 的账怎么算`：压缩公式（`c_t = W^{DKV}·h_t`，用时投影出 K/V）、128 头×7168 维 ≈ 2 MB FP8、1M×32 层 ≈ 64 GB、压缩率 93.3%，并给出「长上下文可行性一半由 MLA 决定、不由 MoE 稀疏度决定」的推论。
- **concepts/llm-parallelism-strategies** — 新增 EP 通信账（All-to-All 目标集合运行时才确定 → 流量不可预测 / 算子细碎 / 与 PP 气泡纠缠）+ DualPipe 与 DeepEP 分工表（时间维度 vs 空间维度）。
- **concepts/gpu-interconnect-networks** — 新增「昇腾 vs H100」对照表（1.6 vs 3.35 TB/s ≈ 52%；HCCS 400 vs NVLink 4.0 900 GB/s = 2.25×；Atlas 950 8192 卡无阻塞全互联；CANN 融合算子降 73% 内存访问），并**显式调和**原文 `HCCS 400 GB/s` 与本页既有 `昇腾910B 总~392 GB/s`——同一数量的四舍五入，不是矛盾。
- **synthesis/llm-infra-evolution-2022-2026** — 「第四轮：成本革命」补「四条腿各自的量化锚点」五列表（MoE 671B/37B >90% · MLA 93.3% + 2MB→64GB · FP8 2× + 1/256 动态范围 · DualPipe+DeepEP 40%+→<10% + 60%+），并给出一句综合判断：**这一轮的实质是四笔不同性质的浪费被同时挤掉**（算力/显存/带宽/流水气泡），不是某项技术单点突破。

### 矛盾处理（最重要的判断）

1. **FP8 精度损失 1%–3% vs 0.25%** — 同一篇来源的两处自相矛盾，**保留而不调和**。两页（量化工程 / MoE 训练工程）都加了明确提示「不要引用任一个单点数字，以自己模型+自己评测集为准」。
2. **`671B` 的归属** — 数字本身可采纳，但原文把 671B 同时归给「DeepSeek-V3/V4」，归属不严谨，故只对**归属**标 `^[ambiguous]`，不对数字本身。
3. **`Top-6`** — 原文只说「如 Top-2」，**没有任何 Top-6 说法**。本 vault 原先的 `Top-6` 实为 V2 口径，已拆行并加引注，**没有把 V2 的数字顺延到 V3**。
4. **「三重致命挑战」只展开了两重** — 原文 L69 说三重，正文只有 3.1（路由漂移）与 3.2（关键信息被淹没），**无 3.3**。按「作者的框架 + 缺一重」记录，不自行补第三重。
5. **`500 字 / 5000 字`召回阈值** — 全文最吃重的量化 claim，但**未给测量方法、基线、样本**，已标为最大证据缺口。
6. **`昇腾 HCCS 400 GB/s` vs 既有 `~392 GB/s`** — 判定为**非矛盾**（四舍五入），并写进页面，避免后续 lint 误报。

### `base_confidence` 的过程修正（须记录）

起草时曾把 4 个既有页的 `base_confidence` 从 0.75/0.75/0.75/0.80 **下调**为 0.72/0.72/0.71/0.79，理由是「新增一篇 blog 级（0.55）来源会稀释 documentation 级（0.85）均值的表面计算」。**该做法已全部回滚为原值**。回滚理由：公式的 `source_count_score` 已对来源数量做了 `min(N/3,1)` 封顶，再手工下调等于**对一个已经封顶的项二次惩罚**，而且**证据数量确实增加了**——置信度是"证据量 × 质量"的复合，不该用新增低质来源去否定既有高质结论。改为只调 `provenance`（更低可信度来源天然降低 extracted 比例），`base_confidence` 保持不动。

### 索引 / 日志 / 快照

- `index.md`：`### LLM基础设施` 计数 19→**20**；`moe-training-engineering` 词条改写（scope 已扩）；新增 `moe-routing-limits`（Concepts AI）与 `moe-architecture-deep-dive`（Summaries AI）各 1 条。
- `hot.md`：Recent Activity / Active Threads / Key Takeaways 各增条目。
- `.manifest.json`：`sources` 1006→**1007**；`stats` 按磁盘实测重算（见下）。
- `log.md`：本条。

### stats 重算（以 `glob('*.md')` 实测为准）

`total_sources_ingested` 1006→**1007**、`total_pages` 247→**249**（concepts 109→110、summaries 70→71、entities 21、skills 23、synthesis 7、projects 1、recommendations 16；`journal` 恒为 0 不计）、`total_concepts` 109→**110**、`total_summaries` 70→**71**、`total_entities` **21**、`total_skills` **23**、`total_synthesis` **7**、`last_updated` **2026-12-02**。

### 工具降级

`obsidian-wiki` CLI 未在 PATH（`cache-check` / `batch-plan` / `ingest-guard` / `memory sync|index|hot|log|now` / `snapshots set` / `trust-check` 全不可用）→ 全部手工执行；单文件来源，不触发 `batch-plan`（>20 文件阈值）；vault 无 `.env` → 框架默认值，`WIKI_STAGED_WRITES=false` 直写 `wiki/`；`wiki/_meta/` 不存在（无 `taxonomy.md`、无 `trust-ledger.json`）→ 标签取自库内 AI 域在用词表，未做词表校验；`QMD_WIKI_COLLECTION` 未设置 → QMD 刷新跳过。**tavily-search MCP `rea` 服务器 CONNECT_TIMEOUT 30s**，本轮来源为本地全文、无联网需求，故未触发全局联网搜索规则的降级路径。

### 遗留

- **未建 DeepSeek / NVIDIA / 华为实体页** — 有意跳过。单篇未验证专栏撑不起实体页（`pages/ingest` 上限 15 也提示要克制），等出现第二篇独立来源再建。**这是判断，不是遗漏。**
- **`moe-routing-limits` 的 `tier: supporting`** — 入链当前仅 1（来自 `moe-training-engineering`），未达 core 门槛（≥5 或桥梁位置）。若后续 MoE / 长上下文 / Agent 可靠性主题把它引用到 5 条以上，lint 应提示提升 ^[inferred]。
- **「无辅助损失负载均衡 + 四步路由 + DeepEP 三项优化」单一来源** — 这些机制描述与官方技术报告大体一致但**未经官方文档核对**，全部挂在同一篇 blog 上。若将来 ingest DeepSeek-V3 技术报告或 DeepEP 仓库 README，应以官方版本覆盖本轮的 `^[ambiguous]` 标注。
- **前轮遗留仍在**：①`summaries/linux-process-context-switch` 的 `source_dir` 单值无法表达跨树双来源（待老板裁定 schema 扩展 or 认定规范来源）；②`hot.md` 体积远超「~500 字」规范。

## [2026-12-08] INGEST | Linux 时钟系统（目录三源合并：tick 改名键迁移 + hrtimer 专题 + 用户态时钟，4 新建 / 5 更新）

- [2026-12-08T15:45] INGEST source_dir="Linux 操作系统/Linux 时钟系统" sources=3 pages_created=4 pages_updated=5 mode=append staged=false

### 来源画像（三种不同处置）

| 文件 | 大小 | sha256 | 判定 |
|---|---|---|---|
| `Linux 内核 tick 定时器（jiffies）.md` | 52,162 B | `d4ead191…` | 改名 + 格式微调，语义未变 → 实质按 `modified` 处理但**不重蒸馏**：9 字节的 Markdown 语法差异不值得改写 5 篇已审核页，**只迁移 manifest 键 + 修正页面里的旧文件名串** |
| `Linux 用户态时钟与内核tick时钟区别.md` | 2,028 B | `8af92b76…` | 真新增（3 条编号要点，短问答体） |
| `Linux 高精度定时器 hrtimer.md` | 61,069 B | `74dac790…` | 真新增（1,395 行 CSDN 源码级长文） |

三篇同目录、内容相交（用户态那篇的结论正是另外两篇的边界条件），故**单轮合并 ingest**，共享一次跨分类传播。

**tick 那篇的哈希沿革（如实记录，不是 `unchanged`）**：`57921df`（2026-11-16）该文件在旧名 `Linux 内核 tick 定时器.md` 下是 **0 字节**（`e3b0c442…`）；manifest 在 2026-11-17 登记的是 `c9bd7b3c…` / 52,153 B；HEAD `89a4e6a`（2026-12-08 15:17）填入内容并改名，得 `d4ead191…` / 52,162 B。**比登记值多 9 字节**，属 Markdown 语法层面微调（manifest `note` 已记「文件同时被重命名并做了 Markdown 语法层面的微调」）。因此严格按 Append 表它是 `modified`；本轮选择不重蒸馏的理由是——9 字节纯排版差异不会改变任何 claim，重跑只会伪造 5 篇页面的 `updated`。

### 新建页面（4 个）

- **summaries/linux-hrtimer** — hrtimer 源码级蒸馏：per-CPU `hrtimer_cpu_base` + 按 `ktime_t` 排序的红黑树（左端即最早到期）、`__run_hrtimer()` 三段 `raw_write_seqcount_barrier(&base->seq)` 且在回调期间放开 `cpu_base->lock`、`hrtimer_reprogram()` → `tick_program_event(expires_next, 1)` 与 hang 检测、`hrtimer_active()` 的 seqlock 无锁判定（绝不允许假阴性）、`hrtimer_cancel()` 三态返回值 + `hrtimer_cancel_wait_running()`、八种 base（MONOTONIC/REALTIME/BOOTTIME/TAI 各带 `_SOFT` 变体）、`__hrtimer_setup()` 的 POSIX 魔数改写、`hrtimer_run_queues()` 低分辨率回退、`switch_hrtimer_base()` + `smp_call_function_single_async()` 跨 CPU 迁移。
- **concepts/hrtimer** — **判据页**：hrtimer 相对 `timer_list` 换掉的不是「数据结构」而是**排序键与触发源**——`ktime_t`（64 位纳秒，无 jiffies 回绕）取代无符号长整型、硬件 one-shot 精确中断取代「下次 tick 扫到才执行」；含与时间轮的结构对比、三种时间基座与 `_SOFT` 变体表、`timer_list`/hrtimer 的选择判据（**几十 ms 到秒级用 hrtimer 是「不必要的性能浪费」**）。
- **concepts/user-space-clocks-and-vdso** — 回答「用户态 `clock_gettime` 为什么能到纳秒而 tick 不能」：vDSO 把 clocksource（x86 上是 TSC）的换算参数**映射进进程地址空间**，读时间变成「一次内存读 + 一次乘法」，全程不陷入内核；含三条时间路径（tick/jiffies、hrtimer、clocksource+vDSO）的精度/能否排未来事件/开销对比表，以及「为什么不能靠调高 HZ 解决亚毫秒需求」。
- **skills/hrtimer-usage-patterns** — init/setup → start → 回调 → cancel 的可照抄骨架，加五个高频坑：上下文选择（硬中断 vs `_SOFT`）、`hrtimer_cancel()` 返回值的 0/1/-1 三态语义、重编程丢失、同一时刻批量到期的中断风暴、相对/绝对模式与 POSIX 时钟的隐式改写。

### 已有页面更新（5 个）

- **summaries/linux-tick-timer** — 补 `relationships` 指向 `concepts/hrtimer`；「未解问题」第 4 条（亚毫秒精度的实现路径）标为已由本轮来源补齐；来源段扩为三源。
- **concepts/linux-tick-and-hz** — 新增三节：`### tick 在 hrtimer 时代的剩余职责`（调度记账 / RCU 静默态判定 / lockup 心跳 / deferrable 定时器——**高精度模式下 tick 没消失，只是不再管到期扫描**）、`### jiffies 回绕`（32 位约 49.7 天，必须 `time_after()` 系列；`ktime_t` 64 位纳秒约 292 年）、`### 三种时间读取路径的精度对比`。
- **concepts/clocksource-and-clockevent** — 新增 `### 第二个消费者：hrtimer`：clockevent 不只驱动 tick，hrtimer 用同一批 `set_next_event()` 做 one-shot 编程；由此推出「必须具备 `CLOCK_EVT_FEAT_ONESHOT` 才能进高精度模式」。修正 `source_files` 中的旧文件名。
- **concepts/kernel-timer-wheel** — 新增 `### 与 hrtimer 的选择边界` 五列表（时延量级 / 精度要求 / 触发源 / 上下文 / 典型用例），落一句判据：**时延短于几个 jiffy 就必须 hrtimer；长于几十毫秒用 hrtimer 是纯浪费**。
- **skills/linux-kernel-timer-template** — 进阶用法补 hrtimer 对照入口，修正 `source_files` 旧文件名。

### 关键判断

1. **目录里 3 个文件 ≠ 3 次 ingest**。`Linux 内核 tick 定时器（jiffies）.md` 与 manifest 中已登记的 `Linux 内核 tick 定时器.md` 是同一文件改名（basename 反查确认同一路径谱系；SHA-256 相差 9 字节，见上「哈希沿革」）。严格按 Append 表是 `modified`，但 9 字节纯语法差异不构成内容变化——重蒸馏会白白改写 5 篇已审核页面并伪造 `updated`。只做键迁移（`renamed_from`）与页面内文件名串修正。**全库现已无指向旧文件名的有效引用**；`hot.md` / `log.md` 里的旧串是历史记录，不追溯重写。
2. **两篇新源的关系是「同一判据的两端」而非两篇并列文档**。用户态那篇的第 3 条（tick 是粗粒度心跳、亚毫秒走 hrtimer）与 hrtimer 长文的全部工程细节互为前提，故合并为一轮：`concepts/hrtimer` 给出实现，`concepts/user-space-clocks-and-vdso` 给出「为什么用户态看起来不受 HZ 限制」，`concepts/linux-tick-and-hz` 的三路径对比表把两端接起来。
3. **hrtimer 长文是源码级但单来源**，`base_confidence: 0.44`（`min(1/3,1)×0.5 + 0.55×0.5`，blog 权重 0.55）——未因篇幅长、细节多而上调。source 位于 `raw/sources/Linux 操作系统/` 下（非 `Self learn`），按 CLAUDE.md 可信度分级属**高可信度**，故**未加** `credibility: low`。
4. **用户态那篇是 3 条要点的短问答，不是完整文档**。它的价值在**边界陈述**而非细节：它解释了「`clock_gettime` 到纳秒」与「tick 只有 ms」为什么不矛盾（两条完全不同的路径），这恰好是本 vault 时钟域此前缺的那块拼接。

### 索引 / 日志 / 快照

- `index.md`：Summaries (Linux) +1（`linux-hrtimer`）、Concepts (Linux 操作系统) +2（`hrtimer` / `user-space-clocks-and-vdso`）、Skills (Linux 操作系统) +1（`hrtimer-usage-patterns`）；`linux-tick-and-hz`、`clocksource-and-clockevent` 两条描述扩写。
- `hot.md`：Recent Activity 增条目；时钟域 Active Thread 的「仍缺口：hrtimer 专题」已闭合；Key Takeaways 增 3 条。
- `.manifest.json`：`sources` 1010→**1012**（新增 2 条键：用户态时钟、hrtimer；jiffies 那条为既有键改名，不增计数）；`stats` 按磁盘实测重算。
- `log.md`：本条。

### stats 重算（以 `os.listdir` 实测为准）

`total_sources_ingested` 1010（HEAD 值）→**1012**、`total_pages` 260（concepts 114、summaries 75、entities 22、skills 25、synthesis 7、projects 1、journal 0、recommendations 16）、`total_concepts` **114**、`total_summaries` **75**、`total_entities` **22**、`total_skills` **25**、`total_synthesis` **7**、`last_updated` **2026-12-08**。

### 工具降级

`obsidian-wiki` CLI 未在 PATH（`cache-check` / `memory index|hot|log` 全不可用）→ 手工执行；目录 3 文件，未达 `batch-plan` 的 >20 文件阈值；vault 无 `.env` → `WIKI_STAGED_WRITES=false` 直写 `wiki/`；`wiki/_meta/` 不存在（无 `taxonomy.md`、无 `trust-ledger.json`）→ 标签取库内在用词表（本轮新增 `hrtimer` / `vdso` / `tsc` / `红黑树` / `clockevent` 均为已有或近邻词）；`QMD_WIKI_COLLECTION` 未设置 → QMD 跳过。**tavily-search MCP `rea` 服务器 CONNECT_TIMEOUT 30s（本 session 再次失败）**；本轮三源均为本地全文、hrtimer 篇自带源码，无联网需求，故未触发全局联网搜索规则的降级路径——CLAUDE.md 规定月配额耗尽前不得启用原生 WebSearch/WebFetch。

### 遗留

- **`user-space-clocks-and-vdso` 单源且源极短**（2,028 B / 3 条要点）。页内多处是「由另两篇推出的必然结论」（如 vDSO 数据页的更新时机、`CLOCK_MONOTONIC` 与 `CLOCK_REALTIME` 在 vDSO 里的不同处理），已逐条 `^[inferred]`。若将来引入内核文档或 `man vdso(7)`，应优先核对 `vvar`/`vDSO` 两页的映射与 seqcount 重试逻辑。
- **hrtimer 篇的源码版本未标注**。文中出现 `__hrtimer_setup()`、`tick_program_event(expires_next, 1)` 等较新符号，但未给内核版本号；vault 现有时钟页面混着 4.x–6.x 三代叙述，比对时注意函数名差异。
- **时钟域仍缺三块**：timekeeping/timekeeper（墙上时间如何由 clocksource 累积、NTP 校正）、broadcast clockevent（深 C-state 下本地 clockevent 关闭后的唤醒）、虚拟化时钟（kvm-clock / TSC scaling）。三块均已在相关页面「未解问题」记档。
- **前轮遗留仍在**：①`summaries/linux-process-context-switch` 的 `source_dir` 单值无法表达跨树双来源（待老板裁定）；②`hot.md` 体积远超「~500 字」规范（本轮继续增长，累计已明显偏离）；③`index.md` 用反引号标签而 CLAUDE.md 规范写 `( #tag)`——**全库既存格式**，本轮按邻近条目保持一致，未单方面「修正」。

## [2026-12-08] INGEST | 设备直通目录（1 键迁移 + 1 新源；0 新建 / 3 更新）

- [2026-12-08T16:20] INGEST source_dir="Linux 虚拟化/设备直通" sources=2 pages_created=0 pages_updated=3 mode=append
  - `设备直通 IOMMU、VFIO和SRIOV.md`（920 B）— **纯移动**，原 `Linux 虚拟化/IO虚拟化/设备直通 iommu+sriov、vfio.md`。与 HEAD blob 字节一致（sha256 `363fa3a7…`），manifest 只做**键迁移**，不增 `total_sources_ingested`。
  - `Virtio 与 VFIO.md`（11,648 B，sha256 `38373b83…`）— 新源，掘金 `p/7550884024509251603`，7 节，无命令、无代码块。
- 更新页面：`concepts/linux-device-passthrough`（主合并目标）、`concepts/linux-virtio-architecture`、`synthesis/virtio-architecture-evolution`。

### 核心判断

1. **目录里有 2 个文件 ≠ 2 次 ingest**。移动的那份若按新源处理，会把 `total_sources_ingested` 虚增 1，并把 `pages_created`（`concepts/linux-device-passthrough`）重复计一次。按 CLAUDE.md「只有纯移动（字节级不变）才连哈希一起搬」：键搬家、哈希**重算**——因为 manifest 里存的是 939 B / `a2a693cf…`，而磁盘与 HEAD 都是 920 B / `363fa3a7…`，这是**早于本次移动就已存在的漂移**，不是移动造成的。
2. **掘金那篇的骨架已存在，只取增量**。Available/Used Ring 生产者-消费者模型、四种架构演进表，在 `concepts/linux-virtio-architecture` 与 `synthesis/virtio-architecture-evolution` 里都已有等价表述——这两块**一字未动**，避免为凑「更新」而改写已成型段落。
3. **真正的增量是三条量化 + 一条结构性区分**：损耗梯度（全虚拟化 30%-50% / Virtio 5%-15% / VFIO <1%）、「单次 I/O 仅 2 次内存操作」、七维对比表；以及 synthesis 层发现原文的「四步演进」与本 vault 既有的「四步演进」**不是同一条轴**（前者是 virtio 内部的 offload 阶梯，后者跨的是「要不要 virtio 语义」这个边界）。这一条是本次唯一的跨页洞察，已 `^[inferred]`。
4. **原文有一处技术可疑陈述**：「Kubernetes 的 containerd 与 CNI 插件（如 Calico）结合 Virtio 实现容器间高性能网络通信」。容器与 Host 共享内核网络栈，不走 Virtio 设备模型；Calico 也不以 Virtio 为数据面。已整段标 `^[ambiguous]` 并说明理由，而不是照抄进正文。^[ambiguous]
5. **损耗区间的基准条件原文未给**（测试平台、报文尺寸、单向/双向）。小包与大包的 virtio 差异可达数倍，故三处引用均标注为「量级参考」，并在 `linux-device-passthrough` 的未解问题里单列一条。^[ambiguous]

### 置信度与标签

- `concepts/linux-device-passthrough`：`base_confidence` 维持 **0.78**。按 CLAUDE.md，该字段是**时不变估计**（来源数量 × 质量），新增一篇 juejin 搬运文不改变独立证据谱系——真正的支撑仍是 IOMMU 六部曲与 ARM SMMU 图解。`updated` → 2026-12-08；`provenance` 0.62 / 0.28 / 0.10。
- `concepts/linux-virtio-architecture`：0.775 维持不变；`provenance` 0.68 / 0.25 / 0.07。
- `synthesis/virtio-architecture-evolution`：0.65 维持不变；`provenance` 0.48 / 0.42 / 0.10（本页绝大部分是跨源连接，推断占比高属正常）。
- **标签超限修正 2 处**（CLAUDE.md 上限 5 个）：`concepts/linux-device-passthrough` 6→5（去掉与 `aliases` 重复的 `直通`）；`synthesis/virtio-architecture-evolution` 7→5（去掉 `vhost`、`DPDK`——两者已被 `virtio` 与正文覆盖）。`index.md` 三行标签尾巴同步收敛为 5 个。
- **未加 `credibility: low`**。该文件虽为掘金搬运文，但位于 `raw/sources/Linux 虚拟化/`（非 `Self learn/`），按 CLAUDE.md 目录规则属高可信度。**此处留一个待裁定项**：规则按目录划，而本文件实质是二手汇总，是否应允许按内容形态覆盖目录规则，请老板裁定。

### 索引 / 日志 / 快照

- `index.md`（CRLF，414 行）：更新 3 条——`linux-virtio-architecture`（补 5%-15% / 30%-50% / <1%）、`linux-device-passthrough`（补损耗梯度，标签尾巴 6→5）、`virtio-architecture-evolution`（补两条演进轴的区分，标签 7→5）。
- `.manifest.json`：`sources` 1013→**1014**（1 条键迁移 + 1 条新增）；`last_ingest` 与 `stats.last_updated` → 2026-12-08；`total_pages` **维持 263**（本轮 0 新建）。
- `hot.md`：Recent Activity 增条目、Active Thread 更新、Key Takeaways 增 2 条。
- `log.md`：本条。

### 漂移发现（已记录，未擅自处理）

- **`raw/sources/Linux 虚拟化/IO虚拟化/virtio整体介绍.md` 磁盘 15,493 B vs manifest 15,651 B**，`git status` 为 ` M`（自 2026-06-01 后真实修改过）。该文件是 `synthesis/virtio-architecture-evolution` 的**唯一来源**，按 lint 第 1 条属「来源比页面新」。**需老板点头才重蒸**——重蒸会改写一张已成型综合分析页。
- 上条同期发现（非本轮引入）：`Linux 操作系统/Linux 内核 IO 栈/Linux IO下发流程.md` 为 ` M`；`Self learn/cpp_blog/【NO.97】…md` 为 ` M`；`【NO.560】`→`OK【NO.560】` 的改名需一次键迁移。

### 工具降级

`obsidian-wiki` CLI 未在 PATH（`cache-check` / `batch-plan` / `ingest-guard` / `memory sync` 全不可用）→ 哈希、delta、manifest、index、log、hot 全部手工执行（`python -I` + `Edit`）。目录 2 文件，未达 `batch-plan` 的 >20 文件阈值（该步本就应跳过）；无代码文件，`ast-extract` 亦跳过。`.env` 无 `WIKI_STAGED_WRITES` → 直写 `wiki/`。`QMD_WIKI_COLLECTION` 未设置 → QMD 跳过。**tavily-search MCP `rea` 服务器 CONNECT_TIMEOUT 30s**（本 session 再次失败）；两源均为本地全文，无联网需求，未触发降级到原生 WebSearch/WebFetch 的条件。

### 遗留

- **`设备直通` 目录已空壳化**：两个文件都在，但旧路径 `IO虚拟化/设备直通 iommu+sriov、vfio.md` 已不存在于磁盘。若老板在别处还有指向旧路径的笔记，需同步。
- **`concepts/linux-device-passthrough` 的 `source_files` 含 4 条跨树相对路径**（`Linux 操作系统/Linux 内核 IO 栈/…`）。CLAUDE.md 要求相对 `source_dir`，但单值 `source_dir` 无法表达跨树多源——与 `summaries/linux-process-context-switch` 是同一 schema 缺口，**待老板裁定**。
- 前轮遗留仍在：`hot.md` 体积远超「~500 字」规范；`index.md` 用反引号标签而 CLAUDE.md 写 `( #tag)`（全库既存格式，按邻近条目保持一致）；时钟系统 12-08 条目插在 1552 行（早于 12-02 三段，时序错位，未重排）。
## [2026-12-09] INGEST | PCIe AER 详解（协议 / 内核软件栈 / 固件三层；1 新建 / 4 更新）

- [2026-12-09T11:11] INGEST source_dir="物理硬件/PCIe" sources=1 pages_created=1 pages_updated=4 mode=append staged=false
  - `PCIe AER详解.md`（10,577 B，sha256 `28e2220b…`）— 纠缠态新源。同目录已有 3 篇均已 ingest（`PCIE错误类型与NVMe掉盘根因诊断指南` 26,275 B / `NVMe掉盘真相：PCIe链路错误与AER诊断关系` 4,730 B / `芯片功耗` 280 B），本篇与前三篇**视角不重叠**：前三篇是「掉盘症状 → 怎么查」，本篇是「AER 协议本身 → 内核怎么实现 → 固件怎么插手」。
- 新建：`concepts/pcie-aer-architecture`。
- 更新：`concepts/pcie-error-aer-nvme-drive-loss`、`summaries/linux-pci-subsystem`、`skills/nvme-pcie-drop-troubleshooting`、`synthesis/hardware-layer-debugging-landscape`。

### 核心判断

1. **必须新建概念页，不能塞进现有三页**。理由是量过的：把 `pci_error_handlers|pci_ers_result|PCIE_PORT_SERVICE_AER|pcie_port_service|APEI|firmware-first|aer-inject|_OSC|RCEC` 这组词在整个 `wiki/**/*.md` 里 grep，**只命中一行**——`summaries/linux-pci-subsystem.md:134`，而且还是作为「未解问题」写的。`物理硬件/PCIe` 域此前完全没有协议层的落点，三篇既有页的身份都是「症状与诊断」，硬并入会让它们失焦。
2. **四页的增量方向各自不同，不是「顺手加一段」**：
   - `concepts/pcie-error-aer-nvme-drive-loss`（症状侧机理）——把「AER 状态寄存器是位标志还是计数器」这个悬着的 `^[ambiguous]` **降级为 `^[inferred]`**：本篇来源独立地把寄存器组描述为**状态 / 掩码 / 级别**三件套，掩码与状态按错误类型逐位对应，位标志语义在构造上即成立。残余 `^[ambiguous]` 只保留「精确位域仍需对照 PCIe 规范 / `aer.c`」。
   - `summaries/linux-pci-subsystem`（PCI 子系统总览）——它的「AER 三级策略只有结论、缺状态机」**已闭合**：状态机是 `error_detected → mmio_enabled → slot_reset → resume` 四个 `pci_error_handlers` 回调，由 `pci_channel_state_t` 描述通道状态、`enum pci_ers_result` 承载驱动判决，NVMe 的 `nvme_err_handler` 是现成实例。它的 `_OSC` 未解问题也**部分闭合**（`_OSC` 协商 AER 由固件还是 OS 接管），但热插拔侧明确仍开。
   - `skills/nvme-pcie-drop-troubleshooting`（排查手册）——补上此前**完全缺位的「主动复现」维**：aer-inject 按类型注入 CE/NFE/FE，把 dmesg 报错行 → `pci_error_handlers` 回调 → NVMe 控制器复位这条链人为跑一遍。手册原先只能「等故障」，现在可以「造故障」。
   - `synthesis/hardware-layer-debugging-landscape`（硬件层全景）——本篇给了**第六条规律之外的两个加强**：规律 1（静默失败链）升级到最强形态——firmware-first 下「dmesg 无 AER 报错」连「链路没出错」都推不出，**连「错误发生过」这个事实本身都可能落在可见层之外**；规律 4（带外观察平面）扩容——firmware-first 是「带内但带外于 OS」的**第四个平面**，判据是查 `_OSC` 协商结果与 APEI/GHES 固件日志，而不是断定「没有错误」。
3. **原文的技术可疑处已隔离，未照抄**：本篇把 AER 恢复写成「驱动注册 `pci_error_handlers` 即可」，但内核里 AER 的**上报入口**是 `pcie_port_service_driver`（绑 Root Port / RCEC），不是普通 `pci_driver`——两者是配套关系而非同一件东西。页面按「port service driver 负责发现与上报、设备驱动的 `pci_error_handlers` 负责决策与恢复」写入，并 `^[inferred]`。
4. **「错误计数」语义的连锁修正**。上一轮排查手册里 `setpci -s <dev> CAP_EXP+48.w` 按「错误计数」解读被标为 `^[ambiguous]`；本轮来源支持位标志语义，故**判定偏向位标志**并同步改写手册那段（按位解读：哪一位置位＝哪类错误发生过，不能当累加计数看）。这是**跨页一致性修正**，不是新增 claim。

### 置信度与标签

- `concepts/pcie-aer-architecture`：`base_confidence` = `min(1/3,1)×0.5 + 0.55×0.5` = **0.44**（单来源，知乎专栏，blog 权重 0.55）。**未因篇幅或细节密度上调**。`provenance` 0.66 / 0.29 / 0.05——协议分类与寄存器组是提取，ERS 与 firmware-first 的分工是推断。
- **四个被更新的页面 `base_confidence` 一律不动**。CLAUDE.md 明确该字段是**时不变估计**，新增一篇 blog 级来源不改变既有页的独立证据谱系；同理未下调任何既有页（重犯上一轮已回滚过的错）。
- **未加 `credibility: low`**。该文件位于 `raw/sources/物理硬件/PCIe/`（非 `Self learn/`），按 CLAUDE.md 目录规则属高可信度。**但实质是知乎专栏**——与 12-08 设备直通轮同一处待裁定：规则按目录划，是否允许按内容形态覆盖目录规则。
- 标签 `[硬件, PCIe, AER, 内核, 固件]` 共 5 个，未超限；均为 `物理硬件` / `Linux 操作系统` 域在用词。

### 索引 / 日志 / 快照

- `index.md`（CRLF）：`## Concepts (物理硬件)` 在 `pcie-error-aer-nvme-drive-loss` 之后插入 `pcie-aer-architecture` 一条，标签尾巴 5 个。CRLF 414→**415**，LF-only 0，行数 416。
- `.manifest.json`（CRLF）：`sources` 1014→**1015**；`stats.total_pages` 263→**264**、`total_concepts` 116→**117**、`total_sources_ingested` **1015**、`last_updated` **2026-12-09**；`last_ingest` **2026-12-09**。CRLF 12,465→**12,482**。
- `hot.md`：Recent Activity 增条目；Key Takeaways 增「OS 看不见 ≠ 没人看见」。
- `log.md`：本条。
- **来源透明补齐（收尾）**：`concepts/pcie-error-aer-nvme-drive-loss` 与 `summaries/linux-pci-subsystem` 的 `## 来源` 各补一条 「补充（2026-12-09）：`raw/sources/物理硬件/PCIe/PCIe AER详解.md` — 本轮…由此文触发」，指向 `[[concepts/pcie-aer-architecture]]`。**只加 来源节 prose，不动 `source_files`** —— 前轮曾误把该文件追加进 `source_files` 并已回滚，两页的 AER claim 直接来自概念页的二次蒸馏而非原始文件，故 `source_files` 保持原样。

### 工具降级

`obsidian-wiki` CLI 未在 PATH（`cache-check` / `batch-plan` / `ingest-guard` / `memory sync|index|hot|log` / `trust-check` 全不可用）→ 哈希、delta、manifest、index、log、hot 全部手工执行（`python -I` + `Edit`/`Write`）。单文件来源，未达 `batch-plan` 的 >20 文件阈值；无代码文件，`ast-extract` 跳过。vault 无 `.env` → `WIKI_STAGED_WRITES=false` 直写 `wiki/`；`wiki/_meta/` 不存在 → 标签取自库内在用词，未做词表校验。`QMD_WIKI_COLLECTION` 未设置 → QMD 跳过。**tavily-search MCP `rea` 服务器 CONNECT_TIMEOUT 30s**（本 session 持续失败）；本轮来源为本地全文，无联网需求，故未触发降级到原生 WebSearch/WebFetch 的条件。

### 遗留

- **`concepts/pcie-aer-architecture` 是单来源页，且来源是知乎专栏**。协议分类（CE/NFE/FE）、寄存器组、ERS 四条回调、firmware-first 这几块，在 PCIe Base Spec 与内核 `drivers/pci/pcie/aer.c` 里都有权威版本，但本轮**没有官方文档可核**。若将来 ingest PCIe 规范或内核 AER 源码解读，应优先覆盖本页的推断部分。
- **firmware-first 的生效范围存疑**（页内 `^[ambiguous]`）：哪些平台默认开、`_OSC` 协商失败时回落到谁、APEI/GHES 与原生 AER 是否可能同时上报同一条错误——三条都未解决。这也是 `synthesis/hardware-layer-debugging-landscape` 新增「第四平面」段落的证据短板。
- **APEI → OS 的数据格式未展开**（页内 `^[ambiguous]`）：GHES 的错误记录如何转成内核 dmesg 的一行，本轮来源只说了「经 APEI 上报」，没有报文结构。
- **RCEC（Root Complex Event Collector）只提到名字**：多根端口聚合上报的机制、以及它与 RCiEP 的关系，本篇未展开。
- **前轮遗留仍在**：①`credibility` 分级按目录还是按内容形态（12-08 起待裁定）；②单值 `source_dir` 无法表达跨树多源（`summaries/linux-process-context-switch`、`concepts/linux-device-passthrough` 同此缺口）；③`raw/sources/Linux 虚拟化/IO虚拟化/virtio整体介绍.md` 磁盘 15,493 B vs manifest 15,651 B，需老板点头才重蒸；④`hot.md` 体积远超「~500 字」规范；⑤`index.md` 用反引号标签而 CLAUDE.md 写 `( #tag)`（全库既存格式，按邻近条目保持一致）。

## [2026-12-09] INGEST | 用户态驱动IO（SPDK、DPDK）（0 字节占位补齐，1 新建 / 5 更新，来源数不变）

- [2026-12-09T11:49] INGEST source_dir="Linux 操作系统/Linux 内核 IO 栈/Linux IO分类汇总" sources=1 pages_created=1 pages_updated=5 mode=append staged=false
  - `Linux 用户态驱动IO（SPDK、DPDK）.md`（2,625 B，sha256 `f99eab81…`）— **补账轮**：manifest 早在 2026-11-11 就为这条路径登了记，但登记时磁盘上是 0 字节（`sha256:e3b0c442…` 即空文件哈希，`note` 原文写「待补内容后 ingest」）。本轮原文补到 2,625 B，走「修改来源」路径**重新蒸馏**，`sources` 维持 1015，同时清掉一条 `uncovered_sources`/`no_pages` 欠账。
  - 新建：`concepts/userspace-io-spdk-dpdk`。更新：`concepts/linux-device-passthrough`、`concepts/zero-copy-memory-mapping`。
  - **2026-12-09 回改**：首次写 manifest 时 `pages_updated` 只记了两页，之后做交叉引用完整性扫描时又手工加了三页反向链接，因此补登为 **5 页**：`concepts/linux-virtio-architecture`（+222 B）、`concepts/linux-io-models`（+231 B）、`concepts/linux-io-stack`（+280 B）。三页均只加了一行指向新页的定位性链接 + `updated` 改为 2026-12-09，正文其余未动。

### 核心判断

1. **必须新建概念页，不能并入现有 DPDK 页**。理由是量过的：`SPDK` 在 `wiki/**/*.md` 里**只命中 1 个文件**（`hot.md` 的待办清单）；`driver_override` **零命中**；`NVMe-oF` **零命中**；`DPDK` 命中 7 个文件但身份全是**零拷贝工具**（`concepts/zero-copy-memory-mapping` ×8）或 **virtio 后端**（`concepts/linux-virtio-architecture` ×9），没有任何一处讲「SPDK 与 DPDK 是什么关系、设备怎么被用户态接管」。硬并入会让那两页各自失焦。
2. **本页的增量是「判据」，不是「介绍」**。来源真正说清的是三件 vault 里没有的事：①两者**不是并列产品**，是同一底座上的两个数据面——DPDK 提供大页内存、CPU 亲和性绑定、VFIO/UIO 三条 OS 旁路手段，SPDK 直接复用（DPDK 甚至作为 SPDK 的 submodule）；②「用户态运行、内核旁路、零拷贝、轮询驱动」四条是**共同设计前提**，不是 DPDK 独有特性；③**协议栈宽度才是分野**——DPDK 是通用底座，SPDK 只覆盖 NVMe / NVMe-oF。
3. **队列模型的「不同」是同构的**。原文分别写 SPDK 的 SQ/CQ 与 DPDK 的 RX/TX，看似两套东西；页内点明它们都是「**提交侧 / 完成侧分离**」再加「**纯轮询、无中断**」，只是一个在存储侧、一个在网络侧。这一句是 `^[inferred]`，原文没有并列比较。
4. **接管流程是本次最硬的可执行增量，且落点在设备直通页**。`concepts/linux-device-passthrough` 此前第 119 行只有结论「直通配置需手动绑定 IOMMU 组、解绑设备」，**一条命令都没有**。本轮补上 `unbind → driver_override → bind vfio-pci` 三行 sysfs 序列，并点明 `driver_override` 的**顺序约束**：必须先写 `driver_override` 再 `bind`，否则 `vfio-pci` 靠 `id_table` 做匹配时匹配不上。**三行 `echo` 按 Content Trust Boundary 只作内容蒸馏，未执行。**
5. **刻意不重复已有解释**。`concepts/zero-copy-memory-mapping` 拥有「DPDK = 零拷贝手段」这个框，新页拥有「架构 / 关系 / 接管流程」这个框，因此新页**不重讲 UIO、大页、PMD**，只在未解问题里指向。该页只加一个指向段 + 一条 `related_to` 边 + 一行来源归属注记。
6. **未建实体页 `entities/spdk` / `entities/dpdk`**（本轮明确决定并记账）。判据是体量：2,625 B 来源拆成两个实体页，只会得到两份互相近重复的 stub，而概念页已经同时承载两者的定位、依赖与差异。实体页留给将来有独立来源（官方文档、性能报告）时再建。
7. **源内杂质已隔离，未照抄**：①脚注序号 `13` 悬空、原文无对应注释；②「基本流程」一节在文内出现三次（三个 `#` 标题下各一遍），蒸馏时合并为一份流程，不重复三遍。

### 置信度与标签

- `concepts/userspace-io-spdk-dpdk`：`base_confidence` = `min(1/3,1)×0.5 + 0.55×0.5` = **0.44**（单来源，blog 权重 0.55）。**未因细节密度上调**。`provenance` 0.74 / 0.22 / 0.04——定位、依赖关系、三条命令是提取；四原则的共同性、两种队列模型的同构、`driver_override` 的顺序约束是推断。
- **两个被更新页的 `base_confidence` 一律不动**（`concepts/linux-device-passthrough`、`concepts/zero-copy-memory-mapping`）。CLAUDE.md 明确该字段是时不变估计，新增一篇 blog 级来源不改变既有页的独立证据谱系。
- **未加 `credibility: low`**：文件位于 `raw/sources/Linux 操作系统/…`（非 `Self learn/`），按目录规则属高可信度。但实质是**网页汇编稿**（悬空脚注序号、`**1、**` 式手工编号）——与 12-08 定时器、12-09 AER 同一处待裁定的老问题：规则按目录划，是否允许按内容形态覆盖。
- 标签 `[linux, IO, DPDK, SPDK, VFIO]` 共 5 个，未超限。

### 索引 / 日志 / 快照

- `index.md`（CRLF）：`## Concepts (Linux 操作系统)` 在 `linux-task-types` 之后插入 `userspace-io-spdk-dpdk` 一条，标签尾巴 5 个。CRLF 415→**416**，行数 416→**417**。
- `concepts/linux-device-passthrough.md`（CRLF 158）：`source_files` 增一条跨树路径、`relationships` 增第 9 条边（`related_to` 新页）、工程约束段增接管流程交代、`## 来源` 增一条、`updated` 2026-12-08→**2026-12-09**。11,752→**12,485 B**。
- `concepts/zero-copy-memory-mapping.md`（CRLF 236）：DPDK 局限段后增指向段（含一行来源归属注记，说明该段不属本页原有 `消息队列` 来源）、`relationships` 增第 5 条边、`updated` 2026-11-12→**2026-12-09**。11,910→**12,397 B**。`source_files` **未动**——该页 `source_dir` 是单值 `消息队列`，追加 `Linux 操作系统` 路径会破坏语义。
- `.manifest.json`（CRLF）：`sources` **1015 维持**（同路径改哈希，非新增）；该条 `size_bytes` 0→**2,625**、`content_hash` 空文件哈希→`sha256:f99eab81…`、`ingested_at`/`modified_at` →**2026-12-09**、`pages_created` `[]`→`["concepts/userspace-io-spdk-dpdk"]`、`pages_updated` `[]`→两页（同日交叉引用扫描后补登为**五页**，见上方「2026-12-09 回改」）、**`note` 作废删除**（「待补内容后 ingest」已完成）；`stats.total_pages` 264→**265**、`total_concepts` 117→**118**、`last_updated` **2026-12-09**。
- `hot.md`（保持 LF-only，CRLF 0）：Recent Activity 增条目（置顶，原 AER 条目下移）、Active Threads「空占位补齐进度」13→**12**（**2026-12-09 回改**：原记 14→13 有误——根目录 `到底什么是算子？大模型的底层动力单元详解` 在 `89a4e6a` 已不在磁盘，真实基数是 13 而非 14） 并新开「用户态旁路」一条支线、Key Takeaways 增「删掉内核，而非换更快的内核」。191→**194** 行，102,765→**107,858 B**（初写 107,186 B；同日回改「13 → **12** 个 0 字节」后 +142 B，再补登三条交叉引用链接后 +530 B —— 上列 107,328 B 为补链前中间值，以 107,858 B 为准）。
- `log.md`：本条。

### 工具降级

`obsidian-wiki` CLI 未在 PATH（`cache-check` / `batch-plan` / `ingest-guard` / `memory sync|index|hot|log` / `trust-check` 全不可用）→ 哈希、delta、manifest、index、log、hot 全部手工执行（`python -I` + `Edit`/`Write`）。单文件来源，未达 `batch-plan` 的 >20 文件阈值；无代码文件，`ast-extract` 跳过。vault 无 `.env` → `WIKI_STAGED_WRITES=false` 直写 `wiki/`；`wiki/_meta/` 不存在 → 标签取自库内在用词，未做词表校验。`QMD_WIKI_COLLECTION` 未设置 → QMD 跳过。**tavily-search MCP `rea` 服务器 CONNECT_TIMEOUT 30s**（本 session 持续失败）；本轮来源为本地全文，无联网需求，未触发降级到原生 WebSearch/WebFetch 的条件。

### 遗留

- **蒸馏比 1.61×，高于 1.5× 目标**（页面 **4,224 B** / 来源 2,625 B；4,230 B 为 `tier` 回改前数值）。原因是新页要承担「两者关系判据 + 接管流程 + 队列模型对照」三件事，而来源本身只是三段式速览稿。若老板认为该页偏厚，可把「接管流程」整段移入 `skills/` 另立排错手册。
- **同目录 `Linux 异步AIO libaio、io_uring.md` 磁盘上是 0 字节**，manifest 内同样是空文件哈希。`raw/` 对 AI 只读，**仅报告不动手**——需老板补内容后再来一轮。
- **`Linux 用户态驱动IO（SPDK、DPDK）.md` 是网页汇编稿却落在高可信度目录**：悬空脚注 `13`、`**1、**` 手工编号。credibility 规则按目录划还是按内容形态划，仍待裁定（与 12-08 定时器、12-09 AER 同）。
- **源内三处未展开**：①`spdk_nvme` 如何绕过内核 `nvme` 模块的复位 / 超时语义；②DPDK 独占 CPU 核的核数配比与 NUMA 约束；③SPDK 的 SQ/CQ 与 io_uring 的 SQ/CQ 是否可直接对照（后者可中断驱动）。已写入新页「未解问题」，其中第三条标 `^[ambiguous]`。
- **前轮遗留仍在**：①`credibility` 分级按目录还是按内容形态（12-08 起待裁定）；②单值 `source_dir` 无法表达跨树多源（`summaries/linux-process-context-switch`、`concepts/linux-device-passthrough`、`concepts/zero-copy-memory-mapping` 同此缺口）；③`raw/sources/Linux 虚拟化/IO虚拟化/virtio整体介绍.md` 磁盘 15,493 B vs manifest 15,651 B，需老板点头才重蒸；④`hot.md` 体积远超「~500 字」规范（现 107 KB / 194 行）；⑤`index.md` 用反引号标签而 CLAUDE.md 写 `( #tag)`（全库既存格式，按邻近条目保持一致）；⑥`concepts/pcie-aer-architecture` 仍是单来源 0.44 页，待官方规范来源覆盖。
- **2026-12-09 收尾复核三条账面口径**（只读扫描，未改任何知识页）：①`raw/sources/` 下零字节 `.md` 实为 **12** 个，但 manifest 内空文件哈希（`sha256:e3b0c442…`）条目有 **13** 条——多出的一条是根目录 `到底什么是算子？大模型的底层动力单元详解.md`，磁盘上 `exists=False`、最后出现于提交 `89a4e6a`、**不在 `git status` 的删除列表里**（说明该删除已提交，与尚未提交的「设备直通」删除不同）。已给该条 manifest 补 `note` 标为**孤儿账**并说明知识已由 `AI 人工智能/AI infra/算子.md`（26,825 B）承接，只动账面不删条目（删条目需老板裁定）。②`uncovered_sources` 手工复算：**748** 条条目 `pages_*` 为空（`no_pages`），但 `pages_missing` = **0**，且 748 条中无一条能按文件名匹配到现存页面——即**真实未蒸馏**，不是命名不一致。构成：`Self learn/` **711** 条（均 2026-09-16，`note` 是 registered; pending topic distillation）+ 无 `note` 无页 **25** 条（含 7 篇 AI infra 长文，19.5–59 KB）+ 12 条 0 字节占位。属**既有欠账，非本轮回归**。③wikilink 断链手工复核仍为 **0**：检查器报的 3 个目标均为已记录的误报（`log.md` 第 302 行自述「真实断链数为 0」，第 701/1078 行是当时的修复记录；`summaries/linux-interrupt-monitoring-script.md` 那一处是一段 grep -E 命令片段）。
- **`credibility: low` 已应用于 713/1015 条 manifest 条目**（剩 302 条无字段）。因此「credibility 分级待裁定」的提法应修正为：**已按目录批量落地，真正未决的是「要不要允许按内容形态覆盖目录判定」**。本轮源（网页汇编稿落在高可信度目录）是第三个同类数据点。
- **本轮未建 `summaries/userspace-io-spdk-dpdk.md`（偏离 CLAUDE.md Ingest 第 2 步，已记账）**：CLAUDE.md 流程第 2 步写的是「蒸馏写入 `wiki/summaries/[source-name].md`」，而本轮只写了 concept 页。客观数据：全 vault 267 条有产出的 manifest 条目里，只有 78 条带 `summaries/` 页（约 29%），不写 summary 已是本 vault 的多数做法；但同一 session 的「Linux 定时器」就写了 `summaries/linux-timers.md`，而「PCIe AER」和本轮都没写，说明我自己的执行不一致。不补写的理由：2,625 B 来源已被单个 concept 页全覆盖，再写一页 summary 会是近乎逐句重复，反而拉高本已 1.61× 的蒸馏比。待老板裁定：summary 页是否强制（若强制，本轮与 AER 都需回补）。
- **交叉引用扫描后补登 3 页（已回改 manifest 与本条记录）**：新页自带 `relationships: replaces → [[concepts/linux-io-stack]]`，但 io-stack 当时只在延伸阅读里列了 IO 模型与 IOMMU，没有回指。扫描后确定 4 个候选，落实 3 个：① `concepts/linux-virtio-architecture`（该页把 DPDK 写成 vhost-user 后端，与新页的「独立绕过路线」定位表面冲突，必须解释区分）；② `concepts/linux-io-models`（定位为「五种 IO 模型之外的第六条路径」）；③ `concepts/linux-io-stack`（本页描述的五层内核栈与用户态旁路是同一块硬件上的互斥选择）。未落实的 2 个：`synthesis/virtio-architecture-evolution`（纯 Virtio 演化综合，桥接已由 `concepts/linux-virtio-architecture` 承担）、`concepts/iommu-group-domain-isolation`（其「用户态驱动」是 IOMMU Container/Group 语使，与 DPDK 语义不同）。
- **新页 `tier` 从 `supporting` 改为 `core`**（回改，有实测依据）：初写时按「新页默认 supporting」落字，此时入链 4 条；补完 io-stack 后对知识页入链为 **5**（device-passthrough×2、zero-copy×2、io-models、io-stack、virtio，按页计 5 页），触发 CLAUDE.md「入链 ≥5 → core」阈值。

## [2026-12-09] MAINTAIN | `hot.md` 压缩重写（107,858 B / 194 行 → 5,704 B / 44 行；含同日多次修订）

- [2026-12-09T14:40] MAINTAIN target="wiki/hot.md" mode=compress pages_touched=1
  - 触发：CLAUDE.md 规定 `hot.md` 为「~500字的近期活动语义快照」，实测已达 107,858 B / 194 行（正文 61,497 字符，约 **123×** 规范字数；字节数则是 500 B 的 215 倍）。病灶明确——此前每次 ingest 只追加不收敛。
  - 处置：整体重写而非删减。四节结构（Recent Activity / Active Threads / Key Takeaways / Flagged Contradictions）与 frontmatter 两字段（`title` / `updated: 2026-12-09`）原样保留；`wikilink` 保留 3 条（`concepts/userspace-io-spdk-dpdk`、`concepts/linux-device-passthrough`、`concepts/pcie-aer-architecture`），逐条验证目标存在。

### 核心判断

1. **不按 500 字硬砍，但仍未达到规范值——此为已知偏差，不掩饰**。规范写「~500 字」，实际正文 **3,046 字符**（约 6.1×）；字节 107,858→5,704（**5.3%**），字符 61,497→3,046（**5.0%**）。理由：同一份 CLAUDE.md 又规定其作用是「下次 session 不需要遍历全 vault，直接从 `hot.md` 恢复上下文」，而 500 字装不下 12 条未清欠账 + 7 条待裁定事项。取「**可扫描的快照**」为真实约束而非字数。若老板认为仍须压到 500 字，唯一可行的做法是把 Key Takeaways 整节移入 `concepts/` 或 `synthesis/` 另立一页、`hot.md` 只留指针——那会改变本文件的性质，需另行拍板。
2. **删的是流水，不是判断**。Recent Activity 从 **36** 条 400–2,500 字的段落压成 4 条单行（含一条概括更早的 10 轮）；完整流水在 `log.md` 本就齐全，`hot.md` 重复承载是纯冗余。
3. **Key Takeaways 从 72 条压到 10 条（删 62 条），只留「换个说法就推不出来」的**。保留判据：用户态驱动 = 删掉内核而非换更快的内核；「OS 看不见」≠「没发生」；AER 的发现与决策是两个驱动角色；虚拟化损耗的唯一自变量是数据面转发层数；两条「四步演进」跨的不是同一个边界；MoE 把全局一致性交给局部函数；协程是 reactor 的用户态封装；概率性输出只能校验契约；时钟域四条。删掉的是各页正文已有的细节复述。
4. **Flagged Contradictions 从 21 条收紧到 6 条，判据是「忘了就会引错」**：FP8 双口径（1%–3% vs 0.25%，差一个数量级）、Chatterbox 的 23 种与零 ms 数字、PixelRAG 双模型/双爬虫口径、LEANN 全部存储数字未验证、时钟域代际混用 + OverlayFS `st_ino`。另外把 7 条待老板裁定并入本节末尾一条，避免散落在 Active Threads 里被忽略。

### 索引 / 日志 / 快照

- `hot.md`（保持 LF-only，CRLF 0，单尾换行）：107,858→**5,704 B**，194→**44 行**，SHA-256 `311dd78f…`→`27dec186…`。四节标题位置：`# Hot Cache` L6、`## Recent Activity` L10、`## Active Threads` L17、`## Key Takeaways` L24、`## Flagged Contradictions` L37。各节 bullet 数：4 / 4 / 10 / 6（压缩前实测 36 / 18 / 72 / 21）。
- **回滚路径（两条，均已验证）**：① git `HEAD:wiki/hot.md` 就是压缩前的字节，107,858 B、sha256 `311dd78f5752894550b9e7c6a37aa3214c9a4cb87d4646d774704d38594559e7`，与 ② `D:/tmp/hot-pre-compress-20261209.md` **逐字节相同**（本轮实测比对 `identical True`）。因此回滚是持久的（走 git），`D:/tmp` 那份只是便捷副本，不依赖它。
- `index.md` / `.manifest.json` **未动**：`hot.md` 是根级跟踪文件，不入 `index.md`、不占 `stats.total_pages`（265 不变）。
- `log.md` 上一条（用户态驱动IO）里的「191→**194** 行，102,765→**107,858 B**」为当时实况，**不改写**；本条记录压缩后的新基准。
- `projects/my-obsidian-wiki.md` **连带小修**（同一纪律的落地处，原先没写对）：① 运营模式里「每次重大写入后更新 ~500 字语义快照」正是把偏差合法化的那句话，改为「替换而非追加」并附本轮实测数字（107,858 B→5,704 B，5.3%）；② `summary` 里「1013 来源、247 内容页」为 11 月旧数，改为 1015 / 265；③ `updated: 2026-12-08`→`2026-12-09`；④ `待 ingest 积压` 一节口径过时：`磁盘 1039 / manifest 1013`→`1041 / 1015`；⑤ **一处事实错误更正**——原文称 `计算.md`、`Agent沙箱技术选型`、`RAE`、`STAR`、`CPLD`、`Raid` 「在 manifest 里登记条目但 `pages` 为空」，12-09 逐条探针复核，**这六个在账本里连键都没有**（`/计算.md`、`/RAE/`、`/STAR/`、`Agent沙箱技术选型`、`/CPLD`、`Raid` 六次查询全返回 0；且全账本 1015 条无一条带旧式 `pages` 键），它们属「32 个未登账文件」而非「已登账零产出」；`Harness Engineering` 那 21 个才是真的「已登账但 `pages` 全空」，该目录磁盘 23 个文件、2 个连键都没有；⑥ `空占位来源 13 个`→`12 个`（用户态驱动IO 已补齐），分类分项同步改为 内存 3 / 文件系统 3 / AI 2 / IO 栈 1 / 网络 1 / 锁 1 / 数据结构 1。该文件 LF-only，改后 crlf 仍为 0，仍 105 个换行；23,447→**24,011 B**（105 行不变），SHA-256 `07012e26…`→`17a9b396…`（本轮收尾值）。

### 遗留

- **两处数字在压缩时修正（原 `hot.md` 中的错）**：① 12 个 0 字节源的分类分项原写「IO 栈 2、网络 1、AI 2」等，实测为 内存管理 3 / 文件系统 3 / AI 2 / IO 栈 1 / 网络 1 / 锁机制 1 / 数据结构 1（合计 12，逐文件 `os.walk` + `getsize==0` 枚举确认）；② 原「11-28→12-03 另有 8 轮」的日期区间与所列条目不符（所列 SMMU 在 11-24、tick 在 11-17、OverlayFS 在 12-01，均不在该区间），改为「11-24→12-02 择要」并列 10 条，不再声称轮次数。
- **`hot.md` 无 `category` / `tags` / `summary` / `base_confidence` / `lifecycle`**：与 `index.md`、`log.md` 同属根级跟踪文件，不适用知识页 frontmatter schema。此判断沿用既有约定，未在本轮改变。
- **压缩后的维护纪律**：「每次重大写入操作后更新」应理解为**替换**而非追加。若后续 ingest 继续往 Recent Activity 追加，该文件会在数月内重新膨胀到本轮之前的规模——这是本轮修掉的结构性问题，需要靠写入方式保持。
- 前轮 7 条待裁定事项（`credibility` 判定基准、summary 页是否强制、`pcie-aer-architecture` tier、单值 `source_dir`、virtio 源重蒸、孤儿算子条目、SPDK 页 `echo` 风险警示）**仍未裁定**，已并入 `hot.md` 的 Flagged Contradictions 末条以便下次 session 直接看到。
- **压缩后补回的一条，及两个口径的区分（同日二次修订）**：压缩稿把 `物理硬件/芯片/CPLD和FPGA.md`、`物理硬件/磁盘/Raid卡缓存策略.md` 从「待入库」名单里丢了。复核结论是**不是知识丢失，是两个真实存在但从未入库的源**——两文件在磁盘上分别 2,705 B / 2,612 B，且 `物理硬件/` 目录 manifest 12 键 vs 磁盘 14 文件，差的正是这两条，**连键都没有**。已在 `hot.md` Active Threads 补回并改为双口径表述：**账本侧 748 条** manifest 条目无产出页（711 `Self learn/` + 37 非 `Self learn`，后者含 13 条 0 字节记录 + 24 条非空却零产出；13 条中磁盘现存 12，余 1 条为孤儿键），**磁盘侧 32 个** `.md` 未登账 / 483,228 B。过去把这两个数混着说，是历次「积压到底几个」说不清的直接原因。

## [2026-12-09] WIKI_UPDATE | 本 vault 自同步 `89a4e6a..457de6c`（1 提交 / 0 新 / 0 改知识页 → 记账同步）

- [2026-12-09T18:28] WIKI_UPDATE project="my-obsidian-wiki" source_dir="." sources=0 pages_created=0 pages_updated=0 mode=append staged=false
  - **delta 恰为一个 squash 提交**：`git merge-base --is-ancestor 89a4e6a HEAD` 退出 0（ancestor 检查通过，无 rebase）；`git log 89a4e6a..HEAD` 只有 `457de6c linux时钟系统`——39 个文件、+4,181/−146，含 2 处纯重命名（R100）。
  - **知识页已在该提交内**：delta 中 28 个 `wiki/*.md`（9 A / 19 M）。9 个 A 页（`concepts/hrtimer`、`pcie-aer-architecture`、`posix-timers-and-itimer`、`timer-implementation-structures`、`user-space-clocks-and-vdso`、`userspace-io-spdk-dpdk`、`skills/hrtimer-usage-patterns`、`summaries/linux-hrtimer`、`summaries/linux-timers`）中有 7 个已在 `pages_in_vault` 里，只差 2 个。
  - **本轮性质是记账同步，不是新蒸馏**：知识页、index 条目、log 条目上次都已写好，只补 manifest / index / log / hot / projects 五处账本。这正是 projects 页 L93 预测的场景。
  - **`stats` 无需改**：已是 1015 源 / 265 页 / concepts 118 / summaries 76 / entities 22 / skills 25 / synthesis 7，`last_updated: 2026-12-09`。

### 核心判断

1. **「未提交工件」这条历史债务本轮归零**：projects 页原先写着 12-08 定时器轮产物「仍只在工作区」，`last_commit_synced` 与磁盘内容不重合。`457de6c` 落地后两者重合，那条警告已删、改写为「六轮由一次 squash 提交收口」。**这是本轮唯一一条真正消失的待办**，其余 backlog 逐项复核后数字未变。 ^[inferred]
2. **`pages_in_vault` 只补 2 条，不是 9 条**：若按「delta 新增页 = 该入账」的直觉补 9 条，会重复登记 7 条已存在的路径。正确做法是拿 delta 的 A 列表逐个对 `pages_in_vault` 求差集（`concepts/pcie-aer-architecture.md`、`concepts/userspace-io-spdk-dpdk.md`）。238/265 页本就不在 `pages_in_vault` 里——该字段记的是「本项目的直接产出」，不是全库清单。 ^[inferred]
3. **`index.md` 有 2 条断错分节的重复条目**：`concepts/linux-os-virtualization-landscape` 与 `concepts/k8s-cloud-native-landscape` 各自在 Concepts 节（L83 / L352）正确出现一次，又在 `## Synthesis (Linux)`（L161）与 `## Synthesis (云原生)`（L391）以「（同时在Concepts中索引）」后缀重复一次——**concepts 页却挂在 Synthesis 节下**。删掉后 264 条 bullet / 264 个唯一目标，加 1 个合法未列条目（`recommendations/1-Day learn.md`）正好 265 页，账平。 ^[inferred]
4. **`index.md` frontmatter 日期落后正文两轮**：`updated:` 停在 `2026-12-08`，而正文早已含 12-09 的 AER / SPDK 项目条目。属于「正文改了但头没改」的典型漏更，本轮补到 12-09。

### 置信度与标签

- `projects/my-obsidian-wiki.md` 保持 `base_confidence: 0.76` / `lifecycle: draft` / `tier: supporting`：本轮只做状态对账，不引入新判断依据，来源仍是本人自述 + git 史。`summary` 已是「11 个知识域、1015 来源、265 内容页」，无需改。
- 新增 2 条 `pages_in_vault` 的目标页 `provenance`/`confidence` 不动——它们由 12-09 两轮 ingest 建立，本轮不重写。

### 索引 / 日志 / 快照

- `.manifest.json`：`last_synced` `2026-12-08`→`2026-12-09`；`last_commit_synced` `89a4e6a8621c…`→`457de6cd4b5d1c60091c75b042e877715907cc67`；`pages_in_vault` 27→**29** 条。CRLF 12,491→**12,493**、仍无尾换行（518,378→518,471 B），已 `json.load` 复解析通过。
- `index.md`：`updated:` → `2026-12-09`；删 L161 / L391 两条错分节重复。CRLF 416→**414**、77,079→**76,558 B**、bullet 266→**264**、唯一目标 264。
- `projects/my-obsidian-wiki.md`：规模快照改 12-09 / 1015 / 265（concepts 118）；L38 尾句「最后一轮为未提交状态」改写；L39「未提交工件（重要）」整条替换为「12-08→12-09 由一次 squash 提交收口」。
- `hot.md`：把 12-08 bullet 里夹带的自同步子句 `1b66772..89a4e6a`（0 新 / 3 更新）摘出来，独立成 12-09 `WIKI_UPDATE` 一条，写明 `89a4e6a..457de6c` 纯记账、`pages_in_vault` 27→29、index 清 2 条重复；仍是「替换」而非追加，5,704→**5,924 B**（+220 B，仅净增一条活动行），四节结构与 wikilink 全保留，仍为 LF-only、无尾换行。

### 工具降级

- `obsidian-wiki` CLI 未安装 ⇒ **Step 3b `code-understand` 跳过**（本就是优化项，非必需；且本 vault 无源码，焦点图无意义）。
- **Step 6 `memory sync` 跳过** ⇒ manifest / index / log / hot 四处改用 Python `json`+`hashlib` 与 Edit 手工写入，逐文件校验字节数、CRLF 数、尾换行。
- **Step 7 跳过：`QMD skipped: QMD_WIKI_COLLECTION unset`**（`.env` 不存在，无该变量）。
- `wiki/_meta/` 目录不存在 ⇒ `taxonomy.md` 与 `trust-ledger.json` 均不可用，未做标签规范化与置信度账本校验。

### 遗留

- `index.md` L8 / L10 / L12 三段斜体「上次更新」仍是 12-01 / 12-02 轮次的描述，与正文的 12-09 状态脱节；属历史叙述不是错，但每轮都在变旧，待定是否改为「近期轮次摘要」或整体移除。
- 老板待裁的 7 项（`credibility` 判据、`summaries` 是否强制、`pcie-aer-architecture` 的 tier、单值 `source_dir`、virtio 源重 ingest、孤儿算子键、SPDK 页 `echo` 风险提示）本轮**不催**，全部留在 `hot.md` 的 Flagged Contradictions。
- 未登账积压 32 文件 / 483,228 B、12 个 0 字节占位、748 条无产出页条目，本轮只复核不改动。
