---
title: "【推荐系统 Paper 日报】2027-01-01"
date: 2027-01-01
authors: [wangshuli]
tags: [推荐系统, Paper日报, arxiv]
km_source: "https://km.sankuai.com/collabpage/2812659753"
---

# 【推荐系统 Paper 日报】2027-01-01

## 📊 今日概览

今天 arXiv cs.IR 公告了 2027 年 1 月 1 日（Fri, 1 Jan 2027）的新论文，共 24 篇，其中推荐系统强相关 4 篇。本期最大亮点是两个"LLM × 推荐"的新玩法：一个让 LLM 直接改推荐模型的权重（WSP4Rec），一个把用户记忆压缩成隐向量让推荐 Agent 长期服役成本暴降 1247 倍（LaMR）。另外还有一篇很有意思的实测研究——营销话术怎么让 LLM 推荐时产生位置偏见，做电商的同学值得一看。

## 🔥 推荐系统论文深度解读

### 1. WSP4Rec: Towards Controllable Weight-Space Programming for Recommender Systems

📄 [arXiv:2612.50459](https://arxiv.org/abs/2612.50459) | arXiv preprint | Hongxu Ma, Hanchen Yang, Chenghou Jin, Jiaqi Wang, Wenqi Rao, Han Zhou, Bingzhe Yu, Renliang Qian, Jihong Guan, Peng Jiang, Qingpeng Cai, Shuigeng Zhou（暨南大学、中山大学、华为等）

**🗣️ 大白话：** 以前调推荐模型的方向（比如想削弱流行度偏差），要么重新收集数据再训练，要么搭一套复杂的在线学习系统。这篇论文走了一条野路子：让 LLM 直接读神经网络的权重，像"改代码"一样精准地"改权重"来达到目的。作者发现 LLM 确实能改，但经常"改过头"或者"改错地方"——比如想抑制热门商品，结果把用户的个性化偏好也一起干掉了。于是他们总结出四条"权重空间推理原则"（改哪里、往哪个方向改、改多大、影响范围可控），让一个"程序员 LLM"照着原则改，再让一个"批评家 LLM"照着原则验收，全程不需要数据也不需要前向推理验证。

**🔬 专业讲解：** 本文系统研究了权重空间编程（Weight-Space Programming, WSP）在推荐场景的应用，并首次提出"可编辑性-可控性鸿沟"（editability-controllability gap）：LLM 能 steering 学到的偏好，却难以在保持个性化信号的前提下精确控制干预效果。作者从推荐模型权重稀疏-稠密耦合的统计结构出发，推导出四条 Weight-Space Reasoning Principles：编辑定位（edit localization）、方向解耦（directional decoupling）、幅度控制（magnitude control）、行为可达性（behavioral reachability）。基于此构建 WSP4Rec 框架，采用 Principle-Guided Programmer + Principle-Guided Critic 双角色架构，在零数据、零前向约束下完成权重编辑。在两个真实领域、六种异构模型架构上的实验验证了可控性、样本效率和可组合性。对平台快速演化的优化目标（如公平性、去偏）而言，这条"免训练干预"路线值得关注。

---

### 2. LaMR: Latent Memory for Long-Horizon Recommendation Agents

📄 [arXiv:2612.50101](https://arxiv.org/abs/2612.50101) | arXiv preprint（19 pages） | Chengliang Liu, Haohao Qu, Wenqi Fan, Qing Li（香港理工大学）

**🗣️ 大白话：** 基于 LLM 的推荐 Agent 要长期服务一个用户，就得记住用户的全部历史。现在的做法是把历史写成文字笔记，每次都用 LLM 重写一遍——又贵又慢，还丢掉了协同过滤那种"人群共性"信号。LaMR 的思路是：别写日记了，把用户记忆变成 LLM 侧边一个固定大小的"隐向量状态"，写入、更新、读取全程不产出文字。效果很猛：在三个 InstructRec 基准上，HitRate@1 最高提升 2.4 倍，稳态服务成本最高降低 1247 倍，而且延迟基本恒定，不会因为历史变长而变慢。

**🔬 专业讲解：** 该工作针对长周期推荐 Agent 的记忆管理问题，指出现有 text-memory 方案的三大缺陷：额外 LLM 调用成本高、文本生成阻断梯度传播、丢失协同信号；而连续隐式记忆又面临多模态冷启动写入、固定容量读取稀释、无文本目标下的长程信用分配三大障碍。LaMR 的核心设计包括：（1）语义-协同码本（SCC）将冷热物品统一映射到共享码空间的紧凑连续 token，解决冷启动写入；（2）递归记忆更新（RMU）以无生成的方式将物品块压缩为请求无关的状态，实现近似无损压缩且延迟恒定；（3）锚定读取（anchored reading）在码空间做细粒度检索，与指令感知的 LLM 推理协同；（4）更新过程可微，链式下一物品预测为中间状态提供密集监督。消融实验验证了各组件的贡献。对于关注 LLM Agent + 推荐、推理成本优化的同学，这篇是本期必读。

---

### 3. ChoiceRec: Eliciting User Intent through Adaptive Multiple-Choice Questions for Interactive Recommendation

📄 [arXiv:2612.49707](https://arxiv.org/abs/2612.49707) | arXiv preprint | Jujia Zhao, Ruihao Yu, Xin Xin, Zhumin Chen, Suzan Verberne, Zhaochun Ren（山东大学、莱顿大学，通讯作者赵钊辰）

**🗣️ 大白话：** 交互式推荐让用户打字描述自己想要什么，但问题是：很多用户自己都说不清楚想要啥，而且系统也猜不到用户的回答会把用户画像更新成什么样。ChoiceRec 的做法很聪明：不让你自由发挥，而是给你出"选择题"——系统给出几个高层意图假设（比如"你是想找送礼的"还是"自己用"），你挑一个就行。认出自己想要的，比凭空组织语言容易多了。而且系统在出题之前就能预判每个选项会把对用户的认知更新到什么程度，值不值得问、什么时候问，都有贝叶斯一套账算得明明白白。

**🔬 专业讲解：** 本文提出基于选择的交互式推荐框架 ChoiceRec，将自由文本交互约束为显式的意图假设选择空间，带来双重收益：用户侧从"生成式"认知负担降为"识别式"，系统侧可在提问前预判每个回答对用户信念的更新效果。技术框架包含四个组件：贝叶斯隐式意图记忆、由推荐决策边界与记忆不确定性构造的决策敏感备选项（decision-sensitive alternatives）、基于信息价值（value of information）的提问时机决策，以及通过 Laplace 后验更新吸收每次选择。在三个公开数据集上，排序性能与交互效率均稳定超越 SOTA 基线。对做对话式推荐、主动询问策略（clarifying questions）方向的同学有直接参考价值。

---

### 4. From Brand Preference to Position Bias: How Marketing Claims Reshape LLM Product Recommendations

📄 [arXiv:2612.49494](https://arxiv.org/abs/2612.49494) | arXiv preprint（12 pages） | Xi Chu

**🗣️ 大白话：** 一个护肤品牌加了一句营销话术，就开始在 LLM 的推荐里赢了——但把两个产品的位置对调，它还赢吗？作者做了 2,219 次选择实验：让三个大模型在老牌劲旅和虚构挑战者之间二选一。不加任何文案时，老牌子 147 次全赢。挑战者加一句营销话术并排在前面后，90 组对比里赢了 44 组；而这 44 组里，把顺序反过来后有 19 组老牌子又夺回了多数票。GPT-4o-mini 20 组里翻了 13 组，Claude Sonnet 8 组里翻 6 组，Gemini Flash 16 组里一组都没翻（最稳）。结论：营销话术会把品牌偏好削弱到"刚好让展示顺序说了算"的程度。

**🔬 专业讲解：** 本文实证研究了营销文案与位置偏见（position bias）在 LLM 产品推荐中的交互效应。实验设计覆盖三个 LLM、2,219 次二选一决策，并在公开数据集（英文+中文四个护肤任务）上交叉验证。核心发现：（1）LLM 存在强烈的品牌先验（无干预时 incumbent 100% 胜出）；（2）营销声明可显著削弱该先验，但削弱幅度恰好落入位置偏见的敏感区间——当品牌偏好被削弱到与位置效应相当时，呈现顺序成为胜负手；（3）该效应模型间差异显著，Gemini Flash 对位置反转完全鲁棒；（4）属性分级实验（81 个系列、五级属性变化）显示位置间选择率的最大差异出现在属性首次改进处。对做电商 LLM 推荐、A/B 实验设计、排序公平性的同学，这是篇必读的"防坑"研究。

---

## 📋 其他论文速览

- **AMIS: Advanced Metadata Intelligent System**（arXiv:2612.50827）：面向出版行业的元数据智能系统，用 LLM 辅助图书元数据的抽取与管理。
- **Private Vector Search for Cloud-Native Databases**（arXiv:2612.50804）：云原生数据库上的隐私保护向量检索方案。
- **GRADE: Relevance-Aligned Grassmannian Subspace Compression for Dense Retrieval**（arXiv:2612.50340）：基于 Grassmann 子空间压缩的稠密检索向量降维方法，对齐相关性保持检索精度。
- **Bool-SPLADE: Expanding the Logical Expressivity of Learned Sparse Retrieval**（arXiv:2612.50101→2612.50164 系列，编号 2612.50164）：扩展学习式稀疏检索的逻辑表达能力，支持布尔语义组合。
- **Auditing Human-AI Agreement in E-Commerce Evaluation**（arXiv:2612.50085）：审计电商场景 LLM 评审与人类标注员的一致性，指出 Fleiss' kappa 混合评分可能掩盖模型与个体标注员的真实匹配率。
- **SURF: Expressive Structural Adaptation for Billion-Scale Link Prediction with Graph Foundation Models**（arXiv:2612.49730）：图基础模型在十亿级链接预测上的表达性结构适配方法。
- **Visibility in Generative Search: The Role of Engagement Signals**（arXiv:2612.49665）：生成式搜索中参与度信号如何影响内容可见性。
- **Living Evidence: a large language model-assisted platform for traceable, continuously updated evidence synthesis**（arXiv:2612.49624）：LLM 辅助的可追溯、持续更新的循证综述平台。
- **GainRank: Marginal-Gain Reranking for Deep-Research Agents**（arXiv:2612.49492）：面向深度研究 Agent 的边际增益重排序方法。
- **What Top-10 Checks Miss: Calibrating Retriever Upgrades Across Context Budgets**（arXiv:2612.49490）：研究不同上下文预算下检索器升级的校准评估，Top-10 指标会漏掉关键差异。
- **An Empirical Study of Hybrid Retrieval Gains under Conformal Filtering**（arXiv:2612.49484）：共形过滤下混合检索收益的实证研究。
- **AI Agents for Chemical Process Safety: Incident and Enforcement Analysis**（arXiv:2612.49463）：AI Agent 分析化工安全事故与执法记录。
- **Do search-augmented models cite their own developer's web properties more?**（arXiv:2612.49366）：基于 Search Arena 对战数据的配对分析，检验搜索增强模型是否偏向引用自家开发者网络资产。
- **EasyMem: Making Long-Term Conversational Memory Easier for Smaller Language Models**（arXiv:2612.50633）：让小参数量 LLM 更容易拥有长期对话记忆的框架。
- **What Aggregate Accuracy Hides in Multimodal Agent Memory**（arXiv:2612.50504）：揭示多模态 Agent 记忆聚合准确率掩盖的细粒度问题。
- **STLQ++: Efficient Index Construction and Search with Topological Linkage Vector Quantization**（arXiv:2612.50427）：拓扑链接向量量化的高效向量索引构建与检索。
- **Arena-OM: Agent Harness for Ontology Matching Evaluation**（arXiv:2612.50420）：本体匹配评估的 Agent 测试框架。
- **Prefill-Only Inference-Cost Attacks and Defenses in Reasoning RAG via Conflict-Induced Hesitation**（arXiv:2612.50090）：通过冲突诱导犹豫对推理型 RAG 发起的纯预填充推理成本攻击及防御。
- **Keeping Weak Signals in View: A Network-Based Approach to Text Mining for Foresight in Space Research**（arXiv:2612.49400）：面向航天研究前瞻文本挖掘的弱信号网络分析方法。
- **Where Semantic Cache Verifiers Break: Minimal Pairs, Uncertainty, and Calibration Drift**（arXiv:2612.49380）：研究语义缓存验证器在最小对立对、不确定性与校准漂移下的失效边界。
