原文： https://zhuanlan.zhihu.com/p/2058051944183289620?utm_medium=openapi_platform&utm_source=cf621feb3f2d


> **摘要**：[混合专家](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E6%B7%B7%E5%90%88%E4%B8%93%E5%AE%B6&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLmt7flkIjkuJPlrrYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.0Vex174hkQv-lwqYDW2919qisuxAo32LL24ZQyuHIZk&zhida_source=entity)（Mixture of Experts, MoE）架构以[稀疏激活机制](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E7%A8%80%E7%96%8F%E6%BF%80%E6%B4%BB%E6%9C%BA%E5%88%B6&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLnqIDnlo_mv4DmtLvmnLrliLYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.U4wVtkDXLbQ34R6cLLpXLFYyyvUMVcIU9OpxpuRdRRQ&zhida_source=entity)实现了大模型推理成本的[指数级](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E6%8C%87%E6%95%B0%E7%BA%A7&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLmjIfmlbDnuqciLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.riWgy9Xuut5uWmu7RrFUHiOO1Hi4tyYqtHnocngL7x0&zhida_source=entity)下降，却也在长程一致性、路由稳定性与硬件效率上付出了结构性代价。本文基于 DeepSeek、[Claude](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=Claude&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiJDbGF1ZGUiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.suqJW__5KkAsbqn7JNaPo_E4yfnGhtaIUQSqbqAmfoE&zhida_source=entity)、GPT-4 等主流模型的工程实践，系统梳理 MoE 的运行原理、核心优势、深层缺陷、优化路径，以及在当前硬件约束下的商业权衡与未来演进方向。

---

### 首先请允许我叠个甲：

本文是从Deepseek的公开论文和资料获得的知识，**我并没有去自己部署和运行Deepseek大模型；也不代表目前的DeepSeek大模型是实际如此运行的。**

  
并且，MoE虽然有各种问题，但请大家一定要认识到到这是我国在受到美国的[出口管制](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E5%87%BA%E5%8F%A3%E7%AE%A1%E5%88%B6&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLlh7rlj6PnrqHliLYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.RPUd8YvJCfF8iV6BXOU4tXYvWZ7daoyWLM0ZzTFomCo&zhida_source=entity)下，

**算力、内存极度受限下的举措**

我只是探讨MoE的实现上的问题以及以后的优化，改进方向，对于能够拿出MoE这样的方案的DeepSeek，唯有敬意。

希望我国的[国产化](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E5%9B%BD%E4%BA%A7%E5%8C%96&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLlm73kuqfljJYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.xXLNztulGzPYbCy7X3ysFIbbO0xpuNHkFMyqBVM248g&zhida_source=entity)替代之路顺畅，完全的国产化将全部解决目前的问题，这一天不会很远。

---

### 1.1 基本架构：稀疏激活的核心机制

混合专家（MoE）架构的本质，是用**条件计算**替代传统 [Transformer](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=Transformer&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiJUcmFuc2Zvcm1lciIsInpoaWRhX3NvdXJjZSI6ImVudGl0eSIsImNvbnRlbnRfaWQiOjI3ODUzNjcyOCwiY29udGVudF90eXBlIjoiQXJ0aWNsZSIsIm1hdGNoX29yZGVyIjoxLCJ6ZF90b2tlbiI6bnVsbH0.uUw4NYsCV_7dL8_P_Uq6HXu1jSYfbRZZXWMGCO0VK0I&zhida_source=entity) 的**全量计算**。在标准 Dense（稠密）模型中，每一个输入 Token 都会激活网络中的全部参数——如同一位全科天才在阅读时调动整个大脑。而在 MoE 中，模型被划分为数十甚至数百个”专家”（Expert），每个专家通常是独立的 [Feed-Forward Network](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=Feed-Forward+Network&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiJGZWVkLUZvcndhcmQgTmV0d29yayIsInpoaWRhX3NvdXJjZSI6ImVudGl0eSIsImNvbnRlbnRfaWQiOjI3ODUzNjcyOCwiY29udGVudF90eXBlIjoiQXJ0aWNsZSIsIm1hdGNoX29yZGVyIjoxLCJ6ZF90b2tlbiI6bnVsbH0.ZIoHHn2CsQafTOstWKMp9XVj-5uy3qkF2dbyb5cc4MA&zhida_source=entity)（FFN）层。

[门控网络](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E9%97%A8%E6%8E%A7%E7%BD%91%E7%BB%9C&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLpl6jmjqfnvZHnu5wiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.lfEICPio6-lXd4yiBE4JfOXusnwDcBLiFjT8w3GxLA4&zhida_source=entity)（Gating Network / Router）是 MoE 的”调度中心”。对于每一个输入 Token，路由器会计算其与各专家的”亲和力”分数（Logits），通过 Softmax 或 Sigmoid 函数转化为[概率分布](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E6%A6%82%E7%8E%87%E5%88%86%E5%B8%83&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLmpoLnjofliIbluIMiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.e6NF_o-vEU6x6S9NbKV7n9d-aDmtoxyOEA8FsB4uqKA&zhida_source=entity)，然后选择 Top-K 个专家进行激活。以 DeepSeek-V3/V4 为例，其总参数量达 671B，但每次推理仅激活约 37B 参数，[稀疏度](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E7%A8%80%E7%96%8F%E5%BA%A6&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLnqIDnlo_luqYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.rCqGUw20T9rizhDQTSzMte8-6aHES7bBi5MfD6YdEic&zhida_source=entity)超过 90%。这种”按需调用”的机制，使得 MoE 在理论上能够以远低于 Dense 模型的[计算成本](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E8%AE%A1%E7%AE%97%E6%88%90%E6%9C%AC&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLorqHnrpfmiJDmnKwiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9._5VTpDzbNawXuK7XSz5_vfJSjvDnmpR52jJioLs8xX0&zhida_source=entity)，达到相近甚至更高的表达能力。

### 1.2 与 Dense 模型的本质差异

Dense 模型（如 Claude Sonnet、早期 GPT-4）的推理过程是**全局连续的**：每个 Token 的计算都浸润在全体[神经元](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E7%A5%9E%E7%BB%8F%E5%85%83&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLnpZ7nu4_lhYMiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.oEkGejTuGa9VeHLCG7ZCPiTydqrkPF0T1fZkcqdUBLk&zhida_source=entity)的权重偏置之中，前序步骤的隐式状态以[浮点数向量](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E6%B5%AE%E7%82%B9%E6%95%B0%E5%90%91%E9%87%8F&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLmta7ngrnmlbDlkJHph48iLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.fNILc497tdrsV6Nwp_i7RDgjY01MDQIQH5Vff8xxyTE&zhida_source=entity)形式持续存在于全局计算流中。这种”全脑同步发光”的特性，赋予了 Dense 模型极强的长程依赖捕捉能力和逻辑一致性。

MoE 则是**局部离散**的：专家 A 处理完”设 X=5”后，传给专家 B 的只能是显式的文字输出”X=5”，而非专家 A 内部的完整激活状态。专家之间没有”突触直连”，仅靠 Token 文字作为”病历本”传话。这种架构在短文本（500 字以内）中能凭借局部爆发力碾压 Dense，但一旦超过 5000 字，专家切换的累积损耗会导致有效召回率断崖式下跌。

### 1.3 路由决策的微观机制

路由器的决策发生在每一个 Token 的推理步骤中。具体流程为：

1. **嵌入映射**：输入 Token 经过 Embedding 层转换为[高维向量](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E9%AB%98%E7%BB%B4%E5%90%91%E9%87%8F&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLpq5jnu7TlkJHph48iLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.sMFW5mUHrkk0MyqLo4-N2wY8GvV2ETu1VpQwLgc74pg&zhida_source=entity)；
2. **分数计算**：路由器（通常是一个简单的[线性层](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E7%BA%BF%E6%80%A7%E5%B1%82&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLnur_mgKflsYIiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.glzS8u_ZWU5UQUvJPKYmvu_84icRbH5D5kXPbOkiooc&zhida_source=entity)）输出每个专家的 Logit 值；
3. **概率[归一化](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E5%BD%92%E4%B8%80%E5%8C%96&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLlvZLkuIDljJYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.zRJmeyST5qYaaMAEEzyr_X81kv4CqcIUmOnti7Ojf9w&zhida_source=entity)**：通过 Softmax 将 Logits 转为概率分布；
4. **专家选择**：根据概率选择 Top-K 专家（如 Top-2）；
5. **[加权聚合](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E5%8A%A0%E6%9D%83%E8%81%9A%E5%90%88&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLliqDmnYPogZrlkIgiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.6j5p56F9-6paFpI3S_PTd5kI6eJ0cl1fVNjA7QpezFo&zhida_source=entity)**：被选专家的输出按路由权重加权求和，作为该层的最终输出。

这一机制在短文本中运行流畅，但在长上下文或复杂思维链中，路由概率的微小扰动会被放大，引发连锁反应。

---

## 二、MoE 的优势：效率与局部爆发力的双重红利

### 2.1 计算成本的指数级下降

MoE 最核心的优势在于**以稀疏性换取效率**。DeepSeek 每次推理仅激活 37B 参数，而 Claude 等 Dense 模型需激活全部参数（数百 B 级别）。这意味着在同等硬件条件下，MoE 模型的推理吞吐量可提升数倍，API 成本可降至 Dense 模型的十分之一甚至更低。对于需要大规模部署的应用场景（如搜索、推荐、代码补全），这种成本优势是决定性的。

### 2.2 局部任务的极致爆发力

由于每个专家可以针对特定类型的数据或任务进行特化训练，MoE 在**单步高难度计算**中表现突出。例如，解一道奥数题、写一个[算法函数](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E7%AE%97%E6%B3%95%E5%87%BD%E6%95%B0&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLnrpfms5Xlh73mlbAiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.EQPI-IRH4VuZLyDS3fPF-_fdb5cY7Mcffr0yKyn5zOk&zhida_source=entity)、完成一次代码片段的局部优化——这些任务逻辑链明确、语义空间集中，恰好落在单一专家的”舒适区”内。DeepSeek 在代码生成和[数学推理](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E6%95%B0%E5%AD%A6%E6%8E%A8%E7%90%86&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLmlbDlrabmjqjnkIYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.ddJSViX57N1wMKvJtsX-cNyoAk3LZXj9Hw9m0h1DYnw&zhida_source=entity)上的强劲表现，正是源于这种”局部专家爆发力”。

### 2.3 超长上下文的技术支撑：[MLA](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=MLA&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiJNTEEiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.uY6OQgNYhqPkCb4flgoBT2WLwOlRh3kOPGEgoN-5IBE&zhida_source=entity)

MoE 模型敢于宣称支持百万级上下文，其底气并非来自 MoE 本身，而是来自**MLA（[Multi-head Latent Attention](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=Multi-head+Latent+Attention&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiJNdWx0aS1oZWFkIExhdGVudCBBdHRlbnRpb24iLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.kfV0V-VGMIIU6NdTsStFQVDREtwnc80LSb_65F4vkZk&zhida_source=entity)，多头潜在注意力）**技术。传统 Dense 模型的 KV Cache 是显存吞金兽，随着上下文长度呈平方级增长。DeepSeek 通过 MLA 将 KV Cache 压缩了 **93.3%**，实现了显存占用的”[降维打击](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E9%99%8D%E7%BB%B4%E6%89%93%E5%87%BB&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLpmY3nu7TmiZPlh7siLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.DutY2l-7RLVXEaNKGOaoGknHOWL48mqHdY_kqr2BZFE&zhida_source=entity)”。

这意味着：你让 Claude 读一本百万字小说，显存可能直接爆炸；而 DeepSeek 能”读得进去”——虽然读得”碎片化”（MoE 的锅），但至少不会因为[显存](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=4&q=%E6%98%BE%E5%AD%98&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLmmL7lrZgiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6NCwiemRfdG9rZW4iOm51bGx9.M5W8dbc_Mr4O4TS_R8jigS2AmJmTpYJ80recbl3S4ZA&zhida_source=entity)瓶颈而崩溃。这是工程上的”舍车保帅”：牺牲一点逻辑连贯性，换取普通开发者根本用不起的超长上下文能力。

---

## 三、MoE 的结构性缺陷：长程一致性的三重断崖

MoE 的劣势并非工程瑕疵，而是**架构层面的结构性代价**。在长文本、多任务、复杂思维链场景下，MoE 面临三重致命挑战。这三重断崖并非独立存在，而是相互叠加、彼此放大，最终形成"长程一致性"的系统性崩塌。

---

### 3.1 第一重：路由漂移导致逻辑断崖

**机制：每个 Token 的"专家切换"都是一次思维重启**

MoE 的核心机制是"[路由门控](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E8%B7%AF%E7%94%B1%E9%97%A8%E6%8E%A7&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLot6_nlLHpl6jmjqciLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.0eU-S7YrIAFQ5K3ZxZ1-rMcXkLMf6KTEg8YjQDD2bT8&zhida_source=entity)"（Gating/Router）。对于每一个输入 Token，路由器会独立计算其与各专家的亲和力分数，然后选择 Top-K 个专家进行激活。这意味着：**[路由决策](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=2&q=%E8%B7%AF%E7%94%B1%E5%86%B3%E7%AD%96&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLot6_nlLHlhrPnrZYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MiwiemRfdG9rZW4iOm51bGx9.ydmzbI_dPvIkKH490O7HATZtHsRc9Yzt8WL8NwOE8SE&zhida_source=entity)是 Token 级别的、局部的、无状态的**。

在长文本中，主题的流动通常是渐变的。例如，一段从"19 世纪欧洲历史背景"过渡到"当时的[经济学](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E7%BB%8F%E6%B5%8E%E5%AD%A6&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLnu4_mtY7lraYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.6l0O7JFsrVB321lpyN69xTZyVxXdtYRMxUEN9GSV_Fk&zhida_source=entity)理论"的文本，对人类读者而言是一个平滑的认知过程。但在 MoE 中，前 1000 个 Token 可能主要激活"历史专家"（擅长处理时间、人物、事件），而第 1001 个 Token 因为出现了"[通货膨胀](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E9%80%9A%E8%B4%A7%E8%86%A8%E8%83%80&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLpgJrotKfohqjog4AiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.IKw4j-U-CcQ41XWxPakZ7OOjCEuAedXYACodeho-pKk&zhida_source=entity)"这个词，路由器瞬间将任务硬切给"数学/经济专家"。

**问题的核心在于：专家之间没有"思维状态的共享协议"。**

"历史专家"在处理前 1000 个 Token 时，形成了大量隐式的中间表征——比如对"当时社会动荡程度"的向量理解、对"各阶层利益关系"的潜在编码。这些隐式状态存在于"历史专家"的神经元激活模式中，**无法被打包、传递或继承**。当"经济专家"接管时，它只能看到上一个 Token 输出的显式文字（如"社会动荡导致[货币贬值](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E8%B4%A7%E5%B8%81%E8%B4%AC%E5%80%BC&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLotKfluIHotKzlgLwiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.akVOzf7v5uO-2DXmvukhT2oipfIjfJBGUURaquc60Hk&zhida_source=entity)"），而完全丢失了"历史专家"对"社会动荡"的深层语境理解。

这就好比一个[会诊](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E4%BC%9A%E8%AF%8A&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLkvJror4oiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.z4ZOA-Af6RYYt3byx420s03E8PFAPzXXzK78aOJ590k&zhida_source=entity)团队：[心内科医生](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E5%BF%83%E5%86%85%E7%A7%91%E5%8C%BB%E7%94%9F&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLlv4PlhoXnp5HljLvnlJ8iLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.W8xjjcUMZg_eITFYTbM8jgwNHXQSDdXf4h31ujWQ1EM&zhida_source=entity)看完病历后，对病人的"整体体质"有了直觉判断，但他能交给骨科医生的，只能是病历本上那几行文字。骨科医生看不到心内科医生的"直觉"，只能基于字面信息做决策。

**具体表现：**

- **写长篇小说时**：主角在第 1 章被设定为"敏感、内向的文科生"，写到第 50 章涉及一场科学辩论时，路由器切换至"科学专家"，主角突然变成了"冷静、理性的理科生口吻"，人物性格出现无解释的断裂。
- **代码分析时**：Agent 要求"先理解业务逻辑，再找出性能瓶颈，最后给出优化方案"。DS 在第一步"理解业务"时激活了"语义专家"，第二步"[性能分析](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E6%80%A7%E8%83%BD%E5%88%86%E6%9E%90&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLmgKfog73liIbmnpAiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.b4dqXE3t-7efIH9qJAL8lcL5UdXrRJXfQW6jiUbiZ_w&zhida_source=entity)"时切换至"系统专家"，但"系统专家"对业务逻辑的理解仅限于第一步输出的几行文字摘要，导致优化方案与业务需求脱节。
- **多轮对话时**：第 1 轮用户设定了"请用严谨的学术语气回答"，第 5 轮讨论到技术细节时，路由器切换至"技术专家"，语气突然变成口语化的"没问题，这个很简单"，因为"[技术专家](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=2&q=%E6%8A%80%E6%9C%AF%E4%B8%93%E5%AE%B6&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLmioDmnK_kuJPlrrYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MiwiemRfdG9rZW4iOm51bGx9.VeylJLJCYXzKCNpW4ifw_5786Ut8yWt2VBrbj7616Ow&zhida_source=entity)"没有被第 1 轮的"学术语气"状态所浸润。

**为什么 Dense 模型不会这样？**

Dense 模型（如 Opus）的每一个 Token 推理都会激活**全部参数**。这意味着，当处理第 1001 个 Token 时，模型中负责"历史理解"的神经元和负责"[经济计算](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E7%BB%8F%E6%B5%8E%E8%AE%A1%E7%AE%97&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLnu4_mtY7orqHnrpciLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.4pRMIaZq2o6UM07PWX1wbxNb7wSPuwW9czF8s7JOoA8&zhida_source=entity)"的神经元是**同时激活、共同工作**的。前 1000 个 Token 形成的隐式状态以浮点数向量的形式，持续存在于全局计算流中，从未丢失。第 1001 个 Token 的推理过程，本质上是在"历史语境的浸润下"进行经济计算，而非"从空白状态开始硬切"。

**对 Agent 场景的影响：**

在 [Claude Code](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=Claude+Code&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiJDbGF1ZGUgQ29kZSIsInpoaWRhX3NvdXJjZSI6ImVudGl0eSIsImNvbnRlbnRfaWQiOjI3ODUzNjcyOCwiY29udGVudF90eXBlIjoiQXJ0aWNsZSIsIm1hdGNoX29yZGVyIjoxLCJ6ZF90b2tlbiI6bnVsbH0.b6KIzsbD7JUP1LRk9l5X6ebtDmqVHN6OtJyxYbPEdiQ&zhida_source=entity) Agent 中，一个 Skill 的调用往往包含多个步骤（如"读取文件 → [分析依赖](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E5%88%86%E6%9E%90%E4%BE%9D%E8%B5%96&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLliIbmnpDkvp3otZYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.QLfRDV_JxL1VJ0Y69bZONuKE5qQL-CwATwL44Au9Wg4&zhida_source=entity) → 修改代码 → 运行测试"）。每一步对应不同的语义空间（文件 I/O、代码语义、编辑操作、测试框架），MoE 的路由器会在这些空间之间频繁切换。每一次切换都是一次"逻辑断崖"，导致步骤被跳过、顺序被打乱、上下文被重置。

---

### 3.2 第二重：关键信息被路由噪声淹没

**机制：路由器的"[信噪比](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E4%BF%A1%E5%99%AA%E6%AF%94&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLkv6Hlmarmr5QiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.vzoNd1zgwRlGwQ_m6umPWLRdDhnoRElL9f1Uopqx_vk&zhida_source=entity)"崩溃**

MoE 的路由器基于 Token Embedding 做专家选择。具体来说，它计算输入 Token 的嵌入向量与每个专家"偏好向量"之间的相似度，然后通过 Softmax 归一化为概率分布。

这个机制在短文本中运行良好，因为输入的"信噪比"很高——路由器能清晰识别 Token 的语义归属。但在长上下文中（如 1M Token），**真正关键的指令可能只有 100 个 Token，其余 999,900 个 Token 都是背景代码、日志、历史对话或无关文档**。

Dense 模型处理这种情况时，依靠[全局注意力机制](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E5%85%A8%E5%B1%80%E6%B3%A8%E6%84%8F%E5%8A%9B%E6%9C%BA%E5%88%B6&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLlhajlsYDms6jmhI_lipvmnLrliLYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.18NXMWXJiAEZ9t3bOPAsnoG1XmwLJFq8Oe9r-KAsnM8&zhida_source=entity)（Global Attention）为所有 Token 计算注意力权重。即使关键指令只占 0.01%，注意力机制也能通过"硬找"（强制学习到的权重分配）将焦点集中在关键 Token 上。这是一种"全局筛选"能力。

MoE 的路由器没有这种"全局筛选"能力。它的决策是**局部的、基于当前 Token 的**。当大量无关 Token 涌入时，这些 Token 的高熵噪声会**系统性污染路由器的概率分布**。具体来说：

- 无关 Token 的 Embedding 向量在语义空间中呈随机散布，它们的集体作用相当于在路由器的决策平面上注入了"[白噪声](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E7%99%BD%E5%99%AA%E5%A3%B0&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLnmb3lmarlo7AiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.BvxTng0J9CmCRHZWduJ_6MB9hAsZJKXgLEtisLDSBzg&zhida_source=entity)"；
- Softmax 函数对输入扰动极其敏感，当噪声足够大时，原本清晰的路由概率变得平坦（高熵），路由器开始"随机选专家"；
- 更致命的是，如果长文本中某一类 Token 占绝对多数（如 10 万行英文日志），路由器的概率分布会被**系统性偏向**与这类 Token 相关的专家，导致后续即使出现中文指令，路由器仍惯性选择"英文专家"。

**具体表现：**

- **多问题 Prompt 中"只回答一个"**：用户提问"请解释这段代码的作用，并优化其性能，同时检查是否有安全漏洞"。三个问题对应三个[语义空间](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=4&q=%E8%AF%AD%E4%B9%89%E7%A9%BA%E9%97%B4&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLor63kuYnnqbrpl7QiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6NCwiemRfdG9rZW4iOm51bGx9.agWmTFH1ozlbV2tfkRbLKTng1yUzS-jZeahAShW3Jpg&zhida_source=entity)（解释、优化、安全）。路由器在处理第一个问题时激活了"解释专家"，但后续问题的语义信号被前文的大量代码 Token 淹没，"优化专家"和"安全专家"未被激活，模型只返回了第一个问题的答案。
- **"请用中文"被遗忘**：用户在 Prompt 开头明确写了"请用中文回答"，但中间插入了 10 万行英文日志。路由器在处理这些日志时，长时间激活"英文专家"，导致后续生成阶段，路由器的概率分布仍被英文语境主导，输出突然变成英文。
- **关键约束被忽略**：在 Agent 场景中，初始 Prompt 包含"不要修改配置文件，只修改业务代码"。随着对话变长，后续代码分析中出现了大量配置文件内容，路由器在处理这些内容时激活了"配置专家"，而"配置专家"没有被初始约束"不要修改配置文件"所标记，导致模型越界修改。

**为什么 Dense 模型不会这样？**

Dense 模型的注意力机制是**全局的、可回溯的**。即使上下文中有 10 万行英文日志，注意力头仍然可以在生成每一个中文 Token 时，"回看"到 Prompt 开头的"请用中文"指令，并给予其高注意力权重。这是一种"抗噪声"能力——注意力机制通过训练学会了在噪声中定位信号。而 MoE 的路由器没有这种"回看"能力，它的决策只基于当前窗口的局部信息，一旦噪声淹没了信号，信号就永久丢失了。

**对 Agent 场景的影响：**

Agent 的 Prompt 通常包含"系统指令 + 工具定义 + 历史记录 + 当前任务"四部分。随着历史记录累积，当前任务的语义信号被稀释。DS 在 Skill 调用中"跳过步骤"或"忽略约束"，往往不是因为"不听话"，而是因为**关键指令在路由层面就被当作噪声过滤了**。

---

## 四、思维链（CoT）的致命陷阱：MoE 的”接力赛跑”困境

思维链（Chain of Thought, CoT）是复杂推理的核心，但 MoE 在执行 CoT 时存在**结构性矛盾**。

### 4.1 推理前提在专家切换时”断片”

思维链的典型结构是：前提 A → 推导 B → 结论 C。假设前提 A 由”逻辑专家”处理，推导 B 由”数学专家”处理。逻辑专家在处理 A 时，会形成隐式的中间变量（如”设 X=5”）。轮到数学专家处理 B 时，它**看不到**逻辑专家内部的激活状态，只能看到上一步输出的几个 Token（”X=5”）。

**后果**：数学专家只认字面量，丢失了逻辑专家对”X 为什么等于 5”的深层语境。当步骤拉长到第 10 步，前提 A 的语义早已被扭曲，最终结论 C 看着像那么回事，但底层逻辑早就垮了。这就是 DeepSeek-R1 在复杂推理时显得”精神分裂”或”自我矛盾”的根本原因。

### 4.2 无法像人脑一样”回溯修正”

人做数学题，发现第三步错了，会回头改第二步。Dense 模型依靠全局注意力机制，能隐式地”回看”并修正。但在 MoE 中，第 2 步的 KV Cache 驻留在”专家 A”的显存里，第 10 步的”纠错专家”想回头修改时，路由信号被分散在不同计算单元。系统**没有机制**去覆盖专家 A 过去的激活状态。

**后果**：R1 经常在推理末尾突然说”等等，我上一步可能错了……”，然后**另起炉灶重新推导**，而不是在原路径上修正。这导致输出 Token 爆炸式增长（在两条错误路径上反复横跳），这正是开发者看到的”无效长输出”。

### 4.3 路由[置信度](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E7%BD%AE%E4%BF%A1%E5%BA%A6&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLnva7kv6HluqYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.VLDNmZCcVhBmu4uensHlPksZgMOMYVQlxNEsZP6at7Q&zhida_source=entity)的”随机游走”

每一步 CoT，路由器都会给专家打分。碰到模糊逻辑时，路由概率变得平坦（高熵）。致命点在于：第 5 步路由器以 90% 置信度选了”[物理专家](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E7%89%A9%E7%90%86%E4%B8%93%E5%AE%B6&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLniannkIbkuJPlrrYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.t4fVw8K5shdmqO5NWiNe-Sa62D1EwiCt0yqSPtVH9WA&zhida_source=entity)”，第 6 步因为突然出现一个数学符号，路由概率瞬间倒向”数学专家”（置信度可能只有 40%）。

**后果**：这种不稳定的专家切换，让模型的”思考流”充满噪音。生成的思维链不是严谨的推导，而是概率分布的随机采样结果。这就是为什么让 R1 做同一道复杂逻辑题三次，可能得到三个完全不同的推理路径——Dense 模型绝对不会这么”飘”。

---

## 五、工程层面的深层困境：训练、通信与精度

MoE 的问题不仅体现在模型行为上，更深入到训练工程、硬件通信和[数值精度](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E6%95%B0%E5%80%BC%E7%B2%BE%E5%BA%A6&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLmlbDlgLznsr7luqYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.NkFklV8OgwteQe_9mATJ2ggvdj9yiqPmPqbsbR2U4gk&zhida_source=entity)层面。

### 5.1 训练与推理的鸿沟：辅助损失的”毒”

DeepSeek 的论文评测分数极其漂亮，但实际使用却”时神时鬼”，根源在于**辅助损失（Auxiliary Loss）**。

训练时，为了让所有专家都干活（[负载均衡](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E8%B4%9F%E8%BD%BD%E5%9D%87%E8%A1%A1&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLotJ_ovb3lnYfooaEiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.8b3KgjdKjI7qvPgAQHVvHxZq2XM7We7Rgr3Z1phx4T4&zhida_source=entity)），训练代码强制给路由器加了一个辅助损失。如果某个专家太冷门，Loss 会惩罚路由器，逼它强行塞 Token 给那个专家。**后果**：模型在训练时被迫学会了把 Token 分配给”不擅长”的专家，只是为了满足数学上的均衡指标。这导致训练出来的权重本身是”扭曲”的。

推理时，API 为了质量会关掉这个负载均衡约束，让路由器”自由选择”。但因为训练时被”强迫营业”的专家们，在推理时一旦没了束缚，表现极其不稳定。这就好比高考前天天被逼着做偏题怪题（为了均衡），真上了考场让你自由发挥，你反而不知道该怎么做了。**这就是评测高分，但实际体感差的隐藏元凶。**

### 5.2 硬件死穴：All-to-All [通信墙](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E9%80%9A%E4%BF%A1%E5%A2%99&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLpgJrkv6HlopkiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.EH8wbPaid_BLgAeud4i4WMqYp2gyqqReFHANGLhPKYs&zhida_source=entity)

MoE 的稀疏激活带来了更隐蔽的杀手——**All-to-All 通信**。每次生成的 Token，会通过路由器分发到不同 GPU 上的专家（如把 Token 发给 GPU 1 上的”数学专家”，和 GPU 3 上的”代码专家”）。这涉及显卡之间的全网广播通信，数据交换量随专家数量指数级增长。

**体感映射**：白天高峰期用 DeepSeek 觉得”卡顿、打字都一顿一顿”，不是因为计算慢，而是因为同一机房的千张显卡都在做 All-to-All 通信，把网络带宽堵死了。模型在干等数据，显卡算力闲置了 40% 以上。你花 1 块钱买推理服务，其中 3 毛钱是付给电费（计算），剩下 7 毛钱实际上是付给网络带宽和显存搬运（数据 I/O）。MoE 为了省钱堆了 256 个专家，结果在硬件通信上把这部分钱又吐了回去。

### 5.3 精度取舍：FP8 的”降智”代价

DeepSeek 采用 FP8（8 位浮点）进行核心矩阵乘法（[GEMM](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=GEMM&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiJHRU1NIiwiemhpZGFfc291cmNlIjoiZW50aXR5IiwiY29udGVudF9pZCI6Mjc4NTM2NzI4LCJjb250ZW50X3R5cGUiOiJBcnRpY2xlIiwibWF0Y2hfb3JkZXIiOjEsInpkX3Rva2VuIjpudWxsfQ.VSDJ6ztuyT--7ve7euizZFUerSCzUx-pkrDz0h6UNko&zhida_source=entity)），将权重和激活值从标准的 FP16/BF16 降级。FP8 的数值动态范围只有 FP16 的 **1⁄256**。在计算”1.0001e-5”这种极小梯度或细微逻辑偏差时，FP8 会直接四舍五入抹成 0。

**体感映射**：Claude 用 BF16，能感知到 Prompt 里极其隐晦的”弦外之音”；而 DeepSeek 因为 FP8 的舍入误差，把这些微妙的语义信号当成了背景噪音直接丢弃。这就是感觉它”理解力差口气”的底层元凶。做数学题（逻辑链明确）时，FP8 的误差能被公式修正；但写小说、做复杂情感分析（依赖极小概率分布）时，误差累计导致”文笔生硬”或”前后矛盾”。

为了缓解这一问题，DeepSeek 引入了**微调缩放（Fine-grained Scaling）**：每 1×128 个参数块就单独乘一个缩放因子，相当于给 FP8 这块粗糙的磨砂玻璃补了无数个”局部高清放大镜”。即便如此，FP8 对比 FP16 仍会损失约 **1%-3%** 的绝对智能精度（[MMLU](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=MMLU&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiJNTUxVIiwiemhpZGFfc291cmNlIjoiZW50aXR5IiwiY29udGVudF9pZCI6Mjc4NTM2NzI4LCJjb250ZW50X3R5cGUiOiJBcnRpY2xlIiwibWF0Y2hfb3JkZXIiOjEsInpkX3Rva2VuIjpudWxsfQ.3wnJ9zjmfX9ULgtLg_CEeuGWNe7nK1xHyu-NAxkXwZQ&zhida_source=entity) 等基准分数）。

---

## 六、优化与补救：在约束下寻找平衡

面对 MoE 的结构性缺陷，工程师们并未坐以待毙，而是发展出一整套"减震"策略。这些优化并非要彻底消除 MoE 的固有限制——那是架构层面的物理定律——而是在现有约束下，尽可能将"断崖"的坡度放缓，将"碎片"的缝隙填补。

---

### 6.1 路由稳定性优化：安抚"摇摆不定的路由器"

路由震荡（Router Drift）是 MoE 架构"时神时鬼"的数学根源。当两个专家的分数接近时，输入的微小扰动就会导致 Softmax 输出剧烈震荡，让路由器"瞬间变卦"。为了应对这一问题，DeepSeek 及学术界提出了一系列"减震"机制：

**负载均衡的"指挥中心"**

传统 MoE 使用辅助损失（Auxiliary Loss）强制均衡专家负载，但这会导致训练时路由器被迫将 Token 分配给不擅长的专家，造成权重扭曲。DeepSeek 提出的**无辅助损失负载均衡策略**（Auxiliary-Loss-Free Load Balancing）用可学习的偏置项（Bias）替代了显式的 Loss 惩罚。具体而言，路由器为每个专家维护一个独立的偏置参数，该参数在训练过程中根据专家的负载情况动态调整：如果某专家过载，其偏置会被自动压低，降低被选中概率；反之则提升。这种"软性调节"避免了强制分配带来的梯度污染，让路由决策更接近真实能力匹配。

**路由平滑约束：熵[正则化](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E6%AD%A3%E5%88%99%E5%8C%96&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLmraPliJnljJYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.86PoHuICEdwpbyyspSF4iTM4onZQawltfmKn4vPgXyg&zhida_source=entity)与历史记忆**

为了防止路由决策在相邻 Token 之间剧烈跳跃，工程师引入了两种平滑机制：

- **熵正则化（Entropy Regularization）**：在路由器的损失函数中加入熵项，惩罚过度极化的概率分布。当路由器对某个专家给出 99% 的置信度时，熵正则化会施加惩罚，鼓励其保持一定的不确定性。这使得路由概率更加"柔和"，相邻 Token 的专家选择更趋于一致。
- **历史状态记忆**：路由器在决策时不仅看当前 Token，还会参考前若干个 Token 的路由选择记录。通过滑动窗口或指数移动平均，将历史路由偏好融入当前决策，避免"上一秒还在用历史专家，下一秒突然切到数学专家"的剧烈跳变。

**归一化 Sigmoid 门控**

传统 MoE 使用 Softmax 进行概率归一化，但 Softmax 对输入尺度极其敏感，容易导致概率分布的极端化。DeepSeek 在部分实现中采用**归一化 Sigmoid 函数**替代 Softmax。Sigmoid 将每个专家的分数独立映射到 (0,1) 区间，再通过归一化确保总和为 1。这种"先独立激活、再归一化"的方式，显著降低了路由器对输入扰动的敏感度，实验表明可将"路由器变化率"（相邻 Token 专家切换频率）降低 30% 以上。

**细粒度专家分割与共享专家隔离**

DeepSeek-V3 采用了**细粒度专家分割**策略：将传统的大专家拆分为更小的子专家单元，配合**共享专家**（Shared Expert）机制。共享专家是一组始终激活的通用专家，负责处理所有 Token 都需要的基础语义理解（如语法、常识推理）。这种设计将"通用能力"与"专业能力"解耦：共享专家保证基础连贯性，细分专家负责特定领域的深度处理。当路由器在细分专家之间切换时，共享专家提供的稳定基础表征起到了"锚定"作用，减缓了逻辑断崖的冲击。

---

### 6.2 MLA：超长上下文的工程奇迹

MLA（Multi-head Latent Attention，多头潜在注意力）是 DeepSeek 真正的"隐藏底牌"，也是 MoE 模型敢于宣称支持百万级上下文的技术底气。

**传统 KV Cache 的"显存吞金兽"困境**

在标准 Transformer 中，每个注意力头都需要为每个 Token 存储 Key 和 Value 向量。对于 128 头、隐藏维度 7168 的模型，每个 Token 的 KV Cache 占用约为：

2 \times 128 \times 7168 \times \text{sizeof(dtype)} \approx 2\text{MB (FP8)}

当上下文达到 1M Token 时，单层 KV Cache 就需要约 2GB 显存，32 层叠加就是 64GB——这还不包括模型权重和激活值。传统 Dense 模型（如 Claude）虽然也有 GQA/MQA 等压缩手段，但 KV Cache 仍是长上下文的最大瓶颈。

**MLA 的"降维打击"：低秩压缩**

MLA 的核心思想是：**KV Cache 不需要存储完整的高维向量，只需要存储一个低维的"潜在向量"（Latent Vector），在计算时通过投影还原。**

具体实现上，MLA 引入了一个压缩矩阵 W^{DKV} ，将原始的 Key-Value 对压缩为一个低维的潜在向量 _ct_​ ：

c_t = W^{DKV} \cdot h_t ​

其中 _ht_​ 是第 _t_ 个 Token 的隐藏状态。在推理时，不需要存储所有历史 Token 的完整 K 和 V，只需要存储压缩后的 _ct_​ 。当需要计算注意力时，通过解压缩矩阵将 _ct_​ 还原为 Key 和 Value：

k_t = W^{UK} \cdot c_t, \quad v_t = W^{UV} \cdot c_t

**量化收益**

通过这种低秩分解，MLA 将 KV Cache 的存储维度从原始的 _dhead_​×_nheads_​ 压缩到 _dc_​ （潜在维度，通常仅为原始维度的 1/8 到 1/16）。DeepSeek-V3 的论文宣称，MLA 将 KV Cache 压缩了 **93.3%**。这意味着：

- 同等显存下，MoE 模型可以处理远超 Dense 模型的上下文长度；
- 百万级上下文不再只是"营销噱头"——虽然 MoE 的"碎片化"导致它读得不够连贯，但至少**它读得进去**，不会因为显存瓶颈而直接崩溃。

**对 MoE 缺陷的补偿作用**

MLA 虽然不能修复路由漂移或专家碎片化，但它通过降低显存压力，间接缓解了 KV Cache 的"专家碎片化"问题。当 Cache 容量不再捉襟见肘时，系统可以采用更保守的压缩策略，减少早期信息的丢弃。这是一种"舍车保帅"的工程权衡：牺牲一部分注意力精度（低秩投影的近似误差），换取长上下文的可行性。

---

### 6.3 通信优化：跨越 All-to-All 的"数据搬运墙"

MoE 的分布式部署面临一个比显存爆炸更隐蔽的杀手——**All-to-All 通信**。每次生成一个 Token，路由器都需要将 Token 的隐藏状态发送到不同 GPU 上的目标专家，计算完成后再将结果收集回来。在 256 个专家分布在 64 张 GPU 的场景中，这一步涉及的数据交换量极为惊人。

**DualPipe：计算与通信的重叠**

DeepSeek-V3 提出了 **DualPipe** 流水线并行策略，其核心思想是**将前向传播、[反向传播](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E5%8F%8D%E5%90%91%E4%BC%A0%E6%92%AD&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLlj43lkJHkvKDmkq0iLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.IXS0RzmyBgpsKplocneb9fqfBXOL8kf2HEwAO6UIbv8&zhida_source=entity)与 All-to-All 通信重叠**。传统流水线中，GPU 在执行计算时处于满载状态，但在通信时必须等待数据到达，导致大量算力闲置。DualPipe 通过精细的调度，将计算任务拆分为更细粒度的微批次（micro-batch），使得 GPU 在计算当前微批次的同时，可以并行发送上一个微批次的通信请求。实验表明，DualPipe 将 GPU 的空闲时间从 40% 以上降低到不足 10%。

**DeepEP：专家并行的通信原语**

DeepSeek 还开源了 **DeepEP**——专为 MoE 设计的专家并行通信库。DeepEP 针对 All-to-All 通信做了深度优化：

- **FP8 传输**：在 GPU 之间传输数据时直接使用 FP8 格式，将通信带宽占用降低 50%；
- **动态路由聚合**：将发往同一 GPU 的多个 Token 聚合为批量传输，减少网络包数量；
- **异步预取**：根据路由概率预测下一步可能激活的专家，提前将数据搬运到目标 GPU 的显存中，实现"零等待"切换。

**专家打包与局部性优化**

另一种思路是减少跨 GPU 通信的必要性。通过**专家亲和性分析**（Expert Affinity Analysis），将经常被同时激活的专家放置在同一个 GPU 或同一个 NVLink 域内。例如，如果"代码专家"和"数学专家"经常在处理技术文档时被同时选中，就将它们部署在物理上相邻的 GPU 上，避免跨节点通信。这种"专家打包"策略可将跨节点 All-to-All 流量降低 60% 以上。

---

### 6.4 精度修复：FP8 的"打补丁"工程

FP8 的数值动态范围（E4M3 格式：最大约 ±448，最小精度约 0.0625）远小于 FP16/BF16，这导致模型在处理微妙语义时容易"丢失信号"。为了在不放弃 FP8 效率红利的前提下保住精度，DeepSeek 做了以下工程创新：

**微调缩放（Fine-grained Scaling）**

传统 FP8 量化使用全局缩放因子（一个张量一个 scale），但不同参数块的数值分布差异巨大。DeepSeek 采用**分组缩放**策略：每 128 个参数为一个块，每个块拥有独立的缩放因子。这相当于给 FP8 这块"磨砂玻璃"补上了无数个"局部高清放大镜"，让模型在关键参数区域保留更高的有效精度。论文报告称，这种策略将 FP8 训练的精度损失控制在 **0.25%** 以下（以 MMLU 等基准衡量）。

**混合精度策略**

并非所有计算都适合 FP8。DeepSeek 在训练时采用**选择性 FP8**：

- **前向传播中的矩阵乘法（GEMM）**：使用 FP8，因为这是计算最密集的部分，收益最大；
- **注意力计算中的 Softmax 和 LayerNorm**：使用 FP16/BF16，因为这些操作对数值精度极其敏感，FP8 容易导致溢出或梯度消失；
- **反向传播中的梯度更新**：关键层使用 FP16，确保参数更新的稳定性。

这种"好钢用在刀刃上"的混合策略，在保持 2× 计算吞吐量的同时，将质量损失压到最低。

---

### 6.5 测试时缩放（Test-Time Scaling）：用算力换质量

当架构层面的优化触及物理极限时，一种"外挂"策略被提出来：**让模型在推理时花更多时间思考**。

**从单次前向到多路径搜索**

传统 LLM 推理是"一次性"的：输入 Prompt → 前向传播 → 输出答案。但前沿模型（如 OpenAI o1、DeepSeek-R1）在推理时，内部会生成多条思维链（CoT），然后对这些候选答案进行评分、回溯、挑选最优解。

具体流程包括：

1. **采样多条路径**：对同一个问题，使用不同的温度（temperature）和 Top-p 采样参数，生成 16~64 条独立的思维链；
2. **自我评估**：模型作为"裁判"，评估每条思维链的逻辑一致性、计算正确性和答案完整性；
3. **回溯与修正**：对评分较低的链，模型尝试回溯到错误步骤，重新推导；
4. **共识聚合**：通过投票或加权平均，从多条高质量链中提取最终答案。

**代价与收益**

这种"测试时缩放"本质上是**用推理阶段的算力消耗换取单条请求的质量**。用户花 1 块钱调用 API，模型内部可能已消耗了价值 10 块钱的算力在"自省"。对于 MoE 模型而言，这种策略尤其重要：因为单条路径容易因路由震荡而"跑偏"，多条路径的[并行搜索](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E5%B9%B6%E8%A1%8C%E6%90%9C%E7%B4%A2&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLlubbooYzmkJzntKIiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.sQ6yWSlxG87Wzga3oIW7dlTjWzdi8Hv0ZgfxS1HMfvo&zhida_source=entity)可以"对冲"这种不稳定性——即使某条路径因路由漂移而逻辑断裂，其他路径仍可能保持连贯。

**对 Agent 场景的启示**

在 Claude Code Agent 中，可以通过外部编排实现类似的"测试时缩放"：将同一个任务分发给 DS 多次，每次使用不同的系统提示或随机种子，然后由 Agent 框架对多个输出进行一致性校验和投票。这虽然增加了 Token 消耗，但能有效绕过 MoE 单路径推理的"精神分裂"问题。

---

### 6.6 训练策略：让专家"学会合作"

MoE 的根本问题之一是专家之间的**孤立性**——它们像会诊专家，只看病历本，不共享大脑。为了缓解这一问题，研究者提出了几种训练层面的补救：

**专家协同预训练**

在预训练阶段，不仅优化语言建模目标，还引入**专家协同损失**（Expert Coordination Loss）：要求被同时激活的专家在输出空间上保持一定的一致性。例如，如果"历史专家"和"地理专家"同时处理"丝绸之路"这个 Token，它们的输出不应南辕北辙。这种损失强制专家在边界区域建立"共同语言"，减少切换时的语义跳变。

**渐进式专家特化**

避免在训练初期就让专家过早分化。采用**课程学习**策略：早期训练阶段让所有专家处理所有类型的数据，后期再逐渐引导专家向特定领域特化。这确保了每个专家都具备"基础常识"，即使被路由器"误分配"，也不会给出完全离谱的输出。

**Dropout 与噪声注入**

在路由器训练中加入**路由 Dropout**：随机屏蔽部分专家的选择概率，迫使模型学习更鲁棒的路由策略。同时，在输入 Embedding 中加入可控噪声，让路由器在"模糊地带"也能做出稳定决策，而非因微小扰动而剧烈震荡。

---

### 6.7 优化的边界：承认物理极限

所有这些优化措施，本质上都是在 MoE 架构的"物理牢笼"内寻找最大活动空间。它们可以：

- **减缓**路由漂移的速度，但无法消除 Token 级独立决策的根本限制；
- **压缩** KV Cache 的体积，但无法修复专家间 Cache 不共享的结构性缺陷；
- **重叠**计算与通信，但无法突破网络带宽的硬件天花板；
- **补偿** FP8 的精度损失，但无法让 8 位浮点拥有 16 位的动态范围。

因此，这些优化不是"治愈"，而是"缓解"。它们让 MoE 在更多场景下变得可用，但在需要**严格长程一致性**的任务（如[法律文书](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E6%B3%95%E5%BE%8B%E6%96%87%E4%B9%A6&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLms5XlvovmlofkuaYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.entADdAcHsAqJLfmCHK8HqiO12FmR0BUHx3hnKZ0FyE&zhida_source=entity)的多条款交叉引用、百万行代码库的全局重构）上，Dense 模型的"全局神经元共振"仍然是不可替代的。理解这一边界，是合理使用 MoE 的前提。

---

## 七、硬件生态与商业权衡：成本、精度与供应链

MoE 的架构选择从来不是纯粹的技术决策，而是**硬件约束、成本压力与商业定位**的综合产物。

### 7.1 英伟达 H100 与 MoE 的”瓶颈转移”

H100 的[显存带宽](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E6%98%BE%E5%AD%98%E5%B8%A6%E5%AE%BD&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLmmL7lrZjluKblrr0iLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.ox1cvXUlBnH8HPAYGlUdfut9dXNnJlOrjZL5xGx-8MQ&zhida_source=entity)（3.35 TB/s）和 NVLink（900 GB/s）看似碾压 A100，但 MoE 的 All-to-All 通信会榨干互联带宽。H100 算力太强，以至于”搬运数据”的速度跟不上”计算数据”的速度，GPU 核心不得不”饿着肚子等数据”。此外，MoE 每生成一个 Token 调用的内核数量是稠密模型的 8-11 倍，这种细碎操作让 CPU 忙于下发指令，导致 GPU 实际计算能力无法被完全填满。

### 7.2 华为昇腾：国产替代的破局与局限

在美国出口管制下，DeepSeek 等中国 AI 企业必须寻找”后路”。华为昇腾芯片的采购价格仅为英伟达对华特供版的四分之一，单卡算力却高出 2.87 倍。DeepSeek 已在推理场景全面适配昇腾，V4 发布时将华为昇腾与英伟达并列写入[硬件验证](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E7%A1%AC%E4%BB%B6%E9%AA%8C%E8%AF%81&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLnoazku7bpqozor4EiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.mREnjhH84Dp4CO3w-0nf58XnA82x8Jv3queZ4L9L01I&zhida_source=entity)清单。

但昇腾的短板同样明显：单卡显存带宽（1.6 TB/s）与 H100（3.35 TB/s）仍有 52% 的差距；片间互联（HCCS 400 GB/s）与 NVLink 4.0（900 GB/s）存在 2.25 倍差距。华为的策略是**以系统补单点**：通过 Atlas 950 超节点（最大可扩展至 8192 张卡无阻塞全互联）和 CANN 软件栈优化（融合算子降低 73% 内存访问量），在集群层面弥补单卡短板。

### 7.3 两种商业哲学的分野

- **DeepSeek 赌”算力成本”**：用 FP8、MoE、[国产芯片](https://zhida.zhihu.com/search?content_id=278536728&content_type=Article&match_order=1&q=%E5%9B%BD%E4%BA%A7%E8%8A%AF%E7%89%87&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzNzY4NjksInEiOiLlm73kuqfoiq_niYciLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNzg1MzY3MjgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.8_HDXdt_5Z8RNTIRoYfyDFmaI0IBxy7Xv8xdZGI6TFo&zhida_source=entity)将单次推理成本压到极限，目标是”让所有人都用得起 AI”。代价是牺牲精度、稳定性和长程连贯性。
- **Anthropic 赌”数理极限”**：Claude 坚持用 BF16（甚至部分 FP32），保留完整的数值范围和隐式状态连续性。代价是 API 价格高出 10 倍，但换来的是法律、医疗、金融等高端场景所需的”确定性”。

这不是”好坏问题”，而是”选择问题”。

---

## 八、未来方向：超越 MoE 的架构演进

> 声明：这部分我没有仔细的读过相关论文，可能不够正确；仅供参考

MoE 的”思维断层”可能在未来几年被新的架构范式缓解甚至淘汰。

### 8.1 Mixture of Depths（MoD）：动态深度跳过

谷歌 DeepMind 正在推行的 MoD 范式，放弃了专家并行，转而让每个 Token **动态决定自己在网络中”跳过多深”**。这意味着模型不再硬切专家，而是根据输入复杂度自适应调整计算路径，从根本上消除了路由切换的损耗。

### 8.2 液态网络（Liquid Networks）与 Mamba

这些新架构直接放弃了 Transformer 的”注意力”机制，让模型大小与上下文长度呈**线性增长**（而非平方级爆炸）。它们通过状态空间模型（SSM）维护一个连续的隐式状态，天然具备比 MoE 更强的长程一致性。

### 8.3 GPT-4 的”缝合怪”设计：MoE 骨架 + Dense 粘合剂

GPT-4 并非纯粹的 MoE，而是一个”以 MoE 为骨架，用 Dense 做粘合剂”的混合体。它由 16 个专家组成（每次激活 2 个，约 280B 参数），但额外配备了一个**550 亿参数的固定 Dense 注意力模块**。所有 Token 都会经过这个 Dense 模块统一理解问题，再分配给专家处理。这种设计在底层用 MoE 控制成本，在上层用 Dense 保证输出质量，部分弥补了 MoE”思维断层”的缺陷。其训练成本据估算高达 6300 万美元，是极致工程权衡的体现。

### 8.4 人类大脑的启示

人类大脑也是”MoE 架构”（左脑语言、右脑空间、小脑平衡），但大脑有数万亿突触连接，且完全并行。当前的 MoE 只做到了”专家分工”，却没做到”专家之间的突触直连”。未来的架构若想真正突破，必须在专家间建立更高效的隐式状态共享机制。

---

## 结语：理解架构边界，理性选择工具

MoE 架构是一场用”全局连贯性”换取”计算效率”的豪赌。它在短文本、单步计算、局部推理上拥有无与伦比的性价比，但在长程一致性、多任务并行、复杂思维链上存在刻在基因里的缺陷。这些缺陷不是 bug，而是**物理铁律**——当你每次只激活 37B 参数时，你物理上就无法拥有 Dense 模型那种”全局神经元共振”的能力。

对于开发者而言，最优策略不是”非此即彼”，而是**分层使用**：

- **短平快的高难度计算**（解数学题、写函数、代码补全）→ 首选 DeepSeek，性价比无敌；
- **长链条推理**（法律文书分析、多跳问答、长篇小说创作）→ 选择 Claude 等 Dense 模型，为确定性付费；
- **Agent 多步骤执行**→ 将任务拆解为单步子任务，用结构化 JSON 强制维持逻辑一致性，绕过 MoE 的”长程遗忘”缺陷。

DeepSeek 的 FP8、MoE、MLA 和国产芯片适配，是在硬件”卡脖子”困境下用极致算法创新走出的”农村包围城市”之路。这条路注定不易，但一旦走通，意义深远。而 Claude 的 Dense 架构，则是在”时序逻辑”上把 Transformer 的优势榨干，是文科生追求的”灵感不断”。两者没有绝对的优劣，只有场景的分野。

理解这些架构的底裤，不是为了站队，而是为了在正确的场景下，选择正确的工具。