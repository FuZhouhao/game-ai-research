# 源文归档｜GameMaker 采纳 Godot AI 贡献准则：引擎社区「人类贡献优先」规范跨引擎扩散

## 元信息

- **原始URL**：https://www.gamesindustry.biz/gamemaker-adopts-godot-engine-projects-ai-contribution-guidelines-to-protect-the-ongoing-stability-and-maintainability-of-its-engine
- **抓取日期与方法**：2026-12-03（curl 带浏览器 UA 落盘 → python 去 HTML 标签抽纯文本；GamesIndustry.biz 无付费墙，正文完整取得）
- **发布日期与作者**：2026-12-02 08:50，Sophie McEvoy（Staff Writer, GamesIndustry.biz）
- **类型**：引擎商务/政策新闻
- **关联条目**：daily/2026-12-03.md 条目 13；详尽版 daily/details/2026-12-03-industry-policy.md
- **窗口口径**：报道发布 2026-12-02，在本日窗口内
- **收录边界**：GameMaker 官方博客原文已另行全文归档（sources/2026-12-03-gamemaker-official-blog-ai-contributions.md）；Godot 6 月准则更新原文未重抓（此为 2026-06 旧闻背景，本条目只收 12-02 的 GameMaker 采纳增量）
- **存档目的**：防 link rot；追踪「引擎项目 AI 贡献政策」从 Godot 向其他引擎扩散的平台动向

## 借鉴要点

1. 事件本体：GameMaker 宣布采纳 Godot Engine Project 的 AI 贡献准则，官方口径是「protect the ongoing stability and maintainability」；时机恰逢 GameMaker 加大引擎源码与 runtime 的开放力度（开源化 + 反 AI 贡献污染同步推进）。
2. 准则源流：Godot 于 2026-06 更新贡献政策（回应「demoralising」的 AI 贡献），内容为：禁止自主 AI agent、禁止 vibe coding、要求全部代码人类编写；GameMaker 是首个公开跟进采纳的外部引擎。
3. GameMaker 采纳的四条主准则：①禁止在人-人沟通中使用 AI 生成文本；②禁止 AI agent 代开发者提交 PR；③限制 AI 生成代码；④限制面向用户的 AI 生成媒体（图像、音频）。
4. 关键立场引语（逐字）：「We do not believe in the 'No more hand-written code' that has been mandated by others. We also feel strongly about not forcing AI-assisted workflows onto GameMaker users. We're not going to be removing editors and replacing them with chatbots.」——明确反对「全面 AI 化」与强推 AI 工作流两种极端。
5. 对本团队的直接含义：团队重度使用 Claude Code 等 AI 工作流，若未来向 Godot/GDExtension 生态上游贡献代码（含本地化工具、导出插件），需先核对目标项目的 AI 贡献政策（Godot 已禁、GameMaker 已跟进）；自用仓库不受限，但开源回馈路径已被政策收窄。另：同期背景为 IWGB 工会上月发布生成式 AI 宣言（「Generative AI is currently harming the games industry, its workers and the games they produce」）。

## 原文全文存档（逐字）

> 2026-12-03 curl 直取 HTML 后抽纯文本；以下为正文全文逐字（含标题栏、图注与「Mentioned in this article」标签），页面导航/广告/推荐位未存档。

GameMaker adopts Godot Engine Project's AI contribution guidelines to "protect the ongoing stability and maintainability" of its engine | GamesIndustry.biz

Support us
Sign in / Create account
If you click on a link and make a purchase we may receive a small commission. Read our editorial policy .

GameMaker adopts Godot Engine Project's AI contribution guidelines to "protect the ongoing stability and maintainability" of its engine

Decision comes as GameMaker increases availability of its engine's source code and runtime

Image credit: GameMaker

News

by Sophie McEvoy

Staff Writer

Published on Dec. 2, 2026, 8:50 a.m.

Cross-platform game engine GameMaker is adopting the Godot Engine Project's AI contribution guidelines .

In June, Godot updated its contribution policy to address concerns about "demoralising" AI contributions. The update banned autonomous AI agents, prohibited vibe coding, and required all code to be human-made.

GameMaker decided to adopt Godot's guidelines as it continues to increase the availability of its engine's source code and runtime .

GameMaker has adopted four main guidelines: banning AI-generated text in human-to-human communication, prohibiting AI agents from submitting pull requests for developers, and restricting AI-generated code and user-facing media such as images and audio.

"We want developers to help shape the future of GameMaker but we also need to ensure that the core codebase remains as stable and maintainable as possible," the company said in a blog post .

"We believe that human developers should be at the forefront of software development. Humans should be the first and last stop for contributions in GameMaker."

"We do not believe in the 'No more hand-written code' that has been mandated by others. We also feel strongly about not forcing AI-assisted workflows onto GameMaker users. We're not going to be removing editors and replacing them with chatbots. We believe strongly in the human creative process, the decision of how high your character jumps isn't something that should be automated, experimentation and failure with code, art and audio is part of that process."

GameMaker acknowledged that while AI "can be used as an effective tool" to streamline certain tasks, it has also "lowered the barriers to entry and unfortunately made it very easy for anyone to create low-effort contributions without understanding the underlying architecture or complications that may arise from blind adoption."

"We believe that there is a place for AI in software development and that it can be a powerful tool when used appropriately by skilled developers. To protect the ongoing stability and maintainability of GameMaker we are adopting these guidelines."

Last month, the IWGB Game Workers Union released a manifesto on generative AI use in the industry , focusing on the technology's uses and implications, and providing recommendations for workers, employers, regulators, and players.

"Generative AI is currently harming the games industry, its workers and the games they produce," the manifesto read. "Left unchecked, this harm will continue to grow and impact more workers, more games, and more players, even more acutely."

Mentioned in this article

AI

Development

Engine

GameMaker

---

本文档为研究用途的原文存档，版权归原方。
