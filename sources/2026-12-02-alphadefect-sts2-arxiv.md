# 源文归档｜AlphaDefect：Slay the Spire 2 专家级 AI（arXiv 2611.31076，v2）

- **标题**：AlphaDefect: Expert-Level AI for Slay the Spire 2
- **原始 URL**：https://arxiv.org/abs/2611.31076
- **抓取日期**：2026-12-02（v1 提交 2026-11-23 17:28:31 UTC；v2 修订 2026-11-29 07:15:59 UTC，3,025 KB；经 v2 收录）
- **类型**：学术论文摘要页（cs.AI / stat.ML，arXiv abs 页逐字存档）
- **作者**：Qiyue Chen, Taian Yu, Junpei Komiyama（v2 注：Removed the fourth author based on his request）
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 「一个角色一张 PPO 网络包办整局所有决策（战斗内外）」的极简架构，在卡牌构筑 roguelike 上做到专家级——对小团队做回合制游戏 AI 对手/测试 agent 是最可抄的架构选择（比 MoE/多网络简单得多且有效）。
- 状态编码三板斧：实体记录（卡/遗物/敌人经学习 embedding 识别）+ 游戏数据属性 + 引擎计算的公开信息后果（consequences）；消融显示「无身份编码 = 一局不胜」「无后果特征 = 掉 8.3 分」——做游戏 RL 特征工程时的优先级排序证据。
- 测试时搜索（test-time search）在 greedy 基础上把胜率再抬 5-6 个百分点（62-77% → 68-80%），「推理期多算」是免重训的即用增益手段。

## 原文全文存档

> 以下为 2026-12-02 抓取的 arXiv abs 页元数据与摘要全文存档，保留原文措辞；版权归原发布方（arXiv / 作者），仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2611.31076] AlphaDefect: Expert-Level AI for Slay the Spire 2

- Authors: Qiyue Chen, Taian Yu, Junpei Komiyama
- Comments: v2. Removed the fourth author based on his request
- Subjects: Artificial Intelligence (cs.AI) ; Machine Learning (stat.ML)
- 提交历史：[v1] Mon, 23 Nov 2026 17:28:31 UTC (3,027 KB)；[v2] Sun, 29 Nov 2026 07:15:59 UTC (3,025 KB)

> Abstract: Slay the Spire 2 (STS2) is a single-player deck-building game that requires long-term planning under heavy randomness. We present AlphaDefect, an expert-level AI system for STS2: for each character, one network trained with proximal policy optimization (PPO) makes every decision of a run, in combat and outside it. At the highest difficulty, Ascension 10, on two versions of the game current in November 2026 and on test seeds not played in training, AlphaDefect wins 62-77% of runs across six characters with greedy play and 68-80% with test-time search, after 1.3 to 6.7 billion decisions of training per character; runs uploaded by human players of all levels are won 11-20% of the time at the same difficulty. The networks read the game as entity records that identify each card, relic and enemy through a learned embedding and attributes from the game data, together with consequences of public information computed by the engine. Ablations show how much the agent depends on this encoding: without these identities, the network did not win a single run, and without the computed consequences it won 8.3 points fewer. To our knowledge, AlphaDefect is the strongest publicly reported STS2 agent as of November 2026.

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的 arXiv abs 页快照，「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。abs 页无代码链接，是否开源「未及抓取（正文 PDF 未下载）」。v2 作者变更备注按原文照录。收录说明：v1 提交 2026-11-23 早于常规窗口，因其 v2 修订于 2026-11-29（窗口内）且为 11 月 STS2 最强公开 agent，按窗口放宽规则经 v2 收录。

- **关联条目**：daily/2026-12-02.md 条目 26
