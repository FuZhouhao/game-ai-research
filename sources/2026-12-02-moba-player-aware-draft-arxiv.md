# 源文归档｜MOBA 选人：玩家感知的价值函数与候选推荐（arXiv 2611.38325）

- **标题**：Drafting for the Players: Player-Aware Values and Proposals for MOBA Draft Search
- **原始 URL**：https://arxiv.org/abs/2611.38325
- **抓取日期**：2026-12-02（论文 v1 提交 2026-11-27 22:12:22 UTC，91 KB）
- **类型**：学术论文摘要页（cs.AI / cs.LG，arXiv abs 页逐字存档）
- **作者**：Max Segan, Ernest Pysher, Hod Lipson
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 评测协议可抄：用「玩家后续在所获推荐英雄上的真实战绩」来给 drafter 打分（而非只看模型预测准确率），84,658 场 Heroes of the Storm 排名对局、后验 patch 未改动——离线数据+未来实绩的无泄漏评测设计。
- 结论结构清晰可复用：玩家信息把预测准确率 57.2%→62.7%；价值与候选两侧都要「玩家感知」才有效（只改价值侧反输 player-aware greedy 3.3 分，因为候选仍来自群体行为）；纯查玩家感知先验（play-time 零搜索）不显著逊于完整搜索——「学一个好的先验 > 运行时搜索」的又一例证。
- 安全性指标顺带可借鉴：drafter 推荐阵容落在覆盖良好区间（1.3% 队伍低于辅助位下限 vs 人类 6.3%），推荐系统「不出格」的量化方式。

## 原文全文存档

> 以下为 2026-12-02 抓取的 arXiv abs 页元数据与摘要全文存档，保留原文措辞；版权归原发布方（arXiv / 作者），仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2611.38325] Drafting for the Players: Player-Aware Values and Proposals for MOBA Draft Search

- Authors: Max Segan, Ernest Pysher, Hod Lipson
- Comments: 21 pages: 11-page main paper and 10-page supplementary material
- Subjects: Artificial Intelligence (cs.AI) ; Machine Learning (cs.LG)
- 提交历史：[v1] Fri, 27 Nov 2026 22:12:22 UTC (91 KB)

> Abstract: A draft model for a multiplayer online battle arena game is a learned value function that scores a draft by its chance of winning, and a search drafter picks heroes by optimizing it. On 84,658 ranked Heroes of the Storm games from a later, untouched patch, adding the ten players raises accuracy from 57.2% to 62.7%. We score drafters by the players' later real results on the heroes each drafter gives them. Search over a hero-only value shows no detected gain over one-step greedy drafting, and adding the players to the value alone loses 3.3 points to player-aware greedy, because the candidate heroes still come from population behavior. When both the value and the candidates know the players, our drafter beats player-aware greedy by 2.2 points and the players' own drafts by 2.8 on those later results. The gain lies in the learned player-aware prior: picking straight from it, with no search at play time, is not detectably behind the full drafter, while a flat prior over greedy's candidates loses 3.6 points. The drafter stays on well-covered compositions, with 1.3% of its teams below a support floor against 6.3% of human teams.

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的 arXiv abs 页快照，「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。abs 页无代码链接，数据集是否公开「未及抓取（正文 PDF 未下载）」。收录说明：提交于 2026-11-27，为窗口放宽边界日期，按放宽规则收录。

- **关联条目**：daily/2026-12-02.md 条目 28
