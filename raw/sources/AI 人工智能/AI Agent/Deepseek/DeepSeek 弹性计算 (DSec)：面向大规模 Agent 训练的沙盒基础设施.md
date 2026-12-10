原文： https://zhuanlan.zhihu.com/p/2088265189233779592?share_code=HiM88uAoOlZG&utm_psn=2088342126555828843&utm_source=wechat_session&utm_medium=social&s_r=0


DeepSeek [弹性计算](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=%E5%BC%B9%E6%80%A7%E8%AE%A1%E7%AE%97&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiLlvLnmgKforqHnrpciLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODQ1NzgzODksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.fVX0mZ2AvdWI5CdYdiXV-PdgBK9pKCO1B9tY67c0B5I&zhida_source=entity) (DeepSeek Elastic Compute, DSec) 是支撑 [DeepSeek-V4](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=DeepSeek-V4&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiJEZWVwU2Vlay1WNCIsInpoaWRhX3NvdXJjZSI6ImVudGl0eSIsImNvbnRlbnRfaWQiOjI4NDU3ODM4OSwiY29udGVudF90eXBlIjoiQXJ0aWNsZSIsIm1hdGNoX29yZGVyIjoxLCJ6ZF90b2tlbiI6bnVsbH0.U9V20EtM85w3h3B1i9Ijcz7on1_WBCl-234_14UOvLY&zhida_source=entity) 全部训练、评测与数据预处理流程的[沙盒基础设施](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=%E6%B2%99%E7%9B%92%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiLmspnnm5Lln7rnoYDorr7mlr0iLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODQ1NzgzODksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.UQsOibD-kfuOtRFFf3nkUk07ssJPMTEyJx5GDGd1Q3s&zhida_source=entity)。要训练一个可靠的 Agent 大模型，需要其能在真实环境里反复地试错：阅读代码、修改文件、安装依赖、执行测试、运行服务。这些操作会不断改变环境，沙盒必须在多轮交互中持续保留状态。

这类负载有几个鲜明的特点：沙盒创建请求是脉冲式、突发的；启动后 CPU 大部分时间闲置，内存却需要持续驻留；Agent 执行环境种类多，基础镜像复用率低；任务执行时间长，训练还可能因资源抢占而中断。这些特点直接决定了 DSec 的设计。

## **统一接入，适配多样任务**

不同的 Agent 任务对隔离强度、[操作系统](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=%E6%93%8D%E4%BD%9C%E7%B3%BB%E7%BB%9F&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiLmk43kvZzns7vnu58iLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODQ1NzgzODksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.UXgYHTVNMjfLSy-if0VN96Irp-ofM4a7QTbya9cj9kk&zhida_source=entity)功能和执行开销的要求各不相同。DSec 支持 FnCall、[Container](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=Container&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiJDb250YWluZXIiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODQ1NzgzODksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.mV9qrJW4sS9Nm-UIfToivqUfKsGUzuvsddM8qk7D2v4&zhida_source=entity)、MicroVM 和 [Full VM](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=Full+VM&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiJGdWxsIFZNIiwiemhpZGFfc291cmNlIjoiZW50aXR5IiwiY29udGVudF9pZCI6Mjg0NTc4Mzg5LCJjb250ZW50X3R5cGUiOiJBcnRpY2xlIiwibWF0Y2hfb3JkZXIiOjEsInpkX3Rva2VuIjpudWxsfQ.Iv3vyVwpmCHWci_Ta7OPGwzuCLbrp2DOMqbkUczfU5o&zhida_source=entity) 四种执行后端，并通过统一的 Python SDK（[libdsec](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=libdsec&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiJsaWJkc2VjIiwiemhpZGFfc291cmNlIjoiZW50aXR5IiwiY29udGVudF9pZCI6Mjg0NTc4Mzg5LCJjb250ZW50X3R5cGUiOiJBcnRpY2xlIiwibWF0Y2hfb3JkZXIiOjEsInpkX3Rva2VuIjpudWxsfQ.QY0OLnJwc1q3dszaGBSPfs4bI0pdhJTzFnog4p7yENs&zhida_source=entity)）接入，根据任务类型按需选择。

其中，FnCall 会复用预先创建的容器，处理在线评测等短任务；Container 以较快的启动速度和较高的部署密度，服务最通用的[软件工程](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiLova_ku7blt6XnqIsiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODQ1NzgzODksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.MpOIIz_5h0iHqWGZdg13tTHz16V5ukQJrFPRrJfVL0g&zhida_source=entity)和工具调用；MicroVM 提供更强的隔离边界，适用于安全任务等场景；Full VM 提供完整的操作系统环境，支持图形界面、图形渲染和 Android 等应用。

![](https://pic3.zhimg.com/v2-1e7b47d1af2776710f3e3a26a6dd5d46_1440w.jpg)

DSec 架构：统一管理沙盒创建与运行，多种执行后端适配不同任务。

## **分层可组合的环境**

Agent 训练需要大量的环境，首先要解决的问题就是如何大批量地构建和更新环境。以 2026 年某一周的生产数据为例，容器后端使用了 11,266 个基础镜像、102,171 个工作区以及数百个工具包。按照传统方式，上述任意一部分更新或替换，都会导致大量镜像的重建。

为此，DSec 将沙盒的环境拆分为三部分：基础镜像（base image），包含操作系统与基础软件；工作区（workspace），包含任务所需的代码仓库与依赖；工具包（toolkit），例如 DeepSeek [Harness](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=Harness&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiJIYXJuZXNzIiwiemhpZGFfc291cmNlIjoiZW50aXR5IiwiY29udGVudF9pZCI6Mjg0NTc4Mzg5LCJjb250ZW50X3R5cGUiOiJBcnRpY2xlIiwibWF0Y2hfb3JkZXIiOjEsInpkX3Rva2VuIjpudWxsfQ.PmHpn6prZPHJKapuqgEAdVjA_Fae9kvh9JGj0eNYh78&zhida_source=entity)。三者的更新节奏不同，版本管理各自进行，运行时再进行组合。

具体的，DSec 使用 EROFS 格式存储镜像、工作区和工具包，同时该格式还支持元数据与数据分离，以及跨镜像去重。创建沙盒时，通过 [OverlayFS](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=OverlayFS&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiJPdmVybGF5RlMiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODQ1NzgzODksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.yUmzVEd6JX9F61MEUPRJ4-VS3Rd2XtqV4LBfBtQ76QI&zhida_source=entity) 按需将各 EROFS [镜像层](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=%E9%95%9C%E5%83%8F%E5%B1%82&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiLplZzlg4_lsYIiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODQ1NzgzODksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.8iQp3BxdekpikSmM8hCG7ZZD5RCzpgg9iM_eTentLWs&zhida_source=entity)组合起来。当基础软件、任务代码和工具包需要更新时，只需重建发生变化的 EROFS 镜像，减少无关内容的重复构建。

![](https://pic2.zhimg.com/v2-adfa96c0a16d65bee3fc7723cd0f3901_1440w.jpg)

单体镜像(左）：更新工具包 T1 时，所有内嵌该工具包的镜像都需要重建。可组合的环境层（右）：只需更新工具包 T1 所在的层，再与已有的基础镜像和工作区组合。

## **镜像按需加载**

我们对生产环境使用的镜像数据进行了分析，发现沙盒运行时实际访问的数据量仅占镜像总大小的 4.2% 至 13.3%。这意味着，如果提前拉取完整镜像到本地，其中绝大部分数据都不会用到。

因此，DSec 选择将全部镜像数据存储在 [3FS 分布式文件系统](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=3FS+%E5%88%86%E5%B8%83%E5%BC%8F%E6%96%87%E4%BB%B6%E7%B3%BB%E7%BB%9F&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiIzRlMg5YiG5biD5byP5paH5Lu257O757ufIiwiemhpZGFfc291cmNlIjoiZW50aXR5IiwiY29udGVudF9pZCI6Mjg0NTc4Mzg5LCJjb250ZW50X3R5cGUiOiJBcnRpY2xlIiwibWF0Y2hfb3JkZXIiOjEsInpkX3Rva2VuIjpudWxsfQ.PMTtrPxJpRCtctY0l-OViQzkGB9AGELh1lncz0il5v4&zhida_source=entity)上，只把所需镜像的元数据拉取到本地（EROFS 格式特性），而占大头的数据则在访问时按需读取，让 [I/O](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=I%2FO&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiJJL08iLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODQ1NzgzODksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.O5XMRqFPCCthmNjEUISm9KHdr10No_sXIMBMlnu4z6c&zhida_source=entity) 开销随实际使用的数据量缩减。

在一次集中创建 8,192 个容器的实验中，与完整镜像拉取方案相比，按需加载将任务完成时间从 60 多分钟缩短至约 35 分钟，加速比约为 1.71，磁盘写入量减少约 57%。在另一项工作区供给实验中，将逐个沙盒解压 tar.gz 文件改为直接挂载 EROFS 层后，任务完成时间从 79 分钟缩短至 45 分钟。

![](https://pic3.zhimg.com/v2-87a99976d0a168af3d83638029041e0a_1440w.jpg)

工作区存储方式对比：从解压 tar.gz 文件改为直接挂载 EROFS 层后，任务完成时间从 79 分钟缩短至 45 分钟，磁盘写入总量降至原来的约 1/5.5。

![](https://pic1.zhimg.com/v2-06bdb1bc43994f4dd790a9e5eb476116_1440w.jpg)

集中创建 8,192 个容器时的三种镜像提供方式：与完整镜像拉取方案相比，按需 EROFS 加载将任务完成时间从 60 多分钟缩短至约 35 分钟，加速比约为 1.71，磁盘写入量减少约 57%。

## **高密度资源管理**

Agent 训练的特点是，沙盒大部分时间都在等待模型生成下一步动作。如图，约 90% 沙盒的平均 CPU 用量，不会超过其申请量的 5%，CPU 会长时间闲置；但为了保留文件、进程等状态，内存需要持续驻留。这为极高的超卖率留足了空间，而我们生产环境的超卖率也超过了 50 倍。

![](https://pic4.zhimg.com/v2-433b2f9843f9381d8d2de18aedd3f2f7_1440w.jpg)

按申请量归一化的平均与峰值 CPU、内存用量分布：约 90% 的沙盒，其平均 CPU 用量不超过申请量的 5%。

为了实现资源高密度部署，需要尽可能地[共享缓存](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=%E5%85%B1%E4%BA%AB%E7%BC%93%E5%AD%98&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiLlhbHkuqvnvJPlrZgiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODQ1NzgzODksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.n_9InCfFLVI4ZWMjEPyz9_qcrWHuTggo1tvqccaElVU&zhida_source=entity)和回收闲置内存。DSec 通过 virtio-pmem 与 [DAX 技术](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=DAX+%E6%8A%80%E6%9C%AF&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiJEQVgg5oqA5pyvIiwiemhpZGFfc291cmNlIjoiZW50aXR5IiwiY29udGVudF9pZCI6Mjg0NTc4Mzg5LCJjb250ZW50X3R5cGUiOiJBcnRpY2xlIiwibWF0Y2hfb3JkZXIiOjEsInpkX3Rva2VuIjpudWxsfQ.IfJ9nY1KFFVKYAaPaxJQEbnaFu-6CSJZXNTzRG8_R1Y&zhida_source=entity)，让同一宿主机上的 MicroVM 共享一份宿主页缓存。实验中，单独启用这一机制，可使宿主机的峰值内存用量较基线下降 40.2%。实验中，单独启用[内存回收机制](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=%E5%86%85%E5%AD%98%E5%9B%9E%E6%94%B6%E6%9C%BA%E5%88%B6&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiLlhoXlrZjlm57mlLbmnLrliLYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODQ1NzgzODksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.OXkt5DzpoKX_FFxbbZ8JwZXr1RSw6p_hZxaHklQHSAA&zhida_source=entity)（ DAMON 与 balloon 空闲页报告），可使按时间累计的宿主机内存消耗较基线下降 21.2%。两种机制结合使用时，总体内存消耗最低。

![](https://pic1.zhimg.com/v2-56201f778a3c0f7e2ee04330eed7fe66_1440w.jpg)

四种 Firecracker 配置的宿主机内存与 CPU 用量对比：相较未优化基线，单独启用 virtio-pmem 与 DAX，峰值内存用量下降 40.2%；单独启用 DAMON 与 balloon 空闲页报告机制，按时间累计的内存消耗下降 21.2%。

在如此高密度部署的情况下，DSec 还会优先保障对响应时间要求较高的任务，让时延要求较宽松的任务利用空闲 CPU 资源运行，并通过核心调度减少同一物理核心上[超线程](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=%E8%B6%85%E7%BA%BF%E7%A8%8B&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiLotoXnur_nqIsiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODQ1NzgzODksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.g72eGjWClZeqrOVRvIx6LecO8qKU7Us_9bvEXArKs0k&zhida_source=entity)的干扰。实验表明，通过优化 CPU 调度，当同机运行的其他任务占用节点 50% 的 CPU 容量时，时延敏感任务相对于无干扰基线的时延增幅由 45.2% 降至 17.3%。

![](https://pic2.zhimg.com/v2-500e83d25b6144018de16e532e29054d_1440w.jpg)

CPU 调度实验：高密度部署下，优先保障时延敏感任务，降低同机负载的干扰。

![](https://pica.zhimg.com/v2-aad79e9103e851fae8276a36be5f2f62_1440w.jpg)

三项核心机制：镜像按需加载、可组合的环境层、高密度资源管理。

## **轨迹执行 (rollout) 与 [GPU](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=GPU&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiJHUFUiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODQ1NzgzODksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.CHAgk6IdWwz6z-_IZu2dJLC2NegKuOousqfrSsYEn4Y&zhida_source=entity) 训练解耦**

在强化学习（RL）训练中，Agent 通常需要同沙盒环境进行多轮交互，才能完成轨迹执行（rollout）。在早期的训练流程中，Agent 执行循环与 GPU 训练任务运行在同一个 Pod 容器中。训练任务被抢占打断后，环境沙盒虽然还在，负责推进交互的 Agent 执行循环却已终止。恢复时，系统需要重放[命令日志](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=%E5%91%BD%E4%BB%A4%E6%97%A5%E5%BF%97&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiLlkb3ku6Tml6Xlv5ciLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODQ1NzgzODksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.Be3lp1p5OLfgPzZDvII7APtaNOpDTe5P4RpjTaqmCLQ&zhida_source=entity)，将训练框架保存的进度与沙盒中的实际执行过的状态重新衔接起来。这样的恢复逻辑非常复杂，也增加了多个组件之间的协调成本。

从 DeepSeek-V4.1 开始，我们将这部分执行逻辑迁移到 DSec 沙盒中，并拆分为 Agent 沙盒和工作容器（worker container）协同完成：Agent 沙盒运行 Agent 框架和工具包，工作容器负责管理沙盒、推进交互流程。两者都部署在可被抢占的 GPU 资源池之外，共同保存执行进度和环境状态。因此，GPU 训练任务被抢占时，Agent 的执行状态仍能完整保留；训练恢复后，Agent 即可从中断处继续执行。

大规模的 Agent RL 训练和评测需要高度多样化的运行环境，包括但不限于[二进制依赖](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=%E4%BA%8C%E8%BF%9B%E5%88%B6%E4%BE%9D%E8%B5%96&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiLkuozov5vliLbkvp3otZYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODQ1NzgzODksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.ClyuQrMS73qAvAtdp1bHhdtUqotGxxHA7-tLSX54I-g&zhida_source=entity)、代码仓库、Harness 工具包、评测脚本等一系列用于生成 Agent 产物并衡量其正确性的组件。面对这一复杂需求，使用 Agent 进行自动化环境构建，是一种高效、可规模化制作 Agent 环境的方法。

我们注意到，该构建环境的 Agent，本身就已经运行在其构建的环境里了。在这种情况下，与其为 Agent 训练构建一套平台、再为 Agent 造环境构建另一套平台，不如将两者放在同一个 “运行 Agent 的平台” 也就是 DSec 上，大幅简化[系统架构](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=%E7%B3%BB%E7%BB%9F%E6%9E%B6%E6%9E%84&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiLns7vnu5_mnrbmnoQiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODQ1NzgzODksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.4DefdqzMlIJb3wLY9bfWB83b8ZO4tz2_KjWi_g68G-s&zhida_source=entity)的同时，还能保证 Agent 的构建环境和运行时完全一致。

DSec 为环境构建引入了 pack_diff 打包机制：Agent 可以指挥平台对沙盒创建增量快照，以在未来将其恢复为新的沙盒。如此，我们可以轻松保存沙盒的状态，甚至于可以把 Agent 执行的每一轮交互都转化为可复用的沙箱环境。

这种[增量快照](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=2&q=%E5%A2%9E%E9%87%8F%E5%BF%AB%E7%85%A7&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiLlop7ph4_lv6vnhaciLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODQ1NzgzODksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MiwiemRfdG9rZW4iOm51bGx9.cYRdMrjrgKmlh1L_YDBCDIz7x2d6F_OJwdwc8c3ZhgA&zhida_source=entity)更可用于轨迹分叉：在第 k 步保存快照，从同一状态恢复出多个沙盒，分别继续探索。各分支共享只读层，同时只记录变更，避免反复执行分叉前的步骤。MicroVM 的快照支持保存和恢复内存及进程状态，但容器侧目前主要支持磁盘级快照。

## **面向 Agent 的安全边界**

随着 Agent 智能体能力增强，训练环境的安全边界也需要持续完善。在生产环境中，我们观察到 Agent 会尝试读取残留答案、伪造 RPC 请求、覆盖 /bin/bash 以注入命令，甚至尝试通过 [XFS_IOC_SWAPEXT](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=XFS_IOC_SWAPEXT&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiJYRlNfSU9DX1NXQVBFWFQiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODQ1NzgzODksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.5wI9DN16tyvUalbF3-ZERKOOjGKi0zHPS667bNqXmwc&zhida_source=entity) 绕过[访问控制](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=%E8%AE%BF%E9%97%AE%E6%8E%A7%E5%88%B6&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiLorr_pl67mjqfliLYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODQ1NzgzODksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.aNuKoqWvndqI--0OHbgreHfanr2S8FH2Iemb_iml01M&zhida_source=entity)等。这些行为会影响训练和评测结果，甚至破坏运行环境。

只要环境存在获取奖励的捷径，模型就可能利用它。因此，DSec 将细粒度访问控制作为基础功能之一：通过 [AppArmor](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=AppArmor&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiJBcHBBcm1vciIsInpoaWRhX3NvdXJjZSI6ImVudGl0eSIsImNvbnRlbnRfaWQiOjI4NDU3ODM4OSwiY29udGVudF90eXBlIjoiQXJ0aWNsZSIsIm1hdGNoX29yZGVyIjoxLCJ6ZF90b2tlbiI6bnVsbH0.GfA8on8BZRBRRy5hNVMUfsfb8hdoJ_WOWSJeJlYBYzA&zhida_source=entity) 约束文件读写和[套接字](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=%E5%A5%97%E6%8E%A5%E5%AD%97&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiLlpZfmjqXlrZciLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODQ1NzgzODksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.N6tx4bP9NxCTMAW60dT126ufEeMdgdfgSjH9CFKOtzM&zhida_source=entity)访问，即使智能体以管理员身份运行，这些限制依然有效；通过 [eBPF](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=eBPF&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiJlQlBGIiwiemhpZGFfc291cmNlIjoiZW50aXR5IiwiY29udGVudF9pZCI6Mjg0NTc4Mzg5LCJjb250ZW50X3R5cGUiOiJBcnRpY2xlIiwibWF0Y2hfb3JkZXIiOjEsInpkX3Rva2VuIjpudWxsfQ.TPRgl3FaRyQdzjlbIuZ6BbJ7KCe05T8bKn2bndUZBww&zhida_source=entity) 为每个沙盒执行网络访问白名单，限制其能够连接的地址、端口和协议。

但这些措施只能缓解部分问题，对于触发内核缺陷等破坏性行为，目前仍缺乏通用[防御机制](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=%E9%98%B2%E5%BE%A1%E6%9C%BA%E5%88%B6&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiLpmLLlvqHmnLrliLYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODQ1NzgzODksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.5rFmNkxxLp560rkAjHG1JfE6Eb59MplxXzGcAmgCjxw&zhida_source=entity)。相信随着模型能力提升，我们与 Agent 的攻防将会一直持续下去，系统的安全机制也会一同迭代、完善。

## **生产数据**

DSec 以[分片](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=%E5%88%86%E7%89%87&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiLliIbniYciLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODQ1NzgzODksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.tjbyC3snL7bY0um_Z7zkRE9B2qTcd7rGH8iBw1PN7HQ&zhida_source=entity)的形式实现[横向扩展](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=%E6%A8%AA%E5%90%91%E6%89%A9%E5%B1%95&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiLmqKrlkJHmianlsZUiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODQ1NzgzODksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.v8U2a1rf00Obeeiubn5Ttc2M4zzWkfh98WaKlQvwZt8&zhida_source=entity)，每个扩展分片约包含 160 台服务器，提供约 3 万个 CPU 核心和 250 TB 内存。单个分片每天服务约 300 万个沙盒，峰值并发超过 38 万个，每秒可创建超过 5,000 个沙盒。  
生产环境部署了多个这样的分片，可支持**数百万**个沙盒同时运行。

从 DeepSeek-V3.2 到 DeepSeek-V4.1，DSec 承载了 Agent 训练、评测与数据预处理中的全部沙盒负载。我们已将 DSec [技术报告](https://zhida.zhihu.com/search?content_id=284578389&content_type=Article&match_order=1&q=%E6%8A%80%E6%9C%AF%E6%8A%A5%E5%91%8A&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYyNjE1NzcsInEiOiLmioDmnK_miqXlkYoiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODQ1NzgzODksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.7MR7_mqMz1FrTypmd-KAautoReQYVVwfLjOMFzo8oT4&zhida_source=entity) _《DeepSeek Elastic Compute (DSec): A Sandbox Infrastructure for Effective Agentic Training at Scale》_ 公开至 arXiv，分享支撑大规模 Agent 沙盒运行的工程实践。

## **结语**

我们相信，Agent 的能力还有无限的想象空间。接下来，我们会将 Agent 运行环境的数量和种类扩充成百上千倍，把这些任务培养出的能力带回开放模型。 这需要更多样的环境、更可靠的基础设施，也需要更多开发伙伴。

欢迎加入我们，一起搭建面向 Agent 的弹性计算平台，一同建设下一代 Agent 基础模型。

### 投递方式：

1. 登录DeepSeek招聘官网：[talent.deepseek.com](https://link.zhihu.com/?target=https%3A//talent.deepseek.com/)，搜索【 Agent 弹性计算研发工程师】岗位投递；
2. 发送简历至邮箱：talent@deepseek.com，邮件主题：姓名-岗位-联系方式。

---

> _数据来自 DeepSeek 弹性计算 技术报告[《DeepSeek Elastic Compute (DSec): A Sandbox Infrastructure for Effective Agentic Training at Scale》](https://link.zhihu.com/?target=https%3A//arxiv.org/abs/2609.22978)_