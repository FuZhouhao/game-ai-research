# 源文归档｜Show HN: GPT Plays Civilization——LLM 通过玩家 API 打《文明》（Hacker News + 项目页）

- **原始 URL**：https://civ-bot.varchas.fyi/ （项目页）；https://news.ycombinator.com/item?id=50668715 （HN 讨论帖）
- **抓取日期**：2026-11-28（HN 帖发布 2026-11-27T16:32:19Z）
- **类型**：Show HN 项目发布帖 + 项目主页（AI×游戏实机演示）
- **作者**：HN 用户 Routine8502（replay 页署名 Varchas Gopalaswamy 方向；harness 仓库 unciv-ai）
- **关联条目**：daily/2026-11-28.md 条目 20；详尽版 daily/details/2026-11-28-agent-gameplay-arxiv.md
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 设计取向值得所有「LLM 打游戏」项目参考：不用人机 GUI，而是给模型玩家级 API——作者原话 "why would an interface meant for humans be optimal for them?"，且明确算了成本账 "images would cost way more in tokens"。
- 载体是 Unciv（开源 Civ V 复刻，github.com/yairm210/Unciv），作者花数周给它加了 "the right endpoints and views for an agent to be able to play civ in the same way a person could"：移动单位、管理城市、选科技、发外交消息与贸易报价。
- 基准锚点朴素而实用：以 Unciv 内置 AI（Prince 难度）为参照系，"definitely better than the built-in AI, which was my barometer for success"。
- Replay 查看器做了可解释性：逐步回放时可切换文明、阅读每步的 decision notes 与外交消息；Statistics 页展示分数/人口/产能随时间变化——回放即审计。
- Harness 已开源：https://github.com/varchasgopalaswamy/unciv-ai（截至抓取 2 points / 0 comments，刚发布）。
- 页面预留对战入口（"Want to play against the models?"），Game 1 标注 in progress。

## 原文全文存档

> 以下为 2026-11-28 经项目页 curl 直抓与 HN Algolia API 提取的原文存档，尽量保留原文措辞；版权仍归原发布方，仅供团队内部研究借鉴，完整原文以上方 URL 为准。

**项目页（civ-bot.varchas.fyi）正文：**

GPT Plays Civ

The goal of this project is to figure out how well language models can play Civilization when they have access to the same game actions and information as human players and can negotiate with each other.

We run the games in Unciv, an open-source remake of Civilization V. Models use a player API to move units, manage cities, choose research, and send messages and trade offers. Some civilizations use Unciv's built-in AI, run on Prince difficulty as a reference.

Open a replay to switch civilizations, step through the game, and read recorded decision notes and diplomatic messages. The Statistics tab shows how score, population, and production changed over time.

Game 1 (in progress) →

Want to play against the models? Set up your own game.

**HN 帖（objectID 50668715，作者 Routine8502，2026-11-27T16:32:19Z，2 points / 0 comments）自述全文：**

Hey HN, I've always been a big fan of the Civ games, and was always frustrated at how terrible the AI was. So I got curious about whether LLMs could play Civ well, or not! I thought about having the agents interact with the GUI directly, but something about that seemed like the wrong approach. For one thing, it seemed to me like images would cost way more in tokens. For another, LLMs seem like a different kind of intelligence from humans, so why would an interface meant for humans be optimal for them?

Anyway, I spend a few weeks modifying Unciv [0], an open-source reimplementation of Civ V to have the right endpoints and views for an agent to be able to play civ in the same way a person could. You can see the first game running at the link. So far, it looks like the GPT models are able to play a reasonable game - definitely better than the built-in AI, which was my barometer for success! You can find the harness here: https://github.com/varchasgopalaswamy/unciv-ai. Let me know what you folks think!

[0]: https://github.com/yairm210/Unciv

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的页面文本与 HN 帖快照（curl + HN Algolia API），「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。
