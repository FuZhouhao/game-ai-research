# 源文存档｜Google Labs 发布 Pillowfort：Gemini 驱动的 2D/3D 游戏创作画布

> lane：⑤ AI 应用实践（大厂 AI 游戏创作工具发布）｜抓取：2026-12-04

## 元信息
- **原始URL**：https://blog.google/innovation-and-ai/models-and-research/google-labs/try-pillowfort/
- **正文抓取方式**：mcp web_reader 逐字全文（见下节）
- **抓取日期**：2026-12-04
- **类型**：官方博客发布（Google Labs，作者 Elliott Breece, Product Manager）
- **发布时间**：2026-12-03T18:00:00Z（北京 12-04 02:00）——窗口内
- **窗口口径**：标准窗口内新发布。
- **关联条目**：daily/2026-12-04.md 条目 35；详尽版 daily/details/2026-12-04-ai-applications.md
- **收录边界**：仅收录官方发布正文；产品体验/上限未经实测，不脑补。
- **存档目的**：记录大厂 AI 游戏创作工具的交互设计取舍——「画布直改 + 圈选批注 + 上传自有素材 + ZIP 导出」是与纯 prompt-to-game 的差异化路线，也是与 12-02 已归档 Unity Spark closed beta 同一生态位的两条线。

## 借鉴要点
1. **「人在驾驶座」的 AI 协作定位写进了产品话术**：官方反复强调 keep you in the driver's seat / human hand guides from concept to delivery——AI 工具说服专业美术团队的核心卖点不是全自动，而是可控性，与我们「人是第一责任人」规约同构。
2. **画布直改是 prompt-to-game 之后的关键交互**：暂停运行中的游戏、在画面上圈选/涂鸦/钉注释来指定改动——比纯聊天改代码的反馈回路更接近美术直觉，值得 Godot 工作流借鉴（截图+圈选→AI 指令）。
3. **上传自有素材且承诺不用于训练**：explicitly "Your uploads are not used to train our models"——商业 AI 工具的资产保密条款已成为选型必查项（对应我们 MinIO 资产不外流的底线）。
4. **ZIP 导出 + 浏览器试玩 + 可 remix 的分发闭环**：创作工具的护城河在「导出后不锁定」；对我们 Steam/itch 发布准备的启示是保留引擎工程全量导出能力。
5. **工作室共创作为发布策略**：ustwo studios（Monument Valley 系）与 plai 作为共创伙伴发布 showcase 游戏（Prism Garden / Bloom / Hoard），并配创意总监背书引言——AI 工具找真实工作室站台正在成为标准动作。

## 原文全文存档（逐字）

Try Pillowfort, an experimental game creation tool built with game creators

Dec 03, 2026 | 4 min read | Elliott Breece, Product Manager, Google Labs

Pillowfort is an experimental canvas from Google Labs for building, iterating on and exporting playable 2D and 3D games.

We're launching Pillowfort, a new Google Labs web tool that lets you design, build, and publish playable 2D and 3D games. Built with our Gemini models, it handles setup and code generation while letting you edit on screen, playtest in real time, and keep full creative control. You can play showcase titles, remix community projects, and build your own games today by visiting Google Labs online.

Today we're introducing Pillowfort, a new experimental game creation canvas from Google Labs for crafting, tinkering with, remixing, and sharing 2D and 3D games.

Game creators work differently, so Google and its partners are collaborating to advance AI game creation across multiple fronts. On Playground, Google's experimental platform, you can build custom games using text prompts — no coding required. Additionally, the Unity Spark closed beta brings games with pro-level 2D/3D mechanics and the Unity runtime straight to Playground.

Built with the Gemini 4 model family, Pillowfort is designed for hands-on co-creation with AI. It's a web-based game creation canvas where you can start from an idea, an uploaded sketch or by remixing another game. Pillowfort keeps you in the driver's seat while handling the repetitive setup, code, and asset generation so you can focus on mechanics, pacing, art, and feel.

## Built with game developers

We've been partnering directly with game makers from the start. Studios like ustwo studios and plai, along with a community of independent game makers and early testers, have been building original games in Pillowfort and documenting what works.

> As creative director, it's critical that we stay in the driver's seat when utilizing AI in our pipeline. Pillowfort allows our concept artists and designers to bring their methods and craft into the process, ensuring a human hand guides the games from concept to delivery.
> — James Dick, Executive Creative Director @ plai

Their feedback shaped what we are launching today:

- **Start with a plan, your own art, or both:** Kick off with a few guided questions about your concept, mechanics, player, and visual style, or upload your own hand-drawn sketches and custom assets right from the start. Your uploads are not used to train our models.
- **Direct changes on the canvas, not just in chat:** Pause your live game and circle, sketch, or pin comments directly on the screen to show exactly what you want adjusted, paired with conversational edits.
- **Remix your work and let others too:** Share a hosted link so others can play in a browser or remix a copy into their own idea, or export your full project as a ZIP file to take it further on your own.
- **Coming soon — Publish to Playground:** In the coming months, you will be able to publish your games directly to Google's Playground.

## Play and remix our showcase games

We're launching Pillowfort with a curated games showcase from our studio partners and early testers. Jump into any game right in your browser, see how it plays, and hit remix to fork your own editable copy.

（展示视频，页面内嵌：Prism Garden by ustwo studios ／ Bloom by plai ／ Hoard by ustwo studios ／ Bedtime Bounce by Google Labs ／ The Great Mochi Escape by Google Labs）

## Try Pillowfort and build with us

Pillowfort is an early Google Labs experiment, and we're building it in the open alongside a community of creators of all stripes. Starting today, Pillowfort is rolling out first in the US, India, Japan, Mexico, Nigeria, Pakistan, and the Philippines for users 18 and older and to waitlist everywhere else.

Try it at labs.google/pillowfort and join us in the Google Labs Discord to share what you build, swap remixes, and tell us what tools you want next.

---

本文档为研究用途的原文存档，版权归原方。
