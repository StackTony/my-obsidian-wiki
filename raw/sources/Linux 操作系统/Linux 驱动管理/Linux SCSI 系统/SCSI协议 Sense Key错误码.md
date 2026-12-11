原文 1：[https://www.sulabs.net/?p=112](https://www.sulabs.net/?p=112) 
原文 2：[https://xxxdk.xyz/xxx/2020/01/SCSI-%E9%94%99%E8%AF%AF%E4%BF%A1%E6%81%AF%E8%A1%A8%E6%95%B4%E7%90%86/](https://xxxdk.xyz/xxx/2020/01/SCSI-%E9%94%99%E8%AF%AF%E4%BF%A1%E6%81%AF%E8%A1%A8%E6%95%B4%E7%90%86/)

SCSI 协议设计了一套精密的错误反馈机制，当设备遇到问题时，会通过 **Sense Data** 结构体传递详细信息。这个数据块包含多个字段，其中最关键的是：

- **Sense Key**（1 字节）：错误大类，相当于疾病的初步诊断
- **ASC**（Additional Sense Code，1 字节）：错误子类
- **ASCQ**（Additional Sense Code Qualifier，1 字节）：错误具体描述

排查顺序是：
**hostbyte → driverbyte → Sense Key → ASC/ASCQ**

这三个值的组合就像医疗诊断中的 ICD 编码，精确指出了问题所在。例如：

- `0x02/0x04/0x00` 表示 “设备未就绪 - 正在启动中”
- `0x03/0x11/0x00` 表示 “介质错误 - 读取时发现不可修复的坏块”

提示：在 Linux 系统中，`sg_sense` 工具可以直接从设备获取原始 Sense Data。
基本用法：
```
sg_sense -r /dev/sdX
```



##### hostbyte 含义

| **hostbyte** | **符号（Symbol）** | **含义**               |
| ------------ | -------------- | -------------------- |
| 0x00         | DID_OK         | 没有错误                 |
| 0x01         | DID_NO_CONNECT | 在超时之前，不能连接           |
| 0x02         | DID_BUS_BUSY   | 在超时期间，BUS一直处于忙状态     |
| 0x03         | DID_TIME_OUT   | 因为其他原因超时             |
| 0x04         | DID_BAD_TARGET | BAD target           |
| 0x05         | DID_ABORT      | 因为其他原因取消             |
| 0x06         | DID_PARITY     | Parity错误             |
| 0x07         | DID_ERROR      | 内部错误（internal error） |
| 0x08         | DID_RESET      | 被复位                  |
| 0x09         | DID_BAD_INTR   | 得到一个未被期望的中断          |

##### driverbyte 含义

|**driverbyte**|**符号（Symbol）**|**含义**|
|---|---|---|
|0x00|DRIVER_OK|没有错误|
|0x01|DRIVER_BUSY|未使用|
|0x02|DRIVER_SOFT|未使用|
|0x03|DRIVER_MEDIA|未使用|
|0x04|DRIVER_ERROR|内部驱动错误|
|0x05|DRIVER_INVALID|完成（DID_BAD_TARGET或DID_ABORT）|
|0x06|DRIVER_TIMEOUT|超时完成|
|0x07|DRIVER_HARD|完成，但有致命错误|
|0x08|DRIVER_SENSE|有sense信息|
|0x10|SUGGEST_RETRY|重试SCSI请求|
|0x20|SUGGEST_ABORT|取消请求|
|0x30|SUGGEST_REMAP|重新映射block，但没有完成|
|0x40|SUGGEST_DIE|让内核Panic|
|0x80|SUGGEST_SENSE|从设备上获取Sense信息|
|0xff|SUGGEST_IS_OK|不需要做任何操作|

##### Sense Key 含义

|**Sense Key 代码**|**Sense Key符号 （Symbol）**|**具体含义描述**|
|---|---|---|
|0x00|NO_SENSE|在特定逻辑单元上，没有特殊的Sense Key信息。发生这种情况情形包括： （1）成功完成一个命令；（2）命令收到CHECK CONDITION或COMMAND TERMINATED状态，原因为filemark,EOM或ILI某个比特位设置为1。|
|0x01|RECOVERED_ERROR|表示最后一个命令成功执行，但在该Target上有恢复动作。 详细原因由Additional Sense Key和信息区域来确定。当一条命令中出现多个纠正的错误时，报告哪一个错误被纠正是和设备相关。|
|0x02|NOT_READY|表示访问的逻辑地址单元不可访问，此时需要人为干预来纠正这种错误。|
|0x03|MEDIUM_ERROR|表示命令因为不可恢复的错误条件而终止，原因可能为存储介质的缺陷或 记录的数据存在错误。当Target区别不了存储介质的缺陷和特定硬件失效（Sense Key 4h）时，也会报告”MEDIUM ERROR”错误。|
|0x04|HARDWARE_ERROR|表示执行一条命令或在自检期间，Target发现了一个不可纠正的硬件错误，如控制器失效、设备失效、校验错误。|
|0x05|ILLEGAL_REQUEST|表示在SCSI命令描述块中有非法参数，或在数据/某些命令中（如FORMAT UNIT、SEARCH DATA等） 非法参数。当Target检测到命令块中有非法参数时，应该终止该命令而不能改变介质。当Target检测到额外参数数据中的无效参数时，Taget可能已经更改了介质。该Sense Key也可以表示收到无效的IDENTIFY消息。|
|0x06|UNIT_ATTENTION|表示可移除的介质可能已经被更改或Target被复位。|
|0x07|DATA_PROTECT|表示命令试图读/写被设置为读/写保护的block。读写操作不会被执行。|
|0x08|BLANK_CHECK|表示一次性写/顺序访问的设备遇到空介质或|
|0x0a|COPY_ABORTED|表示COPY、COMPARE或COPY AND VERIFY命令取消，原因是源设备或目标设备或两者有一个错误条件。|
|0x0b|ABORTED_COMMAND|表示Target取消了命令，SCSI initiator可以重试这个命令来修复。|
|0x0d|VOLUME_OVERFLOW|带缓冲的设备中，访问量分区的末尾，但数据仍在Buffer中，没有写入介质。 RECOVER BUFFERED DATA命令来从缓冲区中读取数据。|
|0x0e|MISCOMPARE|表示源数据和从介质中读取的数据不一致。|




先看 `hostbyte` 判断主机侧是否正常，再看 `driverbyte` 是否带回 sense，最后用 `Sense Key`（以及原文 1 的 ASC/ASCQ）定位具体故障。

hostbyte/driverbyte 是 Linux SCSI 中间层返回结果，Sense Key 是设备返回的感知键，ASC/ASCQ 是 Sense Key 下的进一步细化。


# SCSI 错误信息合并速查表

> 排查顺序：**hostbyte → driverbyte → Sense Key → ASC/ASCQ**

| 层级 | 代码 | 符号 / 关联 | 含义 | 排查提示 |
|---|---|---|---|---|
| hostbyte | `0x00` | DID_OK | 没有错误 | 主机控制器层正常 |
| hostbyte | `0x01` | DID_NO_CONNECT | 在超时之前不能连接 | 检查设备连接、线缆、供电 |
| hostbyte | `0x02` | DID_BUS_BUSY | 超时期间 BUS 一直忙 | 检查总线占用、控制器状态 |
| hostbyte | `0x03` | DID_TIME_OUT | 因其他原因超时 | 检查设备响应、线缆、控制器 |
| hostbyte | `0x04` | DID_BAD_TARGET | BAD target | 目标设备异常或 ID 配置问题 |
| hostbyte | `0x05` | DID_ABORT | 因其他原因取消 | 结合 driverbyte/Sense Key 看是否重试 |
| hostbyte | `0x06` | DID_PARITY | Parity 错误 | 检查总线、线缆、终端电阻 |
| hostbyte | `0x07` | DID_ERROR | 内部错误 | 控制器/驱动内部异常 |
| hostbyte | `0x08` | DID_RESET | 被复位 | 设备或总线发生复位 |
| hostbyte | `0x09` | DID_BAD_INTR | 得到未被期望的中断 | 检查驱动/控制器中断异常 |
| driverbyte | `0x00` | DRIVER_OK | 没有错误 | 驱动层正常 |
| driverbyte | `0x01` | DRIVER_BUSY | 未使用 | — |
| driverbyte | `0x02` | DRIVER_SOFT | 未使用 | — |
| driverbyte | `0x03` | DRIVER_MEDIA | 未使用 | — |
| driverbyte | `0x04` | DRIVER_ERROR | 内部驱动错误 | 检查驱动/控制器 |
| driverbyte | `0x05` | DRIVER_INVALID | 完成，但 DID_BAD_TARGET 或 DID_ABORT | 结合 hostbyte 判断 |
| driverbyte | `0x06` | DRIVER_TIMEOUT | 超时完成 | 检查设备响应与超时设置 |
| driverbyte | `0x07` | DRIVER_HARD | 完成，但有致命错误 | 重点排查硬件/介质 |
| driverbyte | `0x08` | DRIVER_SENSE | 有 sense 信息 | 继续看 Sense Key/ASC/ASCQ |
| driverbyte | `0x10` | SUGGEST_RETRY | 建议重试 SCSI 请求 | 属于建议动作位，不是独立错误码 |
| driverbyte | `0x20` | SUGGEST_ABORT | 建议取消请求 | 属于建议动作位 |
| driverbyte | `0x30` | SUGGEST_REMAP | 建议重映射 block，但未完成 | 介质/坏块相关 |
| driverbyte | `0x40` | SUGGEST_DIE | 建议让内核 Panic | 严重错误 |
| driverbyte | `0x80` | SUGGEST_SENSE | 建议从设备获取 Sense 信息 | 继续看 Sense Key |
| driverbyte | `0xff` | SUGGEST_IS_OK | 不需要做任何操作 | 建议动作位 |
| Sense Key | `0x00` | NO_SENSE | 无特殊 Sense Key 信息；也可能命令成功，或 CHECK CONDITION/COMMAND TERMINATED 由 filemark、EOM、ILI 置位引起 | 结合 ASC/ASCQ 和上下文 |
| Sense Key | `0x01` | RECOVERED_ERROR | 命令最终成功，但 Target 上有恢复动作 | 频繁出现需关注介质退化 |
| Sense Key | `0x02` | NOT_READY | 逻辑单元不可访问，需要人为干预 | 检查介质是否插入、设备是否初始化 |
| Sense Key | `0x03` | MEDIUM_ERROR | 因不可恢复错误终止，可能为介质缺陷或记录数据错误；Target 区分不了介质缺陷与硬件失效时也可能报此键 | 重点查坏道、介质、备份数据 |
| Sense Key | `0x04` | HARDWARE_ERROR | 执行命令或自检期间发现不可纠正硬件错误，如控制器失效、设备失效、校验错误 | 查硬件、连接、供电、设备自检 |
| Sense Key | `0x05` | ILLEGAL_REQUEST | SCSI 命令描述块或参数中有非法参数；也可能表示收到无效 IDENTIFY 消息 | 检查命令码、LBA、CDB 参数、LUN |
| Sense Key | `0x06` | UNIT_ATTENTION | 可移除介质可能已更改，或 Target 被复位 | 多为状态变更，结合是否一次性判断 |
| Sense Key | `0x07` | DATA_PROTECT | 命令试图读/写被读/写保护的 block，读写不会执行 | 检查写保护、介质保护设置 |
| Sense Key | `0x08` | BLANK_CHECK | 一次性写/顺序访问设备遇到空介质或……（原文描述不完整） | 结合设备类型和 ASC/ASCQ |
| Sense Key | `0x0a` | COPY_ABORTED | COPY、COMPARE 或 COPY AND VERIFY 命令取消，源/目标设备有错误条件 | 检查源和目标设备 |
| Sense Key | `0x0b` | ABORTED_COMMAND | Target 取消了命令，initiator 可重试该命令来修复 | 结合 ASC/ASCQ，常见于传输/协议问题 |
| Sense Key | `0x0d` | VOLUME_OVERFLOW | 带缓冲设备访问到分区末尾，但数据仍在 Buffer 中未写入介质 | 可用 RECOVER BUFFERED DATA 读取缓冲数据 |
| Sense Key | `0x0e` | MISCOMPARE | 源数据和从介质读取的数据不一致 | 检查数据完整性、介质、传输 |
| ASC/ASCQ | `11/00` | Medium Error（3h） | 无法恢复的读取错误 | 硬盘物理读取障碍，备份并考虑换盘 |
| ASC/ASCQ | `11/01` | Medium Error（3h） | 读取重试耗尽 | 介质/坏道问题 |
| ASC/ASCQ | `11/04` | Medium Error（3h） | 无法恢复读取错误，自动重分配失败 | 坏道重映射失败 |
| ASC/ASCQ | `11/0B` | Medium Error（3h） | 无法恢复读取错误，建议重新分配 | 建议重分配/换盘评估 |
| ASC/ASCQ | `02/00` | Medium/Hardware（3h/4h） | No Seek Complete，寻道未完成 | 查磁头、介质、硬件 |
| ASC/ASCQ | `03/00` | Medium/Hardware（3h/4h） | Write fault，写故障 | 查写入介质/硬件 |
| ASC/ASCQ | `10/00` | Medium Error（3h） | ID CRC 错误 | 磁盘 ID 区域 CRC 校验失败 |
| ASC/ASCQ | `31/00` | Medium Error（3h） | 介质格式损坏 | 介质格式/分区异常 |
| ASC/ASCQ | `09/00` | Hardware Error（4h） | Track following error，磁道跟随错误 | 查磁头/伺服/硬件 |
| ASC/ASCQ | `32/00` | Hardware Error（4h） | 无可用缺陷备用区 | 缺陷备用区耗尽 |
| ASC/ASCQ | `3E/03` | Hardware Error（4h） | 自检失败 | 设备自检异常 |
| ASC/ASCQ | `44/00` | Hardware/Aborted（4h/Bh） | 内部目标故障 | 设备内部控制器/组件异常 |
| ASC/ASCQ | `20/00` | Illegal Request（5h） | 命令码无效/不支持 | 检查主机命令与设备支持能力 |
| ASC/ASCQ | `21/00` | Illegal Request（5h） | LBA 越界 | 检查访问地址范围 |
| ASC/ASCQ | `24/00` | Illegal Request（5h） | CDB 中字段无效 | 检查命令参数 |
| ASC/ASCQ | `25/00` | Illegal Request（5h） | LUN 无效 | 检查 LUN 配置 |
| ASC/ASCQ | `2C/00` | Illegal Request（5h） | 命令序列错误 | 检查命令顺序/协议流程 |
| ASC/ASCQ | `47/00` | Aborted Command（Bh） | SCSI 奇偶校验错误 | 查 SCSI 线缆、终端电阻、传输稳定性 |
| ASC/ASCQ | `43/00` | Aborted Command（Bh） | 消息拒绝错误 | 检查协议消息/主机适配器 |
| ASC/ASCQ | `1B/00` | Aborted Command（Bh） | 同步数据传输错误（extra ACK） | 检查传输模式/线缆/协议 |

## 使用方式

1. **先看 hostbyte**：`0x00 DID_OK` 表示主机控制器层无错；非 0 先查连接、总线、控制器。
2. **再看 driverbyte**：`0x08 DRIVER_SENSE` 表示有 sense 信息，继续看 Sense Key；`0x07 DRIVER_HARD` 等要重点查硬件/介质。
3. **再看 Sense Key**：先定位大类，如 `3h` 介质、`4h` 硬件、`5h` 非法请求、`Bh` 命令中止。
4. **最后看 ASC/ASCQ**：在 Sense Key 下精确定位，如 `3h + 11/00` 基本指向硬盘无法恢复读取错误。