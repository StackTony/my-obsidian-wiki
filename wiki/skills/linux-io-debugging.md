---
title: Linux IO性能排查与压测实操手册
category: skills
tags: [linux, io, iostat, fio, blktrace, dd, 性能分析]
aliases: [IO调试实操, iostat实操, fio压测]
relationships:
  - target: "[[concepts/linux-io-performance-analysis]]"
    type: implements
  - target: "[[concepts/linux-io-stack]]"
    type: uses
source_dir: DFX工具
source_files: [==IO==/IO常用工具.md, "Linux 操作系统/Linux 内核 IO 栈/Linux IO全景介绍.md", "物理硬件/磁盘/TRIM擦除指令.md"]
summary: IO性能排查与压测实操手册：iostat监控磁盘利用率/时延、fio随机/顺序读写压测、dd裸盘读写速率测试、blktrace追踪IO路径、block_dump+SCSI日志开关、hctx tags busy值确认IO阻塞。
provenance:
  extracted: 0.85
  inferred: 0.10
  ambiguous: 0.05
base_confidence: 0.55
lifecycle: draft
lifecycle_changed: 2026-06-02
tier: supporting
created: 2026-06-02
updated: 2026-12-10
---

# Linux IO性能排查与压测实操手册

IO性能分析从监控(iostat)→压测(fio)→追踪(blktrace)→日志(block_dump)的四步流程。

## 前置条件

- root 权限
- 安装 iostat(sysstat)、fio、blktrace 工具
- 理解 [[concepts/linux-io-stack]] 基础概念

## 步骤

### 1. iostat 监控磁盘状态

```bash
iostat -dmx 1 5 /dev/sda /dev/sdb
# -d: 仅设备统计；-m: MB单位；-x: 扩展统计；1: 每秒刷新；5: 共5次
```

**关键指标解读**：

| 场景 | 判断标准 | 处理方向 |
|------|----------|----------|
| 设备瓶颈 | util≈100% + svctm>5ms | 存储硬件问题，联系硬件同事 |
| 队列过长 | r/s或w/s大 + svctm<5ms + await>>svctm | 优化虚拟机业务降低IO压力 |
| 正常 | r/s或w/s大 + svctm<5ms + await≈svctm | 无需处理 |
| 性能对比 | 同模型svctm越小越好 | svctm降0.1ms可能大幅改善数据库IO |

### 2. fio IO压测

**100%随机读**：
```bash
fio -filename=/opt/testio -direct=1 -iodepth 1 -thread -rw=randread -ioengine=psync -bs=8k -size=10G -numjobs=50 -runtime=60 -group_reporting -name=rand_100read_8k
```

**100%随机写**：
```bash
fio -filename=/opt/testio -direct=1 -iodepth 1 -thread -rw=randwrite -ioengine=psync -bs=8k -size=10G -numjobs=50 -runtime=60 -group_reporting -name=rand_100write_8k
```

**100%顺序读/写**：替换 `-rw=read` 或 `-rw=write`

### 3. dd 读写速率测试

```bash
# 读裸盘
dd if=/dev/sda of=/dev/null bs=5M count=10 iflag=direct

# 写盘上文件（推荐）
dd if=/dev/zero of=/tmp/tmp.log bs=10M count=5 oflag=direct

# 写裸盘（不建议，容易写坏数据）
dd if=/dev/zero of=/dev/sda bs=10M count=5 oflag=direct
```

### 4. blktrace IO路径追踪

blktrace 记录IO请求在各层的流转时间，区分IO Scheduler慢还是硬件响应慢。

**注意**：出现 "Invalid argument" 时需先执行 `echo $$ >> /sys/fs/cgroup/cpuset/cgroup.procs`。

### 5. IO DFX日志开关

| 层 | 开关 | 命令 |
|----|------|------|
| block层 | block_dump | `echo 1 > /proc/sys/vm/block_dump`（开启）/ `echo 0`（关闭） |
| SCSI中层 | SCSI_LOG_MLQUEUE | `scsi_logging_level -s --mlqueue=5`（开启）/ `--mlqueue=0`（关闭） |

打开 SCSI 日志后会看到大量 hostbyte / driverbyte / Sense Key 元组，**怎么读**见 [[skills/scsi-error-code-diagnosis]]（四级排查阶梯）；读到错误码之后内核会怎么处置、什么时候进 EH 逐级复位，见 [[concepts/scsi-error-handling]]。

### 6. IO阻塞确认（hctx tags busy值）

判断进程IO是否卡在等待硬件返回：

```bash
cat /sys/kernel/debug/block/sdX/hctx0/tags
```

- **busy=0** — 队列无未完成请求，IO阻塞不在块层
- **busy非0** — 存在等待IO返回的请求，可能存在IO阻塞（请求已下发但硬件未完成）
- 配合阵列卡Cache模式确认：`cat /sys/class/scsi_disk/0\:2\:0\:0/cache_type`（write through直接与磁盘交互；write back经阵列Cache二传手，Cache故障/掉电保护异常时会卡IO）

### 7. SSD TRIM状态确认与启用（物理硬件/磁盘/TRIM擦除指令.md，2026-11-06补充）

SSD写满后性能退化（写入放大+GC负担）时，先确认TRIM链路——需要SSD固件、OS、文件系统三方都支持，缺一不可：

```bash
# 检测支持（任一方法）：
cat /sys/block/sdb/queue/discard_granularity   # 非0 = 支持
lsblk --discard                                 # DISC-GRAN / DISC-MAX 非0 = 支持
hdparm -I /dev/sdb | grep -i trim
```

启用三法（推荐定时批量而非实时下发）：

| 方法 | 命令 | 特点 |
|------|------|------|
| fstrim.timer（推荐） | `systemctl enable --now fstrim.timer` | CentOS 7+自带，每周定时discard |
| 手动fstrim | `fstrim -a -v` | 一次性，可入crontab |
| fstab discard选项 | 挂载参数加`discard` | 实时下发但降低磁盘性能 |

注意：SSD组RAID0后失去TRIM功能。机理（页读块擦不对称→写放大）详见 [[concepts/ssd-trim-write-amplification]]。

### 8. IO调度器查看与切换

```bash
cat /sys/block/sdX/queue/scheduler          # 查看当前与可用调度器（[方括号]为当前）
echo deadline > /sys/block/sdX/queue/scheduler   # 运行时切换（无需重启）
```

- 内核启动参数 `elevator=noop|deadline|cfq` 可设定默认调度器
- 选择依据（四调度器对比见 [[concepts/linux-io-stack]]）：SSD无寻道开销用 noop/none 即可；数据库类延迟敏感用 deadline；CFQ适合多进程混跑的通用场景 ^[inferred]

## 常见问题

| 问题 | 原因 | 解决 |
|------|------|------|
| await远大于svctm | IO队列过长 | 优化业务降低IO压力 |
| util接近100% | 设备饱和 | 升级存储硬件或检查配置 |
| blktrace报Invalid argument | cpuset cgroup限制 | `echo $$ >> cpuset/cgroup.procs` |
| SSD用久/写满后掉速 | 写入放大，TRIM未启用 | 启用fstrim.timer定期discard |

## 来源

- [[concepts/linux-io-performance-analysis]] — IO性能分析方法
- [[concepts/linux-io-stack]] — IO栈架构