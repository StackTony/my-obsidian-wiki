---
title: 硬件命令/事件环形队列模型（CMDQ/EVENTQ/PRIQ 与同类结构）
category: concepts
tags: [linux, IOMMU, SMMU, 队列, 硬件接口]
aliases: [命令队列模型, 事件队列, Circular Queue, 门铃机制, Doorbell, PROD-CONS, VIRTQ]
relationships:
  - target: "[[concepts/linux-iommu-subsystem]]"
    type: implements
  - target: "[[summaries/linux-smmu-hw-sw-interaction]]"
    type: derived_from
  - target: "[[concepts/iommu-group-domain-isolation]]"
    type: related_to
  - target: "[[concepts/linux-dma-mapping]]"
    type: related_to
source_dir: Linux 操作系统/Linux 内核 IO 栈/Linux IOMMU
source_files: [Linux SMMU的软硬件交互过程.md]
summary: 硬件加速器"内存队列 + MMIO 门铃"的通用接口模型：软件与硬件各持一个指针在共享内存环形缓冲区上推进，SMMU 的 CMDQ/EVENTQ/PRIQ 是其典型实现，与 VT-d QI、NVMe SQ/CQ、virtio vring 同构。
provenance:
  extracted: 0.45
  inferred: 0.52
  ambiguous: 0.03
base_confidence: 0.50
lifecycle: draft
lifecycle_changed: 2026-11-24
tier: supporting
created: 2026-11-24
updated: 2026-11-24
---

# 硬件命令/事件环形队列模型

SMMU 的 CMDQ / EVENTQ / PRIQ 看起来是三个特例，其实同属一个通用接口范式：**描述符放在内存的环形缓冲区里，软件与硬件各自持有一个指针推进，跨设备边界的"新数据已就位"用一次 MMIO 寄存器写（门铃）表达**。本页把这个范式抽出来，一是让 SMMU 的三条队列好记，二是把它与 VT-d 的 Queued Invalidation、NVMe 的 SQ/CQ、virtio 的 vring 放在同一坐标系里对比 ^[inferred]。

## 核心观点

### 三个要素

| 要素 | 位置 | 作用 |
|------|------|------|
| **环（Ring）** | 系统内存，连续物理页 | 固定数量的描述符槽位，索引取模回绕 |
| **双指针** | 一在寄存器/内存（生产者），一在寄存器/内存（消费者） | 生产者推进表示"新条目可读"，消费者推进表示"空间已释放" |
| **门铃（Doorbell）** | MMIO 寄存器 | 生产者更新指针后写一次，通知对端"来取" |

由此得到一条重要的判断：**环满/环空的判定只看双指针是否追尾，不需要额外的计数** ^[inferred]。相应地，队列深度是硬约束——满了要么丢、要么阻塞、要么让生产者自旋等待消费者，具体策略由硬件与驱动约定。

### 方向决定谁是生产者

| 队列 | 生产者 | 消费者 | 内容 |
|------|--------|--------|------|
| SMMU **CMDQ** | 软件（写 `SMMU_CMDQ_PROD`） | 硬件（写 `CONS`） | 失效化、同步命令 |
| SMMU **EVENTQ** | 硬件 | 软件（处理后写 `CONS`） | 翻译失败、配置错误记录 |
| SMMU **PRIQ** | 硬件 | 软件 | PCIe ATS/PRI 缺页请求 |
| NVMe **SQ / CQ** | 主机写 SQ、设备写 CQ | 设备读 SQ、主机读 CQ | 读写命令 / 完成项 |
| virtio **vring**（split） | 前端填 desc/avail，后端填 used | 互读 | 缓冲区描述符与已完成项 |

方向的对称性是这套模型的精髓：**命令流向下、事件流向上**，两者用同一套环形结构，只是生产者身份互换 ^[inferred]。EVENTQ 与 PRIQ 甚至可视为"设备侧的 CMDQ"。

### 为什么不用 MMIO 逐条下发

单条命令当然可以直接写寄存器，但一旦命令有成批、有顺序依赖，逐条 MMIO 会同时踩三个坑 ^[inferred]：

1. **顺序不可控**——两次独立的寄存器写之间没有屏障语义，硬件可能乱序处理；
2. **开销线性放大**——每条命令一次总线事务，批量提交退化成 N 次往返；
3. **无法表达异步完成**——MMIO 写只能表达"发出"，无法承载"完成"这一方向。

环形队列把"数据"放内存、"通知"放 MMIO，于是 N 条命令只需一次门铃；再配一条同步命令（SMMU 的 `CMD_SYNC`）就能显式表达"等前面全部做完"。

### 同步命令是缺省的屏障

失效类命令（`CMD_CFGI_STE`、`CMD_TLBI_NH_ALL`）只是"请求硬件作废缓存"，本身不保证何时完成。`CMD_SYNC` 的作用是让后续命令等待此前命令全部落地。少了它，软件会陷入"我已改完 STE，但硬件仍在用旧配置"的错觉——**这类 bug 的特征是时序随机、难复现，且在压力下更容易出现** ^[inferred]。

同理，TLB 项里带权限位，所以改完映射不够，还必须显式失效 TLB；只改页表不动 TLB，硬件会继续用旧映射放行非法访问 ^[inferred]。这条约束与 [[concepts/linux-iommu-subsystem]] 中 `iommu_flush_iotlb_all` 的存在理由完全一致，与 VT-d 的 Queued Invalidation 也是同一设计。

### 与中断的分工：环承载数据，中断只做唤醒

三个队列的"新条目"最终都由中断通知软件（EVENTQ 尤其如此）。但如果每条事件都中断一次，中断风暴会吃掉全部收益；实际实现通常采用"中断 + 批量消费"——中断里把 EVENTQ 中已有的记录一次取空再更新 `CONS` ^[inferred]。这与网络 NAPI（中断唤醒 + 轮询收敛，见 [[concepts/linux-network-stack]]）是同一种"中断降频"思路。

## 关键细节

- **指针在寄存器还是在内存**：`PROD`/`CONS` 放在 MMIO 寄存器意味着每次推进都要一次总线写；放在内存（再配一个门铃寄存器）可以批量合并。SMMU 明确把 `PROD` 放在寄存器侧，所以批量提交是驱动侧 `arm_smmu_cmdq_batch` 之类优化的动机 ^[ambiguous]。
- **条目定长**：环形队列的槽位大小固定，变长数据（如 PRI 请求携带的上下文字段）要么截断进定长描述符，要么用描述符索引外部缓冲 ^[inferred]。
- **缓存一致性**：环在内存中，设备与 CPU 都要读它，因此这块内存必须是一致性映射（coherent），不能是普通可缓存内存——连接口选择都要对齐 [[concepts/linux-dma-mapping]] 的两类映射语义 ^[inferred]。
- **STE 级旁路不改队列模型**：Bypass 只是让某个 SID 不进入翻译流水线，CMDQ/EVENTQ 仍照常工作；这解释了为什么"旁路了设备，仍能收到配置无效化命令"，见 [[summaries/linux-smmu-io-bypass]]。

## 未解问题

- 三类队列的**具体深度与条目大小**由谁决定（硬件常量 / 设备树 / 驱动探测），超限时的降级策略？
- EVENTQ 溢出的行为：丢最旧、丢最新、还是置错误标志并禁用该 SID？
- PRIQ 与 ATS 组合下的 PASID 生命周期管理（进程退出时如何撤销 outstanding page request）？
- VT-d 的 QI 与 SMMU 的 CMDQ 在语义上的差异（如等待描述符 WAIT/FENCE/DSI 的强弱）？
- 这套"环 + 门铃"模型是否适用于非 PCIe 总线（如 CXL.cache 一致性代理）？^[inferred]

## 来源

- `raw/sources/Linux 操作系统/Linux 内核 IO 栈/Linux IOMMU/Linux SMMU的软硬件交互过程.md` — CMDQ/EVENTQ/PRIQ 三队列的读写方向、PROD/CONS 指针与寄存器名、`CMD_CFGI_STE`/`CMD_TLBI_NH_ALL`/`CMD_SYNC` 的用法
- `raw/sources/Linux 操作系统/Linux 内核 IO 栈/Linux IOMMU/Linux DMA和IOMMU.md` — `iommu_flush_iotlb_all` 等 API 面的失效语义
- 与 [[concepts/linux-virtio-architecture]]（vring）与 [[concepts/zero-copy-memory-mapping]]（io_uring 的 SQ/CQ 共享环）的类比为本页推断，非本文直接陈述
