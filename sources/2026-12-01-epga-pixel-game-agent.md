# 源文归档｜EPGA：像素驱动的进化式游戏智能体（arXiv 2611.36945）

- **原始 URL**：https://arxiv.org/abs/2611.36945
- **抓取日期**：2026-12-01（论文 v1 提交 2026-11-27）
- **类型**：学术论文摘要页（cs.AI，web_reader 抓取 arXiv abs 页）
- **作者**：Xinyu Liu, Chenwei Tang, Zizhou Wang, Jiawei Du, Liangli Zhen, Jiancheng Lv
- **关联条目**：daily/details/2026-12-01-academic-art-audio.md 条目 29
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 去先验化路线：不依赖人工标注交互元素/预定义动作空间/工程化奖励，直接从原始像素自学策略——对依赖 UI 变动就失效的传统脚本测试是个对照方案。
- 四组件闭环：结构化记忆（上下文回溯+经验泛化）、持续物体发现（识别新交互元素）、置信度引导动作更新（探索/利用平衡）、游戏进程追踪（阶段感知长程规划）。
- 实测数据：Slay the Spire + Civilization V 两款策略游戏，StS 峰值局内分 109，执行响应率 >98.73%，且对未见游戏有泛化、对非平稳环境保持持续学习。

## 原文全文存档

> 以下为 2026-12-01 经 web_reader 抓取的 arXiv abs 页元数据与摘要全文存档，保留原文措辞；版权归原发布方（arXiv / 作者），仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2611.36945] Evolving Pixel-Based Game Agent: Generalizable Strategy Learning from Open-World Exploration

- 提交时间：2026-11-27 06:00:16 UTC（v1，2,692 KB）
- 分类：cs.AI

> Abstract: Enabling agents to autonomously master complex, open-ended environments with minimal human preparation is a critical step toward general-purpose agents. However, existing approaches often rely on labor-intensive task-specific priors, e.g., manually annotating interactive elements, predefining action spaces, or engineering rewards and workflows, which become brittle as game rules, units, or UI evolve over time, especially in strategy games with large, dynamic state spaces. To eliminate this dependency, we propose the Evolving Pixel-Based Game Agent (EPGA), a framework that enables autonomous learning in complex, open-ended strategy games directly from raw pixels. EPGA continuously builds and updates its understanding of the game by discovering interactive elements, maintaining contextual and experiential memory, tracking long-horizon game progress, and adaptively refining its action strategy. These capabilities are realized through four synergistic components: structured memory for contextual recall and experience generalization, con- tinual object discovery for identifying novel interactive elements, confidence-guided action updating for balancing exploration and exploitation, and game-process tracking for phase-aware planning over extended horizons. Experiments on two challenging strategy games, i.e., Slay the Spire and Civilization V, demonstrate that EPGA consistently outperforms strong baselines that rely on manually curated task-specific priors, achieving a top in-game score of 109 in Slay the Spire, while maintaining an execution- responsive rate above 98.73%. Moreover, EPGA exhibits robust adaptation to unseen games and sustained learning in non- stationary environments, demonstrating its potential as a scalable paradigm for long-horizon autonomous agents.

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的 arXiv abs 页快照（web_reader 原样提取），「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。
