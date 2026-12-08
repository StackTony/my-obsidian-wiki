# 深度解析报告

## 执行摘要

本报告深入解析了由DeepSeek团队发布的面向大规模智能体（Agent）训练的沙盒基础设施——DeepSeek弹性计算（DSec）。作为支撑DeepSeek-V3.2至V4.1模型研发的核心生产级基座，DSec系统性地解决了Agent强化学习训练中面临的请求突发性强、状态长时驻留导致资源利用率低、环境依赖繁杂以及安全防御要求严苛等关键基础设施痛点。

报告的核心发现与技术突破主要集中在以下五个维度：

1. 灵活的多后端隔离策略：DSec通过统一的Python SDK接入，提供FnCall、Container、MicroVM及Full VM四种执行后端。该架构能够根据不同任务特征，在极低开销启动与强内核级安全隔离之间实现精准匹配与灵活调度。
2. 敏捷的环境构建与I/O优化：系统将沙盒环境创新性地解耦为基础镜像、工作区和工具包三层，并结合EROFS与OverlayFS技术实现基于3FS分布式文件系统的按需加载。该机制仅拉取元数据，使大规模容器集中创建的耗时缩短近一半，磁盘写入量锐减约57%。
3. 极致的高密度部署与资源调度：针对Agent执行中CPU长期闲置、内存需持续驻留的负载特征，DSec综合运用virtio-pmem与DAX内存共享机制，配合DAMON主动内存回收技术，在保障时延敏感任务的前提下，于生产环境中实现了超50倍的资源超卖率。
4. 训练稳定性与状态解耦复用：系统将Agent执行逻辑与GPU训练任务进行物理解耦，有效化解了GPU资源被抢占导致的状态丢失风险。同时引入pack_diff增量快照机制，支持环境状态保存与轨迹分叉，大幅降低了多轮探索试错中的重复执行开销。
5. 细粒度的系统级安全防线：为应对高能力Agent潜在的破坏性行为，DSec在内核层构建了双重防御——利用AppArmor严格约束文件与进程权限，并通过eBPF技术实施精准的网络访问白名单，彻底切断非法探测。

在生产规模验证方面，DSec展现出了卓越的高吞吐与横向扩展能力。单一扩展分片（约160台服务器）每日可稳定服务约300万个沙盒，峰值并发超过38万，并在极致优化下达到每秒创建5000个以上沙盒的效率。

总体而言，DSec创造性地将云计算与底层虚拟化技术跨界应用于AI训练场景。它不仅通过极高的资源超卖和I/O优化带来了突破性的降本增效商业价值，更作为业界首个大规模Agentic训练生产级沙盒参考架构，填补了该领域的工程与学术空白，为下一代智能体基座模型的研发确立了全新的技术范式。

## 目录

- [1. 文章基本信息解析](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#1-%E6%96%87%E7%AB%A0%E5%9F%BA%E6%9C%AC%E4%BF%A1%E6%81%AF%E8%A7%A3%E6%9E%90)
- [2. 核心观点与论据深度解析](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#2-%E6%A0%B8%E5%BF%83%E8%A7%82%E7%82%B9%E4%B8%8E%E8%AE%BA%E6%8D%AE%E6%B7%B1%E5%BA%A6%E8%A7%A3%E6%9E%90)
- [3. 文章逻辑脉络与结构化要点](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#3-%E6%96%87%E7%AB%A0%E9%80%BB%E8%BE%91%E8%84%89%E7%BB%9C%E4%B8%8E%E7%BB%93%E6%9E%84%E5%8C%96%E8%A6%81%E7%82%B9)
- [4. 结论](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#4-%E7%BB%93%E8%AE%BA)

## 1. 文章基本信息解析

在深入探讨大语言模型（LLM）时代的智能体（Agent）基础设施之前，对目标文献的基础信息、发布语境及核心议题进行系统性解析，是理解其技术价值与行业意义的关键前提。本章节将围绕知乎专栏文章《DeepSeek 弹性计算(DSec)：面向大规模Agent 训练的沙盒基础设施》展开全面的背景剖析。

### 1.1 文章基础信息与作者学术背景

该知乎专栏文章的完整标题为《DeepSeek 弹性计算(DSec)：面向大规模Agent 训练的沙盒基础设施》[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。文章由 DeepSeek 的官方知乎账号（@DeepSeek）发布[2](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-2)，代表了官方对内部核心技术的权威解读。

![DeepSeek Logo](https://cloud.iflow.cn/sites/Z0FBQUFBQnJEaWVkelQ2bG44TUxKMTNyV09xVWhMUmhtMnpJRDIxcjloY200c3h4QlhxbS1yTjRNMEVOU0psclptRzUzZG5TT2ZlQkdGWnBneUlBeGJ3RjNYMnpKTXFhYm9yYTFZZW9VWmFWM0JoVVhsbDQzRUJUTFF4NWUxVGx3NkZGY254czBUVXQ/images/deepseek.jpg)

Preview

图1: DeepSeek Logo

图1展示了 DeepSeek 的品牌标识。作为一家顶尖的人工智能公司，DeepSeek 不仅在模型算法上屡创佳绩，其在底层基础设施上的深厚积累同样令人瞩目。

从学术与工程背景来看，这篇专栏文章并非孤立的技术博客，而是基于 DeepSeek 弹性计算团队在预印本平台 arXiv 上发布的一篇长达 31 页的同名重量级系统论文——《DeepSeek Elastic Compute (DSec): A Sandbox Infrastructure for Effective Agentic Training at Scale》[3](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-3)。该论文的作者阵容极其庞大，汇聚了超过 130 名研究人员与工程师，其中包括 DeepSeek 创始人梁文锋[4](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-4)[5](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-5)。这种“全明星”阵容不仅彰显了该项目在公司内部的战略地位，也反映了构建生产级沙盒基础设施所需的跨领域工程复杂度。

在技术贡献方面，由该团队打造的 DSec 系统，成功承载了从 DeepSeek-V3.2 到 DeepSeek-V4.1 模型在 Agent 训练、评测与数据预处理过程中的全部沙盒负载[6](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-6)，展现了极强的工程落地与实践能力。

### 1.2 发布语境与核心诉求

理解文章的发布语境，有助于我们洞察 DeepSeek 披露核心技术的深层动机。

#### 1.2.1 技术揭秘与行业分享

该系统对应的学术论文于 2026 年 9 月 23 日在 arXiv 平台上正式发布，论文编号为 [2609.22978][5](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-5)[3](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-3)[7](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-7)。知乎专栏文章在论文发布后不久上线，作为官方的独家技术分享与揭秘[2](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-2)[8](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-8)。这是 DeepSeek 首次系统性披露其用于大模型 Agent 训练的内部沙盒基础设施的技术细节，向业界展示了其在大规模弹性计算和环境构建方面的深厚壁垒[5](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-5)[8](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-8)。

#### 1.2.2 强烈的招聘导向

除了技术分享，该文章的发布带有非常强烈的招聘意图。多方信息指出，DeepSeek 官方正通过这篇“热乎的技术资料”进行高调宣传，“为了招聘拼了”。文章及相关社交媒体（如推特上的 Tianyi Cui）明确表示，DeepSeek 弹性计算团队正在大量扩招，释放了大量 HC（Headcount），尤其渴望资深工程师的加入，邀请业界顶尖人才共同建设下一代 Agent 基础模型[9](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-9)[10](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-10)[2](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-2)。

2026年9月23日arXiv 预印本发布《DeepSeek ElasticCompute(DSec)》31页系统论文上线2026年9月下旬知乎专栏发布官方技术揭秘与深度中文解读上线同期持续进行团队战略扩招释放大量HC，招募资深工程师共建下一代Agent 基座DeepSeek DSec 技术发布与动作时间线

图2: DeepSeek DSec 技术发布与动作时间线

图2展示了 DSec 技术从学术论文发布到技术社区传播，再到人才招募的时间线脉络，清晰反映了 DeepSeek “以技术秀肌肉带动顶尖人才引进”的战略意图。

### 1.3 正文核心议题概述

该文章的核心议题紧紧围绕 **DeepSeek Elastic Compute (DSec)** 这一系统展开，详细阐述了其作为大规模 Agent 训练沙盒基础设施的设计理念与技术实现。

![Sandbox Infrastructure](https://cloud.iflow.cn/sites/Z0FBQUFBQnJEaWVkelQ2bG44TUxKMTNyV09xVWhMUmhtMnpJRDIxcjloY200c3h4QlhxbS1yTjRNMEVOU0psclptRzUzZG5TT2ZlQkdGWnBneUlBeGJ3RjNYMnpKTXFhYm9yYTFZZW9VWmFWM0JoVVhsbDQzRUJUTFF4NWUxVGx3NkZGY254czBUVXQ/images/sandbox_infrastructure.jpg)

Preview

图3: Sandbox Infrastructure

图3展示了构建沙箱环境（Sandbox）时的核心考量因素，包括隔离与爆炸半径、身份与访问控制、可观测性以及成本管理等。DSec 的设计正是为了应对这些严苛的工程挑战。

文章正文主要涵盖了以下几个核心技术议题：

1. **核心定位与挑战应对**：DSec 被定位为支撑 DeepSeek-V4 全部训练流程的生产级沙盒基础设施。它重点解决了 Agent 在真实环境中反复试错所需的状态保留、高频突发请求以及资源高密度部署等核心挑战[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。
2. **灵活的执行后端**：为满足不同任务对隔离强度和执行开销的差异化要求，DSec 通过统一的 Python SDK 接入，支持四种沙盒后端：复用容器处理短任务的 **FnCall**、服务通用工具调用的 **Container**、提供强隔离边界的 **MicroVM**，以及提供完整操作系统及图形界面支持的 **Full VM**[3](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-3)[7](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-7)。
3. **环境构建与存储优化**：系统将沙盒环境拆分为基础镜像、工作区和工具包，结合 EROFS 格式实现独立版本管理。同时，利用 3FS 分布式文件系统实现按需加载机制，仅拉取镜像元数据，数据在访问时按需读取。实验表明，此举将大规模容器的集中创建时间缩短了近一半，大幅降低了 I/O 开销。
4. **资源调度与高密度部署**：在生产环境中，DSec 实现了惊人的 **50 倍超卖率**。通过 virtio-pmem、DAX 技术共享宿主机页缓存，结合 DAMON 等机制回收闲置内存，并优先保障时延敏感任务的 CPU 调度，大幅降低了超线程干扰。
5. **强化学习（RL）状态保留与快照**：将推进交互的 Agent 执行循环迁移至 DSec 沙盒中，与 GPU 训练任务解耦。引入 `pack_diff` 打包机制，支持增量快照和轨迹分叉，避免了多轮探索中的重复执行。
6. **安全隔离与系统规模**：通过 eBPF 实施网络白名单，通过 AppArmor 约束文件与套接字访问。在规模上，采用分片架构横向扩展，单个分片每天可服务约 300 万个沙盒，峰值并发超过 38 万个，每秒创建量逾 5000 个[5](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-5)[11](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-11)。

图4: DSec 核心技术架构思维导图

图4以思维导图的形式系统梳理了 DSec 的核心技术架构与创新点，直观展示了其解决大规模 Agent 训练痛点的技术全貌。

### 1.4 延伸拓展：业界 Agent 沙盒基础设施现状

在解析 DeepSeek 发布的 DSec 文章基础之上，结合当前的业界动态，我们可以看到 Agent 沙盒基础设施正经历着深刻的演进。

首先是**从应用部署到“后训练（Post-train）”的核心转变**。传统的智能体沙箱多用于应用的最终部署与隔离；而在大语言模型的发展中，沙箱已成为强化学习阶段不可或缺的基础设施[12](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-12)。它特别适用于代码生成验证、工具调用和浏览器操作训练等场景，为模型提供了真实的反馈环境[13](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-13)。

其次是**成本与弹性的双重挑战**。业界专家指出，Agent 要实现大规模落地与应用，不仅需要降低大模型推理的 Token 成本，执行模型决策所需的沙箱成本也必须大幅降低[14](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-14)。DSec 实现的 50 倍超卖率和百万级并发，正是对这一行业痛点的直接回应。

最后是**底层运行时的统一化趋势**。业界在构建 Sandbox 管理系统时，普遍面临着解耦不同底层运行时（如 Container、MicroVM、Wasm）接口差异的挑战。DSec 提供的统一 SDK 架构，与行业内屏蔽底层差异、定义统一标准接口的探索方向高度一致[15](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-15)。这篇论文被广泛认为是将沙箱基础设施写成了一篇严谨的系统论文，展示了从单机容器隔离向超大规模云原生弹性计算演进的工程范式[16](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-16)[11](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-11)。

## 2. 核心观点与论据深度解析

本文的核心论点聚焦于：DeepSeek Elastic Compute (DSec) 是一个专为大规模 Agent 训练、评测与数据预处理设计的沙盒基础设施。为了应对 Agent 训练中面临的资源请求突发、环境种类繁杂、执行状态长时保留以及严苛的安全防御等一系列挑战，DSec 提出了一套完整的系统级解决方案[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。原作者通过严密的逻辑推演，从业务痛点出发，逐步论证了各项技术破局点，并最终以大规模生产环境的数据验证了系统的有效性。

### 2.1 业务挑战剖析与核心诉求

训练可靠的智能 Agent 需要在真实环境中进行海量试错。作者在论证起点深刻剖析了 Agent 大模型训练的几项极端负载特征：

1. **脉冲式与突发性请求**：模型生成动作时，对沙盒资源的请求常常呈现瞬间的波峰与波谷交替[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。
2. **长时驻留与低 CPU 利用率**：沙盒大部分时间都在等待模型推理生成下一步动作，导致 CPU 长时间闲置，但为了保留执行状态，内存又必须持续驻留[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。
3. **环境多样性与低复用率**：任务执行环境种类繁多，传统的全量镜像拉取方式面临极大的 I/O 瓶颈[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。

基于上述挑战，DSec 确立了兼顾隔离强度、极速启动与极致资源复用的基础设施设计目标。

### 2.2 关键技术突破与详实论据支撑

为了支撑核心论点，文章分模块详细阐述了 DSec 的技术架构，并引用了大量的对比测试数据。

#### 2.2.1 灵活的多后端沙箱隔离策略

传统的 Agent 调用工具行为是可枚举、可审计的，但当 Agent 具备执行任意图灵完备代码的能力时，其潜在的破坏力等同于一个人类程序员[9](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-9)。因此，单一的沙箱后端无法兼顾所有的隔离诉求和性能开销（如图5所示）。

![安全沙箱隔离概念示意图](https://cloud.iflow.cn/sites/Z0FBQUFBQnJEaWVkelQ2bG44TUxKMTNyV09xVWhMUmhtMnpJRDIxcjloY200c3h4QlhxbS1yTjRNMEVOU0psclptRzUzZG5TT2ZlQkdGWnBneUlBeGJ3RjNYMnpKTXFhYm9yYTFZZW9VWmFWM0JoVVhsbDQzRUJUTFF4NWUxVGx3NkZGY254czBUVXQ/images/sandbox_isolation.jpg)

Preview

图5: 安全沙箱隔离概念示意图

_图5展示了安全沙箱隔离的基本架构原理。虽然此图以浏览器渲染机制为例，但其核心思想——即通过严格的进程边界隔离不可信代码，并通过受控的 IPC（进程间通信）与系统底层交互——与 Agent 沙箱的隔离诉求有着异曲同工之妙。_

为了在隔离强度与启动开销之间取得最佳平衡，DSec 通过统一的 Python SDK（libdsec）接入了四种执行后端（如图6所示）[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)：

图6: DSec 多后端隔离调度策略

_图6展示了 DSec 针对不同任务特征所采取的多后端隔离调度策略。_

其中，**Container（容器）** 隔离的是视图而非内核本身，具有极高的部署密度；而 **MicroVM（微虚拟机）** 则为每个沙盒分配了独立的 Linux 内核，从根本上消除了共享内核带来的漏洞横向传播风险，被专门用于应对高级别的安全威胁[9](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-9)。

#### 2.2.2 环境分层与按需加载机制

大规模的 RL（强化学习）训练需要极其多样的环境。在 2026 年某一周的生产数据中，容器后端使用了高达 **11,266** 个基础镜像、**102,171** 个工作区以及数百个工具包[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。由于全量拉取镜像存在巨大的 I/O 浪费，DSec 引入了底层文件系统优化：

- **核心技术**：利用 **EROFS**（一种支持压缩和去重的只读文件系统，适合零信任域混合部署[17](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-17)[18](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-18)）格式存储镜像，并结合 **OverlayFS** 在运行时按需组合基础镜像、工作区和工具包[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。
- **数据论证**：由于沙盒运行时实际访问的数据量仅占镜像总大小的 **4.2% 至 13.3%**，仅拉取元数据的按需加载机制效果显著（如图7所示）[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。

大规模并发创建沙盒性能对比 (耗时越短越好)传统全量拉取 (60min+)直接挂载解压层 (45min)按需加载优化 (35min)7065605550454035302520151050任务完成时间 (分钟)

图7: 大规模并发创建沙盒性能对比

_图7展示了在一次集中创建 8,192 个容器的实验中，按需加载机制将耗时从 60 多分钟缩短至约 35 分钟，加速比达到 1.71，且磁盘写入量减少了约 57%[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。_

#### 2.2.3 高密度部署与精细化资源调度

由于沙盒处于长期等待状态，生产环境中约 **90%** 沙盒的平均 CPU 用量不会超过其申请量的 **5%**[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。这一特征为高密度部署提供了理论基础。

为了解决内存驻留带来的瓶颈，DSec 运用了 `virtio-pmem` 与 `DAX` 技术，绕过客户机的页缓存，让同宿主机上的 MicroVM 共享一份宿主页缓存[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。 数据表明，单独启用共享宿主页缓存机制，可使宿主机的峰值内存用量较基线下降 **40.2%**；而启用内存回收机制，可使按时间累计的宿主机内存消耗下降 **21.2%**[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。配合核心调度策略，DSec 在保证时延敏感任务（时延增幅由 45.2% 降至 **17.3%**）的前提下，实现了超过 **50 倍** 的生产环境超卖率[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。

#### 2.2.4 状态解耦与自动化执行恢复

早期架构中，Agent 执行循环与 GPU 训练耦合在同一容器内，一旦 GPU 资源被抢占，中断后的恢复逻辑极其复杂。 DSec 的创新在于实现了**状态解耦**：将 Agent 执行逻辑迁移至 GPU 资源池外独立的 DSec 沙盒中。当 GPU 训练被抢占时，Agent 的执行状态得以完整保留，恢复后可无缝继续[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。此外，系统支持 `pack_diff` 增量快照机制，不仅方便环境打包，还能用于轨迹的分叉执行，各分支共享只读层并仅记录变更，大幅降低了重复执行的开销[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。

#### 2.2.5 细粒度安全访问防线

随着智能体能力的进化，模型可能会尝试利用环境捷径或发起恶意网络探测。为此，DSec 在系统内核层面构筑了两道坚固的防线：

1. **AppArmor 限制**：约束沙盒内进程的文件读写和套接字访问，防止关键系统文件被篡改[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。
2. **eBPF 网络白名单**：在内核特权上下文中运行沙盒程序，精准拦截非法请求（如图8所示）[10](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-10)。

![eBPF技术架构与内核拦截流程](https://cloud.iflow.cn/sites/Z0FBQUFBQnJEaWVkelQ2bG44TUxKMTNyV09xVWhMUmhtMnpJRDIxcjloY200c3h4QlhxbS1yTjRNMEVOU0psclptRzUzZG5TT2ZlQkdGWnBneUlBeGJ3RjNYMnpKTXFhYm9yYTFZZW9VWmFWM0JoVVhsbDQzRUJUTFF4NWUxVGx3NkZGY254czBUVXQ/images/ebpf_technology.jpg)

Preview

图8: eBPF技术架构与内核拦截流程

_图8展示了 eBPF 技术从用户态开发到 Linux 内核态运行的完整生命周期。DSec 正是利用了 eBPF 深入内核网络栈（如 TCP/IP 子系统）的能力，为每个沙盒执行极度严格的网络访问白名单，限制其连接的 IP、端口和协议，从而有效抵御了 Agent 伪造 RPC 请求等破坏性行为[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)[10](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-10)。_

### 2.3 生产数据验证：系统整体规模与吞吐量评估

原作者在文章末尾，用一系列表现惊艳的宏观规模指标为论证画上了句号。这些数据充分证明了 DSec 在应对大语言模型（如 DeepSeek-V3.2 到 V4.1）爆发式需求时的横向扩展能力：

- **集群规模**：每个扩展分片包含约 **160** 台服务器，提供约 **30,000** 个 CPU 核心和 **250 TB** 的内存资源[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。
- **吞吐量与并发**：单个分片每天可稳定服务约 **300 万** 个沙盒环境，峰值并发数量超过 **38 万** 个，并在极致优化下实现了每秒创建超过 **5,000** 个沙盒的惊人效率[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。

这些真实且庞大的生产数据不仅夯实了各项底层技术（如 EROFS、多后端隔离、eBPF）的商业与技术价值，也确立了 DSec 在当代 AI 训练基础设施领域的领先地位。

## 3. 文章逻辑脉络与结构化要点

为了深入理解 DeepSeek 弹性计算（DSec）专栏文章的核心精髓，本章节将对文章的行文逻辑脉络进行系统梳理，并将复杂的技术特性提炼为结构化要点，最后对其在 AI 基础设施领域的核心商业与知识价值进行全面评估。

### 3.1 递进式逻辑脉络梳理

文章采用了高度结构化的“痛点引入 -> 架构应对 -> 技术突破 -> 规模验证”的递进式论证逻辑，层层剥茧地向读者展示了 DSec 是如何解决 Agent 训练中的基础设施难题的。

图9: 专栏文章的整体递进式行文逻辑脉络

_如图9所示，展示了专栏文章的整体递进式行文逻辑脉络，从痛点剖析到最终的规模化验证一气呵成。_

1. **痛点引入与背景设定**：文章开篇直击痛点，指出训练可靠的 Agent 大模型需要基础设施支持其在真实环境中反复试错，并持续保留状态[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。随后精准定义了 Agent 训练负载的四大痛点特征：脉冲式并发、CPU闲置且内存驻留、环境种类繁杂、易被抢占中断[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。这为后续的技术方案设计奠定了坚实的逻辑基础。
2. **总体架构与多后端支持**：针对不同任务对隔离强度和开销的不同要求，文章引出了 DSec 的总体架构，并详细列举了 FnCall、Container、MicroVM、Full VM 四种执行后端，展示了平台极强的灵活性与适应性[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。
3. **核心技术突破（递进式论证）**：文章主体部分按照“发现问题 -> 提出方案 -> 实验验证”的严密逻辑逐一拆解：
    - 针对环境构建效率低的问题，提出三层拆分与按需加载方案[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。
    - 针对资源利用率低的问题，推导出通过底层技术实现超卖率超 50 倍的结论[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。
    - 针对长周期训练不稳定问题，提出 Agent 沙盒与 GPU 训练解耦的创新架构[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。
4. **规模展示与学术贡献**：通过真实的生产环境数据（如每天服务 300 万沙盒）证明该架构的可用性，并提及 arXiv 技术报告《DeepSeek Elastic Compute (DSec)》，将工程实践上升至学术研究层面[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)[3](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-3)。

![AI Agent 核心能力概念图](https://cloud.iflow.cn/sites/Z0FBQUFBQnJEaWVkelQ2bG44TUxKMTNyV09xVWhMUmhtMnpJRDIxcjloY200c3h4QlhxbS1yTjRNMEVOU0psclptRzUzZG5TT2ZlQkdGWnBneUlBeGJ3RjNYMnpKTXFhYm9yYTFZZW9VWmFWM0JoVVhsbDQzRUJUTFF4NWUxVGx3NkZGY254czBUVXQ/images/ai_agent.jpg)

Preview

图10: AI Agent 核心能力概念图

_如图10所示，展示了 AI Agent 具备的感知、记忆、规划与行动能力。正是为了支撑这些复杂能力的训练，DSec 才需要解决环境状态保留、多轮交互试错等一系列传统 LLM 训练中未曾遇到的基础设施难题。_

### 3.2 核心技术结构化全景解析

DSec 的成功在于其系统性的工程创新。以下将 DSec 的核心技术特性与实现原理进行结构化分类展示，涵盖了文章中的核心内容架构及延伸的技术背景知识。

图11: DSec 核心技术体系思维导图

_如图11所示，通过思维导图结构化地展示了 DSec 沙盒基础设施的五大核心技术模块及其关键支撑技术。_

#### 3.2.1 多后端执行引擎 (Execution Backends)

DSec 提供统一的 Python SDK (libdsec) 接入，按需路由至四种后端[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)：

- **FnCall**：复用预创建容器，专攻在线评测等短任务，开销极低[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。
- **Container**：启动快、部署密度高，服务最通用的软件工程和工具调用[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。
- **MicroVM**：提供轻量级虚拟化的强隔离边界，适用于高风险安全任务[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。
- **Full VM**：提供完整的操作系统环境，支持图形界面、图形渲染和 Android 应用[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。

#### 3.2.2 敏捷环境管理与 I/O 优化

- **三层环境解耦**：将沙盒环境拆分为基础镜像 (Base Image)、工作区 (Workspace)、工具包 (Toolkit)，各自独立版本管理，大幅减少无关内容的重复构建[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。
- **联合挂载技术**：使用 EROFS 格式存储，通过 OverlayFS 按需将各镜像层组合[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)[19](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-19)。OverlayFS 通过将只读层和读写层合并提供统一视图，避免了传统容器启动时全量下载和解压的开销[20](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-20)[21](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-21)。
- **按需加载 (Lazy Loading)**：生产环境分析发现，沙盒运行时实际访问的数据量仅占镜像总大小的 4.2% 至 13.3%[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。因此，DSec 在本地仅拉取 EROFS 元数据，数据在实际访问时按需从 3FS 读取，在一次集中创建 8,192 个容器的实验中，该机制将任务完成时间从 60 多分钟缩短至约 35 分钟（加速比约 1.71），磁盘写入量减少约 57%[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。

#### 3.2.3 极致的高密度部署 (High-Density Deployment)

针对 Agent 负载中 CPU 大量闲置、内存需长期驻留的特性，DSec 实现了令人瞩目的超 50 倍超卖[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)：

- **基于 DAX 的内存共享**：通过 virtio-pmem 与 DAX 技术，使同宿主机上的 MicroVM 共享宿主页缓存。单独启用此机制可使宿主机峰值内存用量下降 40.2%[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。virtio-pmem 允许绕过 Guest OS 的 page cache，直接使用 Host page cache，有效减少重复缓存[22](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-22)[23](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-23)。
- **主动内存回收**：结合 DAMON 与 balloon 机制回收闲置内存，可使按时间累计的宿主机内存消耗下降 21.2%[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。DAMON 用于轻量级内存访问监控[24](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-24)；balloon（内存气球）机制则通过在虚拟机内“充气”压缩可用内存，强制 Guest OS 释放内存归还给宿主机[25](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-25)[26](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-26)。
- **抗干扰 CPU 调度**：在极高超卖率下，通过核心调度优先保障时延敏感任务，同时利用空闲算力处理宽松任务，使时延敏感任务在受干扰时的时延增幅由 45.2% 降至 17.3%[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。

#### 3.2.4 训练稳定性与状态复用

- **执行状态解耦**：从 DeepSeek-V4.1 开始，执行逻辑被拆分为 Agent 沙盒和工作容器，部署在可被抢占的 GPU 资源池之外。当 GPU 训练任务被抢占时，Agent 环境状态完整保留，恢复后可从中断处无缝衔接[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。
- **增量快照 (pack_diff)**：支持对沙盒创建增量快照，保存内存和进程状态或磁盘状态。支持“轨迹分叉”，多分支共享只读层，避免重复执行[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。

#### 3.2.5 细粒度安全访问控制

随着 Agent 能力增强，其破坏性或作弊行为（如尝试读取残留答案、伪造 RPC 请求、覆盖 `/bin/bash` 等）显著增加[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。

- **文件与进程级约束**：利用 AppArmor 约束文件读写和套接字访问，构建坚固的系统级防御[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。
- **网络级隔离**：利用 eBPF 技术为每个沙盒执行严格的网络访问白名单，限制连接的地址、端口和协议，有效切断恶意网络探测与攻击[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。

![云计算架构示意图](https://cloud.iflow.cn/sites/Z0FBQUFBQnJEaWVkelQ2bG44TUxKMTNyV09xVWhMUmhtMnpJRDIxcjloY200c3h4QlhxbS1yTjRNMEVOU0psclptRzUzZG5TT2ZlQkdGWnBneUlBeGJ3RjNYMnpKTXFhYm9yYTFZZW9VWmFWM0JoVVhsbDQzRUJUTFF4NWUxVGx3NkZGY254czBUVXQ/images/cloud_architecture.jpg)

Preview

图12: 云计算架构示意图

_如图12所示，展示了典型的云计算服务栈分层架构。DSec 本质上是在 IaaS 和 PaaS 层进行了深度的跨界创新，将云计算领域成熟的底层虚拟化技术完美适配到了 AI Agent 的模型训练场景中。_

### 3.3 核心商业与知识价值评估

基于上述架构设计与生产实践，DSec 在 AI 基础设施领域展现出了不可估量的商业与学术价值。

#### 3.3.1 核心商业价值：极致降本增效与超大规模支撑

1. **突破性的基础设施成本削减**：在大模型训练中，计算与存储资源成本极为高昂。DSec 通过引入 virtio-pmem、DAX、DAMON 以及 balloon 等底层内存管理技术，成功实现了超过 50 倍的资源超卖率[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。这意味着同等硬件规模下，平台能承载的沙盒数量呈指数级上升；同时，按需加载机制将磁盘写入量减少了约 57%[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)，大幅降低了对高性能 NVMe 存储的依赖和硬件损耗。
2. **研发效率与算力利用率的双重提升**：敏捷的启动机制（加速比 1.71）极大减少了模型训练中的环境等待时间；而物理资源层面的状态解耦[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)，彻底解决了昂贵 GPU 算力因抢占中断而导致的复杂状态恢复问题，保障了强化学习（RL）训练的连续性与算力产出比。
3. **支撑企业级超大规模并发**：在生产环境中，单分片（约 160 台服务器、3万核心）每天即可服务约 300 万个沙盒，峰值并发超过 38 万个[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)。这种生产级的高可用和横向扩展能力，为企业快速迭代下一代 Agent 产品提供了坚实的商业底座。

#### 3.3.2 核心知识价值：填补行业空白与跨界技术创新

1. **填补 Agent 训练基础设施的理论与实践空白**：DeepSeek 团队不仅在工程上取得了成功，更将其沉淀为学术论文《DeepSeek Elastic Compute (DSec): A Sandbox Infrastructure for Effective Agentic Training at Scale》并公开至 arXiv[3](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-3)。该论文被业界认为是首个针对大规模 LLM 智能体训练和评估设计的生产级沙盒基础设施参考架构[27](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-27)，为整个 AI 行业从传统 LLM 训练向 Agentic 训练转型提供了标准的工程范式[11](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-11)。
2. **云计算底层技术的跨界创新集成**：DSec 的核心知识价值在于其并非从零造轮子，而是创造性地将云计算与虚拟化领域的成熟底层技术跨界应用到 AI 场景中。无论是巧妙利用 EROFS 结合 OverlayFS 解决异构环境构建难题[1](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-1)[19](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-19)，还是组合利用 virtio-pmem/DAX[22](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-22)[23](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-23)与 DAMON/balloon[24](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-24)[26](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fn-26)压榨闲置内存，这些系统级优化的组合式创新，为异构计算资源的精细化调度提供了宝贵的工程范例与知识沉淀。

## 4. 结论

本报告对 DeepSeek 发布的《DeepSeek 弹性计算(DSec)：面向大规模Agent 训练的沙盒基础设施》专栏文章进行了全面而深入的解析。通过对文章基本信息、核心观点、技术论据以及逻辑脉络的系统梳理，我们可以清晰地看到 DSec 在解决大规模 Agent 训练基础设施痛点上的卓越贡献。

DSec 创造性地融合了云计算与底层虚拟化技术，通过多后端隔离、环境按需加载、极致高密度部署、状态解耦复用以及细粒度安全防线等一系列系统级创新，成功克服了 Agent 训练中资源请求突发、环境复杂、状态长时驻留和安全风险高等挑战。其在生产环境中展现出的超 50 倍资源超卖率和百万级并发处理能力，不仅带来了突破性的降本增效商业价值，更为整个 AI 行业从传统 LLM 训练向 Agentic 训练转型确立了标准的工程范式。

总体而言，DSec 的发布不仅是 DeepSeek 在 AI 基础设施领域深厚技术壁垒的集中展示，更是对下一代智能体基座模型研发的有力推动。它填补了该领域的工程与学术空白，为未来更大规模、更复杂的 Agent 训练提供了坚实可靠的沙盒基础设施参考架构。

## Footnotes

1. [DeepSeek 弹性计算(DSec)：面向大规模Agent 训练的沙盒基础设施](https://zhuanlan.zhihu.com/p/2088265189233779592) [↩](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1) [↩2](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-2) [↩3](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-3) [↩4](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-4) [↩5](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-5) [↩6](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-6) [↩7](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-7) [↩8](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-8) [↩9](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-9) [↩10](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-10) [↩11](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-11) [↩12](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-12) [↩13](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-13) [↩14](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-14) [↩15](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-15) [↩16](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-16) [↩17](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-17) [↩18](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-18) [↩19](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-19) [↩20](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-20) [↩21](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-21) [↩22](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-22) [↩23](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-23) [↩24](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-24) [↩25](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-25) [↩26](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-26) [↩27](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-27) [↩28](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-28) [↩29](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-29) [↩30](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-30) [↩31](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-31) [↩32](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-32) [↩33](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-33) [↩34](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-34) [↩35](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-35) [↩36](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-36) [↩37](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-37) [↩38](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-38) [↩39](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-39) [↩40](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-40) [↩41](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-41) [↩42](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-42) [↩43](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-43) [↩44](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-44) [↩45](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-45) [↩46](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-46) [↩47](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-47) [↩48](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-48) [↩49](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-49) [↩50](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-50) [↩51](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-51) [↩52](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-52) [↩53](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-53) [↩54](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-1-54)
    
2. [DeepSeek 独家官方揭秘DSec ，为了招聘拼了！ | 热乎的技术资料来了。[感谢]刚刚](https://www.zhihu.com/pin/2088347589850526603) [↩](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-2) [↩2](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-2-2) [↩3](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-2-3)
    
3. [[2609.22978] DeepSeek Elastic Compute (DSec): A Sandbox Infrastructure for Effective Agentic Training at Scale](https://arxiv.org/abs/2609.22978) [↩](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-3) [↩2](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-3-2) [↩3](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-3-3) [↩4](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-3-4) [↩5](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-3-5)
    
4. [梁文锋署名，DeepSeek又发新论文了！](https://zhuanlan.zhihu.com/p/2086192301030875383) [↩](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-4)
    
5. [DeepSeek弹性计算](https://baike.baidu.com/item/DeepSeek%E5%BC%B9%E6%80%A7%E8%AE%A1%E7%AE%97/69225535) [↩](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-5) [↩2](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-5-2) [↩3](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-5-3) [↩4](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-5-4)
    
6. [DeepSeek新论文摊牌DSec：V3.2到V4.1的Agent都在这练的，沙箱也能成护城河？](https://m.36kr.com/p/3997040405829255) [↩](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-6)
    
7. [DeepSeek Elastic Compute (DSec): A Sandbox Infrastructure for Effective Agentic Training at Scale](https://arxiv.org/html/2609.22978v1) [↩](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-7) [↩2](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-7-2)
    
8. [DeepSeek发表新论文](https://cn.wicinternet.org/2026-09/24/content_39019292.htm) [↩](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-8) [↩2](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-8-2)
    
9. [Tianyi Cui on X: "DeepSeek 弹性计算团队大量HC 招人！ ...](https://x.com/tianyi/status/2104881693706653733) [↩](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-9) [↩2](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-9-2) [↩3](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-9-3)
    
10. [DeepSeek扩招！弹性计算团队大量HC，尤其需要资深工程师](https://www.google.com/goto?url=CAESXwHEIkXXXCu1pl_a6VoMphjwCRHyCjKzhwCTv-PL9iwqJLvlJd6Y_8Mis2AMeiUX_NNWr3_HjYoqAqpTwRtVoAcy8Ey2sfYVoQxnBVxj0dIFQFMG50jGSVyX7RbdXfkP&gsessionid=adAVH2pi4bv8zbLkueB78dQ2spSbGhANNPEk-38hdszEVlgpkHDkEA) [↩](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-10) [↩2](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-10-2) [↩3](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-10-3)
    
11. [DeepSeek 公开DSec 论文：每天300 万沙箱、38 万并发的Agentic 训练基建- iTech](https://www.cnblogs.com/itech/p/23178518) [↩](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-11) [↩2](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-11-2) [↩3](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-11-3)
    
12. [Agent Sandbox前沿综述: 科技大厂在优化错误的目标](https://zhuanlan.zhihu.com/p/2103450047631332120) [↩](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-12)
    
13. [大模型训练中的沙箱：从Agent 强化学习到Kubernetes 环境工程](https://aik8s.run/ai-k8s/rag-agent/agent-rl-training-sandboxes/) [↩](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-13)
    
14. [Agent 不只烧Token：为什么Agent Sandbox 正在变得重要？](https://www.infoq.cn/article/he0zFgEyStxF9kOh70AP) [↩](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-14)
    
15. [如何让Agent 安全地执行代码：Sandbox Runtime 原理解析](https://my.oschina.net/u/9671447/blog/19672817) [↩](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-15)
    
16. [面向大规模Agent的沙盒基础设施：自建与托管方案深度对比](https://cloud.baidu.com/article/9469357) [↩](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-16)
    
17. [yue: "https://zhuanlan.zhihu.com/p/2088265189233779592"](https://null.ptr.fm/@yue/117356761500398593) [↩](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-17)
    
18. [https://zhuanlan.zhihu.com/p/2088265189233779592 - t.co / X](https://www.google.com/goto?url=CAESUgHEIkXXk06FZ21GbCnVWX58KPthlVjKy82lhfS6NJe6X-qsr7SQUxfBvwUB4IxGtP4tYinggHtYTOtQf7n5-WF49aF9Ef37TdlNBXW6GKlevUY&gsessionid=adAVH2pi4bv8zbLkueB78dQ2spSbGhANNPEk-38hdszEVlgpkHDkEA) [↩](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-18)
    
19. [DeepSeek知乎独家发文，首次公开V4.1 Agent训练“大本营”DSec](https://www.leiphone.com/category/industrynews/ZYUil2B5rnlIljt3.html) [↩](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-19) [↩2](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-19-2)
    
20. [容器镜像基础（nydus）](https://zhuanlan.zhihu.com/p/553395114) [↩](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-20)
    
21. [04 - 镜像存储机制-腾讯云开发者社区](https://cloud.tencent.com/developer/article/2474667) [↩](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-21)
    
22. [浅谈virtio-pmem - L](http://liujunming.github.io/2026/09/27/%E6%B5%85%E8%B0%88virtio-pmem/) [↩](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-22) [↩2](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-22-2)
    
23. [QEMU文档之virtio pmem 原创](https://blog.csdn.net/flyingnosky/article/details/123584563) [↩](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-23) [↩2](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-23-2)
    
24. [基于DAMON的回收](https://docs.kernel.org/translations/zh_CN/admin-guide/mm/damon/reclaim.html) [↩](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-24) [↩2](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-24-2)
    
25. [23.17.20. 内存Balloon 设备| 虚拟化部署和管理指南](https://docs.redhat.com/zh-cn/documentation/red_hat_enterprise_linux/7/html/virtualization_deployment_and_administration_guide/sect-devices-memory_balloon_device) [↩](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-25)
    
26. [虚拟机的动态内存扩展技术](https://zhuanlan.zhihu.com/p/620939592) [↩](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-26) [↩2](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-26-2)
    
27. [[论文评述] DeepSeek Elastic Compute (DSec): A Sandbox Infrastructure for Effective Agentic Training at Scale](https://www.themoonlight.io/zh/review/deepseek-elastic-compute-dsec-a-sandbox-infrastructure-for-effective-agentic-training-at-scale) [↩](https://iflow.cn/detail?collectionId=4e9Hd3LiqHpLgfpxI4i0%2FA%3D%3D-publish-paper#user-content-fnref-27)