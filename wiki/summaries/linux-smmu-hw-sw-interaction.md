---
title: Linux SMMU 软硬件交互过程：三通道与四阶段
category: summaries
tags: [linux, SMMU, IOMMU, ARM, 命令队列]
aliases: [SMMU软硬件交互, SMMU三通道, SMMU四阶段, StreamTable, CMDQ-EVENTQ-PRIQ]
relationships:
  - target: "[[concepts/iommu-command-event-queue]]"
    type: related_to
  - target: "[[concepts/linux-iommu-subsystem]]"
    type: related_to
  - target: "[[summaries/linux-smmu-io-bypass]]"
    type: related_to
  - target: "[[summaries/linux-iommu-smmu-illustrated]]"
    type: related_to
source_dir: Linux 操作系统/Linux 内核 IO 栈/Linux IOMMU
source_files: [Linux SMMU的软硬件交互过程.md]
summary: SMMU 交互体系的三大通道（MMIO 控制寄存器、STE/CD/页表三层内存配置表、CMDQ/EVENTQ/PRIQ 三个环形队列）与四个运行阶段（初始化、绑定与建映射、DMA 翻译、异常上报与刷新）。
provenance:
  extracted: 0.82
  inferred: 0.15
  ambiguous: 0.03
base_confidence: 0.44
lifecycle: draft
lifecycle_changed: 2026-11-24
tier: supporting
created: 2026-11-24
updated: 2026-11-24
---

# Linux SMMU 软硬件交互过程：三通道与四阶段

一篇 3.8KB 的结构化笔记，把 ARM SMMU 的软硬件接口拆成**三大核心通道**（软件怎么配置硬件、硬件怎么回报软件）和**四个运行阶段**（从初始化到故障处理的生命周期）。它补上了 [[concepts/linux-iommu-subsystem]] 中此前只写着"原文以图为主、待补"的那一节，也回答了我库里悬置的"SMMUv3 命令队列/event queue 机制"疑问。x86 侧的对应实现见 [[summaries/linux-iommu-deep-dive]]，STE 级旁路见 [[summaries/linux-smmu-io-bypass]]。

## 核心观点

### 三大核心通道

| 通道 | 方向 | 承载什么 |
|------|------|----------|
| **MMIO 控制寄存器** | CPU ↔ SMMU 内部寄存器 | 初始化配置（开关 SMMU、队列基址与大小）与队列指针同步，如 `SMMU_CR0`、`SMMU_STRTAB_BASE`、`SMMU_CMDQ_PROD` |
| **内存配置表** | 软件写、硬件读 | Stream Table（`STE`，按 SID 索引，决定该设备走 Stage 1 / Stage 2 / Bypass）→ Context Descriptor（`CD`，按 SSID/PASID 索引，给出 `TTB0`/`TTB1`）→ 多级转换页表（IOVA→IPA/PA 的映射与权限） |
| **三大环形队列** | 双向 | `CMDQ`（软件写→硬件读，无效化/同步命令）、`EVENTQ`（硬件写→软件读，配置或翻译错误）、`PRIQ`（硬件写→软件读，PCIe ATS/PRI 设备的缺页请求） |

三条通道的分工是一条清晰的分界线：**配置走内存表、控制走 MMIO、异步事件走环**。表是"静态数据"，环是"动态命令流"，MMIO 只负责指路与开门 ^[inferred]。

### 四个运行阶段

1. **初始化（软件主导）**：驱动先在系统内存里分配 Stream Table、Command Queue、Event Queue 的连续物理内存，再把基地址与队列大小写进 MMIO 寄存器，最后置 `SMMU_CR0` 使能命令队列、事件队列与全局转换。
2. **设备绑定与映射建立（软件配置 → 硬件读取）**：外设初始化或申请 DMA 缓冲时，驱动在内存里填对应 SID 的 STE、CD 与多级页表；随后向 CMDQ 写入无效化命令（`CMD_CFGI_STE`、`CMD_TLBI_NH_ALL`）与同步命令 `CMD_SYNC`，最后写 `SMMU_CMDQ_PROD` 通知硬件取指。
3. **DMA 地址转换（纯硬件执行）**：外设发出带 IOVA、StreamID（及可选 SubstreamID）的 DMA 请求 → SMMU 先查内部 TLB，命中则校验读写权限后直接给出 PA；未命中则硬件自动执行表遍历（SID→STE→CD→逐级 PTW）→ 结果回填 TLB 并把转换后的 PA 事务发往系统总线。
4. **异常与状态更新（硬件上报 → 软件处理）**：越权或翻译失败时硬件拦截事务、向 EVENTQ 写一条记录（含 SID、IOVA、原因）并触发 IRQ；驱动在中断服务程序里读取事件、输出日志或终止异常进程，最后更新 `SMMU_EVENTQ_CONS` 释放队列空间。设备释放 DMA 内存时，驱动清页表项后必须再经 CMDQ 发 TLB 失效命令，确保硬件不会复用旧缓存映射。

## 关键细节

### 队列是"双指针 + 门铃"的生产者-消费者环

- CMDQ 由软件推进 `PROD`、硬件推进 `CONS`；EVENTQ 与 PRIQ 方向相反——硬件写记录、软件消费后推进 `CONS`。判断环形队列是否写满，依据就是生产者是否追尾消费者 ^[inferred]。
- 门铃只是"我更新了指针"的 MMIO 写操作，真正的命令数据在内存里——这样一条命令只需一次寄存器写，批量命令也只多一次 ^[inferred]。
- 失效操作必须走 CMDQ 而不是"MMIO 直写单条"：队列保证顺序与批量，逐条 MMIO 会破坏顺序语义并把寄存器写变成瓶颈 ^[inferred]。该模式与 VT-d 的 Queued Invalidation、NVMe 的 SQ/CQ、virtio 的 vring 同构，横向对比见 [[concepts/iommu-command-event-queue]]。

### `CMD_SYNC` 是顺序屏障，不是普通命令

`CMD_CFGI_STE`/`CMD_TLBI_*` 是"让缓存失效"的请求，硬件执行有延迟；`CMD_SYNC` 用于等待前面的命令全部完成后才继续。没有它，软件会误以为 STE 已刷新、而硬件仍在用旧配置——这是"改了 STE 却不生效"类问题的机制根源 ^[inferred]。

### TLB 命中也要查权限

源文在命中路径上明确写了"检查读写权限后放行"，说明 TLB 项除地址映射外还携带权限位；因此权限变更同样需要失效 TLB，而不是只改页表 ^[inferred]。

### SID 与 SSID 是两把不同的钥匙

- `SID`（StreamID，PCIe 场景即 Requester ID/BDF）标识**设备**，用于定位 STE——这也是 [[concepts/iommu-group-domain-isolation]] 里"BDF 是每设备 DMA 唯一标记"在 SMMU 侧的直接落地。
- `SSID`（SubstreamID / PASID）标识**设备内的地址空间**（进程），用于定位 CD；只有在 SVA 这类"CPU 与设备共享页表"的场景里才真正被用到 ^[inferred]。
- STE 的三种去向（S1 / S1+S2 / Bypass）与 [[summaries/linux-smmu-io-bypass]] 的结论对得上：Bypass 就是 STE 指向"直通"，硬件照跑、该 SID 不查 IOTLB 也不查权限。

### PRIQ 意味着 SMMU 支持"设备缺页"

PRIQ 存在的前提是 PCIe ATS/PRI：设备访问未映射页时不直接失败，而是通过 Page Request 通知 OS，由 OS 分配物理页并补映射后再重试。这与 CPU 缺页异常在语义上同构——**页表不必预先全量建立，可以按需填充** ^[inferred]。

## 未解问题

- STE 与 CD 的具体位域布局，SMMUv2 与 SMMUv3 的差异（本来源只给结构关系，未给编码）？
- `CMD_SYNC` 的完成语义、`arm-smmu-v3` 驱动里的 `arm_smmu_cmdq_batch` 批量提交优化？
- EVENTQ 的记录格式、溢出行为与 `arm_smmu_evtq_thread` 的消费路径？
- PRIQ 与 ATS/PASID 组合下 SVA 的完整缺页-补映射流程？
- 队列深度/条目大小如何按平台配置，超限时是丢事件还是阻塞？

## 来源

- `raw/sources/Linux 操作系统/Linux 内核 IO 栈/Linux IOMMU/Linux SMMU的软硬件交互过程.md` — SMMU 三大通道（MMIO 寄存器 / Stream Table-CD-页表 / CMDQ-EVENTQ-PRIQ）与四阶段生命周期
