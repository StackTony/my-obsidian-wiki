## 注意区分两个上下文

1. **进程上下文（process context）** 执行某个用户态 / 内核态进程的代码，有 `task_struct`，可以睡眠、阻塞、调度、使用 mutex/semaphore/rwsem。 
	例：sys_read、驱动 open、write。

2. **中断上下文（interrupt context）** 硬件触发中断，CPU 打断当前代码，跑去执行中断处理函数（irq handler）。**不属于任何进程**，没有进程上下文。 
	✘ 禁止：睡眠、阻塞、schedule ()、mutex、semaphore、rwsem（这些拿不到会睡眠） 
	✔ 允许：自旋锁类（spinlock、rwlock、bit spin、seqlock、MCS）、原子操作
    
    补充：softirq、tasklet 也属于**中断上下文**，规则同上；workqueue 是进程上下文！这点高频踩坑。

> 经典死锁场景： 
> 进程上下文拿到 spinlock → 发生中断 → 中断处理函数尝试拿同一把 spinlock → 原地自旋，永远等不到锁释放 → **死锁** 解决方案：`spin_lock_irqsave()` / `spin_lock_irq()`，拿锁前关本地中断。