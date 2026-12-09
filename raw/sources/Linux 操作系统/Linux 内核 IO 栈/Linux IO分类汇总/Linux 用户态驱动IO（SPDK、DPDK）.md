# SPDK、DPDK二者关系

**1、核心定位与功能互补**
**DPDK (Data Plane Development Kit)**：专注于**网络数据平面加速**。它通过在用户态直接处理网络数据包，绕过操作系统内核，从而实现极高的网络吞吐量和极低的延迟，常用于构建路由器、防火墙、负载均衡器等高性能网络应用。

**SPDK (Storage Performance Development Kit)**：专注于**存储I/O性能优化**，特别是针对NVMe等高速存储设备。它同样在用户态运行，绕过内核存储栈，以释放存储设备的极致性能，常用于数据库、分布式存储系统等对延迟敏感的存储场景。

**2、技术上的依赖与继承**
- **共享核心理念**：两者都遵循“用户态运行、内核旁路、零拷贝、轮询驱动”等核心设计思想，以规避传统操作系统内核在处理网络包和存储I/O时的性能开销13。
- **SPDK依赖DPDK**：SPDK在实现上复用了DPDK的底层关键技术，如大页内存管理、CPU亲和性绑定、UIO/VFIO设备直通机制等。在实际项目中，SPDK通常将DPDK作为子模块进行集成和编译，其环境抽象层也直接封装了DPDK的功能


**3、基本流程**
先将设备从对应驱动解绑，之后绑定到vfio-pci，然后通过vfio驱动的mmap功能映射BAR、配置IOMMU，之后用户态发命令，轮询队列。

二者的切换驱动的基本流程命令如下：
1. 确保盘当前已经从 nvme /相关网卡 驱动解绑（处于无驱动状态）
	`echo "0000:03:00.0" > /sys/bus/pci/devices/0000:03:00.0/driver/unbind`
2. 单独执行绑定 vfio-pci（被vfio驱动接管）
	`echo "vfio-pci" > /sys/bus/pci/devices/0000:03:00.0/driver_override` 
	`echo "0000:03:00.0" > /sys/bus/pci/drivers/vfio-pci/bind`


# SPDK介绍

SPDK一般配套RDMA结合用于网络存储（NVMe-oF），也广泛用于直接访问本地NVMe SSD。

SPDK的流程，需要先将NVME盘从内核nvme驱动解绑，之后绑定到vfio-pci，然后通过vfio驱动的mmap功能映射BAR、配置IOMMU，之后用户态发命令，轮询提交队列（SQ）+ 完成队列（CQ）。


# DPDK介绍

DPDK并不像SPDK绑定单一协议（RDMA/NVMe-oF）那样只对应一种网络技术，而是作为**通用数据面加速底座**，配套多种上层网络技术与架构，如NIC、OVS-DPDK等。

DPDK的流程，需要先将网卡从内核对应的网卡驱动（igb、ixgbe、mlnx等）解绑，之后绑定到vfio-pci，然后通过vfio驱动的mmap功能映射BAR、配置IOMMU，之后用户态发命令，驱动（PMD）轮询收发包队列（RX/TX Queue）。
