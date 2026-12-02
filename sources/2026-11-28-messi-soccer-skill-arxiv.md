# 源文归档｜MESSI：多专家足球技能集成的物理角色控制（arXiv 2611.33011）

- **原始 URL**：https://arxiv.org/abs/2611.33011
- **抓取日期**：2026-11-28（论文 v1 提交 2026-11-24）
- **类型**：学术论文摘要页（cs.CV / cs.GR，经 arXiv export API 抓取）
- **作者**：Xiaogang Peng, Jiaqi Zou, Lei Zhong, Sirui Xu, Huaizu Jiang
- **关联条目**：daily/2026-11-28.md 条目 21；详尽版 daily/details/2026-11-28-agent-gameplay-arxiv.md
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 直击物理角色动画的经典痛点："skills that perform well in isolation may fail when executed sequentially, as preceding behaviors can leave the character and ball in unfamiliar states"——单技能都好用，衔接就崩，因为前一技能把角色和球带进了目标技能没见过的状态。
- 框架分两步：先用 motion priors + task rewards 训练八个任务胜任的专家，再蒸馏进统一的 skill-conditioned Transformer。
- 核心机制：不重训各专家，而是在**冻结的 student** 上通过在线强化学习训练共享的 context-conditioned **低秩 adapter**；技能切换时激活 adapter 帮目标技能消化陌生进入状态，由学习到的 exit 机制决定何时把控制权交回原 student。
- 结构性保证："By disabling the adapter during native skill execution, MESSI preserves the original student policy by construction"——原生技能执行期 adapter 关闭，原策略按构造不被破坏。
- 效果：单项技能、技能衔接、连续技能链上全面优于直接切换；运球→射门成功率 **19.8% → 61.8%**。
- 项目页：https://neu-3dvi.github.io/MESSI/（据论文页面信息）。

## 原文全文存档

> 以下为 2026-11-28 经 arXiv export API（curl 直抓 Atom 源）提取的论文元数据与摘要全文存档，尽量保留原文措辞；版权仍归原发布方，仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2611.33011] MESSI: Multi-Expert Soccer Skill Integration for Physics-Based Character Control

- 提交时间：2026-11-24T17:32Z（v1）
- 分类：cs.CV, cs.GR
- 项目页：https://neu-3dvi.github.io/MESSI/

> Abstract: Physics-based soccer characters must perform diverse motor skills and transition smoothly between them, such as dribbling into a shot. However, skills that perform well in isolation may fail when executed sequentially, as preceding behaviors can leave the character and ball in unfamiliar states. We present MESSI (Multi-Expert Soccer Skill Integration), a framework that enables multiple soccer skill transitions through shared adaptation while preserving the original skill policy outside transitions. MESSI first trains eight task-competent experts using motion priors and task rewards, then distills them into a unified, skill-conditioned Transformer. Rather than retraining individual experts for different transitions, we train a shared, context-conditioned low-rank adapter on the frozen student through online reinforcement learning. Activated upon skill switching, the adapter helps the target skill handle unfamiliar entry states, while a learned exit mechanism determines when to return control to the original student. By disabling the adapter during native skill execution, MESSI preserves the original student policy by construction. Experiments across individual skills, skill transitions, and continuous skill chains demonstrate substantial improvements over direct switching, including an increase in dribbling-to-shooting success from 19.8% to 61.8%.

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的元数据与摘要快照（arXiv export API 提取，非逐字节 HTML），「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。
