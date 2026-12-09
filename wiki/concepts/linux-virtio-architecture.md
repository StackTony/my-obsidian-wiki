---
title: Linux Virtio架构
category: concepts
tags: [linux, 虚拟化, virtio, IO虚拟化, 半虚拟化]
aliases: [virtio, virtio框架, Virtio IO]
relationships:
  - target: "[[concepts/linux-io-stack]]"
    type: extends
  - target: "[[concepts/linux-interrupt-system]]"
    type: uses
  - target: "[[concepts/linux-interrupt-virtualization]]"
    type: uses
  - target: "[[concepts/linux-device-passthrough]]"
    type: related_to
  - target: "[[concepts/linux-network-stack]]"
    type: uses
  - target: "[[concepts/sandbox-density-oversubscription]]"
    type: related_to
source_dir: Linux 虚拟化/IO虚拟化
source_files: [virtio整体介绍.md, "virtio-blk和virtio-scsi的理解.md", virtio相关博客.md, 设备直通/Virtio 与 VFIO.md]
summary: Virtio是Linux半虚拟化IO框架，通过前后端分离+共享内存+eventfd通知实现高效IO，损耗5%-15%（全虚拟化30%-50%、VFIO<1%）。四种架构演进：传统virtio→vhost-net→vhost-user(DPDK)→vDPA。
provenance:
  extracted: 0.68
  inferred: 0.25
  ambiguous: 0.07
base_confidence: 0.775
lifecycle: draft
lifecycle_changed: 2026-06-01
tier: supporting
created: 2026-06-01
updated: 2026-12-09
---

# Linux Virtio架构

Virtio是Linux半虚拟化IO的标准框架，核心思想是让Guest知道自己在虚拟环境中，从而使用高效的共享内存+通知机制而非完全模拟硬件。前后端分离是其根本架构——前端是Guest内核驱动，后端是Host上的处理程序。

## 核心观点

### 前后端分离架构

Virtio设备驱动分前端（Guest内核驱动）和后端（Host上的QEMU/内核/DPDK程序），两大核心机制支撑通信：

1. **消息通知机制** — 前端kick通知后端取请求，后端interrupt通知前端处理完成。通过[[summaries/virtio-io-notification-mechanism]]的ioeventfd/irqfd实现[[concepts/zero-copy-memory-mapping|零拷贝]]通知。
2. **数据共享机制** — 前端在Guest内存中创建vring共享区域，后端直接从共享内存存取数据。详见[[summaries/virtio-vring-data-sharing]]。

### vring生产者-消费者模型

每个Virtqueue由一个Available Ring + Used Ring组成：
- Available Ring：前端向后端发送数据（前端写、后端读）
- Used Ring：后端向前端返回结果（后端写、前端读）

前端是请求的生产者和响应的消费者，后端是请求的消费者和响应的生产者^[inferred]。

Ring 的设计把单次 I/O 压到 **2 次内存操作**（Guest 写请求、Host 写结果），这是 virtio 相对全虚拟化的核心收益来源——不再为每次 I/O 模拟寄存器读写与设备状态机。

### 相对全虚拟化的损耗区间

| 路径 | 性能损耗 | 约束 |
|------|---------|------|
| 全虚拟化（QEMU 纯软件模拟） | 30%-50% | 无硬件依赖，但三层转发 |
| **Virtio 半虚拟化** | **5%-15%** | Guest 需内置前端驱动；Host 后端仍中转 |
| VFIO 设备直通 | < 1% | 设备独占；需 IOMMU |

Virtio 的两条固有局限：**Guest 侵入性**——需安装前端驱动（Linux 2.6+、Windows Server 2012+ 已内置，故实际影响有限）；**Host 中转开销**——请求仍经后端转发，微秒级响应场景不满足，这是 vhost/vDPA 演进的动因。损耗数字的基准条件原文未给，宜作量级参考。^[ambiguous] 详见[[concepts/linux-device-passthrough]]。

### virtio-blk vs virtio-scsi

| 特性 | virtio-blk | virtio-scsi |
|------|-----------|-------------|
| 设备标识 | /dev/vda | /dev/sda |
| 通知机制 | ioeventfd前端→后端，中断注入后端→前端 | 同上 |
| 可扩展性 | ~30个设备，耗尽PCI插槽 | 数百个设备 |
| 后端驱动 | virtio_blk | scsi-block → virtio-scsi |

virtio-scsi是新一代半虚拟化SCSI控制器，提供更好的可扩展性^[inferred]。

### IO请求完整流程

```
1. Guest IO请求 → 前端virtio驱动接收 → 存入scatterlist
2. virtqueue_add_buf → 将数据映射至vring共享区域
3. kick通知 → 写PCI配置空间 → kvm_exit → ioeventfd通知QEMU
4. QEMU从vring取数据 → 封装virtioreq → 发送至硬件
5. 硬件完成 → QEMU更新vring_used → irqfd注入中断到Guest
6. Guest中断处理 → 从used ring取结果 → 释放desc表项
```

**控制面始终经过QEMU**：设备初始化、特性协商、队列配置、热迁移等由QEMU管理（保持虚拟化功能完整性）。

### 四种架构演进对比

| 架构 | 控制面过QEMU | 数据面过QEMU | 数据面过内核KVM | 性能 |
|------|-------------|-------------|---------------|------|
| 传统virtio | ✅ | ✅ | ✅ | 基础 |
| vhost-net | ✅ | ❌ | ✅ | 较高 |
| vhost-user(DPDK) | ✅ | ❌ | ❌ | 高 |
| vDPA | ✅ | ❌ | ❌ | 最高 |

演进逻辑：数据面逐步脱离QEMU用户态，从完全软件模拟到内核态offload再到用户态DPDK轮询再到硬件[[concepts/linux-device-passthrough|设备直通]]^[inferred]。

## 关键细节

### vhost-net（内核态后端）

QEMU用户态后端性能不佳（频繁上下文切换、低效数据拷贝），于是内核实现了vhost-net驱动：
- QEMU通过ioctl与/dev/vhost-net交互（控制面）
- 数据面：virtio-net与vhost-net共享vring，基于eventfd通知
- 仍通过TAP设备与外界交换数据包
- vhost-net工作在内核态，减少用户态/内核态切换开销

### vhost-user（DPDK用户态后端）

DPDK社区基于vhost协议设计了vhost-user协议：
- 通信方式从ioctl改为Unix Socket
- 特性协商、内存区域mmap映射、Vring配置、eventfd通知都通过Socket完成
- DPDK优化技术：CPU亲和性、巨页、轮询模式驱动(PMD)
- OVS-DPDK支持vhost-user端口
- Guest内部也可用DPDK virtio PMD作为前端（100% CPU占用轮询取包）
- 这里的 DPDK 是**后端加速器**角色：负责把数据面从 QEMU 用户态接管过来；而 DPDK 作为「用户态绕过内核」的独立路线（大页 / 绑核 / VFIO 解绑绑定、与 SPDK 的分工）见 [[concepts/userspace-io-spdk-dpdk]]。

### vDPA（硬件加速数据面）

vDPA(vhost Data Path Acceleration)让virtio数据平面不需主机干预：
- 控制面仍通过vDPA driver传递到硬件
- 数据面：虚拟机与网卡之间[[concepts/linux-device-passthrough|设备直通]]，类似SR-IOV直通性能
- 网卡可直接将中断发送到虚拟机中，无需主机介入
- 硬件必须至少支持virtio ring标准
- 保留virtio标准接口，云服务提供商无需改变前端驱动

### 另一个方向的成员：virtio-pmem（2026-12 补充）

本页前文讨论的 virtio-blk/scsi/net 都在优化**IO 吞吐**——让数据传输更快。virtio-pmem 优化的是另一个维度：**内存去重**。

机制：宿主把一段内存以持久内存设备的形式暴露给 guest，配合 DAX（Direct Access）让 guest 按字节直接访问，**不经过 guest 页缓存**。效果是同宿主的 N 个 VM 映射共享同一份宿主页缓存，而不是各存一份。

| 维度 | virtio-blk/scsi/net | virtio-pmem |
|------|---------------------|-------------|
| 优化目标 | IO 吞吐与延迟 | 内存占用（跨 VM 去重） |
| 数据路径 | vring 描述符 + 通知 | DAX 直接映射，无 vring 队列 |
| 典型收益 | 带宽/IOPS | 峰值内存下降 |

生产数据：DeepSeek 在 Agent 沙盒集群上用 virtio-pmem + DAX 让全机 MicroVM 共享一份页缓存，**峰值宿主内存下降 40.2%**。详见 [[concepts/sandbox-density-oversubscription]]。

一个结构性观察：virtio 家族的价值不止"半虚拟化快"，而在于**它是一组可扩展的抽象**——同一个"guest 知道自己在虚拟环境里"的前提，既能用来加速 IO，也能用来共享内存、暴露持久内存。 ^[inferred]

## 未解问题

- Packed Ring vs Split Ring的性能差异和切换时机？
- vDPA在实际云环境中的部署成熟度？
- virtio设备初始化的realize流程细节？


## 延伸阅读

综合分析：[[synthesis/virtio-architecture-evolution]]

## 来源

- [[summaries/virtio-io-notification-mechanism]] — ioeventfd/irqfd机制详解
- [[summaries/virtio-vring-data-sharing]] — vring数据共享机制
- `raw/sources/Linux 虚拟化/IO虚拟化/virtio整体介绍.md` — 四种架构演进、整体流程
- `raw/sources/Linux 虚拟化/IO虚拟化/virtio-blk和virtio-scsi的理解.md` — blk/scsi对比
- `raw/sources/Linux 虚拟化/IO虚拟化/virtio相关博客.md` — 参考博客链接
- `raw/sources/Linux 虚拟化/设备直通/Virtio 与 VFIO.md` — 相对全虚拟化的损耗区间（30%-50% / 5%-15% / <1%）、Virtio 两条固有局限（Guest 侵入性、Host 中转开销）
- `raw/sources/AI 人工智能/AI Agent/Deepseek/DeepSeek 弹性计算 (DSec)：面向大规模 Agent 训练的沙盒基础设施.md` — virtio-pmem + DAX 的内存去重用法（2026-12-01 补充）