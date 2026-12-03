# 源文归档｜GameMaker 官方博客：AI-Assisted Contributions in GameMaker

## 元信息

- **原始URL**：https://gamemaker.io/en/blog/gamemaker-ai-contributions
- **抓取日期与方法**：2026-12-03（web_reader 正文抽取，逐字；页面元数据完整）
- **发布日期与作者**：2026-12-01 00:30 UTC，Russell Kay（Head of GameMaker；从业 30+ 年，参与开发 Lemmings / GTA / Medal of Honor / Harry Potter Quidditch / F1）
- **类型**：引擎官方政策博文
- **关联条目**：daily/2026-12-03.md 条目 13；详尽版 daily/details/2026-12-03-industry-policy.md
- **窗口口径**：发布 2026-12-01，Hacker News 12-02 达 201 分，在本日窗口内
- **存档目的**：防 link rot；本条为一手政策原文（同事件媒体报道见 2026-12-03-gamemaker-adopts-godot-ai-guidelines.md）

## 借鉴要点

1. **采纳 Godot 的 AI 贡献准则**：GameMaker 正式采纳 Godot Engine Project 建立的 AI 贡献指南，动机是 Source Available 产品在 AI 时代「稳定与可维护性优先于开发速度」。
2. **四条准则**（比媒体报道更细）：①人际沟通禁用 AI 生成文本（自动检查作为 first-pass quality gate；机器翻译可用于人写文本的英译）；②禁止 AI agent 代提 PR（必须本人 review）；③禁止 AI 生成 substantial code——**15 行以内视为 trivial（与 Godot 同标准），超过逐案评估**；④禁止 AI 生成 user-facing 媒体：文档必须亲写（机器翻译可作初稿）、图片用真实截图、**不接受生成式 AI 图像与音频**。
3. **立场边界**：「人类是贡献的第一站和最后一站」（架构/规划/修复/审批全部人工把关）；明确反对两种极端——「No more hand-written code」式全面 AI 化，与「把编辑器换成聊天机器人」式强推 AI 工作流；「角色跳多高不该被自动化，代码/美术/音频的试错本身就是创作过程」。
4. **准则对内同样生效**：这些给贡献者的准则也是 GameMaker 内部作为贡献者的自我要求。
5. **动态政策**：声明随社区反馈演进（"guidelines for now"）。

## 原文全文存档（逐字）

> 2026-12-03 web_reader 抽取正文全文逐字；封面图 URL 与页面导航未存档。

As we increase the availability of GameMakers source code to the wider community it is important to all of our users that we address the evolving adoption of Generative AI and LLM tools within the industry. We want developers to help shape the future of GameMaker but we also need to ensure that the core codebase remains as stable and maintainable as possible.

We believe that human developers should be at the forefront of software development. Humans should be the first and last stop for contributions in GameMaker. This means all architecture, planning, bug fixes and approval must have human eyes on them. We do not believe in the "No more hand-written code" that has been mandated by others. We also feel strongly about not forcing AI assisted workflows onto GameMaker users. We're not going to be removing editors and replacing them with chatbots. We believe strongly in the human creative process, the decision of how high your character jumps isn't something that should be automated, experimentation and failure with code, art and audio is part of that process.

As with the early days of code compilers, it is undeniable that AI tools have changed the way that software is being built. In the right hands, AI can be used as an effective tool to streamline repetitive tasks, trackdown elusive issues, and is able to highlight areas that are easily overlooked. Now while it can bring some good it has also massively lowered the barriers to entry and unfortunately made it very easy for anyone to create low effort contributions without understanding the underlying architecture or complications that may arise from blind adoption. To help us mitigate the potential overwhelming task of managing a Source Available product in the world of AI and to establish clear expectations, GameMaker is formally adopting the AI contribution guidelines that have been established by the Godot Engine project.

The open source community around Godot has done an excellent job in creating a pragmatic standard for balancing AI assistance and human accountability. We see that aligning with these guidelines ensures a little bit of consistency across the game development industry in a time of great uncertainty and divisive opinions, we hope that this will also help us to protect the quality of our core engine and give our users a bit of peace of mind that we are committed to quality over speed of development.

### Guidelines for Contributors

If you are using AI tools (Claude, ChatGPT, Copilot, or similar LLMs) when contributing to GameMaker you must adhere to the following guidelines:

- Do not use AI-generated text in human-to-human communication
  - Engage with your contributions and have an actual discussion if anyone replies to you.
  - We do have automated checks that run on contributions so some replies or comments you get from us may be machine generated and act as a first pass quality gate.
  - Please submit everything in English, machine translations can be used for human written text if English is not your first language.
- Do not allow an AI agent to submit PRs on your behalf
  - It is very important that you personally review and understand the contributions that you are submitting, to help with this we ask that you do not automate your submissions.
- Do not use AI to generate substantial pieces of code
  - As above, we ask that you understand the code that you are contributing, if you do not have the technical knowledge to write it yourself and take responsibility for it, then please do not use AI to generate it and submit it back to us.
  - Substantial code is a loose term used to describe large changes that could pose potential risks to stability, maintainability, or architectural integrity.
  - As with Godot we will treat changes of 15 lines or less as trivial but larger than that will be assessed on an individual basis.
- Do not use AI to generate user-facing media (e.g. documentation, images and audio)
  - As proof that you understand the contribution that you are making, please write the documentation for it yourself. If English is not your first language we will accept machine translation of documentations for a first draft.
  - Where appropriate, images should be actual screenshots.
  - We do not want generative AI used for images or audio.

*These are the guidelines set out for contributors that we strive to follow internally as contributors to GameMaker.*

### Human Developers First

We believe that there is a place for AI in software development and that it can be a powerful tool when used appropriately by skilled developers. To protect the ongoing stability and maintainability of GameMaker we are adopting these guidelines.

As with everything else, we must be open to feedback and change. These are our guidelines for now, but we expect to evolve these with the community based on the reception to future development and contributions.

If you are interested in helping us to build the future of GameMaker please get involved with the community and keep an eye out for updates.

*Happy GameMaking!*

（作者简介）Russell Kay is Head of GameMaker. Russell has been in the games industry for over 30 years and is using that experience to help guide GameMaker as it grows. Along the way, he helped develop Lemmings, Grand Theft Auto, Medal of Honor, Harry Potter Quidditch, and F1.

---

本文档为研究用途的原文存档，版权归原方。
