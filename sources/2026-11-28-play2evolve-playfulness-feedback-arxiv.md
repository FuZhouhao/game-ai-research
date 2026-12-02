# 源文归档｜Play2Evolve：以"好玩度"为反馈信号的智能体游戏开发框架（arXiv 2611.33457）

- **原始 URL**：https://arxiv.org/abs/2611.33457
- **抓取日期**：2026-11-28（论文 v1 提交 2026-11-24）
- **类型**：学术论文摘要页（cs.CV，经 arXiv export API 抓取）
- **作者**：Weijia Mao, Kevin Qinghong Lin, Zhen Fang, Danze Chen, Dongxing Mao, Mike Zheng Shou（Show Lab, NUS 团队方向）
- **关联条目**：daily/2026-11-28.md 条目 19；详尽版 daily/details/2026-11-28-testing-evidence-arxiv.md
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 把「可运行」升级为「好玩」：论文主张可玩的游戏应满足三条——"1) reliable core functionality, 2) appealing visual design and assets, and 3) rich gameplay that supports exploration and progression"，并直接把这三条当作智能体迭代的目标函数。
- Play2Evolve 三段式递归开发：Initialization → Refinement → Evolution；智能体自己 playtest 自己生成的游戏，诊断功能 / 视觉 / 玩法三层问题，反馈既驱动修 bug、也驱动提出新的玩法与美学目标（游戏可随评测持续进化，而非一次性生成）。
- 资产层做法值得管线借鉴："combine a video generation model with code to create appealing static and dynamic assets and integrate them into interactive gameplay"——视频生成模型产出静态+动态资产，由代码接进交互循环。
- 指标：GameCraft-Bench 60.05（SOTA），对比初始化后 50.81、Play2Code 52.46；人类整体质量评分 3.67 vs 2.38 / 2.43。
- 代码承诺开源：https://github.com/showlab/Play2Evolve（截至抓取时点写 "will be released"）。

## 原文全文存档

> 以下为 2026-11-28 经 arXiv export API（curl 直抓 Atom 源）提取的论文元数据与摘要全文存档，尽量保留原文措辞；版权仍归原发布方，仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2611.33457] Playfulness as Feedback for Agentic Game Development

- 提交时间：2026-11-24T21:30:09Z（v1，无后续修订）
- 分类：cs.CV
- Comments: 29 pages
- 项目页/代码：https://github.com/showlab/Play2Evolve

> Abstract: Coding agents can generate runnable games from natural-language descriptions. However, a runnable game does not guarantee an excellent gameplay experience for players. In our view, a playful game should provide 1) reliable core functionality, 2) appealing visual design and assets, and 3) rich gameplay that supports exploration and progression. How agents can improve these aspects of playfulness remains underexplored. In our work, we propose Play2Evolve, a recursive game development framework with three stages: Initialization, Refinement, and Evolution. Using playfulness as feedback, agents playtest the game and diagnose issues in its functionality, visual presentation, and gameplay. Their feedback guides bug fixes and asset improvements. It also helps agents propose new gameplay and aesthetic goals for continued game evolution. To enrich game materials, we combine a video generation model with code to create appealing static and dynamic assets and integrate them into interactive gameplay. Finally, Play2Evolve achieves state-of-the-art performance among the evaluated methods, scoring 60.05 on GameCraft-Bench compared with 50.81 after Game Initialization and 52.46 for Play2Code. Human overall-quality ratings reach 3.67, compared with 2.38 and 2.43, respectively. Our code will be released at https://github.com/showlab/Play2Evolve.

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的元数据与摘要快照（arXiv export API 提取，非逐字节 HTML），「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。
