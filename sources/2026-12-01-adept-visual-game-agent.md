# 源文归档｜ADEPT：程序化专家做逐步监督训练视觉游戏智能体（arXiv 2611.37849）

- **原始 URL**：https://arxiv.org/abs/2611.37849
- **抓取日期**：2026-12-01（论文 v1 提交 2026-11-27）
- **类型**：学术论文摘要页（cs.AI，web_reader 抓取 arXiv abs 页）
- **作者**：Zhuotong Zhou, Qian Zeng, Zijun Liu, Wentao Liu, Biao Yuan, Siyu Song, Jingying Zhou, Youjia Li, Xiaokun Wang, Min Ji, Ji Wan
- **关联条目**：daily/details/2026-12-01-academic-art-audio.md 条目 33
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 「程序化专家」一鱼两吃：读游戏内部状态，训练时既当离线示范者（合成高成功率验证轨迹）又当在线逐步裁判——不依赖人工示范数据，对小团队做游戏自动化测试是低成本数据管线思路。
- 两个监督稀释点的对症处理值得记：冗长 rationale 稀释动作监督（Action-Focused SFT 对抗）、长程稀疏终局奖励（截断 rollout + 专家奖励的 on-policy 学习），都不增加推理期开销。
- 量化结果：九款游戏 45 任务，对最强 VLM baseline 成功率 +39.7%、进度率 +38.6%、任务覆盖 +40.0%——键鼠原生动作（非抽象动作空间）直出。

## 原文全文存档

> 以下为 2026-12-01 经 web_reader 抓取的 arXiv abs 页元数据与摘要全文存档，保留原文措辞；版权归原发布方（arXiv / 作者），仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2611.37849] ADEPT: Expert-Guided Policy Learning for Visual Game Agents via Action-Focused Step-Level Supervision

- 提交时间：2026-11-27 18:10:08 UTC（v1，6,403 KB）
- 作者提交：From: Zhuotong Zhou
- 分类：cs.AI

> Abstract: Training visual game agents that map multimodal observations directly to native keyboard-and-mouse actions is challenging: offline imitation suffers from costly data collection, diluted action supervision, and poor generalization to unseen states, whereas online reinforcement learning struggles with sparse terminal rewards over long horizons. We propose Apprentice, a three-stage framework that trains a unified visual game agent across diverse games, leveraging lightweight programmatic experts that read internal game states during training as both offline demonstrators and online step-level judges. First, programmatic experts synthesize verified gameplay trajectories at high success rates, which are annotated offline with step-level rationales and goals. Second, Action-Focused Supervised Fine-Tuning cold-starts the agent while counteracting supervision dilution from verbose rationales and repetitive waiting steps without extra inference latency. Third, Expert-Guided On-Policy Learning updates the agent over truncated rollouts via criticality-adaptive on-policy imitation and expert-rewarded policy optimization, providing dense step-level supervision to generalize to unseen states. Across 45 tasks from nine games, our trained agent outperforms the strongest VLM baseline by 39.7% in success rate, 38.6% in progress rate, and 40.0% in task coverage.

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的 arXiv abs 页快照（web_reader 原样提取），「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。
