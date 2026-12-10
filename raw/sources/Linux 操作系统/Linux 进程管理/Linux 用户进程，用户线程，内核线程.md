原文： https://blog.csdn.net/qq_45652092/article/details/152928402

> Linux 内核就是一套运行在特权态的程序，负责把底层的硬件资源（CPU、内存、外设）封装起来，为用户提供统一的系统调用接口。 那么问题来了：**Linux 内核是如何完成用户的各种需求的呢？**

---

### 一、从用户态与内核态说起

在现代操作系统中，**CPU**​​**​ 运行在两种模式**​：

- ​**用户态（User Mode**​：运行用户程序（如浏览器、编辑器等），权限受限；
- ​**内核态（Kernel Mode**​：运行内核代码，可以访问所有硬件资源。

每个用户程序运行时，都会在虚拟内存中被划分为两个区域：  
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/dd5d8d2b447f4100b295f228a85e22dd.png)

用户程序要操作硬件（例如读文件、发送网络包），必须通过系统调用（syscall）陷入内核，由内核代为完成。

---

### 二、进程： Linux 的基本执行单元

Linux 内核为了同时管理成千上万个任务，发明了**进程(Process)**这个概念。 每个进程都拥有：

- 一段独立的用户空间；
- 一份内核态的栈；
- 一组运行状态（就绪、运行、睡眠等）；
- 一堆资源引用（文件、内存、信号、权限等）。

在内核中，进程被抽象为一个结构体：

```
/* include/linux/sched.h */
struct task_struct {
    pid_t pid;                 /* 进程ID */
    long state;                /* 进程状态 */
    struct mm_struct *mm;      /* 用户空间内存描述符 */
    struct mm_struct *active_mm; /* 当前活动地址空间 */
    struct files_struct *files;  /* 打开的文件 */
    struct signal_struct *signal; /* 信号 */
    struct cred *cred;         /* 权限凭证 */
    ...
};
```

所有进程都挂在一个全局链表 `task_list` 上，调度器正是通过 `task_struct` 来选择下一个要运行的进程。

---

### 三、内核线程：没有用户空间的“特殊进程”

在内核中，有一类特殊的任务 —— ​**内核线程（ kernel thread）**​。 它们只运行内核代码，没有任何用户态部分。

换句话说，**内核线程的 ​**​**`task_struct->mm`**​**​ 为 ​**​​**`NULL`**​：

```
if (clone_flags & CLONE_KERNEL)
    p->mm = NULL;
else
    p->mm = current->mm;
```

因此，内核线程：

- 没有用户态虚拟地址空间；
- 不会通过系统调用从用户态进入；
- 只能在内核中被创建和调度。

例如：

- `ksoftirqd`：软中断处理线程；
- `kworker/*`：通用工作队列；
- `kswapd`：内存回收线程；
- `flush-*`：文件系统写回线程。

这些线程由 `kthread_create()` 或 `kthread_run()` 创建：

```
struct task_struct *kthread_create(int (*threadfn)(void *data),
                                   void *data,
                                   const char namefmt[], ...);
```

它们在系统启动阶段由 `kthreadd` 负责管理。

> 所有内核线程的内核空间映射是相同的， 因为整个内核空间是**全局共享**的。 唯一不同的是它们的内核栈、寄存器上下文以及调度状态。

---

### 四、线程：共享地址空间的“轻量级进程”

如果一个进程既拥有用户态虚拟地址空间，又拥有内核态虚拟地址空间，那么它就是一个完整的用户进程。

但如果该进程调用了 `clone()` 并指定了某些共享标志，比如：

```
clone(CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SIGHAND, 0);
```

那么新创建的任务将**共享**​**父进程**​**的用户态**​​**内存**​。 这类任务被称为 ​**线程（Thread）**​，又称“轻量级进程（LWP, Light Weight Process）”。

也就是说：

> 线程其实就是一类特殊的进程，它们共享同一份 `mm_struct`（即同一用户空间）。

在 `task_struct` 中，`thread_group_leader` 和 `signal->thread_group` 字段用于将这些共享同一地址空间的任务组织成​**线程组**​：

```
/* kernel/fork.c */
p->signal = current->signal;  /* 共享信号 */
p->mm = current->mm;          /* 共享用户空间 */
```

典型例子：

一个 Chrome 进程可以包含多个线程，分别负责 UI、网络、渲染等任务；它们共用相同的虚拟地址空间。

---

### 五、进程组与线程组

Linux 还引入了“​**进程组（Process Group）**​”和“​**线程组（Thread Group）**​”这两个概念：

- ​**进程组**​：由多个独立进程（拥有不同 `mm_struct`）组成；
- ​**线程组**​：由共享同一 `mm_struct` 的多个线程组成。

它们的层次关系如下：  
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/9f1876822e864ba9ba291320728faa09.png)

线程组用于实现 多线程 程序，进程组则用于信号广播、作业控制（如 shell 的前后台切换）。

---

### 六、futex 与线程同步（补充）

在多线程共享地址空间后，线程间同步就成为关键问题。 Linux 提供了 **futex（fast userspace ​**​​**mutex**​**）** 机制，让线程之间可以高效等待/唤醒。

用户空间的 `pthread_mutex_lock()` 实际上底层会调用 futex 系统调用：

```
futex(uaddr, FUTEX_WAIT, val, timeout, NULL, 0);
futex(uaddr, FUTEX_WAKE, n, NULL, NULL, 0);
```

在无竞争时完全在用户空间自旋，在竞争时通过 futex 进入内核等待唤醒。

而内核线程没有用户空间，自然也不会使用 futex。

---

### 七、总结

|类型|是否有用户空间|是否共享地址空间|内核结构|创建方式|示例|
|---|---|---|---|---|---|
|普通进程|有|否|task_struct + mm_struct|fork()/exec()|bash、vim|
|线程（轻量级进程）|有|是|多个 task_struct 共享一个 mm_struct|clone()|pthread|
|内核线程|无|N/A|仅 task_struct（mm = NULL）|kthread_create()|kswapd、ksoftirqd|

---

### 八、示例代码：创建内核线程与用户线程

**内核线程示例（必须以模块形式加载 或者直接编译进内核）：**

```
static int my_kthread(void *data)
{
    while (!kthread_should_stop()) {
        pr_info("running in kernel thread, pid=%d\n", current->pid);
        ssleep(1);
    }
    return 0;
}

static int __init my_module_init(void)
{
    struct task_struct *task;
    task = kthread_run(my_kthread, NULL, "my_kthread");
    return 0;
}
```

**用户线程**​**示例：**

```
void* thread_func(void *arg)
{
    printf("Hello from pthread, tid=%ld\n", syscall(SYS_gettid));
    return NULL;
}

int main(void)
{
    pthread_t tid;
    pthread_create(&tid, NULL, thread_func, NULL);
    pthread_join(tid, NULL);
    return 0;
}
```

两者的执行环境完全不同，一个只运行在内核态，一个运行在用户态但可通过系统调用进入内核。

---

### 九、结语

在 Linux 内核中：

1. **task_struct** 是一切任务的核心抽象；
2. “进程”和“线程”本质都是 task_struct，只是资源共享程度不同；
3. “内核线程”是一类特殊任务，仅在内核空间运行；
4. 所有任务（无论进程还是线程）都通过调度器统一调度。

> 理清这三者的关系，是理解 Linux 进程管理、调度系统、以及用户态多线程运行原理的基础。