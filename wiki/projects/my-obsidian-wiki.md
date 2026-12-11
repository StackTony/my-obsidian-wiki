---
title: my-obsidian-wiki 知识库
category: projects
tags: [obsidian, wiki, 知识管理, llm]
aliases: [本vault, my-obsidian-wiki]
sources: [projects/my-obsidian-wiki]
summary: 本 vault 自身的项目知识枢纽：Karpathy 式 LLM wiki（raw/wiki/schema 三层），2026-06-01 经 wiki-setup 诞生，11 个知识域、1015 来源、265 内容页；架构决策索引、运营模式、ingest 对账教训与待办债务。
provenance:
  extracted: 0.71
  inferred: 0.26
  ambiguous: 0.03
base_confidence: 0.76
lifecycle: draft
lifecycle_changed: 2026-11-09
tier: supporting
created: 2026-11-09
updated: 2026-12-09
relationships:
  - target: "[[concepts/linux-os-virtualization-landscape]]"
    type: related_to
  - target: "[[concepts/linux-tick-and-hz]]"
    type: related_to
  - target: "[[concepts/iommu-command-event-queue]]"
    type: related_to
---

# my-obsidian-wiki 知识库

本页是 vault 自我描述的项目枢纽——给 3 个月后零上下文的自己（或新 session）快速恢复"这是什么、怎么运转、现在什么状态"。约定与工作流的权威定义在 `CLAUDE.md`，本页不重复其全文，只做索引与状态记录。

## 概述

- **定位**：基于 obsidian-wiki 框架的 Karpathy 式 LLM wiki，老板的知识第二大脑——LLM 负责所有整理维护（写 `wiki/`），人类是产品经理和审核者。
- **诞生**：2026-06-01 经 `/wiki-setup` 初始化（首日即执行过 rebuild，快照存于 `wiki/_archives/2026-06-01-rebuild/`）。
- **规模快照**（2026-12-09）：11 个知识域、1015 个已 ingest 来源、249 个内容页（concepts 118 / summaries 76 / entities 22 / skills 25 / synthesis 7 / projects 1）+ recommendations 16 = `total_pages` 265；另有 32 个磁盘文件未登账（见待办）。
  - 口径说明：`total_pages` 计 recommendations 但不计 `index/log/hot` 三个根文件，与磁盘 `concepts+summaries+entities+skills+synthesis+projects+recommendations` 之和一致，不存在计数漂移（2026-12-09 按 `os.walk('*.md')` 实测复核：磁盘 268 = 265 + 3 根文件，与 manifest `stats` 逐项相等）。
  - **2026-11-28 中断上下文轮**（`c1ac13a`，2026-11-28 16:39，是 `1b66772..HEAD` 两个提交中的第一个，早于 12-01 窗口故单列）：来源 994→1000、页 226→231；wiki 侧 20 个文件 +965/−94，新建 `summaries/linux-process-context-switch`（190 行，本轮最大单页）+ `linux-interrupt-context-vs-process-context` + `linux-thread-five-states-java` + `ai-operator-explained` + `concepts/ai-operator`，另更新调度/锁机制/中断系统/GPU/CUDA/vLLM/TLB 等 15 页——这一轮是"上下文切换源码链路"闭环，补齐了 11-17 tick 轮留下的调度侧缺口。 ^[inferred]（计数按 `git show --numstat` 实测）
  - **2026-12-01 → 2026-12-08 六轮增量**（来源 1000→1013、页 231→263，净 +13 源 / +32 页；连同上一轮，全 delta 为 994→1013 源 / 226→263 页 = +19 源 / +37 页）：① **12-01 LEARN** Agent 底座/沙箱推荐（`recommendations/2026-12-01.md` 九章 + 10 篇博客 140,513 字符落 `Self learn/Agent沙箱/`，7 项量化缺口）——0 页面改写；② **12-01 LINT** 全库体检 317 项（orphans 5 / broken_links 0 / stale 91 / contradictions 0 / prov_issues 73 但为系统口径）；③ **12-01 DAILY-UPDATE** 判明 **mtime 在本库无意义**，改 SHA-256+CRLF 三重比对（fresh 974）；④ **12-01 INGEST OverlayFS**（2 新建 + 4 更新 + 1 事实纠错）；⑤ **12-03 三轮 ingest**（PixelRAG / Chatterbox / LEANN，全部低可信度、判据优先于参数）；⑥ **12-08 两轮 ingest**（时钟系统目录三源合并 4 新建 + 5 更新，随后 Linux 定时器 3 新建 + 3 更新）。六轮产物已随 `457de6c` 一次性落地，见下条。
  - **12-08 → 12-09 由一次 squash 提交收口（重要）**：`457de6c`（`linux时钟系统`，2026-12-09）把上述六轮连同 PCIe AER 与 SPDK/DPDK 轮全部收进**一个**提交——39 个文件、+4,181/−146，含 2 处纯重命名（R100）。因此 `last_commit_synced: 457de6c` 与磁盘内容已重合，「已蒸馏到哪个提交」和「磁盘内容在哪个提交」不再是两回事。本轮 `/wiki-update` 的 delta 就是这一个提交，性质是**记账同步**：9 个新建知识页已在提交内，只补 manifest / index / log / hot 四处账本。 ^[inferred]
  - **两处事实纠错/闭合**：① OverlayFS 轮修正"删除目录建 opaque"（实为 whiteout，opaque 的真实用途是在被删目录位置**新建**同名目录时遮住下层）；② 定时器轮部分闭合 [[concepts/kernel-timer-wheel]] 自 2026-11-17 起自承的「级联成本无来源」债务（补入位宽 8/6/6/6/6 → 2^32 tick 与级联成本尖峰）。
- **仓库**：GitHub `StackTony/my-obsidian-wiki`；工作流为定期"vault backup"全量提交 + remote 推送。
- **双重身份**：既是知识库，又是 Obsidian 沉浸式主页——根目录 `dashboard.md` 定义沉浸式面板（快捷操作/天气/倒数日/音乐卡片），`.dashboard-backup/` 存面板配置备份。

## 架构决策

全部 codified 在 `CLAUDE.md`，此处只列决策与理由索引：

1. **三层 Zone 边界** — `raw/`（原始来源，AI 只读）、`wiki/`（AI 自治领地）、`CLAUDE.md`（schema）。原始资料不可变保证可追溯，wiki 可完全自动维护。
2. **编译而非检索** — ingest 时更新每个相关页面而非只建摘要；manifest SHA-256 delta 追踪支持增量 ingest，知识随时间复合而非每次查询重推导。
3. **来源透明** — `^[inferred]`/`^[ambiguous]` 行内标记 + frontmatter provenance 比例；隐藏猜测的 wiki 会无声腐烂，标记猜测的 wiki 保持可信。
4. **信任双轨** — `base_confidence`（来源数量×质量的公式化估计）× `lifecycle` 状态机（draft 由 ingest 设置，其余状态人工转换；stale 是计算叠加不是状态）。
5. **tier 分层** — core/supporting/peripheral 控制 ingest 更新意愿与检索优先级，防止低价值页面消耗上下文预算。
6. **可信度隔离** — `raw/sources/Self learn/` 为低可信度区（AI 自主收集、未经用户审核），其余 raw 目录高可信度。
7. **Recommendations 链接隔离** — 推荐报告禁止 wikilink 连核心知识页，Obsidian 图谱只显示知识网络本体。

## 关键模式（运营中沉淀）

- **知识域扩张路线**：Linux 基础（6月）→ 虚拟化 → AI Agent 协议（8月）→ skill 化运维（9月）→ IO/面板（10月）→ 物理硬件层（11月上旬）→ 内核子系统纵深（11月中：驱动六子系统、内存分配与回收闭环、lockup 检测）→ **时序与硬件交互收口（11月下：tick/clockevent 成篇、SMMU 三通道四阶段、上下文切换源码链路）**——先横向铺满软件栈，再回头把每个子系统打穿上中下三层，最后由"子系统各自成篇"转向"跨子系统的公共机制"。 ^[inferred]（读自 git log 提交序列与 ingest 日志的归纳）
- **重叠来源合并**：多篇讲同一主题的来源合并为一个 summary、source_files 双列（如 PCIe 错误双文、softirq 三件套）。
- **稀薄笔记折叠**：<1KB 的来源不建独立页，并入相关页面并在 manifest 登记产出（如芯片功耗 280B、ECC 792B）。
- **vault backup 自动提交**：git 定期全量提交（"vault backup: <时间戳>"），配合 GitHub remote 双端保存。
- **skill 生态外置**：35+ 驱动 skills（wiki-ingest/lint/dedup/update/cross-linker/daily-update 等）装在用户全局 `~/.claude/skills/`，vault 内 `.claude/` 仅存 anthropic-agent-skills——skill 迭代不污染知识库 git 历史。 ^[inferred]
- **hot.md 会话接力**：每次重大写入后更新语义快照，新 session 从 `hot.md` 恢复上下文而无需全库扫描。**关键纪律是「替换」而非「追加」**——历次 ingest 只往后接、从不收敛，该文件从模板一路长到 107,858 B / 194 行（正文 61,497 字符，约 123× 规范字数），2026-12-09 一次整体重写压回 5,704 B / 44 行（原体积 5.3%），四节结构与 wikilink 全保留。规范里的「~500 字」实测仍为 6.1×，属已知偏差：删的是流水（`log.md` 本就齐全），不是判断。 ^[inferred]
- **raw 目录重排会打断 manifest 键**：manifest 以"vault 相对路径"为键，源文件移动后哈希不变但旧键指向不存在的路径，delta 检测会报 missing。正确做法是**迁移键**（保留 hash/pages/ingested_at）并同步改 wiki 页面里的 `source_files`/来源路径，而不是重新 ingest；`log.md` 历史条目保持原样不回改。2026-11-11 一次批量对账迁移了 18 个键（内存管理 4 个重命名、`设备驱动管理/`→`驱动管理/` 8 个、PCI/IO 目录归属 6 个），迁移依据是「git 明确重命名」或「旧记录哈希与磁盘文件逐一比对命中」，不靠文件名猜测。 ^[inferred]
- **导入源追踪链接清洗**：知乎/腾讯云文章复制进 raw 后，正文术语被包成 `[文字](zhida.zhihu.com/search?zd_token=...)`、外链被 `cloud.tencent.com/developer/tools/blog-entry?target=` 或 `link.zhihu.com/?target=` 包裹。2026-11-11 清洗 14 个文件、437 处，只保留链接文字；文首 `原文：` 裸 URL 保留。因文字语义未变，**只同步 manifest 哈希，不重新蒸馏**。完整流程见 [[skills/raw-source-link-sanitization]]。
- **raw 目录按内核子系统重组**：`Linux 设备驱动管理/` 更名 `Linux 驱动管理/`，下分 PCI / SCSI / Block / 字符设备 / USB / 网络设备 子目录；IOMMU 后续独立迁入 `Linux 内核 IO 栈/Linux IOMMU/`。配套新增六份子系统手册（PCI 242KB、网络 231KB、SCSI 139KB、USB 95KB、块设备 54KB、DMA 与 IOMMU 52KB）。知识域正从"主题文集"向"子系统手册"演化。 ^[inferred]
- **子系统手册入库补齐了驱动域骨架**：六篇文档蒸馏为 6 篇摘要（`linux-pci-subsystem`/`linux-scsi-subsystem`/`linux-block-subsystem`/`linux-usb-subsystem`/`linux-network-device-subsystem`/`linux-dma-iommu-subsystem`）+ 1 篇总纲概念页（`linux-driver-model`）。六个子系统的结构体/API 命名高度同构，说明内核"框架层+驱动实现层"是横跨所有总线的统一范式，不是各子系统各自发明。 ^[inferred]
- **ingest 期间 raw 目录可能被并发重组**：2026-11-11 这次 ingest 全程 raw 树在变（IOMMU 目录迁位、文件改名、新手册陆续落入）。教训是 delta 结果只是"某一时刻的快照"——写 manifest 前必须重新扫盘并按 basename/哈希做键迁移，否则会写出指向不存在路径的键。 ^[inferred]
- **小体积不是"已入库"的证据**：2026-11-13 发现 `Linux 内存回收机制.md` 在 manifest 里只有 **36 B**（原文仅一张回收调用图），磁盘上已是 125 KB 全文，此前摘要蒸馏自那张图。判据是**磁盘体积 / 账本体积** 的比值而非哈希匹配：放大十倍以上应按"新增来源"全文重蒸馏。流程见 [[skills/ingest-integrity-verification]]。
- **Obsidian 会在 ingest 期间改写 raw 文件**：同一天源文件被编辑器自动重存两次（125,882→125,903 B、5,041↔5,063 B），diff 只有标题编号空格与 `[NR_WMARK]`→`\[NR_WMARK\]` 转义。教训：ingest 时不要在该笔记上操作，蒸馏后重算哈希，只校正账本、不重蒸馏，并把"格式变更 vs 内容变更"写进 log。 ^[inferred]
- **"原子域成篇"是单次 ingest 的最佳产出形态**（2026-11-17 tick 定时器、2026-11-24 SMMU）：一个 50KB 级来源不再只产一篇摘要，而是拆成"1 摘要 + 3 概念 + 1 技能模板"的成套页面——摘要存源码链路，概念页各守一个可复用抽象（HZ/jiffies、clocksource/clockevent、时间轮），技能页做可照抄骨架。判据是来源内是否同时存在**机制层、抽象层、操作层**三种知识；只有一层的来源仍只出摘要。 ^[inferred]
- **跨领域同构比领域内细节更值得沉淀**：SMMU 的 CMDQ/EVENTQ 与 VT-d Queued Invalidation、NVMe SQ/CQ、virtio vring、io_uring SQ/CQ 是同一个"内存环 + 双指针 + MMIO 门铃"范式，因此单独抽成 [[concepts/iommu-command-event-queue]] 而非塞进 IOMMU 页。同理 tick 是调度/时间/定时器三个子系统的公共分母，单独立 [[concepts/linux-tick-and-hz]]。**能跨 2 个以上子系统复用的抽象，才值得从摘要里升格为概念页。** ^[inferred]
- **来源的"两层混淆"要靠源码对照纠正**：NO.625 原文把 `pt_regs` 与 `cpu_context` 都说成"保存在 task_struct 的内核栈"，实际前者在内核栈顶部、后者在 `task_struct.thread`。这类错误在教材式文章中很常见，纠正时**保留被纠正的旧表述并标 `^[ambiguous]`**，让读者看得见修正痕迹，而不是静默改写。 ^[inferred]
- **对账要先辨"改名"再谈"新增"**：2026-11-28 扫盘得到 22 个未登账文件，逐一比对后只有 17 个是真新增，1 个是新增空占位，4 个是 git 重命名/移动（Mutex、SpinLock 改名 98–99% 相似，AIGC 两篇 100% 移动）。若按"22 个新源"直接 ingest，会重复蒸馏两篇锁机制文章。流程见 [[skills/ingest-integrity-verification]]。
- **"结构性来源"单文件也能出 5 页**：2026-12-01 DSec 一篇 25.7 KB 的技术博客产出 1 摘要 + 3 概念 + 1 实体。判据不是篇幅而是**来源内部是否同时含三层知识**——负载画像（现象层）、四后端/三层环境/超卖的取舍（机制层）、`pack_diff`+轨迹分叉+rollout 解耦（决策层）。与"原子域成篇"的区别：那次是同一机制拆成机制/抽象/操作三层，这次是同一系统的**现象→机制→决策**三层，后者更容易长出概念页而非技能页。 ^[inferred]
- **索引的"条数"标注会静默漂移**：`index.md` 的分节标题带 `— N条` 手写计数，每次增删条目要同步改，否则标题与列表不符。2026-12-01 发现并修复三处历史漂移（`### Agent框架` 标 9 条实为 14 条、实体侧标 5 条实为 6 条、`### K8s 核心` 标 5 条实为 6 条），均非当轮 ingest 引入。**不要信任标题里的数字，按 `grep -c` 实测重算**；同类漂移也应定期扫。 ^[inferred]
- **可信度判据是内容形态，不是目录归属**：CLAUDE.md 规定 `raw/sources/Self learn/` 为低可信度区，但 2026-12-03 三轮 ingest 的来源全部在 `Self learn/` 之外，仍全部标 `credibility: low`——判据是**内容形态**：CSDN 速览文、微信公众号搬运文、两篇 CSDN 拼合文，都属于未经审核的二手转述。反例同样成立：同目录下 9 月的技术文集因为老板逐篇确认过，仍算高可信度。**目录只是默认值，落笔时按内容重新判一次**。 ^[inferred]
- **同一主题的三个文件可能是三种来源形态，不能一视同仁**：2026-12-01 DSec 目录里三份同名主题文档分别是 ① 25.7 KB 知乎转载（`原文：zhuanlan.zhihu.com/p/…`，被蒸馏的实际来源）、② 56.5 KB `# 深度解析报告`（LLM 生成的分析，正文开头即自陈）、③ 91.3 KB arXiv 论文译文（`arXiv:2609.22978`）。只有 ① 被登账。**判据：文首若有 `原文：`/`arXiv:`/`# 深度解析报告` 这类自陈，先定性再决定谁当 source**；把 ② 消化进 page 会让"来源"变成"另一个 LLM 的推断"，层级就塌了。 ^[inferred]
- **用户态延时是 hrtimer 的精度，不是 HZ 的精度**：来源的 API 对照表直接给出 `nanosleep()` → 内核 `nanosleep` → hrtimer、「精度契约由 hrtimer 兑现」，且最有力的一条旁证是内核源码注释里 hrtimer 的四个消费者有三个是用户态 API（`itimers`/POSIX timers/`nanosleep`）。所以"睡眠至少睡一个 tick"只属于 2.6.16 之前的纯 tick 时代；现代内核 `usleep(1)`/`nanosleep` 的精度不由 `CONFIG_HZ`（作者机器 250 → 4 ms 的"低精度天花板"）决定。**凡讲"HZ 决定延时精度"的旧表述，先确认它是不是只在低精度回退路径上成立**。 ^[inferred]（"回退路径仍按 tick 粒度"这一句是通用内核知识，来源未展开，勿当作来源结论引用）

## 待办

- ~~**manifest vault_path 过期**~~ → **2026-12-08 已修复**：顶层 `vault_path` 现为 `D:\lkj_Data\my-obsidian-wiki`（此前是旧机器路径 `C:\Users\23363\Data\code\...`，连续多轮上报未动，本轮直接改）。注意 `source_repo` 仍是 `github.com/StackTony/my-obsidian-wiki`，与机器路径解耦——这是正确的：账本要能跨机器复用，`vault_path` 才是本机唯一允许的绝对路径。
- **draft 页面待人工审核**：几乎全部页面 `lifecycle: draft`；CLAUDE.md 未来候选已记录 `--consolidate` 自动提升模式（30天+confidence>0.7），引入时机待定。
- **CLAUDE.md 已记录的未来候选**：QMD 语义检索（vault>100 页后）、projects 子目录结构（≥3 活跃项目时）、`_raw/` 暂存区模式、跨项目 wiki-update。
- **待 ingest 积压（2026-12-09 重扫：磁盘 1041 个 `.md`/`.html` vs manifest 1015 条）**：**32** 个磁盘文件未登账 / 3 组重命名（其中 2 组需键迁移）/ 6 条过期键 / 未登账合计 **483,228 B**。**已排除的假积压**：2026-11-28 那份 22 条清单里 17 条真新增，经查 12-03 各轮已正确登账（DSec→5 页、PixelRAG→3、Chatterbox→3、LEANN→1、MoE→3、Golden→3、中断上下文→1、用户进程→2、overlayfs→2）——**"文件在磁盘上"不等于"没入库"，报积压前必须逐条去 manifest 反查产出页**。真积压集中在三类：① `Self learn/` 下 12-01 LEARN 落地的 Agent 沙箱博客（`credibility: low`）——**磁盘实测 9 个文件 / 150,468 B**，而 `recommendations/2026-12-01.md` 记的是"10 篇 / 140,513 字符"，两者不符，差额待查（可能有一篇被删除或被改写）；② `Self learn/ACP协议/` 6 个文件在 manifest 里**完全没有键**（键只存在于旧路径 `AI 人工智能/AI Agent/各种协议/` 下 4 条），属路径迁移未做；③ 零产出主题——**这里原来写错过，分两种口径别混**：（a）`Self learn/Harness Engineering/` 有 21 个条目已登账但 `pages` 全为空（该目录磁盘 23 个文件，余下 2 个连键都没有）；（b）`Agent沙箱技术选型`、`RAE（Reverse Engineer Anything）`、`STAR提问法`、`CPLD和FPGA`、`Raid卡缓存策略` 这五个**在 manifest 里连键都没有**（探针全返回 0），属上面 32 个未登账文件，并非「登记了但 `pages` 为空」——2026-12-09 逐条复核后更正。另 `计算.md` 磁盘与账本两侧都已不存在，应从积压清单剔除。另有 `Linux VFS 虚拟文件系统.md` 已登账但仅 180 B，等同未入库。扫描与辨别方法见 [[skills/ingest-integrity-verification]]。
- **空占位来源（12 个 0 字节，2026-12-09 复核）**：内存管理 3（MMU / 缺页异常 / 虚拟地址和物理地址）、文件系统 3（ext4 / proc / sysfs）、AI 2（ACL访问控制 / Ollama 本地运行）、IO 栈 1（异步AIO）、网络 1（NAT协议）、锁机制 1（MCS锁）、数据结构 1（有向无环图）。原为 13 个，`Linux IO 栈/…/Linux 用户态驱动IO` 已于 2026-12-09 由 SPDK/DPDK 轮补齐内容，不再是空占位；另 `到底什么是算子？…` 文件本身已从磁盘消失（manifest 留孤儿键，待裁）。补内容后再 ingest；0 字节文件 SHA-256 相同（`e3b0c442…`），不能作改名判据。
- **文件名与内容不符（新发现，待人工处置）**：`Linux 操作系统/Linux 进程调度/Linux 进程的五种状态.md` 实际讲的是 **Java 线程的五种状态**（新建/就绪/运行/阻塞/死亡），却放在 Linux 目录下；其描述的模型与 [[concepts/linux-process-scheduling]] 的 R/D/T/Z/S 表**不一致**。入库时应标 `^[ambiguous]` 并明确它属于 Java 线程模型，不能当作 Linux 进程状态来源，否则会污染调度页。 ^[ambiguous]
- **ACP 事实漂移待纠偏**：`summaries/acp-protocol` 与 `concepts/agent-communication-protocols` 仍把 ACP 写成独立的三方协议，而 IBM ACP 已并入 A2A、Zed ACP 是编辑器↔Agent 的另一条线（2026-11-12 Learn 流程发现，报告在 `recommendations/2026-11-12.md`）。下次碰到 A2A/ACP 源时优先改这两页，不要只加新页。
- **manifest 残留旧键（2026-12-08 重扫：共 6 条）**：①已迁移——`Linux Mutex锁.md`→`Linux Mutex锁（互斥锁 ）.md`、`Linux SpinLock锁.md`→`Linux SpinLock锁（自旋锁）.md`（注意 `）` 前有空格，键须逐字照抄）；②**待迁移 3 条**——`Self learn/cpp_blog/【NO.560】…`→`【NO.560】OK…`、`【NO.586】…`→`【NO.586】OK…`（619/622/624/625 四个同类改名**已带 `OK` 前缀**，只剩这两个漏了）、`AI 人工智能/AI Agent/Deepseek Harness/DSH几个插件推荐.md`→目录已并入 `Deepseek/`；③**待确认 2 条**——`Linux 操作系统/Linux 内核 IO 栈/Linux 缓存IO和直接IO.md`（13.3 KB，内容已由 `Linux 直接IO、缓存IO、内存映射mmap.md` 取代，键仍挂 `concepts/linux-io-models`；删除动作提交于 `d605389`，早于上次同步点，属长期遗留）、`Self learn/cpp_blog/【NO.358】ClickHouse 查询优化详细介绍.md`（45.0 KB，磁盘已无此文件，无产出页）。**迁移规则**：早期记的「保留 hash」是错的——改名常伴随内容微调（Mutex 17,259→16,893 B、SpinLock 28,664→28,208 B），正确做法是**保留 `ingested_at`/`pages_created`、刷新 `size_bytes`+`content_hash`**；只有纯移动（字节级不变）才连哈希一起搬。 ^[inferred]
- **来源路径已对齐**：`Linux 设备驱动管理` → `Linux 驱动管理`（11 页）、`Linux 驱动管理/Linux IOMMU` → `Linux 内核 IO 栈/Linux IOMMU`（10 页，manifest 8 键按 basename 迁移）；`log.md` 历史条目按约定不回改。**raw 目录仍在被重组**，ingest 前需重新扫盘。
- **断链实为 0**：2026-11-17 复核全库 222 页、约 1,750 条 wikilink，脚本报的 2 条全是假阳性（`[:space:]` POSIX 字符类撞 wikilink 语法、log 里带反引号的历史修复记录）——不必再当遗留债务追。
- **工具链缺失时降级为手工记账**：本机 `obsidian-wiki` CLI 未安装，`cache-check`/`batch-plan`/`code-understand`/`memory sync`/`lint` 全部不可用；`/wiki-update` 的 Step 3b 跳过（缺 CLI）、Step 7 跳过（`QMD_WIKI_COLLECTION` 未设，即使有 CLI 也无集合可刷），manifest/index/log/hot/projects 五处靠 Python + Edit 手工维护。降级本身可接受（SHA-256 与 git 差集足以复现 delta），但**每次都要在回复里明说跳过了什么**，否则下次 session 会以为缓存层是健康的。 ^[inferred]

## 相关概念

- [[concepts/linux-os-virtualization-landscape]] — Linux OS/虚拟化知识域导航页（最大知识域的入口）
- [[concepts/linux-driver-model]] — 驱动域总纲（三大设备类型 + LDM + 总线框架），PCI/Block/网络/SCSI 四篇摘要的上游
- [[concepts/linux-memory-management]] — 内存域入口（分配 / 回收 / Page Cache 的整合页）
- [[concepts/linux-tick-and-hz]] — 时钟域入口（tick 三职责、jiffies、tickless），2026-11-17 五页成套的来源之一
- [[concepts/iommu-command-event-queue]] — "内存环 + 双指针 + MMIO 门铃"通用模型，SMMU/VT-d/NVMe/virtio/io_uring 同构的抽象落点
- [[synthesis/linux-kernel-subsystem-interactions]] — 内核子系统交互综合页（tier: core 的跨领域枢纽）
- [[skills/raw-source-link-sanitization]] — raw 导入源的追踪链接清洗流程（本 vault 维护技能）
- [[skills/ingest-integrity-verification]] — 源文件对账流程（小体积陷阱、哈希抖动、改名识别、积压扫描）
- 基础设施文件（纯文本路径）：`wiki/index.md`（内容目录）、`wiki/hot.md`（近期快照）、`wiki/.manifest.json`（来源账本）、`wiki/log.md`（操作日志）、`CLAUDE.md`（schema 权威）
