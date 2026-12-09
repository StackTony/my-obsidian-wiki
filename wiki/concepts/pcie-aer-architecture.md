---
title: PCIe AER 协议与内核软件栈
category: concepts
tags: [硬件, PCIe, AER, 内核, 固件]
aliases: [AER协议, PCIe AER软件实现, pcie_port_service_driver, pci_error_handlers, firmware-first]
relationships:
  - target: "[[concepts/pcie-error-aer-nvme-drive-loss]]"
    type: related_to
  - target: "[[concepts/linux-driver-model]]"
    type: implements
  - target: "[[skills/nvme-pcie-drop-troubleshooting]]"
    type: related_to
source_dir: 物理硬件/PCIe
source_files: [PCIe AER详解.md]
summary: AER 从协议到内核的完整栈——CE/NFE/FE 三级分类、状态/掩码/级别寄存器组、MSI 与固件双上报路径、pcie_port_service_driver 的 Root Port/RCEC 绑定、pci_error_handlers 恢复状态机、firmware-first 经 ACPI APEI 交给 OS。
provenance:
  extracted: 0.66
  inferred: 0.29
  ambiguous: 0.05
base_confidence: 0.44
lifecycle: draft
lifecycle_changed: 2026-12-09
tier: supporting
created: 2026-12-09
updated: 2026-12-09
---

# PCIe AER 协议与内核软件栈

AER（Advanced Error Reporting，高级错误报告）是 PCIe 的高级特性，负责把 PCIe 错误信息报告出来，是 **PCIe RAS 特性中最重要的部分**。本页讲的是**协议 → 内核 → 固件**这一整条栈：错误怎么分、寄存器怎么组、上报走哪条路、内核用什么结构接、固件在什么条件下抢在前面。

与 [[concepts/pcie-error-aer-nvme-drive-loss]] 的分工：那页从**症状**出发（NVMe 掉盘 → 链路静默失败），本页从**机制**出发（寄存器与驱动结构）。两者互为镜像。

## 核心观点

- 错误先分两类：**Correctable（可纠正）** 与 **Uncorrectable（不可纠正）**；不可纠正再分 **ERR_FATAL** 与 **ERR_NONFATAL**。
- 分界线不在"严重程度"，而在**硬件能否自愈**与**链路是否还在**：CE 是硬件自动恢复的；Uncorrectable 影响设备功能、硬件不能自动恢复。**FE 影响 PCIe link 链路本身，NFE 只影响设备功能而 link 仍稳定**——这条差异直接决定了错误恢复里要不要做链路恢复。
- AER 寄存器组是**状态 / 掩码 / 级别**三类，不是单一计数器。**状态**位标志"发生了什么错"，**掩码**决定哪些错上报，**级别**（severity）决定归到 corrected 还是 uncorrected/fatal。 ^[inferred]
- 上报有**两条独立路径**：一条是 MSI/INTx 中断交给 OS 的 AER 驱动；另一条是系统错误的中断交给 **firmware**。两条路并存，因此**同一类错误可能被固件先看到、也可能被 OS 先看到**。 ^[inferred]
- 内核侧的 AER 驱动不是普通 `pci_driver`，而是 **PCIe port service driver**（`pcie_port_service_driver`，`service = PCIE_PORT_SERVICE_AER`），挂在 port bus 上。它是 [[concepts/linux-driver-model]] 总线-设备-驱动三角之上的一层**服务驱动**分层。 ^[inferred]
- 设备要支持 AER 错误恢复，**必须由它自己的驱动注册 `pci_error_handlers`**；内核的 AER 驱动只负责发现和通知，恢复动作是设备驱动的事。这是"通用基础设施"与"设备私有恢复策略"的职责切分。 ^[inferred]

## 关键细节

### 绑定对象：Root Port 与 RCEC

驱动声明 `port_type = PCIE_ANY_PORT`，而 `aer_probe` 里又显式把类型限制为 `PCI_EXP_TYPE_ROOT_PORT` 或 `PCI_EXP_TYPE_RC_EC`。两处看似矛盾，实为两层过滤：`PCIE_ANY_PORT` 让端口总线上的所有端口都进入 probe 视野，probe 再用类型判断收敛到**根端口**与**根复合体事件收集器（RCEC）**。

RCEC 的存在说明 AER 的处理者不必是根端口本身：一个 RCEC 可以代表多个根端口/端点收集错误事件。 ^[inferred]

### 上报流程

端点（EP）发生 AER 错误 → 通过 error message 上报到 root port → root port 向 CPU 发中断 → OS 的 AER 驱动处理。三类错误的处理步骤递进：

| 错误类型 | 处理步骤 | 关键差异 |
|---|---|---|
| Correctable | ① 定位出错设备并清状态 ② 读取设备详细错误信息 | 到此为止，不进入恢复 |
| Non-Fatal | ①② + ③ **错误恢复处理** | 恢复设备功能，链路不动 |
| Fatal | ①② + ③ 错误恢复 | **fatal 影响 link，恢复包含链路恢复** |

OS 从设备读出的错误信息包含 Error Severity（Corrected / Uncorrected (Non-Fatal) / Uncorrected (Fatal)）、Bus Error type（Physical Layer / Transaction Layer）、具体错误项（Receiver Error / Completion Timeout / Unsupported Request，带 First 或 Multiple 计数语义）、Requester/Receiver ID，以及 VendorID/DeviceID/Bus/Device/Function 五元组；Fatal 样本还附带 TLB Header 的原始四字。**这组字段就是 dmesg 里 AER 报错行的结构**，也是 [[skills/nvme-pcie-drop-troubleshooting]] 里对齐时间戳时读的那几行。

### 错误恢复状态机（ERS）

`struct pci_error_handlers` 定义四个回调，构成一条从"发现"到"复活"的链：

| 回调 | 时机 | 驱动在这里做什么 |
|---|---|---|
| `error_detected(dev, state)` | 错误刚被发现 | 停掉 IO、判断能否恢复，返回 `pci_ers_result` |
| `mmio_enabled(dev)` | MMIO 已恢复可用 | 可尝试不重置就恢复 |
| `slot_reset(dev)` | 槽位已复位 | 重新初始化硬件 |
| `resume(dev)` | 恢复完成 | 重启 IO |

配套两个枚举：`pci_channel_state_t` 描述**通道状态**（`io_normal` / `io_frozen` 冻结 / `io_perm_failure` 卡已死），`enum pci_ers_result` 描述**驱动给出的判决**（`NONE` / `CAN_RECOVER` 无需槽复位即可恢复 / `NEED_RESET` 要求槽复位 / `DISCONNECT` 彻底不可恢复 / `RECOVERED` 已完全恢复）。

NVMe 就是一个实现了这套回调的例子：`nvme_driver.err_handler = &nvme_err_handler`，注册了 `error_detected` / `slot_reset` / `resume`，另加 `reset_prepare` / `reset_done` 一对前后钩子。**这也解释了掉盘现象**——NVMe 驱动对 NFE/FE 的响应就是一次控制器级复位，设备从总线上消失再重新枚举，与 [[concepts/pcie-error-aer-nvme-drive-loss]] 描述的"设备消失"链是同一件事的两侧。

### 固件参与：firmware-first 与 \_OSC 仲裁

- **firmware-first**：AER 错误先上报给 firmware，固件收集处理后再通过 **ACPI APEI** 接口上报给 OS，用于服务器和 PC 场景。
- MSI/INTx 那条路径由 **ACPI `_OSC` 方法**控制：固件接管还是 OS 接管，由 `_OSC` 协商结果决定。

这意味着"OS 的 dmesg 里没有 AER 报错"不等于"链路没出错"——错误可能被固件全流程吃掉了。这与 [[synthesis/hardware-layer-debugging-landscape]] 的"静默失败链"是同一个规律的固件侧版本：**OS 看不见 ≠ 没人看见**。 ^[inferred]

### 错误注入：aer-inject

PCIe AER 的硬件错误极难触发，验证 AER 软件处理是否正确要用注错工具 **aer-inject**（Linux AER Test Suite，内核 git 上的 `gong.chen/aer-inject.git`）。它按错误类型向指定设备注入 CE/NFE/FE，让恢复路径可以被人为走到。 ^[inferred]

## 未解问题

- firmware-first 的生效范围只被描述为"用于服务器和 PC 场景"，哪些平台默认开启、`_OSC` 协商失败时的降级行为，来源未展开。 ^[ambiguous]
- APEI 把错误交回 OS 时的数据格式与内核 `apei`/`ghes` 驱动的对接细节，本页未覆盖（来源引用了 ACPI 6.4 规范但只给了结论）。 ^[ambiguous]
- RCEC 的多根端口事件聚合机制（一个 RCEC 如何归属到具体发生错误的 EP）缺具体流程。

## 来源

- 单一来源，未单独建 summary（全文已蒸馏进本页）：`raw/sources/物理硬件/PCIe/PCIe AER详解.md`（知乎 zhuanlan.zhihu.com/p/389745492；作者参考 PCIe Base 5.0、ACPI 6.4、PCI Firmware 3.2、OLS 2007）
- 症状侧姊妹页：[[concepts/pcie-error-aer-nvme-drive-loss]]（其来源为同目录另外两篇 NVMe 掉盘文章）
- 排查实操：[[skills/nvme-pcie-drop-troubleshooting]]
