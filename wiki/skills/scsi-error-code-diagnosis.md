---
title: SCSI 错误码四级排查手册
category: skills
tags: [linux, scsi, 存储, 排障, 错误处理]
aliases: [SCSI错误码, Sense Key, hostbyte, driverbyte, ASC-ASCQ]
relationships:
  - target: "[[summaries/linux-scsi-subsystem]]"
    type: derived_from
  - target: "[[concepts/scsi-error-handling]]"
    type: related_to
  - target: "[[skills/linux-io-debugging]]"
    type: related_to
source_dir: Linux 操作系统/Linux 驱动管理/Linux SCSI 系统
source_files: [SCSI协议 Sense Key错误码.md]
summary: SCSI 错误四级排查阶梯 hostbyte→driverbyte→Sense Key→ASC/ASCQ：10 个 hostbyte、15 个 driverbyte（含 6 个建议动作位）、13 个 Sense Key、20 组 ASC/ASCQ 速查，附 sg_sense 取证与逐级定位法。
provenance:
  extracted: 0.92
  inferred: 0.06
  ambiguous: 0.02
base_confidence: 0.61
lifecycle: draft
lifecycle_changed: 2026-12-10
tier: supporting
created: 2026-12-10
updated: 2026-12-10
---

# SCSI 错误码四级排查手册

一次 SCSI IO 失败后，内核返回的不是一个错误码，而是**四个层级叠在一起的诊断信息**。查错的关键不是记住码表，而是**按固定顺序逐级排除**：先确认主机侧通不通，再确认驱动侧有没有带回 Sense，然后才看设备报的是什么病。跳级排查会把「线缆松了」误判成「硬盘坏了」。

## 前置条件

- 能拿到失败 IO 的错误信息。三种来源：
  - `dmesg` — 内核打印的 `Sense Key : 0x3 [current]` / `ASC=0x11 ASCQ=0x0` 之类行
  - 块层/SCSI 日志开关 — `scsi_logging_level -s --mlqueue=5`（见 [[skills/linux-io-debugging]]）
  - 直接向设备取证 — `sg_sense -r /dev/sdX` 读原始 Sense Data（需 `sg3_utils`）
- 知道失败发生在哪一层：块层报错、SCSI 中间层报错、还是设备直接拒绝。层级不明时先看 [[concepts/linux-io-stack]] 的五层分工。

## 步骤

### 第一级：hostbyte — 主机侧到底有没有连通

`hostbyte` 由 SCSI 中间层填写，回答的是「这条命令有没有走出主机」。非 `0x00` 说明问题在**主机适配器或链路**，此时 Sense Key 完全无意义（设备根本没说话）。

| hostbyte | 符号 | 含义 | 指向 |
|---|---|---|---|
| 0x00 | DID_OK | 没有错误 | 正常，往下一级 |
| 0x01 | DID_NO_CONNECT | 超时前不能连接 | 连接、线缆、供电 |
| 0x02 | DID_BUS_BUSY | 超时期间 BUS 一直忙 | 总线占用、控制器状态 |
| 0x03 | DID_TIME_OUT | 因其他原因超时 | 设备响应、线缆、控制器 |
| 0x04 | DID_BAD_TARGET | BAD target | 目标设备异常或 ID 配置 |
| 0x05 | DID_ABORT | 因其他原因取消 | 结合后两级判断能否重试 |
| 0x06 | DID_PARITY | Parity 错误 | 总线、线缆、终端电阻 |
| 0x07 | DID_ERROR | 内部错误 | 控制器/驱动内部异常 |
| 0x08 | DID_RESET | 被复位 | 设备或总线发生过复位 |
| 0x09 | DID_BAD_INTR | 收到未被期望的中断 | 驱动/控制器中断异常 |

`DID_OK` 才继续往下；`DID_TIME_OUT` / `DID_RESET` 这类还有救——它们正是 [[concepts/scsi-error-handling]] 里错误恢复线程要处理的输入。

### 第二级：driverbyte — 驱动有没有带回 Sense

`driverbyte` 低 4 位是**错误类别**，高 4 位是**建议动作位**（suggestion bits），两者可叠加。

| driverbyte | 符号 | 含义 |
|---|---|---|
| 0x00 | DRIVER_OK | 没有错误 |
| 0x01 / 0x02 / 0x03 | DRIVER_BUSY / SOFT / MEDIA | 未使用 |
| 0x04 | DRIVER_ERROR | 内部驱动错误 |
| 0x05 | DRIVER_INVALID | 完成，但带 DID_BAD_TARGET 或 DID_ABORT |
| 0x06 | DRIVER_TIMEOUT | 超时完成 |
| 0x07 | DRIVER_HARD | 完成，但有致命错误 |
| 0x08 | DRIVER_SENSE | 有 Sense 信息 → 必须往第三级看 |

建议动作位（与上面叠加，不是独立错误码）：

| 位 | 符号 | 建议 |
|---|---|---|
| 0x10 | SUGGEST_RETRY | 重试该 SCSI 请求 |
| 0x20 | SUGGEST_ABORT | 取消请求 |
| 0x30 | SUGGEST_REMAP | 重映射 block（未完成）→ 介质/坏块 |
| 0x40 | SUGGEST_DIE | 让内核 Panic，严重错误 |
| 0x80 | SUGGEST_SENSE | 去设备取 Sense |
| 0xff | SUGGEST_IS_OK | 不需要做任何操作 |

判据：**`DRIVER_SENSE`（0x08）出现才说明设备回了 Sense Data**。只有 `DRIVER_HARD`/`DRIVER_TIMEOUT` 而没有 0x08 时，问题在链路或控制器，往下翻 Sense Key 是徒劳。 ^[inferred]

### 第三级：Sense Key — 设备自己说的大类

Sense Data 结构 = Sense Key（1 字节大类）+ ASC（1 字节子类）+ ASCQ（1 字节细分）。Sense Key 相当于 ICD 编码的大类，先定科室再定病。

| Sense Key | 符号 | 含义 |
|---|---|---|
| 0x00 | NO_SENSE | 无特殊信息；也可能是命令成功，或 CHECK CONDITION 由 filemark/EOM/ILI 置位引起 |
| 0x01 | RECOVERED_ERROR | 命令最终成功，但 Target 上有恢复动作 |
| 0x02 | NOT_READY | 逻辑单元不可访问，需人为干预（未插介质、正在启动） |
| 0x03 | MEDIUM_ERROR | 介质缺陷或记录数据错误导致不可恢复终止 |
| 0x04 | HARDWARE_ERROR | 不可纠正的硬件错误：控制器失效、设备失效、校验错误 |
| 0x05 | ILLEGAL_REQUEST | CDB 或参数非法；也可能是收到无效 IDENTIFY |
| 0x06 | UNIT_ATTENTION | 可移除介质可能已更换，或 Target 被复位 |
| 0x07 | DATA_PROTECT | 读写被保护的 block，操作不会执行 |
| 0x08 | BLANK_CHECK | 一次性写/顺序访问设备遇到空介质（源文描述不完整） |
| 0x0a | COPY_ABORTED | COPY/COMPARE/COPY AND VERIFY 取消，源或目标有错误 |
| 0x0b | ABORTED_COMMAND | Target 取消了命令，initiator 可重试修复 |
| 0x0d | VOLUME_OVERFLOW | 带缓冲设备访问到分区末尾，数据仍在 Buffer 未落介质 |
| 0x0e | MISCOMPARE | 源数据与介质读回数据不一致 |

表里缺 `0x09` 与 `0x0c` 两键——SPC 中分别是 VENDOR_SPECIFIC 与 EQUAL。 ^[inferred]

工程上只需记四个：`3h` 介质、`4h` 硬件、`5h` 非法请求、`Bh` 命令中止。`5h` 通常是**主机自己发错了**（命令码不支持、LBA 越界、LUN 不对），不要先怀疑硬盘。

### 第四级：ASC/ASCQ — 精确定位

同一 Sense Key 下靠 ASC/ASCQ 区分具体病灶。常用 20 组：

| ASC/ASCQ | 归属 | 含义 | 排查提示 |
|---|---|---|---|
| 11/00 | 3h | 无法恢复的读取错误 | 物理读取障碍，备份并考虑换盘 |
| 11/01 | 3h | 读取重试耗尽 | 介质/坏道 |
| 11/04 | 3h | 不可恢复读取错误，自动重分配失败 | 坏道重映射失败 |
| 11/0B | 3h | 不可恢复读取错误，建议重新分配 | 重分配/换盘评估 |
| 02/00 | 3h/4h | No Seek Complete，寻道未完成 | 磁头、介质、硬件 |
| 03/00 | 3h/4h | Write fault，写故障 | 写入介质/硬件 |
| 10/00 | 3h | ID CRC 错误 | 磁盘 ID 区 CRC 校验失败 |
| 31/00 | 3h | 介质格式损坏 | 格式/分区异常 |
| 09/00 | 4h | Track following error | 磁头/伺服/硬件 |
| 32/00 | 4h | 无可用缺陷备用区 | 备用区耗尽 |
| 3E/03 | 4h | 自检失败 | 设备自检异常 |
| 44/00 | 4h/Bh | 内部目标故障 | 设备内部控制器/组件异常 |
| 20/00 | 5h | 命令码无效/不支持 | 对比设备支持能力 |
| 21/00 | 5h | LBA 越界 | 检查访问地址范围 |
| 24/00 | 5h | CDB 字段无效 | 检查命令参数 |
| 25/00 | 5h | LUN 无效 | 检查 LUN 配置 |
| 2C/00 | 5h | 命令序列错误 | 检查命令顺序/协议流程 |
| 47/00 | Bh | SCSI 奇偶校验错误 | 线缆、终端电阻、传输稳定性 |
| 43/00 | Bh | 消息拒绝错误 | 协议消息/主机适配器 |
| 1B/00 | Bh | 同步数据传输错误（extra ACK） | 传输模式/线缆/协议 |

### 一次完整走查

`0x03/0x11/0x00` = Sense Key 3h（介质错误）+ ASC/ASCQ 11/00（不可恢复读取错误）→ 读到了物理坏块，且设备自身重试已耗尽。`0x02/0x04/0x00` = 2h（未就绪）+ 04/00（正在启动）→ 设备还在自检，等即可，不是故障。

## 常见问题

- **只看 Sense Key 就下结论**：`3h` 只说明介质侧有问题，`11/00`（真坏块）和 `31/00`（格式损坏）处置完全不同。必须走完第四级。
- **hostbyte 非 0 还去解读 Sense Key**：此时设备没有回过话，Sense Data 是上次残留或全零，解读会得到完全错误的结论。
- **把建议动作位当错误码**：`0x30`/`0x40` 是「建议怎么做」的标志位，与 `DRIVER_*` 类别按位或在一起。看到 `0x38` 应拆成 `0x08 DRIVER_SENSE` + `0x30 SUGGEST_REMAP`。 ^[inferred]
- **把 `5h` 系列当硬件故障**：`20/00`/`24/00`/`25/00` 几乎都是主机侧把命令发错了，换盘无效。
- **`0h` / `1h` 报警当成失败**：`NO_SENSE` 与 `RECOVERED_ERROR` 都是「命令成功」，后者只说明设备做了恢复动作——频繁出现才是介质退化的早期信号。

## 进阶用法

- **与错误恢复流程对照**：这些码表决定的是「重试还是放弃」，而真正执行重试/复位的是 [[concepts/scsi-error-handling]] 中的 EH 线程。看到 `DRIVER_SENSE` 却不在 `SUCCESS`/`NEEDS_RETRY` 分支，就会进入逐级升级的恢复阶梯。
- **横向对比 PCIe AER**：两者是同构的分层诊断——AER 也是「先看链路层有没有报，再看设备自己报什么」，见 [[concepts/pcie-error-aer-nvme-drive-loss]]。
- **写脚本聚合**：把 `dmesg` 里的 hostbyte/driverbyte/Sense Key 三元组按 ASC/ASCQ 计数，可区分「单盘坏块」与「整条链路劣化」——后者会表现为大量 `47/00`、`1B/00` 集中在同一 host 上。 ^[inferred]

## 来源

- `raw/sources/Linux 操作系统/Linux 驱动管理/Linux SCSI 系统/SCSI协议 Sense Key错误码.md` — Sense Data 结构与四级排查顺序、四张码表与合并速查表
- 该文件自身标注的两处原文：sulabs.net（Sense Key/ASC/ASCQ 表）、xxxdk.xyz（SCSI 错误信息表整理）
- 交叉：[[summaries/linux-scsi-subsystem]]（Sense Data 在三层架构中的位置）、[[concepts/scsi-error-handling]]（错误码之后发生什么）、[[skills/linux-io-debugging]]（SCSI 日志开关与 IO 阻塞确认）
