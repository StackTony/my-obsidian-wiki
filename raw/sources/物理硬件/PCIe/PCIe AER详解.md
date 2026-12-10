原文： https://zhuanlan.zhihu.com/p/389745492


- **简介**

AER 即 Advanced Error Reporting[高级错误报告](https://zhida.zhihu.com/search?content_id=174740458&content_type=Article&match_order=1&q=%E9%AB%98%E7%BA%A7%E9%94%99%E8%AF%AF%E6%8A%A5%E5%91%8A&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTY5NTc5NDQsInEiOiLpq5jnuqfplJnor6_miqXlkYoiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoxNzQ3NDA0NTgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.8gaolIfC_ldYjmkRrjNPuNa8fn65e3KPV-mYCaGHVgM&zhida_source=entity)，是PCIe高级特性，用于报告PCIe 错误信息，是[PCIe RAS](https://zhida.zhihu.com/search?content_id=174740458&content_type=Article&match_order=1&q=PCIe+RAS&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTY5NTc5NDQsInEiOiJQQ0llIFJBUyIsInpoaWRhX3NvdXJjZSI6ImVudGl0eSIsImNvbnRlbnRfaWQiOjE3NDc0MDQ1OCwiY29udGVudF90eXBlIjoiQXJ0aWNsZSIsIm1hdGNoX29yZGVyIjoxLCJ6ZF90b2tlbiI6bnVsbH0.hZW9W5cylCT3JsnX23Zz2-LwpSHIP0mAGPnLcWDr3NQ&zhida_source=entity)特性最重要的部分，本文从[PCIe AER](https://zhida.zhihu.com/search?content_id=174740458&content_type=Article&match_order=1&q=PCIe+AER&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTY5NTc5NDQsInEiOiJQQ0llIEFFUiIsInpoaWRhX3NvdXJjZSI6ImVudGl0eSIsImNvbnRlbnRfaWQiOjE3NDc0MDQ1OCwiY29udGVudF90eXBlIjoiQXJ0aWNsZSIsIm1hdGNoX29yZGVyIjoxLCJ6ZF90b2tlbiI6bnVsbH0.5XPYYrDivd0QwowDb5rFbNiVddt2qxwpavEfUZ5wqsw&zhida_source=entity)协议、固件、linux内核实现讲述PCIe AER知识。

- **AER 协议介绍**

1. AER错误分类

分为可纠正错误和不可纠正错误 ， Correctable errors and Uncorrectable errors

不可纠正错误分为ERR_FATAL和ERR_NONFATAL。

![](https://pic3.zhimg.com/v2-76b5d34673553627ac95d210c4c2473a_1440w.jpg)

Correctable Errors可纠正错误是指错误发生后，硬件可以自动恢复。

Uncorrectable errors错误发生后，影响设备功能，硬件不能自动恢复。

ERR_FATAL错误是致命错误，此错误类型影响了PCIe link链路。

ERR_NONFATAL错误是指影响了设备功能，但是PCIe link还是稳定的。

2. AER寄存器

![](https://pic3.zhimg.com/v2-54c594a961861941ebe43aea7c3167f0_1440w.jpg)

包含了AER 状态、掩码、级别等寄存器。

3.错误控制上报路径

![](https://pic3.zhimg.com/v2-5a1dc98c14c48e2e6ccf130069dc17f0_1440w.jpg)

这里最终有两条路径： [MSI/INTx中断](https://zhida.zhihu.com/search?content_id=174740458&content_type=Article&match_order=1&q=MSI%2FINTx%E4%B8%AD%E6%96%AD&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTY5NTc5NDQsInEiOiJNU0kvSU5UeOS4reaWrSIsInpoaWRhX3NvdXJjZSI6ImVudGl0eSIsImNvbnRlbnRfaWQiOjE3NDc0MDQ1OCwiY29udGVudF90eXBlIjoiQXJ0aWNsZSIsIm1hdGNoX29yZGVyIjoxLCJ6ZF90b2tlbiI6bnVsbH0.0Spd-Oswdco-_HBDOZYaD2CBv0hoKA1xM4lA_Qpg6Qk&zhida_source=entity)上报给OS AER[驱动程序](https://zhida.zhihu.com/search?content_id=174740458&content_type=Article&match_order=1&q=%E9%A9%B1%E5%8A%A8%E7%A8%8B%E5%BA%8F&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTY5NTc5NDQsInEiOiLpqbHliqjnqIvluo8iLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoxNzQ3NDA0NTgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.u5Wp1Ao9p2jDbY_WRuLV0EQ1W1vEvhMlHsK_Bv1K6DU&zhida_source=entity)，还有一个系统错误的中断上报给[固件](https://zhida.zhihu.com/search?content_id=174740458&content_type=Article&match_order=2&q=%E5%9B%BA%E4%BB%B6&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTY5NTc5NDQsInEiOiLlm7rku7YiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoxNzQ3NDA0NTgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MiwiemRfdG9rZW4iOm51bGx9.Bu8d_J0VeEH2k6k_i8gnklzcX7Swi5KrR_zGcBAQfO0&zhida_source=entity)firmware。

- **AER软件实现**

![](https://pica.zhimg.com/v2-979b66b1765bf548a282375b6fe2c470_1440w.jpg)

PCIe AER驱动属于PCIe port driver， 其绑定的是PCIe root port。

![](https://pic2.zhimg.com/v2-611eb0cae1dee7f9a31efae925037f45_1440w.jpg)

```c
# drivers/pci/pcie/aer.c
static struct pcie_port_service_driver aerdriver = {
    .name       = "aer",
    .port_type  = PCIE_ANY_PORT,
    .service    = PCIE_PORT_SERVICE_AER,

    .probe      = aer_probe,
    .remove     = aer_remove,
};

/**
 * pcie_aer_init - register AER root service driver
 *
 * Invoked when AER root service driver is loaded.
 */
int __init pcie_aer_init(void)
{
    if (!pci_aer_available())
        return -ENXIO;
    return pcie_port_service_register(&aerdriver);
}
```

注：port_type = PCIE_ANY_PORT, AER绑定的不是ROOT PORT么，怎么是PCIE_ANY_PORT,这个澄清内核增加了PCIE RCEC支持，除了ROOT PORT针对RCEC设备也可以AER处理。

```c
/**
 * aer_probe - initialize resources
 * @dev: pointer to the pcie_dev data structure
 *
 * Invoked when PCI Express bus loads AER service driver.
 */
static int aer_probe(struct pcie_device *dev)
{
    int status;
    struct aer_rpc *rpc;
    struct device *device = &dev->device;
    struct pci_dev *port = dev->port;

    /* Limit to Root Ports or Root Complex Event Collectors */
    if ((pci_pcie_type(port) != PCI_EXP_TYPE_RC_EC) &&
        (pci_pcie_type(port) != PCI_EXP_TYPE_ROOT_PORT))
        return -ENODEV;
...
}
```

PCIe AER错误上报流程。

EP设备发生AER错误，通过error msg上报到root port, root port上报中断给CPU处理。

![](https://pic3.zhimg.com/v2-e30d79913160e64141d3ee2e54d18dc4_1440w.jpg)

PCIe Correctable Errors处理流程

1）、获取出错的设备和清状态

2）、读取设备详细错误信息。

![](https://pic4.zhimg.com/v2-e1a7af9160ebd64d240d5bcabc798d51_1440w.jpg)

```
Error Severity : Corrected
PCIE Bus Error type : Physical Layer
Receiver Error : Multiple
Receiver ID : 0020
VendorID=8086h, DeviceID=3597h, Bus=00h, Device=04h,
Function=00h
```

PCIe NON-FATAL Errors处理流程

1）、获取出错的设备和清状态

2）、读取设备详细错误信息。

3) 、错误恢复处理

![](https://pic2.zhimg.com/v2-1b12d32209093c9d1be84bb347ac9397_1440w.jpg)

```
Error Severity : Uncorrected (Non-Fatal)
PCIE Bus Error type : Transaction Layer
Completion Timeout : Multiple
Requester ID : 0018
VendorID=8086h, DeviceID=3596h, Bus=00h, Device=03h,
Function=00h
```

PCIe FATAL Errors处理流程

FATAL错误处理流程大体类似non-fatal，只是错误恢复的时候有差异，fatal错误影响pcie link链路，会做链路的恢复。

```
Error Severity : Uncorrected (Fatal)
PCIE Bus Error type : Transaction Layer
Unsupported Request : First
Requester ID : 0200
VendorID=8086h, DeviceID=0329h, Bus=02h, Device=00h,
Function=00h
TLB Header:
04000001 00180003 02040000 00020400
```

关键结构

设备支持AER错误恢复，需要设备驱动注册pci_error_handlers

```c
struct pci_error_handlers
{
        int (*error_detected)(struct pci_dev *dev, pci_channel_state_t);
        int (*mmio_enabled)(struct pci_dev *dev);
        int (*slot_reset)(struct pci_dev *dev);
        void (*resume)(struct pci_dev *dev);
};
The possible channel states are:

typedef enum {
        pci_channel_io_normal,  /* I/O channel is in normal state */
        pci_channel_io_frozen,  /* I/O to channel is blocked */
        pci_channel_io_perm_failure, /* PCI card is dead */
} pci_channel_state_t;
Possible return values are:

enum pci_ers_result {
        PCI_ERS_RESULT_NONE,        /* no result/none/not supported in device driver */
        PCI_ERS_RESULT_CAN_RECOVER, /* Device driver can recover without slot reset */
        PCI_ERS_RESULT_NEED_RESET,  /* Device driver wants slot to be reset. */
        PCI_ERS_RESULT_DISCONNECT,  /* Device has completely failed, is unrecoverable */
        PCI_ERS_RESULT_RECOVERED,   /* Device driver is fully recovered and operational */
};
```

nvme驱动nvme_err_handler注册

drivers/nvme/host/pci.c

```c
static const struct pci_error_handlers nvme_err_handler = {
    .error_detected = nvme_error_detected,
    .slot_reset = nvme_slot_reset,
    .resume     = nvme_error_resume,
    .reset_prepare  = nvme_reset_prepare,
    .reset_done = nvme_reset_done,
};
......

static struct pci_driver nvme_driver = {
    .name       = "nvme",
    .id_table   = nvme_id_table,
    .probe      = nvme_probe,
    .remove     = nvme_remove,
    .shutdown   = nvme_shutdown,
#ifdef CONFIG_PM_SLEEP
    .driver     = {  
        .pm = &nvme_dev_pm_ops,
    },   
#endif
    .sriov_configure = pci_sriov_configure_simple,
    .err_handler    = &nvme_err_handler,
};
```

- **AER和firmware关系**

![](https://pic1.zhimg.com/v2-c3fa05c6f4b2f22458ea397eca745fe4_1440w.jpg)

1. AER错误可以先上报给firmware，叫做firmware-first机制。固件错误收集处理后再通过[ACPI APEI接口](https://zhida.zhihu.com/search?content_id=174740458&content_type=Article&match_order=1&q=ACPI+APEI%E6%8E%A5%E5%8F%A3&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTY5NTc5NDQsInEiOiJBQ1BJIEFQRUnmjqXlj6MiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoxNzQ3NDA0NTgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.i5SJpbJwg75hUeYnUr6A3pYhHKazXHw66iScGzP4jKA&zhida_source=entity)上报给OS处理，用于服务器和PC场景。
2. 前面介绍AER上报还有机制MSI/INTx中断上报。 需要通过ACPI _OSC方法控制是固件接管还是OS接管.

- **PCIe AER错误注入**

PCIe AER硬件错误较难触发，如何调试AER软件处理的正确，提供了AER注错工具aer-inject

[Linux AER Test Suite](https://link.zhihu.com/?target=https%3A//git.kernel.org/cgit/linux/kernel/git/gong.chen/aer-inject.git/)

- **小结**

本文主要介绍下PCIe AER知识，从协议、linux内核软件实现原理、和固件关系，错误注入工具介绍，能够对PCIe AER知识有个系统性认识。

- **参考文档**

8_PCI_Firmware_v3.2_01-26-2015_ts_clean_Firmware_Final.pdf

NCB-PCI_Express_Base_5.0r1.0-2019-05-22.pdf

[Welcome to PCI-SIG | PCI-SIG](https://link.zhihu.com/?target=https%3A//pcisig.com/)

ACPI_Spec_6_4_Jan22.pdf

[https://uefi.org/sites/default/files/resources/ACPI_Spec_6_4_Jan22.pdf](https://link.zhihu.com/?target=https%3A//uefi.org/sites/default/files/resources/ACPI_Spec_6_4_Jan22.pdf)

ols2007v2-pages-297-304.pdf

[https://www.kernel.org/doc/ols/2007/ols2007v2-pages-297-304.pdf](https://link.zhihu.com/?target=https%3A//www.kernel.org/doc/ols/2007/ols2007v2-pages-297-304.pdf)