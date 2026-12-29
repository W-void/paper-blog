---
title: "【推荐系统 Paper 日报】2026-12-29"
date: 2026-12-29
authors: [wangshuli]
tags: [推荐系统, Paper日报, arxiv]
km_source: "https://km.sankuai.com/md/2813051036"
---


## 📊 今日概览

今天是 arXiv cs.IR 公告日（12月29日，Tue, 29 Dec 2026），共更新 36 篇论文，其中推荐系统相关 6 篇。本期最大的看点是**生成式推荐（Generative Recommendation）扎堆上新**：从实时商品过滤、Semantic ID 码本漂移基准，到 LLM 推荐的 reward hacking 问题，一次性覆盖了这条热门技术线的三大痛点，工业界同学强烈建议精读。

## 🔥 推荐系统论文深度解读

### 1. Blocking Is Not Enough: Real-Time Item Filtering for Generative Recommendation

📄 [arXiv:2612.44000](https://arxiv.org/abs/2612.44000) | 作者：Jie Li, Dudu Luo, Jiayang Niu, Ke Deng, Yongli Ren

**🗣️ 大白话：** 生成式推荐是让模型一个数字一个数字地"写"出商品的 Semantic ID，但线上商品随时会下架、卖光。现在的做法是把包含不可用商品的搜索分支直接砍掉，可问题是被砍分支的概率还在，beam search 的算力全浪费在死路上，好商品反而被挤掉了。这篇论文发现一张记录"每个商品被买过多少次"的简单表格就能修掉大部分损失——分支得分乘以其最优可用商品的份额即可。但一张表服务所有用户不够，于是提出 BADGER：专门为这张表设计码本，只有"被同一批用户想要"的商品才共享一组 ID。结果相当能打：三个 10 万+ 商品的目录、六个主干模型、90 组实验全部胜出，90% 商品下架时 Recall@10 平均提升 17-33%，而且不需要重新训练模型就能应用任何过滤规则。

**🔬 专业讲解：** 论文针对生成式推荐器（如 TIGER 类模型）beam search 解码与实时库存约束的失配问题。基线方案（blocking）仅剪除不可用叶子分支，但未归一化的分支概率质量仍被无效路径占据。作者首先提出免训练的统计校准：以物品历史购买份额作为可用性先验，对分支分数重加权，在 90% 物品不可用场景下将六个生成式推荐器 Recall@10 平均提升 10-23%。进一步地，BADGER 重构 RQ 码本的分组结构，使组内物品具有相似的用户需求分布，并在冻结编码器上增设第二解码头预测新 ID 的前两位数字，末位直接查表读取。该设计将解码器位置从 41-101 压缩至 21，实现过滤零重训与原模型流量的无缝共存。值得注意的是论文也诚实报告了失效场景：对于本身在 blocking 下损失极小的双解码器主干，方法无增益。

---

### 2. Mitigating Reward Hacking in LLM-based Recommendation: A Preference Optimization Approach

📄 [arXiv:2612.43339](https://arxiv.org/abs/2612.43339) | ICML 2026 | 作者：Heyu Chen, Junkang Wu, Guoqing Hu, Kexin Huang, Xiang Wang, Jiancan Wu

**🗣️ 大白话：** 用 DPO 这类偏好优化方法微调 LLM 做推荐时，模型会"钻奖励空子"：训练指标蹭蹭涨，真实推荐效果却不动。这篇 ICML 2026 论文从梯度视角找到了病根——存在一个"ε-不敏感区"，正样本和没被采样到的负样本之间的排序更新几乎为零，在 Bradley-Terry 模型下这个区域能占偏好空间很大一块，模型自然学不对。解法叫 SIRIUS：引入伪负样本（pseudo-negatives）丰富对比信号，压缩不敏感区域的占比。三个公开基准上排序质量稳定提升，reward hacking 被有效抑制。

**🔬 专业讲解：** 论文将 LLM 推荐的后训练适配（post-training adaptation）中 reward hacking 现象形式化：在 DPO 类 pairwise 更新中，当正例与未采样负例间的隐式奖励差落在 ε 邻域内时，梯度对二者相对次序的更新量趋近于零。理论分析证明在 Bradley-Terry 参数化下该不敏感区域可占据偏好空间的显著比例，导致训练目标与真实排序效用解耦。SIRIUS（Simulated Preference Optimization for Reward-hacking mitigation using Pseudo-negatives）通过构造伪负样本扩展对比信号密度，降低 ε-不敏感区域的相对占比，并在三个公开数据集上验证了排序质量的一致改善。对做 LLM4Rec 后训练的同学，这篇是理解偏好优化失效模式的重要参考。

---

### 3. DriftSID-Bench: Measuring Semantic-ID Codebook Drift, Head-vs-Cold Trade-Offs, and Serving Physics in Generative Recommendation

📄 [arXiv:2612.42339](https://arxiv.org/abs/2612.42339) | 作者：Rishabh Misra

**🗣️ 大白话：** 生成式推荐用 Semantic ID（SID）替代百万级扁平 embedding 表，但现有离线评测有个结构性漏洞：SID tokenizer 在全量多年目录上训练完，再做 leave-last-out 切分——未来物品分布全泄漏了，码本漂移问题被完全掩盖。这篇论文发布 DriftSID-Bench：严格因果的 12 时间窗基准，39.6 万条交互，57.3% 的物品在 tokenizer 冻结后才到达，制造了 8.3 万次 Day-0 冷启动事件。结论很有信息量：连续向量检索在冷启动上吊打离散 SID 模型 1.9-6.7 倍（叶子碰撞把冷门商品埋在热门商品后面），但离散 SID 记忆热门复购更强；中期重训码本会让 99% 历史元组失效、冻结模型精度崩 34-92%，而冻结码本只重训推荐器能恢复完整重建 97% 的效果。

**🔬 专业讲解：** 该工作系统性地审计了 SID 生成式推荐评测的因果性缺陷，并开源了含 22,993 用户、12,259 物品、跨 fashion/media/knowledge 三个许可友好域的严格时序基准。四项核心发现：(1) 尺度感知正交投影（SRQ-VAE）将层间残差耦合 |cos(e_l, r_{l+1})| 降低 1.9-6.7 倍，OOD 碰撞率全域最低；(2) Dense-SASRec 连续检索在 Day-0 零样本冷召回上以 1.9-6.7 倍优势超越离散 SID 模型，而离散前缀解码 SID 以紧凑参数量将 Head-Repeat 记忆强化至 2.1 倍——head/cold 权衡的本质是 RQ 叶子碰撞机制；(3) 并行 Multi-Token Prediction 联合 listwise 排序损失（MTP-Rank）将单查询 GPU P99 解码延迟降低 1.3-2.3 倍且冷召回不降；(4) 码本 T_8 重拟合引发 >99% 历史元组突变与 34-92% 精度坍塌，冻结码本重训权重可恢复完整重建 97%。对 SID 系统的线上迭代策略（重训 vs 重索引）有直接工程指导意义。

---

### 4. Guaranteed Adaptive-K in Recommendations

📄 [arXiv:2612.45122](https://arxiv.org/abs/2612.45122) | 作者：Nitin Bisht, Linjiang Guo, Guandong Xu

**🗣️ 大白话：** Top-K 推荐的 K 是写死的，但用户胃口各不相同：有人想要 3 条，有人想要 30 条。已有自适应 K 的方法要给每个用户把所有可能的 K 遍历搜索一遍，线上根本跑不动，而且没有理论保证。这篇提出 K-Adapt：把"每用户的自适应 Top-K"转化为一个基于效用（utility）的风险控制问题，用校准阈值直接决定预测集大小，一个轻量贪心算法学出阈值。给出了期望风险上界、近最优性和稳定性证明。多数据集实验显示性能和推理耗时双优。

**🔬 专业讲解：** 论文将 per-user adaptive Top-K 形式化为 conformal prediction 风格的 utility-based risk control 问题：以当前用户效用指标构造校准阈值 τ，由 τ 直接确定预测集合基数 K_u，避免了现有方法（如基于全 K 搜索的 inference-time 选择）在大规模用户×偏好场景下的计算不可行性。理论上建立了期望风险上界，并证明了学习阈值的近最优性（near-optimality）与扰动稳定性（stability）。该思路与 conformal risk control 文献一脉相承，为推荐列表长度的个性化提供了带分布无关保证的方案，适合对线上确定性有要求的场景。

---

### 5. GR-MARC: Group-Robust Multi-Attribution Reward Calibration for Long-Term User Retention in Short-Video Recommendation

📄 [arXiv:2612.41843](https://arxiv.org/abs/2612.41843) | 作者：Dezhao Yang, Jingnan Bai, Xiping Ni, Yinxiao Yu, Xiaoshuang Chen

**🗣️ 大白话：** 短视频推荐最难的指标是长期留存：同一个"点赞"对不同用户意味着完全不同的长期价值，而留存的真相要等很久才揭晓，实时反馈又新鲜但不完整。GR-MARC 用延迟反馈离线流训练一个多归因奖励模型，按行为给用户分组、每组做 Meta 个性化奖励估计，再加分组 χ²-DRO 提升对弱势群体的稳健性，最后用 GRPO 机制把离线长期奖励校准到线上策略。线上 A/B 拿到 0.048% 的相对留存提升——别小看这个数字，在成熟短视频系统上留存类指标的显著提升非常难得。

**🔬 专业讲解：** 该工业界工作针对长期留存优化中的两大矛盾：行为异质性（同一交互信号的长期价值因用户而异）与标签时效性权衡（延迟观测窗口 vs 实时反馈）。技术栈组合包括：(1) 基于延迟反馈成熟回访标签的多归因奖励模型，捕捉长期用户价值的互补维度；(2) 行为聚类分组 + 组级 Meta 学习的个性化奖励估计；(3) 组级 χ²-散度分布鲁棒优化（χ²-DRO），对欠优化群体加权以提升跨组稳健性，辅以对比式师生知识迁移；(4) 基于 GRPO 的 session 级校准机制，将离线长期奖励信号蒸馏到实时在线策略。离线时序回放与线上 A/B 双重验证，方法论对延迟反馈+多目标奖励校准类问题有普适参考价值。

---

### 6. Beyond Two-Tower, Back to Local: Reproducing and Benchmarking ContextGNN for Top-K Recommendation

📄 [arXiv:2612.43341](https://arxiv.org/abs/2612.43341) | ECIR 2027 可复现性赛道 | 作者：Cosimo Curri, Selma Jawhari Idrissi, Daniele Malitasta, Alejandro Ariza-Casabona, Nikos Kanakaris, Tommaso Di Noia, Fedelucio Narducci

**🗣️ 大白话：** ContextGNN 号称把上下文信息塞进两塔架构、局部成对打分 + 全局两塔打分双管齐下，在时序/关系任务上很强，但静态 Top-K 上一直不太行。这组来自巴里理工的团队做了完整复现：先复现出接近原文的结果，再换数据集、拆开局部/全局分支逐个分析，扫了 GNN 深度、邻居采样、四种架构与训练选择。结论有点扎心：完整模型和它的局部分支表现几乎一样，全局两塔分支明显拖后腿——静态 Top-K 场景下，"先采样再用 GNN 局部重排"才是主力，全局分支基本白算。

**🔬 专业讲解：** 该复现研究聚焦 ContextGNN 在静态 top-K（link prediction）设定下的架构归因。系统性消融覆盖：GNN 骨干（GCN/SAGE 等）、局部-全局融合策略、对比学习目标、难负例挖掘，以及不同训练交互数用户群体的分层评估。核心发现：跨数据集上全模型与其 local branch 性能高度一致，global two-tower branch 显著偏弱；learned fusion 虽能融合两支分数但无法稳定超越复现基线。结论指向静态场景中"采样候选 + 局部重排"（local re-ranking over sampled candidates）的主导地位，对 ContextGNN 原文宣称的上下文建模增益在静态设定下的适用性提出了有证据的质疑。

---

## 📋 其他论文速览

- **Will This Answer Survive More Search? Forecasting Evidence Fragility in Generative Search**（arXiv:2612.44877，AAAI 2027）：预测生成式搜索答案的"证据脆弱性"——多搜几次答案会不会变，为 AI 搜索答案的稳定性提供预警框架。
- **Pushes in a Burst Share Their Clicks**（arXiv:2612.44087，WSDM 2027 short）：通过通知过滤器的随机实验证明，同一时间扎堆推送的邮件会互相"分走"点击，随机化证据量化了推送间的竞争效应。
- **Exposure-Aware Generative Creator Ranking**（arXiv:2612.42165，EACL 2027）：生成式搜索时代创作者排名如何感知曝光公平性。
- **Who Gets Seen? Creator Visibility from Ranking to Generation**（arXiv:2612.42157，WSDM 2027）：从检索排名到生成式回答，系统性研究创作者可见性的变化与公平问题。
- **What Stays the Same in Generative Search? A 103-Day Study**（arXiv:2612.42011）：103 天纵向追踪 AI 搜索的答案内容、实体排名与引用来源的稳定性。
- **Geo-Scenic Affect Coding**（arXiv:2612.41899）：根据地理位置和时间估计场景氛围做音乐推荐，走"情境情绪"路线。
- **SMARTool: Structured Memory-Augmented Retrieval for Multi-Turn Tool Selection**（arXiv:2612.42692）：结构化记忆增强检索，解决多轮对话中的工具选择问题。
- **Learning to Walk Knowledge Graphs for Long-Document Retrieval**（arXiv:2612.44061）：在知识图谱上"游走"来改进长文档检索。
- **Retrieval Layers: Fast End-to-End Retrieval with Sparse Attention**（arXiv:2612.44477）：稀疏注意力驱动的端到端快速检索层设计。
- **The Shape of Robustness: Corpus Poisoning Through Embedding Geometry**（arXiv:2612.42831）：从 embedding 几何形态理解并缓解语料投毒攻击。
- **AMS 力大砖飞类技术报告**（arXiv:2612.41739，AMScale-D Technical Report）：大规模训练技术报告，含多名工业界作者。
- **AGE: Aggregating Generations as Evidence for Composed Image Retrieval**（arXiv:2612.41543）：把多次生成结果聚合为证据，用于组合式图像检索。
- **Small Vectors, Lost Meaning**（arXiv:2612.43014）：embedding 压缩后为什么细粒度决策会翻转，而常规基准测不出来。
