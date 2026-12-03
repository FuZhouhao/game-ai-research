# 源文归档｜SpireBench：用 Slay the Spire 评测 agentic 模型长程策略（arXiv 2610.12596）

- **标题**：SpireBench: Evaluating Long-Horizon Strategic Play of Agentic Models with Slay the Spire
- **原始 URL**：https://arxiv.org/abs/2610.12596
- **抓取日期**：2026-12-03（论文 v1 提交 2026-10-08 18:18:19 UTC，2,011 KB；v2 修订 2026-12-01 17:53:26 UTC，8,576 KB——按窗口放宽规则经 v2 收录，v1 早于常规窗口）
- **类型**：学术论文摘要页（cs.AI / cs.CL / cs.LG，arXiv abs 页逐字存档）
- **作者**：Scott C. Lowe, Sander W. Keemink（2 人）
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 首个给模型完整原版商业 roguelike 卡牌构筑游戏的 harness：完整一局而非单场战斗，天然把「长程策略」从短回合评测里剥离出来。
- 诊断结论具体可迁移：①强模型强在短期决策；②所有模型都在中期风险上失准——保血量而非追求能变强的更大收益；③谜题套件显示「收益越远判断越差，即使结果确定」；④改写游戏术语后性能下降证明部分能力靠先验记忆；⑤跨局记忆常错且过度谨慎，模型不能可靠地从自己写的记忆改进。
- 与 12-02 收录的 AlphaDefect（STS2 专家 RL）形成对照组：LLM 与专家的差距随局长拉大，而 RL 可达专家级——选路线时的证据。

## 原文全文存档

> 以下为 2026-12-03 抓取的 arXiv abs 页元数据与摘要全文存档，保留原文措辞；版权归原发布方（arXiv / 作者），仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2610.12596] SpireBench: Evaluating Long-Horizon Strategic Play of Agentic Models with Slay the Spire

- Authors: Scott C. Lowe, Sander W. Keemink
- Subjects: Artificial Intelligence (cs.AI); Computation and Language (cs.CL); Machine Learning (cs.LG)
- 提交历史：[v1] Thu, 8 Oct 2026 18:18:19 UTC (2,011 KB)；[v2] Tue, 1 Dec 2026 17:53:26 UTC (8,576 KB)

> Abstract: Agentic large language models now tackle complex tasks, yet strategic reasoning over long horizons is under-studied: most agentic benchmarks are short and episodic, and performance on long tasks is hard to dissect into stored knowledge, reasoning, and luck. We introduce SpireBench, in which models play the complete commercial roguelike deck-builder Slay the Spire, where players build their future action space by drafting cards into a deck over the course of the game. Across 20 large language models (LLMs) at the game's highest difficulty, frontier models beat heuristic baselines, matching the average human player but far behind experts. This gap widens as the run lengthens: the strongest models win the first act as often as experts, then fall behind. What separates strong models from weak ones is their short-term decision making; all misjudge risk over the medium-term, preserving hit points rather than pursuing larger rewards that would let them grow stronger. Our puzzle suite shows the same in isolation: accuracy falls as a decision's payoff is further into the future, even when outcomes are certain. A self-consistent renaming of every game term shows that part of their performance rests on prior knowledge of the game, and models do not reliably improve from the memories they write across runs, which are often wrong and overly cautious. Our harness is the first to give a model the complete original game. Overall, SpireBench offers an unsaturated long-horizon benchmark with tools to locate where and why agents fail.

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的 arXiv abs 页快照，「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。v2 相对 v1 的具体改动未及抓取（未逐版 diff，正文 PDF/HTML 未下载）；20 个 LLM 的具体型号与胜率表、harness 的动作接口形式、代码是否开源未及抓取（正文未下载）。

- **关联条目**：daily/2026-12-03.md 条目 22；详尽版 daily/details/2026-12-03-academic-art-audio.md
