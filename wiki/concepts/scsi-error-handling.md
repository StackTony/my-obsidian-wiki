---
title: SCSI 错误处理与恢复（EH）
category: concepts
tags: [linux, scsi, 内核, 存储, 错误处理]
aliases: [SCSI EH, scsi_error_handler, 错误恢复, scsi_decide_disposition, LIBSAS error handling]
relationships:
  - target: "[[summaries/linux-scsi-subsystem]]"
    type: derived_from
  - target: "[[skills/scsi-error-code-diagnosis]]"
    type: related_to
  - target: "[[concepts/linux-io-stack]]"
    type: implements
source_dir: Linux 操作系统/Linux 驱动管理/Linux SCSI 系统
source_files: [SCSI错误处理 代码分析.md]
summary: SCSI IO 完成的五种处置、scsi_decide_disposition 的判决逻辑、EH 线程的触发条件与策略选择，以及 LIBSAS 从 LUN→I_T nexus→port→HA 的四级逐级升级恢复路径。
provenance:
  extracted: 0.88
  inferred: 0.10
  ambiguous: 0.02
base_confidence: 0.44
lifecycle: draft
lifecycle_changed: 2026-12-10
tier: supporting
created: 2026-12-10
updated: 2026-12-10
---

# SCSI 错误处理与恢复（EH）

SCSI 层的错误处理有两个阶段，性质完全不同：

1. **判决**（快路径，中断上下文）——`scsi_complete()` 拿到一次 IO 的结果，决定它是成功、部分完成、重试，还是丢给错误处理。
2. **恢复**（慢路径，进程上下文）——被判为「需要恢复」的 IO 进入 EH（Error Handler）队列，由专门的线程按**从轻到重**的顺序逐级尝试。

分离的原因：判决必须在中断上下文里快速做完，而恢复要做 abort、reset、clear nexus 这类可能睡眠、可能耗秒级的操作。把它们塞进中断路径会拖垮整条 IO 链路。 ^[inferred]

## 核心观点

- **一次 IO 只有五种结局**，其余所有复杂分支都归到这五种里。
- **判决函数是 `scsi_decide_disposition()`**——它把 hostbyte / driverbyte / Sense Key 翻译成「接下来干什么」。
- **进入 EH 的门槛比想象的高**：不是所有错误都进 EH，只有**超时的 inflight IO** 或**异常返回的 IO** 才会真正挂入。普通可重试错误在快路径就地重试掉了。
- **EH 是可插拔的**：驱动若提供 `eh_strategy_handler()`，内核用驱动的；否则用通用实现 `scsi_unjam_host()`。
- **恢复的核心思想是逐级升级**：从最轻的 LUN 级恢复开始，一级无效才升到下一级，绝不一步到位做 host reset。

## 关键细节

### 一次 IO 的五种结局

`scsi_complete()` 对每个完成的命令给出五种处置之一：

| 结局 | 含义 |
|---|---|
| 成功完成 | 数据完整，直接向上返回 |
| 完成部分 IO | 只搬了一部分数据，剩余部分需要**重组后重排队** |
| 重试 IO | 可恢复错误，重新下发同一条命令 |
| 失败完成 | 不允许重试，或重试次数已用尽 — 向上报错 |
| 进入错误处理恢复 | 快路径解决不了，交给 EH |

「完成部分 IO」是最容易被忽略的一种：SCSI 允许一次读写在设备侧只完成一部分，剩余请求要重新组装成新的 `scsi_cmnd` 再排队。把它当成普通失败处理，会造成静默的数据短读。 ^[inferred]

### 判决的依据

`scsi_decide_disposition()` 输入的是 `scsi_cmnd` 上累积的 hostbyte、driverbyte、Sense Key 三元组，输出上面五种结局之一。它的判断顺序就是 [[skills/scsi-error-code-diagnosis]] 里那条排查阶梯的程序化版本：先看 hostbyte 是否连通，再看有没有 Sense，最后按 Sense Key 决定重试还是放弃。

> 源文此处写作 `scsi_decisde_disposition`（多了一个 `d`），应为笔误。 ^[ambiguous]

### 什么时候才真正进入 EH

`scsi_eh_scmd_add()` 负责把一个命令挂入 EH 队列，但调用它的条件是：

- **inflight 的 IO 超时了**，或
- IO 以**异常方式返回**（快路径无法就地解决）

也就是说，EH 处理的是「卡住的」和「说不清的」IO，不是「明确失败的」IO。

### EH 线程与策略

- 每个 `Scsi_Host` 在分配/初始化时创建自己的 EH 线程，入口是 `shost->ehandler()`。**每个 host 一个线程，不是全局一个**——一台机器插多块 HBA 就有多个并行的 EH 线程，一个 host 卡死不会阻塞另一个的恢复。 ^[inferred]
- 驱动若定义了 `eh_strategy_handler()`，EH 线程调用它；否则调用通用实现 `scsi_unjam_host()`，由它做「abort → device reset → host reset」的标准升级。

### LIBSAS 的具体恢复路径

`eh_strategy_handler()` 在 LIBSAS（SAS 控制器驱动库）中的实现是 `sas_scsi_recover_host()`，六个步骤：

1. **把待恢复 IO 分成两组**——带 `sas_task` 的（超时的 IO）和不带的（异常返回的 IO）。这两组的恢复路径不同，这是整个流程的关键分叉。
2. **处理超时 IO**：先 abort 并查询结果。
   - `DONE` / `ABORTED` — 视为已处理完
   - `TASK_IS_AT_LUN` — 问题在天路（LUN）一级，调 `sas_recover_lun()`
   - `TASK_IS_NOT_AT_LUN` / `ABORT_FAIL` — 升级：`lldd_I_T_nexus_reset()` → `lldd_clear_nexus_port()` → `lldd_clear_nexus_ha()`
3. **处理异常返回 IO**：取其 Sense Key，`SUCCESS` / `NEEDS_RETRY` 的直接完成；否则交 `scsi_eh_ready_devs()` 继续逐级升级。
4. **`sas_eh_handle_resets()`** — 处理本轮的复位请求。
5. **有 ATA 设备则交给 libata 的 EH**——SAS 控制器下挂 SATA 盘时，ATA 协议有自己的错误恢复，必须转交而不是用 SAS 的逻辑硬套。
6. **检查已完成的 IO，尝试重试**。

四级升级阶梯：

```
LUN 级恢复 → I_T nexus reset → port 级 clear nexus → HA（主机适配器）级 clear nexus
  最轻                                                        最重
```

先 LUN：只影响一个逻辑单元。不行再 I_T nexus：重置这条 initiator-target 会话。再不行清 port：整条端口上的 nexus 全清。最后才是 HA 级。**每升一级，影响面扩大一个数量级**——这是「恢复操作从轻到重、逐步升级」原则的具体落地。

### 源文的图未能获取

原文含 4 张流程图（CSDN 图床），本地无副本，故本页的流程描述依据正文文字而非图。图中若有额外的分支细节，本页未能覆盖。 ^[ambiguous]

## 未解问题

- 五种结局中「重试 IO」的重试上限在哪里计数、由谁递减——源文给的是分类而非机制。
- `scsi_eh_scmd_add()` 之后到 EH 线程真正取走命令之间，超时判定用的是什么时钟、超时值从哪个字段来。
- 通用路径 `scsi_unjam_host()` 与 LIBSAS 路径的升级粒度不同（前者按设备，后者有 port 级），这种差异是否会导致同一故障在不同驱动下表现不同。
- 4 张流程图的内容缺失，无法确认正文描述是否完整覆盖了所有分支。

## 来源

- `raw/sources/Linux 操作系统/Linux 驱动管理/Linux SCSI 系统/SCSI错误处理 代码分析.md` — 五种处置、`scsi_decide_disposition`、EH 触发条件、LIBSAS 六步恢复
- 原文出处：`https://blog.csdn.net/flyingnosky/article/details/121717421`（CSDN 博客，含 4 张未能本地化的流程图）
- 交叉：[[summaries/linux-scsi-subsystem]]（中间层在三层架构中的位置）、[[skills/scsi-error-code-diagnosis]]（进入 EH 之前怎么读错误码）、[[concepts/linux-io-stack]]（EH 在整条 IO 栈中的层次）
