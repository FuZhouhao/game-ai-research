# 源文归档｜Unity Spark 12-02 开启封闭 beta：浏览器内「自然语言 → AI agent 生成可玩 build」

## 元信息

- **原始URL**：https://www.invenglobal.com/articles/29428/unity-spark-launches-closed-beta-for-ai-game-creation
- **官方页面**：https://unity.com/spark（2026-12-03 curl 核验 200 在位；JS 渲染无法抽正文，meta 区含 tagline「Prompt your AI and start creating」，正文未存档）
- **抓取日期与方法**：2026-12-03（curl 带浏览器 UA 落盘 → python 抽纯文本；Inven Global 无付费墙，正文完整取得）
- **发布日期与作者**：2026-12-02，Seoho "Ruudi" Yoon（ruudi@inven.co.kr；韩文原稿 AI 辅助翻译 + 编辑审校，文末自注）
- **类型**：引擎厂商 AI 平台发布新闻（Inven Global 注明 PRESS RELEASE 性质译稿）
- **关联条目**：已存档未收录（有意不立条；见 daily/2026-12-03.md 检索覆盖·已存档未收录候选清单）
- **窗口口径**：Unity 官方宣布于当地时间 2026-12-02，在本日窗口内
- **收录边界**：定价、封闭 beta 名额与申请入口、生成游戏是否可商业发行等关键商务条款官方未在译稿中给出（官方页 JS 渲染未取到）——需复核；本条目不含任何实测/截图
- **存档目的**：防 link rot；记录头部商用引擎「AI 原生创作平台」上线的官方口径与功能边界

## 借鉴要点

1. 事件本体：Unity 于当地时间 2026-12-02 宣布 Unity Spark 封闭 beta 上线——AI 原生游戏创作平台，浏览器内用日常语言描述 → AI agent 产出「actual playable game」，无需安装软件、无需编程经验、无需学引擎。
2. 技术口径：官方称创作过程使用 Unity Runtime（「the underlying technology behind games played by billions of people worldwide」），产出「movement, interaction, and stable gameplay」——即 Spark 产物直接跑在 Unity 正式 runtime 上，不是网页玩具原型层。
3. 迭代工作流：AI agent 产出后可在 web 编辑器里调整细节元素继续精修，成品可直接发布或分享——「agent 生成 + 人工 web 编辑器精修」两段式，与本团队 Claude Code + Godot 编辑器的分工同构，可对照其 UI 设计。
4. 生态绑定：直连 Unity Asset Store（角色/环境/特效/声音资产直接进 build）；支持多人共创 + 与 Spark AI agent 协作开发——资产商店成为 AI 生成管线的素材供给层，这是 itch/Steam 生态之外的新变量。
5. 对本团队的定位判断：不改变技术选型（Godot 4.7.2 已锁），但它是「引擎厂商官方下场做 prompt-to-game 平台」的标志性事件，与 GameMaker 同日反 AI 贡献准则形成引擎阵营两条路线分化；关注其对 itch.io 等轻量发行平台的流量分流风险。

## 原文全文存档（逐字）

> 2026-12-03 curl 直取 HTML 后抽纯文本；以下为正文全文逐字（页面导航、排行榜、编辑推荐位未存档；文末译者注为原文自带）。

Unity Spark Launches Closed Beta for AI Game Creation

Seoho "Ruudi" Yoon

ruudi@inven.co.kr

Dec 2, 2026

© Unity

Unity announced on December 2 (local time) that it has launched the closed beta for Unity Spark, an AI-native game creation platform. The platform allows users to describe their desired game in a browser, which an AI agent then turns into an actual playable game.

According to Unity, the creation process utilizes the Unity Runtime, the underlying technology behind games played by billions of people worldwide. Unity Spark runs on the Unity Engine and is designed to deliver the movement, interaction, and stable gameplay required for games.

Creators can start building by describing their game ideas in everyday language without requiring separate software installation, coding experience, or learning a game engine. The output created by the AI agent can be refined by tweaking detailed elements in a web-based editor, and finished games can be published or shared.

The platform also features asset integration and co-creation capabilities. Directly connected to the Unity Asset Store, creators can use a variety of assets in their builds, including characters, environments, effects, and sound. In addition to creating alongside fellow players, users can also build games together with Unity Spark's AI agent.

Further details on Unity Spark can be found on its official website.

Originally written in Korean, this article was translated with AI assistance and edited by a native English-speaking editor. Every translation is reviewed by our editorial team before publication.

[Read Original]

PRESS RELEASE

---

本文档为研究用途的原文存档，版权归原方。
