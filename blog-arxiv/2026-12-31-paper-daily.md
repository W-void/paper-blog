---
title: "【推荐系统 Paper 日报】2026-12-31"
date: 2026-12-31
authors: [wangshuli]
tags: [推荐系统, Paper日报, arxiv]
km_source: "https://km.sankuai.com/collabpage/2813263785"
---

# 【推荐系统 Paper 日报】2026-12-31

## 📊 今日概览

今天是 2026 年最后一个交易日（也是最后一个 arXiv 更新日），arXiv cs.IR 公告日期为 12 月 31 日（周四），共更新 14 篇论文，其中推荐系统强相关 3 篇。本期最大亮点是快手发布的工业级 LLM 生成式检索框架 KAD——已在电商广告场景全量上线，A/B 实验 GMV +2.23%，日服务 4 亿+ 用户，堪称"LLM 推荐落地"的年度收官之作。此外还有一篇单步扩散生成推荐（SwiftDiff）和一篇长序列推荐记忆检索（CMR）值得关注。

## 🔥 推荐系统论文深度解读

### 1. From Pretrained LLMs to Industrial Generative Retrieval: Adaptation, Personalization, and Efficiency

📄 [arXiv:2612.48404](https://arxiv.org/abs/2612.48404) | 快手 KAD 框架 | Zida Liang, Shuhang Chen, Wencai Ye, Chaoyi Wang, Wenbin Luo, Wenjin Wu, Peng Jiang 等

**🗣️ 大白话：** 快手把"用大模型做推荐召回"这件事真正跑到了线上。核心思路是：让 LLM 直接读用户的上下文（兴趣画像、行为文本），一步生成商品/内容的语义 ID（SID），相当于让大模型当"推荐引擎"。但要落地得闯三关：怎么让通用大模型学会推荐领域知识还不忘本、用户画像文本太长塞不进有限输入、以及线上高吞吐解码扛不住。KAD 对症下药给了三件套：WideTuning（给 FFN 网络扩几条可训练"新通道"腾出适配容量，配合多任务继续预训练 + 检索 SFT）、软 token 压缩长画像 + InterGate 门控（中间层残差融合动态加权）、GRBeam（无状态后缀回放，砍掉 beam search 的解码状态显存开销）。最终线上 A/B 电商广告收入 +2.23%，已在快手 App 全量部署，日服务 4 亿+ 用户。

**🔬 专业讲解：** 这是一篇工业界 LLM 生成式检索（Generative Retrieval）的系统化落地工作，三个贡献分别对应三个工程瓶颈：① 适配容量与灾难性遗忘的权衡——WideTuning 在预训练 FFN 上扩展可训练通道，配合多任务 CPT 与检索监督微调实现 SID grounding 与个性化能力注入；② 长文本用户画像的输入预算约束——将全局画像压缩为一小组 soft tokens，通过中间层残差融合的 InterGate 交互门控做动态加权；③ 混合注意力（hybrid-attention，即 GQA/线性注意力混合架构）下的宽束生成效率——GRBeam 利用无状态后缀回放（stateless suffix replay）复用 KV 缓存状态，降低宽 beam 解码的显存峰值。对做 LLM4Rec 落地的同学来说，这篇的三个模块基本都是可以直接抄作业的工程方案，开源代码在 [GitHub](https://github.com/Greek-Guardian/KADllm)。

---

### 2. Replacing Serial Denoising with Parallel Mixtures for Generative Recommendation

📄 [arXiv:2612.48268](https://arxiv.org/abs/2612.48268) | 清华系（Siran Chen, Songming Zhang 等） | Siran Chen, Songming Zhang, Yunqi Mi, Yuxiao Luo, Beibei Kong, Lei Cheng, Chengxiang Zhuo, Zang Li

**🗣️ 大白话：** 生成式推荐现在两条主流路子——自回归吐 SID，或者扩散模型多步去噪恢复 SID——都有个共同的毛病：**解码是串行的**，去噪步数一多、beam 一宽，推理成本就爆炸。这篇 SwiftDiff 的想法很妙：别一步步去噪了，把"跨位置依赖"的建模从**串行深度**搬到**并行宽度**上——一次前向传播里，用一组共享主干、用户条件化的并行混合分支（JUMP）直接把整个 SID 的联合分布端出来，一步到位。再配上 FlashJUMP 融合 GPU 算子做全库打分、HAT 用历史行为偏置修正分布。六个 Amazon 数据集上精度领先，延迟低了几个数量级；JUMP 还能当即插即用解码器，把三个扩散推荐主干加速 23-140 倍不掉点。

**🔬 专业讲解：** 该工作将生成式推荐中的离散扩散（discrete diffusion）去噪过程重构为单步（one-pass）联合分布预测。核心模块 JUMP（Joint User-Conditioned Mixture Prediction）以用户条件化的并行混合分支建模联合 SID 分布，所有分支共享单次主干评估，将 T 步串行去噪的 O(T) 次前向压缩为 1 次；HAT（History-Aware Tilting）在输出分布上施加由历史行为导出的倾斜修正以注入个性化偏好。实验证明其作为 plug-and-play 解码器对多个扩散推荐基座（23-140× 加速无精度损失）的通用性，本质上是把"扩散模型慢"这个落地拦路虎给拆了，工程价值突出。

---

### 3. CMR: Content-Anchored Selective Memory Retrieval for Long-Sequence Recommendation

📄 [arXiv:2612.48366](https://arxiv.org/abs/2612.48366) | 华为系（Pinbo Wang, Zhijie Lai 等） | Pinbo Wang, Zhijie Lai, Yimei Zhang, Ruiji Xu, Linan Zhu, Zhi Liu, Guojiang Shen, Xiangjie Kong 等

**🗣️ 大白话：** 长行为序列推荐的一个现实痛点：用户历史动辄几千条，但真正影响下一次点击的没几条，而且序列里的 item ID 换个目录（catalog）就全废了。这篇 CMR 研究一个很有意思的设定——"预算受限的读取"：模型只准从历史里挑 B 条读，还得保证换目录时这套读取规则依然能用。做法是把读取建模成"受控对比"（让增益可归因：到底是读得多还是选得准），并把最有选择性的读出锚定在**离线构建、冻结不动的内容 key** 上——换目录只需重建 key，不需要重训模型。Amazon Books 和 Yelp18 上全面超越基线。

**🔬 专业讲解：** CMR 针对长序列推荐的两个被忽视的问题：① 增益不可归因（长历史带来的提升无法区分来自"读取更多"还是"选择更准"）；② ID-based key 的目录耦合性（换 catalog 后学习到的 identifier key 退化）。方法上将固定预算 B 下的读出组织为受控比较实验，并以离线冻结的内容锚点（content-anchored keys）作为检索底座，使 catalog 迁移成本仅为重建离线 key。这个"内容锚定 + 受控归因"的实验设计方法论对做序列推荐评测的组也很有参考价值，代码开源。

---

## 📋 其他论文速览

- **FrontierScholar: Mapping Scientific Progress to Navigate Research Frontiers**（arXiv:2612.48820）：构建分层文献 wiki，让 AI 科研 agent 从"以论文为中心"转向"以知识为中心"探索，提升检索召回与 idea 新颖度。
- **Rethinking Visual Document Retrieval with Agentic Search using Learned Sparse Representations**（arXiv:2612.48794）：学习型稀疏检索 + 倒排索引 + agentic search 在视觉文档检索上追平甚至超越稠密检索基线。
- **Reason2Vec: Dense Retrievers Can Teach Themselves with LLM Reasoning**（arXiv:2612.47471）：把 LLM 推理文本当训练期"特权信息"蒸馏进稠密检索器，推理型检索 BRIGHT 上 nDCG@10 达 44.5，测试时零 LLM 调用。
- **Query Expansion with Knowledge Graphs via Activation Steering in Dense Retrievers**（arXiv:2612.47634）：KG-Steer 用激活转向把知识图谱三元组注入检索器隐层而非拼接查询文本，免训练且更抗查询漂移。
- **SparseMem: LLM-Free Sparse Retrieval for Long-Term Conversational Agent Memory**（arXiv:2612.47959）：用学习型稀疏表示同时编码语义与结构信息做长程对话记忆检索，比 LLM 方案快 150-3600 倍。
- **Learning What to Keep: Online Semantic Retention for Long-Horizon LLM Contexts**（arXiv:2612.48925）：SAVOR 策略联合打分 B+1 个候选淘汰项，解决长程 agent 上下文压缩时"留什么"的在线决策问题。
- **RoboDB: Retrieval-Augmented Robot In-Context Learning from Internet Demonstrations**（arXiv:2612.48582）：从 Hugging Face 1.1 万+ 数据集清洗索引机器人演示，"机器人 RAG"让真机任务成功率 47% → 67%。
- **Simeron Recall pairs dual-plane retrieval with encrypted and one-bit memory**（arXiv:2612.48768）：加密压缩存储 + 一比特权重库 + 冻结模型重排的检索系统，零明文泄漏下的存储-精度边界探索。
- **Reproducing Three Knowledge Tracing Models**（arXiv:2612.48888）：复现审计发现三个知识追踪模型存在答案泄漏路径（网络通路/预计算查表/兄弟行重复），修复后领先优势消失，对推荐系统评测同样有警示意义。
- **Choosing Pseudonym Scope for Text Deduplication**（arXiv:2612.47996）：法院文书去重中伪名范围的选择——能用原文就先匹配再替换，仅有伪名文本时需报告判决书损失。
- **ATLAS - Actionable Topic Learning At Scale**（arXiv:2612.47363）：无监督聚类 + LLM 迭代精炼 + 蒸馏成 T5 分类器的主题建模系统，推理成本比逐文档 LLM 标注便宜 71-213 倍。
