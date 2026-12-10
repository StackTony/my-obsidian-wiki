---
title: Linux 内存管理 TLB
category: summaries
tags: [linux, 内核, TLB, 分页, PCID]
aliases: [TLB原理, 转换检测缓冲区, TLB shootdown, PCID, ASID]
source_dir: Linux 操作系统/Linux 内存管理
source_files: [Linux TLB（页表项Cahce）.md]
summary: TLB作为MMU内的页表缓存：表项结构(标识区+数据区)、ARM Cortex-A72两级TLB、进程切换刷新的global/local权衡、多核TLB shootdown与PCID(CR4.PCID/4.15全面启用)、ARM ASID的位数与回绕回收。
provenance:
  extracted: 0.86
  inferred: 0.12
  ambiguous: 0.02
base_confidence: 0.61
lifecycle: draft
lifecycle_changed: 2026-10-21
tier: supporting
created: 2026-10-21
updated: 2026-11-30
---

# Linux 内存管理 TLB

TLB（Translation Lookaside Buffer，转换检测缓冲区）是 MMU 内部用于缓存页表项的硬件，直接决定虚拟地址到物理地址转换的命中率与进程切换的开销。本页是 [[concepts/virtual-memory-and-paging]] 中 TLB 一节的硬件/内核实现补充。

## 核心观点

- **TLB 本质是页表的缓存**：与指令 cache/数据 cache 解决"CPU访问main memory慢"的问题类似，TLB 解决的是"地址翻译慢"的问题——避免每次访存都遍历多级 Translation table 读取内存中的页表。原文将其定位为"地址转换后援缓冲器"或"快表"。
- **TLB 表项 = 标识区 + 数据区**：标识区存放虚拟地址中用于比对的位，数据区存放物理页号与状态位（有效位、引用位、脏位），与页表项字段一一对应。
- **TLB 是每个 CPU 核私有的**，因此"进程切换"和"多核一致性"各自都需要额外的刷新机制——这是 TLB 管理的两大成本来源。
- 内核地址映射被所有进程共享，因此硬件允许把页表描述符标记为 **global/local**：global 表项在进程切换时**不必**失效，只刷新进程私有的 local 表项即可。 ^[inferred]
- **PCID（Process-Context ID）**是消除进程切换 TLB 刷新的关键机制：虚拟地址与进程上下文 ID 组合后再查 TLB，从而在加载 CR3 时无需 flush；但它把成本转移成了**跨核 TLB shootdown**。

## 关键细节

### 硬件形态（以 ARM Cortex-A72 为例）

| 层级 | 容量 | 结构 |
|------|------|------|
| L1 iTLB（指令） | 48 项 | 全相联 |
| L1 dTLB（数据） | 32 项 | 全相联 |
| L2 统一 TLB | 1024 项 | 4 路组相联 |

- **每个 CPU 核有独立 TLB**，缺失时按 L1 → L2 → 页表遍历（page table walk）的层级查找。
- TLB 容量很小，因此进程刚被调度上来时 TLB 为空，会出现一段 **cold TLB** 性能下降期；工作集超过 TLB 容量则出现 **TLB 颠簸（thrashing）**。

### TLB 表项数据区字段

数据区包含物理页号和以下辅助信息：

| 字段 | 含义 | 更新时机 |
|------|------|----------|
| 有效位(Valid) | 为1表示页在内存，为0触发缺页异常（需到外存查找并加载） | 页调入/调出时 |
| 引用位(Reference) | 用于LRU替换算法选择被淘汰的TLB项；页表中也有引用位 | TLB命中时由硬件置1 |
| 脏位(Dirty) | 标记页是否被修改过，移除时脏页需先写回外存 | TLB命中且为写操作时由硬件置1 |

### TLB 访问流程

1. CPU 收到虚拟地址 → 在 TLB 中根据 Tag 寻找
2. TLB 命中且有效位=1 → 直接获取物理页号
3. 有效位=0 → 缺页异常，CPU从外存调入页面并更新页表和TLB
4. TLB 未命中 → 通过分页机制遍历页表查找
5. TLB 已满 → 根据替换算法（如LRU，利用引用位）选择淘汰项

### 进程切换时的 TLB 处理

进程切换后，旧进程的地址映射对新进程无效，必须处理：

| 策略 | 代价 | 适用 |
|------|------|------|
| 刷新整个 TLB（内核空间 + 用户空间） | 高：内核映射也被清掉，切换后立刻 cold TLB | 早期简单实现 |
| 只刷新用户空间 local 表项，保留 global（内核）表项 | 低：内核映射继续可用 | 现代硬件+内核的常规做法 |

### 多核场景与 TLB shootdown

- 一个 task 被调度到不同 CPU 执行后，会在**多个 CPU 上留下该进程的残余 TLB 表项**——即使进程已不在那个核上运行，映射仍然存在。
- 因此刷新粒度有两层选择：**flush all cores（广播给所有核）** vs **flush local core（只刷当前核）**，后者更省但需保证其他核不再持有该映射。
- 由于 TLB 由各核私有，一次需要全局生效的映射变更必须通过 **IPI 通知其他核执行 TLB shootdown**。

### PCID：让进程切换不再刷 TLB

- **Westmere 引入 PCID**（Process-Context ID）：TLB 表项从 (虚拟地址 → 物理地址) 扩展为 (虚拟地址 + 进程上下文 ID → 物理地址)。
- 内核设置 `CR4.PCID = 1` 后，**加载 CR3（切换页表）不再触发 TLB 刷新**，进程切换的 TLB 成本大幅下降。
- 代价：PCID 长度有限，**最多同时区分 4096 个进程 ID**，超出后仍需回收；同时全局生效的映射变更要依赖 IPI 做 TLB shootdown。
- ARM 架构上与之对应的机制是 **ASID（Address Space ID）**，细节见下节。

### ARM ASID：位数与回收策略

2026-11-28 ingest 补入（linux-5.0 / arm64 源码视角，来源可信度 low）：

- **硬件 ASID 可选 8 位或 16 位**（由 `TCR_EL1.AS` 与硬件能力决定，内核用 `asid_bits` 记录）。8 位时 0 保留，可分配 1–255，最多同时标识 255 个进程；16 位时对应 1–65535。
- **软件 ASID 是 64 位**，存放在 `mm_struct.context.id`：低 8 位是硬件 ASID，高 56 位是**版本号**；进程创建时初始化为 0。全局变量 `asid_generation` 标识当前分配批次。
- **回收靠"换批次"而不是逐个回收**：当 `new_context` 需要分配硬件 ASID 而 `asid_map` 位图已满（全 1）时，内核把 `asid_generation` 加 1（**ASID 回绕**）、清空所有 CPU 的 TLB（置位 per-CPU `tlb_flush_pending`）、清空 `asid_map`，再重新分配。旧批次的进程下次被调度时会发现版本号不符，重新走分配流程——原硬件 ASID 若仍空闲就沿用（策略 3），已被新批次占用才换号（策略 2）。
- **由此，TLB 刷新的频率从"每次进程切换"降到"每次 ASID 耗尽"**：这是 ASID 相对"切换即刷全表"的核心收益。 ^[inferred]
- TLB 表项用**非全局位（nG）**区分内核页表项与用户页表项，命中由虚拟地址 + ASID + nG 共同决定。 ^[inferred]

完整推导（四条分配策略、版本 800→801 回绕实例、`cpu_do_switch_mm` 汇编）见 [[summaries/linux-process-context-switch]]。

### Linux 的采纳时间线

| 时间点 | 事件 |
|--------|------|
| 4.14 | PCID 部分支持 |
| 4.15 | **全面启用 PCID**，进程切换默认不再刷新 TLB |

## 未解问题

- TLB shootdown 在高核数服务器上的开销如何量化？原文只说明了机制，未给出 IPI 风暴的实测数据。 ^[ambiguous]
- PCID 只有 4096 个可用 ID，进程数远超该值时内核如何做 PCID 回收（striping 策略）——原文未展开。 ^[inferred]
- ~~ARM ASID 的位数与回收策略~~ —— **已补齐**（2026-11-28，见上文「ARM ASID：位数与回收策略」）；仍缺**虚拟化侧**：ASID 在 EL2 嵌套页表（stage-2）下如何与 VMID 分工，无来源。 ^[ambiguous]
- 8 位与 16 位 ASID 的运行时选择依据未给出（推测与 `ID_AA64MMFR0_EL1.ASIDBits`、KASAN/vHE 需求有关）。 ^[inferred]

## 来源

- [[concepts/virtual-memory-and-paging]] — 虚拟内存与分页的原理基础
- [[concepts/linux-memory-management]] — Linux 内存管理总览
- [[summaries/linux-memory-cpu-relationship]] — 教材视角的分页与 TLB
- `raw/sources/Linux 操作系统/Linux 内存管理/Linux TLB（页表项Cahce）.md`（原文：developer.aliyun.com/article/1479067）
- `raw/sources/Self learn/cpp_blog/OK【NO.625】Linux内核进程上下文切换深入理解.md`（ASID 位数与回收策略一节，`credibility: low`，2026-11-28 补入，2026-11-30 改名同步）
