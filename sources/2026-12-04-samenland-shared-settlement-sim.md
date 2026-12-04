# 源文归档｜samenland：无引擎 2:1 等距共享定居点模拟（确定性生长——「状态是推导的不是存储的」，README 明示 MIT 含全部资产）

## 元信息

- **原始URL**：https://github.com/retrogames23/samenland
- **README 原文**：https://raw.githubusercontent.com/retrogames23/samenland/HEAD/README.md
- **抓取日期**：2026-12-04（curl 直取 raw README 逐字；页面框架、图片未存）
- **GitHub API 元数据**（2026-12-04 核查）：retrogames23/samenland 创建于 2026-11-06T20:42:12Z，最后 push 2026-12-04T01:11:58Z，stars 7，TypeScript，API license 字段 NOASSERTION，topics：无
- **License**：README 明示 MIT 且覆盖代码与全部资产（sprites、插画、音乐、音效、文本）；GitHub API license 字段为 NOASSERTION——引用其资产前以仓库 LICENSE/README 原文为准
- **类型**：开源仓库 / 开源游戏项目（多人共享定居点模拟，Web，无游戏引擎）
- **关联条目**：daily/2026-12-04.md 条目 26；详尽版 daily/details/2026-12-04-game-practices.md
- **窗口口径**：2026-11-06 创建，以窗口内 push（2026-12-04T01:11:58Z）为收录锚点，README 为当前版本；live 实例在 samenland.app
- **收录边界**：游戏本体无 AI 玩法（lane ④）；README 如实记录开发过程用 Lovable 辅助，作为开发侧 AI 辅助旁证一并记录；架构描述以 README 自述为准未读源码核验
- **存档目的**：防 link rot；「游戏状态是推导的不是存储的」确定性架构样本 + 无引擎 2:1 等距 canvas 渲染器 + AGENTS.md 设计文档随目录放置给 AI 协作者的仓库工程实践

## 借鉴要点

1. 「状态是推导的不是存储的」：一座镇=种子坐标+建立时间的纯函数，所有玩家共享同一座镇、离线进度一致、数据库只存玩家决策——若团队做放置/模拟/养成类玩法，这套确定性架构从根上省掉状态同步与存档膨胀。
2. 无引擎 2:1 等距 canvas 渲染器：精灵图层 + 夜景窗光图层 + 深度排序遮挡——2D 等距视角不引引擎的参考实现，可与 Godot 2D 方案对比取材。
3. 共享时钟驱动 NPC：4 个区域各有时钟，村民的住所/手艺/日常/婚育疾病全部从共享时钟推导——NPC 生命周期便宜且可复现，适合程序生成类玩法的叙事层。
4. 仓库工程：AGENTS.md 设计文档随目录放置（AI 协作者进哪个目录读哪份）、8 语言 i18n 含阿拉伯语 RTL/Hindi/zh-CN/ja、TanStack Start + React 19 SSR + Vite 8 + Tailwind v4 + Supabase + Vitest + Drizzle——「给 agent 的工作说明放进仓库目录」是 AI 辅助开发的仓库组织范式。
5. 许可注意：GitHub API license 字段 NOASSERTION 与 README 明示 MIT 并存——复用其 sprites/音乐/文本前，先读仓库 LICENSE 原文确认资产覆盖范围，不凭 API 字段下结论。

## 原文全文存档（逐字）

> 以下为 2026-12-04 curl 直取 raw README 逐字内容；页面框架（徽章、图片渲染）未存档。

# Samenland

**A slow, cozy, shared settlement game set in Northern Germany around 1500.**

Plant a single seed somewhere on a large shared map — and watch a hamlet grow, in real time, into a village, a market town and eventually a Hanseatic city. Your town keeps growing whether you are watching or not. Every now and then you step in: you decide on trade roads, answer visitors, commission buildings and walk through the streets as the village mayor (*Schulze*).

Live: **https://samenland.app**

## Features

- **Real-time, deterministic growth** – towns are a pure function of their seed position and founding time, so every player sees exactly the same town, even offline.
- **Shared multiplayer maps** – four regional realms, each with its own clock; neighbouring towns connect by trade roads and slowly grow together.
- **Living villagers** – every resident has a home, a craft, a daily routine, Sundays, weddings, illness and feasts, all derived from the shared clock.
- **Historical setting** – Northern Germany c. 1500: church feasts, three-field rotation, guilds, the prince's court, fires, floods and raids.
- **Day, night, seasons and weather** – real sunrise/sunset times per realm, seasonal art and atmospheric weather.
- **Isometric painted look** – 2:1 isometric canvas renderer with sprites, night window layers and depth-sorted occlusion.
- **Eight languages** – German, English, French, Spanish, Arabic (RTL), Hindi, Simplified Chinese and Japanese.

## Tech stack

- [TanStack Start](https://tanstack.com/start) (React 19, SSR, server functions) on Vite 8
- TypeScript, Tailwind CSS v4
- HTML5 Canvas renderer (no game engine)
- Supabase-compatible backend (Postgres, auth, realtime) via Lovable Cloud
- Vitest for tests

## Getting started

Requirements: Node.js 20+ (or [Bun](https://bun.sh)).

```sh
git clone <this-repository-url>
cd samenland
npm install        # or: bun install
npm run dev        # starts the dev server on http://localhost:8080
npm test           # runs the test suite
```

The app expects backend credentials in `.env` (`VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY`, `VITE_SUPABASE_PROJECT_ID`). Database migrations live in `drizzle/migrations/` (plain SQL, numbered in journal order); `supabase/` holds only the project configuration.

## Project structure

```text
src/
  game/         simulation, economy, villagers, seasons, weather and the canvas renderer
    lang/       game texts and translation catalogs
  components/   React UI (HUD, windows, overlays)
  routes/       TanStack routes and server endpoints
  assets/       sprites, music and sound
drizzle/        database migrations (migrations/) and the Drizzle Kit placeholder schema
supabase/       backend project configuration (config.toml)
```

Design rules for each area are documented in the `AGENTS.md` files throughout the repository — please read them before changing game logic. The key principle: **game state is derived, not stored.** Growth, villagers, goods and events are computed from seeds and the shared clock; the database stores only player decisions.

## Contributing

Contributions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Samenland — the source code **and all assets** (sprites, illustrations, music, sounds, texts) — is released under the [MIT License](LICENSE).

Built with [Lovable](https://lovable.dev/invite/LN0I260).

---

本文档为研究用途的原文存档，版权归原方。
