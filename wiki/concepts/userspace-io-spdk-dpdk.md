---
title: 用户态驱动 IO：SPDK 与 DPDK
category: concepts
tags: [linux, IO, DPDK, SPDK, VFIO]
aliases: [SPDK, DPDK, 用户态驱动IO, 内核旁路]
relationships:
  - target: "[[concepts/linux-device-passthrough]]"
    type: uses
  - target: "[[concepts/linux-io-stack]]"
    type: replaces
  - target: "[[concepts/zero-copy-memory-mapping]]"
    type: related_to
source_dir: Linux 操作系统/Linux 内核 IO 栈/Linux IO分类汇总
source_files: [Linux 用户态驱动IO（SPDK、DPDK）.md]
summary: 把设备从内核驱动交给用户态进程：DPDK 做网络数据面、SPDK 做存储 I/O 并复用 DPDK 的大页/绑核/VFIO 底座；含解绑→driver_override→vfio-pci 绑定命令与 SQ/CQ、RX/TX 轮询队列差异。
provenance:
  extracted: 0.74
  inferred: 0.22
  ambiguous: 0.04
base_confidence: 0.44
lifecycle: draft
lifecycle_changed: 2026-12-09
tier: core
created: 2026-12-09
updated: 2026-12-09
---

# 用户态驱动 IO：SPDK 与 DPDK

把设备从内核驱动手里拿走、交给用户态进程直接控制，是网络与存储两条数据面共同的加速路线。DPDK 做网络包，SPDK 做存储 I/O；前者是通用底座，后者建在它上面。

## 核心观点

- **定位互补，不是替代关系**。DPDK（Data Plane Development Kit）面向**网络数据平面**——用户态直接处理报文、绕过内核网络栈；SPDK（Storage Performance Development Kit）面向**存储 I/O**——用户态直接驱动 NVMe、绕过内核存储栈，用于数据库、分布式存储等延迟敏感场景。被绕过的对象见 [[concepts/linux-io-stack]]。
- **四个共同设计前提**：用户态运行、内核旁路、零拷贝、轮询驱动。^[inferred]（来源直接列出这四项；零拷贝与轮询的展开见 [[concepts/zero-copy-memory-mapping]]）
- **SPDK 依赖 DPDK**：大页内存管理、CPU 亲和性绑定、UIO/VFIO 设备直通机制都复用 DPDK；工程上 SPDK 把 DPDK 作为子模块集成编译，其环境抽象层直接封装 DPDK 功能。
- **协议栈宽度不同**：SPDK 绑定单一协议栈——RDMA / NVMe-oF 做网络存储，或直接访问本地 NVMe SSD；DPDK 不绑定协议，是**通用数据面加速底座**，可配 NIC、OVS-DPDK 等多种上层。^[inferred]（「底座 vs 单一协议栈」由来源两处描述推出）
- **队列模型不同，这是分工的直接体现**：SPDK 轮询**提交队列（SQ）+ 完成队列（CQ）**，DPDK 的驱动（PMD）轮询**收 / 发包队列（RX/TX Queue）**。

## 关键细节

### 设备接管流程（两者共用）

1. 从内核原生驱动解绑，使设备处于无驱动状态：
   `echo "0000:03:00.0" > /sys/bus/pci/devices/0000:03:00.0/driver/unbind`
2. 先指定 `driver_override`，再绑定 `vfio-pci`：
   `echo "vfio-pci" > /sys/bus/pci/devices/0000:03:00.0/driver_override`
   `echo "0000:03:00.0" > /sys/bus/pci/drivers/vfio-pci/bind`
3. 经 VFIO 的 mmap 映射设备 BAR、配置 IOMMU，之后由用户态程序下发命令并轮询队列。

`driver_override` 决定下一次匹配落到哪个驱动，写在 `bind` 之前才能保证设备被 `vfio-pci` 接住、而不被原生驱动重新抢走。^[inferred] 解绑对象按设备类型不同：存储侧是 `nvme`，网络侧是 `igb` / `ixgbe` / `mlnx` 等。绑定能生效的前提是内核已启用 IOMMU（如 `intel_iommu=on`），否则 VFIO 无法建立 DMA 映射。^[inferred]

接管完成后该设备在内核 IO 栈里不再有功能驱动——这是「绕过内核」的机制落点，也是 [[concepts/linux-device-passthrough]] 里 VFIO 直通的同一条路径，区别只在接管者是虚拟机还是用户态进程。

## 未解问题

- 来源没有给出 SPDK 与所集成 DPDK 的版本对应关系，也没说明 `env_dpdk` 抽象层在 DPDK 升级时的兼容边界。^[ambiguous]
- 大页（2MB / 1GB）与 `isolcpus` 绑核只在「共享理念」里一句带过，容量规划与 NUMA 亲和的具体约束未展开。

## 来源

- `raw/sources/Linux 操作系统/Linux 内核 IO 栈/Linux IO分类汇总/Linux 用户态驱动IO（SPDK、DPDK）.md` — 定位互补、SPDK 依赖 DPDK、四点共享理念、解绑与绑定命令、两侧队列差异
