# 源文归档｜对抗多智能体环境中面向战斗目标的稳健任务分配（arXiv 2611.34158）

- **原始 URL**：https://arxiv.org/abs/2611.34158
- **抓取日期**：2026-11-28（论文 v1 提交 2026-11-25）
- **类型**：学术论文摘要页（cs.MA / cs.AI / cs.LG，经 arXiv export API 抓取）
- **作者**：Jonas Peché, Dmitry Matveev, Vladimir Ciric, Lizaveta Sakalova, Günter Wallner
- **关联条目**：daily/2026-11-28.md 条目 23；详尽版 daily/details/2026-11-28-agent-gameplay-arxiv.md
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 工业界信号：系统"built on a commercial game"，作者自述 "is an R&D research prototype built on a commercial game and is not deployed in the shipped game"——商业游戏团队把实时战术分配做成研究原型评测，本身就是值得关注的管线信号。
- 混合 predict-then-optimize 架构：masked multi-head 模型为每个 agent 预测五个战术信号——survival chance、local superiority、combat interaction、travel time、objective contribution。
- 决策层不交给网络：信号与规则项合成 score matrix，由**最小费用流求解器**算出全局协调分配，显式约束 capacity、occupancy、stability、defensive strategies——保证分配稳定、可行、可审计。
- 设计哲学明确："Learning is limited to tactical scoring, while explicit rules and solver structure preserve controllability and interpretability"——学习只管打分，结构保可解释，这条对自研战斗 AI 直接可抄。
- 评测四件套：predictive metrics、offline assignment diagnostics、online A/B 评测、latency 测量，结论是"learned tactical estimates can support stable, feasible, and inspectable objective allocation under strict real-time constraints"。

## 原文全文存档

> 以下为 2026-11-28 经 arXiv export API（curl 直抓 Atom 源）提取的论文元数据与摘要全文存档，尽量保留原文措辞；版权仍归原发布方，仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2611.34158] Strategic and Robust Task Allocation for Combat Objectives in Adversarial Multi-Agent Environments

- 提交时间：2026-11-25T10:51Z（v1）
- 分类：cs.MA, cs.AI, cs.LG

> Abstract: Task allocation in contested-objective team games requires coordinated decisions under uncertainty, spatial constraints, and changing tactical conditions. In such settings, multiple agents must anticipate both teammate behavior and opponent actions. We study a hybrid predict-then-optimize approach for assigning controllable agents to objectives in real time. A masked multi-head model predicts tactical signals for each agent, including survival chance, local superiority, combat interaction, travel time, and objective contribution. These signals are combined with rule-based terms in a score matrix, and a minimum-cost flow solver computes coordinated global assignments constrained by capacity, occupancy, stability, and defensive strategies. Learning is limited to tactical scoring, while explicit rules and solver structure preserve controllability and interpretability. We evaluate the system using predictive metrics, offline assignment diagnostics, online A/B evaluation, and latency measurements. The system is an R&D research prototype built on a commercial game and is not deployed in the shipped game. The results indicate that learned tactical estimates can support stable, feasible, and inspectable objective allocation under strict real-time constraints.

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的元数据与摘要快照（arXiv export API 提取，非逐字节 HTML），「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。
