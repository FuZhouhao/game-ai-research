# 源文归档｜Coding4Games：现代编程智能体能玩现代游戏吗？（arXiv 2611.31974）

- **原始 URL**：https://arxiv.org/abs/2611.31974
- **抓取日期**：2026-11-28（论文 v1 提交 2026-11-24）
- **类型**：学术论文摘要页（cs.AI，经 arXiv export API 抓取）
- **作者**：Shifang Zhao, Haoyu Wang, Yuyang Yin, Dong Chen, Xingyilang Yin, Yunkang Tao, Honghao Chen, Guangzhi Wang, Yiran Wang, Junfu Pu, Cheng Cheng, Xiaodong Cun, Ying Shan
- **关联条目**：daily/2026-11-28.md 条目 18；详尽版 daily/details/2026-11-28-testing-evidence-arxiv.md
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 反 computer-use 主流范式：现有游戏基准把 LM 当 computer-use agent 全程调用推理，"incurring repeated inference cost and, in real-time games, acting while the environment continues to evolve"；Coding4Games 反其道——"develop standalone game-playing programs that run without language model inference"，即开发期用 LLM、成品零推理。
- 15 款现代游戏（含现代 AAA 级别需求：复杂场景感知、动作控制、长时程决策），覆盖多样视觉/策略/控制需求。
- **开发-测试分离**是评测设计核心：coding agent 在 sandbox 里用标准玩家接口迭代开发程序，之后 "the selected program is frozen and independently tested without language-model inference"——考的是把理解固化成可靠程序的能力。
- 结果+过程双评测：不只测游戏表现与可靠性，还测 "how agents use feedback, revise programs, and resolve problems during development"。
- 战绩：每款游戏的最佳程序在 **13/15** 款上超过最强 GUI 基线、1 款打平；人类玩家在 10 款上超过所有 agent——程序化路线已过 GUI 基线，但离人类仍有一半距离。
- 另考察开发预算（development budgets）的影响；项目页：coding4game.github.io。

## 原文全文存档

> 以下为 2026-11-28 经 arXiv export API（curl 直抓 Atom 源）提取的论文元数据与摘要全文存档，尽量保留原文措辞；版权仍归原发布方，仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2611.31974] Coding4Games: Can Modern Coding Agents Play Modern Video Games?

- 提交时间：2026-11-24T05:24Z（v1）
- 分类：cs.AI
- 项目页：coding4game.github.io

> Abstract: Games, especially modern AAA games, challenge language models to perceive complex scenes, control actions, and make decisions over long horizons. Existing game benchmarks primarily test language models as computer-use agents that query a language model throughout play, incurring repeated inference cost and, in real-time games, acting while the environment continues to evolve. We ask whether coding agents can learn from game interaction to develop standalone game-playing programs that run without language model inference. We thus introduce Coding4Games, a benchmark for evaluating whether coding agents can develop standalone programs that play modern games through visual observations and standard game inputs. Coding4Games has three defining features: 1) Diverse Modern Games, covering 15 games with diverse visual, strategic, and control demands; 2) Development-Test Separation, in which a coding agent uses a sandbox and the standard player interface to iteratively develop a program, after which the selected program is frozen and independently tested without language-model inference; and 3) Outcome and Process Evaluation, which measures not only game performance and reliability but also how agents use feedback, revise programs, and resolve problems during development. Across 15 games, the best program per game outscores the strongest GUI baseline on 13 and ties it on one. The human player outscores all agents on 10 games. We additionally examine the effects of development budgets. Coding4Games evaluates whether coding agents can turn their understanding of complex interactive environments into programs that work reliably on their own.

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的元数据与摘要快照（arXiv export API 提取，非逐字节 HTML），「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。
