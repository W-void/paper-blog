---
title: "【推荐系统 Paper 日报】2026-12-18"
date: 2026-12-18
authors: [wangshuli]
tags: [推荐系统, Paper日报, arxiv]
km_source: "https://km.sankuai.com/md/2808428430"
---

# 【推荐系统 Paper 日报】2026-12-18

## 📊 今日概览

今天介绍的是 arXiv cs.IR 在 2026 年 12 月 17 日（周四）公告的最新论文，共 22 篇，其中推荐系统相关 4 篇。本期亮点十足：Apple Music 的搜索个性化实践、微信视频号广告的工业级统一排序架构 RecFormer、亚马逊风格的异构转化排序 MoE，以及短视频平台的整排（slate 级）生成式排序，四篇全是工业界的硬核实战，含金量很高。

## 🔥 推荐系统论文深度解读

### 1. Where Taste Meets Intent: Relevance-Gated Personalization for Apple Music Search

📄 [arXiv:2612.26242](https://arxiv.org/abs/2612.26242) | ECIR 2027 Industry Day | Vishalaksh Aggarwal, Suriya Venkatesan, Jagan Varadarajan, Nick Tucey, Santosh Shankar（Apple）

**🗣️ 大白话：** 你在 Apple Music 搜"red"，是想听 Taylor Swift 的专辑还是某个叫 Red 的歌手？光看 query 根本猜不出来。这篇论文的思路是：把你的听歌历史"平均"成一个用户向量（不用单独训练用户塔，白嫖 item embedding 就行），然后和基础排序分做个门控融合。个性化信号分成两路——"口味相似"负责探索新歌，"播放量亲和"负责稳推老歌，两路互补。最妙的是 relevance gating：个性化只能在相关性分足够高的时候加一点分，防止系统把你困在信息茧房里只推你听过的东西。美国区 A/B 测试转化率 +0.26%（受影响会话 +0.56%），现在已经全球上线。

**🔬 专业讲解：** 本文提出 relevance-gated personalization 机制应用于音乐搜索的歧义消解。用户表征采用历史 item embedding 的 mean-pooling，实现 zero-cost user tower；排序分数由 base ranker 与个性化项通过相关性门控组合，保证相关性优先、个性化兜底。个性化项设计为 taste similarity（discovery 信号，基于向量相似度捕捉泛化偏好）与 play-count affinity（historical-match 信号，捕捉确定性偏好）的双路组合，并在冷启动（无历史）时优雅退化为非个性化排序。该方案以极低的架构改动换取全量收益，是"轻量级个性化"在垂类搜索场景的标杆案例。

---

### 2. RecFormer: Unified Feature Interaction and Sequence Modeling from Co-Scaling to Industrial Serving

📄 [arXiv:2612.26106](https://arxiv.org/abs/2612.26106) | 微信（腾讯）团队 | Tingyu Jiang, Yuan Le 等 37 人

**🗣️ 大白话：** 工业推荐模型的两个核心组件——特征交叉（DNN 搞不定的高阶交互）和序列建模（用户行为历史）——以前是"各管各的"，这篇直接把它们统一成一个 Encoder-Decoder 大架构。核心是两个编码器：DASE 按域分开编码行为序列（不做 candidate 交叉，便宜！），TASE 把长序列压缩成记忆 token，再和候选 item 做交互。最后 SeqDecoder 把所有信息喂进异构 token 做特征交叉。配套一整套工程优化（ragged 算子、kernel fusion、用户级共享预计算、混合精度），全量部署在微信视频号广告 pCVR：11.5B 的离线大模型蒸馏出 3.5B(A1.9B) 的在线学生模型，1.1B 版本就比 MixFormer 涨了 2.16% 的 GMV，继续扩到 3.5B 再涨 3.12%，而且推理成本没涨。这就是"大模型蒸馏 + 架构统一"路线在广告系统的完整答卷。

**🔬 专业讲解：** RecFormer 是面向 dense-sequence co-scaling 的统一 Encoder-Decoder 排序架构。DASE（Domain-Aware SeqEncoder）对多域行为序列采用域内注意力编码，避免候选条件化以降低编码开销；TASE（Target-Aware SeqEncoder）通过 Seq Memory Tokens 压缩超长序列（12K 长度）并注入候选反馈实现双向信息流；SeqDecoder 将编码后序列与异构非序列 token 融合进行可扩展特征交互。训练与部署侧配套 ragged operators、kernel fusion、user-shared precomputation 与混合精度推理，支撑 11.5B→3.5B(A1.9B) 的多通道蒸馏。线上全量后 GMV 相对 MixFormer-1.1B 提升 2.16%，扩展至 3.5BA1.9B 再提升 3.12%，且 serving 吞吐更高，验证了架构化 scaling 在工业广告场景的持续收益。

---

### 3. CaVE: Comparable-Value Mixture-of-Experts for Ranking Heterogeneous Conversions

📄 [arXiv:2612.25649](https://arxiv.org/abs/2612.25649) | Amazon 团队 | Keerthi Gopalakrishnan, Aysenur Inan, Abhinav Prakash 等

**🗣️ 大白话：** 一个促销坑位要在完全不同的转化类型里挑一个：订阅（0/1）、下单量（次数）、返现金额（美元）——这些标签连量纲都不一样，更别说价值差异了。传统 LTR 假装它们在同一把尺子上，结果模型容量被标签分辨率大的类型吃掉，学的不是"用户偏好"而是"标签怎么分布"。这篇的解法三件套：① 把所有原始标签映射到统一的"转化事件"概率空间，类型间可比；② 外挂一个因果估计的价值项（每个转化值多少钱）；③ MoE 架构按类型路由专家，防止表征坍缩。提供两种打法：CaVE-M（价值只在打分时乘 p×V）效果最好、可免重训改目标，但覆盖窄；CaVE-V（价值进训练）牺牲一点精度换更广覆盖，是实际上线的版本。线上 A/B 提升 30 天用户生命周期收入 0.48%，高价值转化上升，人均点击 +16%。

**🔬 专业讲解：** 本文将混合类型标签（binary/count/continuous）的排序问题形式化为 heterogeneous entity ranking，指出标准 pairwise LTR 在异构标签下会出现 within-type dispersion 主导梯度分配的问题。CaVE 通过 conversion event 映射实现跨类型概率可比性，结合外生因果价值项估计构建期望值排序目标；type-conditioned gate 的共享专家池路由避免多类型联合训练中的表征坍缩。CaVE-M（p×V 解耦打分）取得最高 value-weighted NDCG（0.762）与 expected-value capture（0.870），支持免重训 retargeting 但 coverage 仅 0.332；CaVE-V（value-in-training）以 vNDCG 0.691 换取 coverage 0.622 并最终部署。该工作为"多目标价值化"提供了从形式化到线上验证的完整方法论。

---

### 4. Generative Contextual Ranking: Request-Level Global Optimization of Recommendation Slates

📄 [arXiv:2612.25623](https://arxiv.org/abs/2612.25623) | Kuaishou（快手）团队 | Lawrence Liu, Wenjie Hu, Renjie Jiang 等 16 人

**🗣️ 大白话：** 推荐系统现在都是"一个 item 一个分数"，独立打分然后排序。但用户刷到的其实是一整个列表——前面的内容会影响后面内容的效用（连刷三条同主题视频直接腻死）。这篇把逐条打分换成自回归生成整排：每次选一个 item 时，既看用户历史，也看"已经排了什么"，能感知主题重复、互补性和位置依赖。妙处在于它是轻量改动，可以插在任何排序阶段，不用推倒重来。自回归解码慢？配套 serving 优化把吞吐提了约 10 倍。在快手短视频大盘和公开数据集上，离线预测质量和线上指标都有统计显著提升。

**🔬 专业讲解：** GCR 将推荐排序从 pointwise 独立打分重构为 request-level 的自回归 slate 构造。每步选择以用户历史与已放置 item 序列为条件，显式建模 inter-item 效应（topical redundancy、complementarity、position dependence），实现整排级别的全局优化。架构上以 plugin 形式嵌入任意排序阶段，避免全栈改造；针对自回归解码的 serving 开销，通过一系列推理优化（如缓存、并行化）实现约 10 倍吞吐提升。在大规模短视频平台 A/B 实验与公开 benchmark 上均验证了统计显著的业务收益，是 generative ranking 范式在工业整排场景的代表性落地。

---

## 📋 其他论文速览

- **What is "Good" for IR-for-Good?**（arXiv:2612.27032）：批判性分析社会导向 IR 研究中的价值观与规范，探讨"好的 IR 研究"到底意味着什么
- **Alambic: Open Medical Rerankers**（arXiv:2612.26959）：开源医疗领域重排序模型系列，面向医学检索场景
- **WebSearchActions**（arXiv:2612.26861）：利用站点搜索端点增强 Agent 搜索与联邦检索的新范式
- **Stochastic Generalised Second-Price Auctions**（arXiv:2612.26479）：随机化 GSP 拍卖机制的理论分析
- **Beyond the Top-K**（arXiv:2612.25779）：迭代式检索精化让弱检索器也能精准识别目标商品
- **Disagree to Deploy**（arXiv:2612.25779）：通过分歧检索实现 LLM 的稀疏化评测
- **Sentence Filtering for Adaptive RAG**（arXiv:2612.25581）：多跳问答中自适应 RAG 的句子级过滤策略
- **Analogical Reasoning Between Concept Lattices**（arXiv:2612.25564）：基于概念格类比推理的安全关键知识迁移
- **We Told It Not to Trust Itself**（arXiv:2612.25252）：LLM 更相信"被投喂的内容"而非"被写入的指令"，揭示上下文注入风险
- **Wikis That Disagree**（arXiv:2612.25242）：把多元主义作为知识系统的表征原语，构建审议式知识库
- **EnterpriseSaga**（arXiv:2612.25235）：十亿 token 级企业知识演化基准，考证据检索与推理能力
- **Retrieval Strategies Matter**（arXiv:2612.25182）：系统性评测 LLM 在海关关税分类任务中的检索策略
- **Retrieval Usefulness as Preference Signal**（arXiv:2612.25176）：用检索效用作为自动偏好信号训练小型 RAG 模型
- **Knowing How to Respond**（arXiv:2612.26537）：回应策略对齐对 LLM-as-a-Judge 可靠性的影响
- **Hierarchical Encoders for Speaker Attribution**（arXiv:2612.26491）：层级编码器在法庭判决书说话人/角色归属任务上超越 LLM
- **Bilge-embedding-1B 评测**（arXiv:2612.25729）：土耳其金融领域检索的领域专用 embedding 模型评测
- **TimeFolder**（arXiv:2612.25249）：面向时间序列数据可视化的自适应压缩框架
- **SALT**（arXiv:2607.17486）：显著性感知的词法 Trie，用于长上下文压缩
