# 源文归档｜EviCraft：Minecraft 智能体评测的「证据封闭」形式化与运行时（arXiv 2611.32765）

- **原始 URL**：https://arxiv.org/abs/2611.32765
- **抓取日期**：2026-11-28（论文 v1 提交 2026-11-24）
- **类型**：学术论文摘要页（cs.AI，经 arXiv export API 抓取）
- **作者**：Wenyou Yi, Lantian Zhang, Guanlin Chen, Xingqiu Xu, Haiyang Sun, Minrui Huang, Tianle Liang, Hao Chen, Haorui Xu, Zhou Zhao
- **关联条目**：daily/2026-11-28.md 条目 15；详尽版 daily/details/2026-11-28-testing-evidence-arxiv.md
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 点破 Minecraft 类评测的系统性漏洞：`mineBlock` 等语义工具直接从模拟器已加载的世界状态取目标、不做可见性检查——"a buried ore the agent has never seen is one call away, and scores cannot show whether the agent searched"。工具层作弊让分数失去意义。
- 提出并形式化 **evidence closure（证据封闭）**：智能体系统的每一次决策（包括工具内部的决策）只能依赖「智能体持有证据的事实」。这对任何自研游戏智能体评测 harness 都是可直接落地的约束条款。
- 实验设计干净：把准入规则做成实验变量——感知接地 regime（G，只允许视线内或智能体自身动作返回的信息）vs 已加载状态 regime（L，复现标准工具栈），智能体、工具、世界全部固定。
- 效应量惊人：Survival 模式下三个中型模型在 G 下 32%–40% 找到钻石，L 下 76%–94%；且"G 下最强模型低于 L 下其中任何一个"——regime 效应超过模型间差距。
- 归因拆解：仅移除视线检查就关闭 93%–96% 的分差；只在工具内部加载状态即可回收 70%–98%——「对观察和查询做防护」堵不住大部分泄漏，必须在工具实现层管。
- 代码与基准已开源：https://github.com/AllenReder/EviCraft

## 原文全文存档

> 以下为 2026-11-28 经 arXiv export API（curl 直抓 Atom 源）提取的论文元数据与摘要全文存档，尽量保留原文措辞；版权仍归原发布方，仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2611.32765] EviCraft: Can Minecraft Agents Find What They Cannot See?

- 提交时间：2026-11-24T15:03:47Z（v1，无后续修订）
- 分类：cs.AI
- Comments: 27 pages
- 代码：https://github.com/AllenReder/EviCraft

> Abstract: In Minecraft, a common testbed for embodied agents, semantic tools such as mineBlock pick targets from the simulator's loaded world state without a visibility test, so a buried ore the agent has never seen is one call away, and scores cannot show whether the agent searched. We formalize the missing requirement as evidence closure: every decision of an agent system, including those inside its tools, may depend on the world only through facts for which the agent holds evidence. EviCraft is a runtime and benchmark that enforces closure below the agent and makes the admission rule an experimental variable: a perception-grounded regime (G) admits only what is in line of sight or returned by the agent's own actions, and a loaded-state regime (L) reproduces standard tool stacks, with agents, tools, and worlds held fixed. On Survival, the regime effect exceeds the strongest agent's lead: under G, three mid-sized agents reach the diamond in 32%-40% of runs, against 76%-94% under L, and the strongest agent under G scores below each of them under L. In two models, removing only the line-of-sight test closes 93%-96% of the score gap, and loading state only inside tools recovers 70%-98%, so safeguards on observations and queries leave most of the leak open. In open-ended acquisition, the gain from L concentrates in items that depend on buried resources or mobs. Code and benchmark are available at https://github.com/AllenReder/EviCraft

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的元数据与摘要快照（arXiv export API 提取，非逐字节 HTML），「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。
