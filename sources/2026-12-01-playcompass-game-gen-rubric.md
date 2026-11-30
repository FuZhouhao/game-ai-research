# 源文归档｜PlayCompass：视觉接地+演化评分表驱动游戏生成递归自改进（arXiv 2611.36378）

- **原始 URL**：https://arxiv.org/abs/2611.36378
- **抓取日期**：2026-12-01（论文 v1 提交 2026-11-26）
- **类型**：学术论文摘要页（cs.AI / cs.CV，web_reader 抓取 arXiv abs 页）
- **作者**：Fuxiang Zhai, Sixiang Chen, Tengjun Huang, Lei Zhu
- **关联条目**：daily/details/2026-12-01-academic-art-audio.md 条目 34
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 训练自由（training-free）的递归改进框架：固定 anchor rubric 管核心需求 + 演化 rubric 管当轮改进目标——「固定底线 + 动态目标」的双层评分结构可直接搬进本团队的 agent 生成游戏实验作评测闭环。
- 每轮用当前 build 的实机画面帧提新目标、验证旧目标是否达成；被接受的修改后录 showcase demo（核心循环+变更点）喂给下一轮 rubric 更新——「以画面为证据」防止短录像漏掉该验证的状态。
- 量化：55 个 GameCraft-Bench 任务全任务提升，平均 +14.0 分；比固定 rubric 循环 +5.4 分且省 32% token；人类评审 30 任务中 25 个偏好其产出。主题库在评估前冻结，防泄漏。

## 原文全文存档

> 以下为 2026-12-01 经 web_reader 抓取的 arXiv abs 页元数据与摘要全文存档，保留原文措辞；版权归原发布方（arXiv / 作者），仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2611.36378] PlayCompass: Recursive Self-Improvement for Game Generation with Visually Grounded Evolving Rubrics

- 提交时间：2026-11-26 16:53:18 UTC（v1，2,278 KB）
- 作者提交：From: Fuxiang Zhai
- 分类：cs.AI, cs.CV
- Comments: 10 pages, 5 figures, 3 tables

> Abstract: Coding agents can turn text briefs into playable games whose initial builds often lack content depth and visual polish. A fixed rubric can miss opportunities for improvement that emerge as a game changes, and short gameplay recordings can omit the states needed to verify an improvement. We present PlayCompass, a training-free framework for recursive game development that pairs a fixed anchor rubric for core requirements with an evolving rubric for improvement targets. Each round, PlayCompass uses gameplay frames from the current build to propose new targets and check which targets have been met. It ranks open targets using a theme library distilled from scored tasks outside the evaluation set and frozen before evaluation. After each accepted revision, showcase demos capture the core loop and changes to inform the next rubric update. On 55 GameCraft-Bench tasks with one model in every role, PlayCompass improves the native coding agent on every task, by 14.0 points on average, and outperforms a fixed-rubric loop by 5.4 points with 32% fewer tokens; human raters prefer its games on 25 of 30 tasks.

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的 arXiv abs 页快照（web_reader 原样提取），「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。
