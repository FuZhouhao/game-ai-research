# 源文归档｜BitCraft Online 客户端 12-04 全面开源（代码 Apache 2.0，IP/资产明确禁止训练 AI 模型）

## 元信息

- **原始URL**：https://bitcraftonline.com/news/the-whole-game-is-yours-to-explore-bitcraft-s-client-goes-open-source-tomorrow
- **抓取日期**：2026-12-04（web_reader 直取官方新闻页正文，逐字；页面图片未存）
- **媒体名**：BitCraft Online 官方博客（Clockwork Labs）
- **类型**：官方公告 / 开源与 IP 许可政策（MMO 客户端全量开源 + 禁 AI 训练条款）
- **关联条目**：daily/2026-12-04.md 条目 12；详尽版 daily/details/2026-12-04-industry-policy.md
- **窗口口径**：官方公告页发布于开源日前夕，明文「as of tomorrow December 4, 2026」——12-04 当天事件，窗口内首发
- **收录边界**：仅官方公告本身；GitHub 仓库（clockworklabs/BitCraftPublic）12-04 后的实际文件清单与 license 原文未抓（后续可增量归档）
- **存档目的**：防 link rot；「游戏公司开源全量客户端 + Community License 显式禁止 AI 训练」是 2026 年开源游戏许可里第一个带 AI 条款的大型样本，供发行准备期团队参考许可边界写法

## 借鉴要点

1. **开源范围分层清晰**：客户端 Unity 项目（代码+美术+模型+世界数据）、登录/购买/NPC 动物行为/地图生成/relay 服务、世界生成与数据编辑工具全开放；不开放的只有「不可再分发的付费第三方资产」与完整 commit 历史。团队将来若开源 exp 产物可照抄这套「能开全开、付费资产除外」清单写法。
2. **双许可结构**：代码 Apache 2.0（可商用、可做自己的游戏）+ 美术/IP 走 BitCraft Community License（仅个人非商业、禁止商用与再分发、禁用商标与冒充官方、禁私服、禁改客户端连官服）。代码与资产的许可分离是发行团队可直接借鉴的模板。
3. **AI 条款写进了「不允许」清单末位**："Train AI models on BitCraft's IP, art, or assets"——与代码的宽松形成一对显式矛盾位：代码随便用，资产不许喂模型。这是目前少见的「开源代码 + 禁 AI 训练资产」成对条款实证。
4. **开源后安全数据反而更好**：服务器代码开源近一年，作者明说未见 exploit 数量上升、「实际 exploit 数量下降因为更早被抓」，并承认部分探测可能来自「人或 AI 梳理服务器代码」；配合 SECURITY.md 私报通道 + 游戏内奖励。对「开源=更易被攻击」的直觉是一次有数据的反驳。
5. 对 2D 像素小团队：这是学习「单世界 MMO 工程结构」的免费完整样本（DEVELOP.md 可本地跑），但团队当前是 2D Godot 栈、Unity 客户端代码仅作参考价值；真正要抄的是许可文本与「开源不等于放弃 IP」的边界设计。

## 原文全文存档（逐字）

> 以下为 2026-12-04 web_reader 直取官方新闻页正文逐字内容；页面头图未存。

## The Whole Game Is Yours to Explore: BitCraft's Client Goes Open Source December 4, 2026.

Hello BitCrafters, Tinkerers, Modders

We have an exciting announcement, we are finally ready to open source the entirety(*) of the BitCraft Online codebase.

We promised this a long time ago, and I've definitely had my share of patient (and not so patient) questions about when the code would finally be made fully available.

The full code will be available as of tomorrow December 4, 2026.

The server-side code has been open source for nearly a year now (see our original announcement here) and I wanted to tell you a little bit about what we've learned and how that process went.

We received a lot of support when we made the decision originally, but some reasonable worries were raised too, especially around the possibility of finding exploits more easily. We've had a few issues with exploits both before and after the open sourcing, and we didn't see any increase in the number of exploited bugs (item duplication, speed hacking etc.) after the code was made available publicly. In fact the number of actual exploits went down because we caught them sooner.

We certainly had exploits for which we had to analyze the server transaction history to trace where duplicated items were distributed, but luckily thanks to our backend architecture we are always able to get to the bottom of who did what and when. I am sure that some of these exploits were a result of people or AI combing through our server code, but in the long run that has substantially hardened our code.

Especially because we knew that with enough detective work we would be able to undo any significant damage an exploit could cause. For the authoritative server, the best time to do that was in Early Access. We have amazing community members that were willing to invest their time to find possible gaps, figure out if they were actually exploitable and then report them to us to fix before anyone else even knew about them.

This is the power of open source, and why we believe in it. I'd like to deeply thank everyone from the community that has helped us find and fix issues. You've made the game significantly more robust and secure over the last 10 months. If you find something, please keep reporting it privately through the form in SECURITY.md; verified reports still earn a unique in-game reward.

As of tomorrow, December 4th, the BitCraft client code will be available for use under an open source license, and the game assets we own will be available under the X license. Now you can use the BitCraft client code to understand how BitCraft works or to help you get started building your own game.

### What is in the public repo

The following are made available:

- The client-side Unity project: the code, plus the art, models and world data
- Various services (login and purchases, NPC and animal behavior, map generation, the relay between server modules)
- Tools (world generation, game data editors etc.)

Things that are not made available:

- Paid assets that we are not allowed to redistribute
- Full commit history of the project

The public repo is still at the same url as before: https://github.com/clockworklabs/BitCraftPublic and will contain everything as of tomorrow December 4, 2026.

If you check it out locally you can follow the ___Run the game locally___ guide in DEVELOP.md to run a version of BitCraft to try it out. Without the paid assets which we are not allowed to redestribute, that version has no audio and slightly simpler visuals, but it's the full game.

### A note on Licensing

The BitCraft client is licensed under a dual license. The code is licensed under the Apache 2.0 license, and the game's assets and IP are licensed under the BitCraft Community License. The exact license details are in the public repo, but to avoid confusion this is a summary of what is and isn't allowed as of right now:

The license allows you to:

- Read and modify the code
- Use the code in your own production games or apps
- Run BitCraft on your own machine for development and testing
- Use it as a reference for building your own projects
- Make (and sell) a game similar to BitCraft with your own IP (art and themes) using our code
- Use BitCraft's art and assets for personal, non-commercial projects, such as learning, 3D modeling and animation practice, or fan art

The license does not allow you to:

- Use BitCraft's art, game content, music, or other protected assets commercially, redistribute the asset files, or include them in a game or other product you distribute
- Use BitCraft's name or trademarks
- Use BitCraft's IP or represent your work as the official game
- Exploit or share information about any discovered exploits in the game with anyone other than us
- Operate official, unofficial, private or any otherwise competing BitCraft servers
- Do anything that violates the open source license
- Create a modified version of the client and connect it to the official servers
- Train AI models on BitCraft's IP, art, or assets

The game's assets and IP remain protected, and the official BitCraft servers will continue to be operated by us.

### Parting Thoughts

We hope this gives anyone who is curious a real head start on building and understanding a game of this scope, whether that's learning how a single-world MMO fits together or using our code as a starting point for your own idea. We will continue to be the main developers and maintainers of the game, we will operate and administer the official servers, and although we're really looking forward to collaboration with and contributions from the community, the direction of BitCraft's development will still be led by the team here at Clockwork Labs.

We hope that by making the source code available we inspire current and aspiring game developers to build on top of our work to create the worlds that they have always dreamed of inhabiting and sharing with others.

And lastly I personally would like to thank all the team members whose combined contributions added up to what we are making available tomorrow. It was a long road to bring all these pieces together. This is the result of many long hours from our incredibly talented team made over the course of the last 8 years. This is by all accounts an unusual step for a game company to take, much less for an MMORPG, but it means so much to us to give this gift to our dedicated community. We hope you can appreciate all the hard work that went into creating this.

(*) Everything except a handful of paid third-party assets we're not allowed to redistribute.

---

本文档为研究用途的原文存档，版权归原方。
