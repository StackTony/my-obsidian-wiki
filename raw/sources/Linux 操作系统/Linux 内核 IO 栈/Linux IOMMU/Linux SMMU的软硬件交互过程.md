整个交互体系主要分为三大核心通道和四个运行阶段：
### 一、 软硬件交互的三大核心通道

#### MMIO 控制寄存器（Control Registers）
- 作用：用于初始化阶段的基础配置（如开启/关闭 SMMU、配置队列与基地址）以及环形队列指针的同步。
- 读写方向：CPU 读写 SMMU 的内部寄存器（如 SMMU_CR0、SMMU_STRTAB_BASE、SMMU_CMDQ_PROD 等）。

#### 内存配置表（In-memory Configuration Tables）
- Stream Table（流表，由 STE 组成）：根据设备的 StreamID (SID) 索引，决定该设备启用 Stage 1、Stage 2 还是 Bypass 模式。
- Context Descriptor（上下文描述符，CD）：当开启 Stage 1 转换时，根据 SubstreamID (SSID/PASID) 索引，指向具体的转换表基地址（TTB0/TTB1）。
- Translation Tables（页表）：与 CPU MMU 格式兼容的多级页表，记录虚拟地址（IOVA/VA）到物理地址（IPA/PA）的映射与权限。

#### 三大环形队列（Circular Queues）
- Command Queue（命令队列，软件写 -> 硬件读）：软件向内存写入命令（如无效化 TLB、同步缓存），更新生产者指针（PROD）；SMMU 硬件读取执行后，更新消费者指针（CONS）。
- Event Queue（事件队列，硬件写 -> 软件读）：当硬件发生配置错误或转换异常（Translation Fault）时，SMMU 将错误信息写入内存并触发中断，驱动读取事件并更新 CONS 指针。
- PRI Queue（Page Request Interface 队列，硬件写 -> 软件读）：用于支持 PCIe ATS/PRI 设备的缺页请求，硬件收到设备缺页请求后写入队列并中断通知 OS 分配物理内存。

### 二、 完整的软硬件交互生命周期

#### 初始化阶段（软件主导）
- 驱动在系统内存中分配好 Stream Table、Command Queue 和 Event Queue 的连续物理内存。
- 驱动通过写 MMIO 寄存器，将上述内存基地址、队列大小告诉 SMMU 硬件。
- 驱动配置 SMMU_CR0 寄存器，使能命令队列、事件队列以及 SMMU 全局转换功能。

#### 设备绑定与映射建立（软件配置 -> 硬件读取）
- 配置表项：当外设初始化或申请 DMA 缓冲区时，驱动在内存中填写对应 SID 的 STE、CD 以及多级页表。
- 同步缓存：由于 SMMU 内部有缓存（Configuration Cache / TLB），驱动修改内存表项后，会向 Command Queue 写入无效化命令（如 CMD_CFGI_STE、CMD_TLBI_NH_ALL）和同步命令（CMD_SYNC），随后写 SMMU_CMDQ_PROD 寄存器通知硬件取指执行。

#### DMA 地址转换阶段（纯硬件执行）
- 外设发起 DMA 读写请求，总线上携带 IOVA（设备虚拟地址） 和设备的 StreamID（及可选的 SubstreamID）。
- SMMU 硬件首先查询内部的 TLB。若命中（Hit），直接得到物理地址（PA）并检查读写权限后放行。
- 若未命中（Miss），SMMU 硬件自动执行硬件查找（Table Walk）：SID -> 查 Stream Table 获取 STE -> 查 CD -> 逐级遍历页表（PTW）。
- 拿到最终的 PA 后，SMMU 将结果填入 TLB，并将转换后的 PA 事务发送到系统总线访问内存。

#### 异常与状态更新（硬件上报 -> 软件处理）
- 配置/权限错误：若设备访问了未映射的 IOVA 或违反只读权限，SMMU 硬件拦截该事务，向 Event Queue 写入一条错误记录（包含发生错误的 SID、IOVA 和原因），并向 CPU 发送中断（IRQ）。
- 中断处理：CPU 响应中断进入驱动的中断服务程序，读取 Event Queue 中的事件详情（输出报错日志或终止异常进程），处理完毕后更新 SMMU_EVENTQ_CONS 指针释放队列空间。
- 页表刷新（Unmap）：当设备释放 DMA 内存时，驱动清空页表项，再次通过 Command Queue 发送 TLB 失效命令，确保硬件不会使用旧的缓存映射。