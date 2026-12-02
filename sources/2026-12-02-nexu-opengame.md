# 源文归档｜nexu-io/opengame（Super Game Agent 开源全栈 AI 游戏工作室）

## 一、元信息

- **原始URL**: https://github.com/nexu-io/opengame
- **抓取日期**: 2026-12-02
- **抓取方式**: mcp__web_reader__webReader 逐字抓取（GitHub 仓库页 README 全文）；仓库元数据（star/创建时间/release）来自 GitHub REST API 同日查询
- **类型**: 开源仓库（AI agent 游戏开发框架 / 本地 Studio + MCP + Skills）
- **关联条目**: 2026-12-02 雷达 Lane 1 条目 38
- **存档目的**: 防 link rot；留存其 QA 验证环与 Game-as-Code 工作流原文，供团队 agent 工作流借鉴
- **仓库硬事实（API 口径，2026-12-02）**: 创建于 2026-11-25，pushed 2026-12-02，TypeScript，约 4546 stars，**无任何 release、无任何 tag**（README 驱动型仓库，版本状态不明，需人工复核成熟度）
- **注意**: README 宣传语「100+ viral games to remix」与正文「25 built-in playable templates」不一致（100+ 属 Roadmap「Top 100 Profitable Mini-Game Templates」条目），引用时以 25 为准。

## 二、借鉴要点

1. **自动化 QA 验证环可直接移植**：validate（50-tick 无头冒烟，<5ms/tick）→ 3 层确定性平衡模拟（reference 应赢 / weak 应挣扎 / idle 应输，<2500 ticks）→ headless Chromium 真实输入 playtest（1–4 客户端、390×844 布局、console 零报错）→ 封面截取 → 自动预告片（FFmpeg 合成 ~19s MP4）。「agent 不得只输出代码就宣称完成」的门禁思路与团队 settle_gate 同构。
2. **Game-as-Code 结构**：每局游戏 = index.html + 确定性 logic.js + vendored Three.js + 结构化设计文档（design/plan.md、style.md、assets.csv、verification.md），把「验证过的工程」与「主题/美术/内容」分离，一键 Remix 不破坏物理与胜负规则——对 2D 像素团队即「玩法逻辑与美术皮分离」的模板化思路。
3. **Skill + MCP 双层接入**：入口 Skill（opengame）+ 工作流 Skill（openmotion-game）+ 18 本工程手册（3C、游戏手感、 playable ad 规范、质量门禁等），12 个 openmotion_game_* MCP 工具走本地 stdio；「手册教会 agent、工具限制 agent」与团队 godot-ai MCP + skills 架构同构。
4. **BYOK 模型网关 + 零 key 兜底**：图/乐/声/视频按资产层列推荐模型（Seedream、Suno、ElevenLabs、Wan 等），同时每层给「零 API 成本兜底」（程序化 Canvas/SVG 精灵、Web Audio 合成 BGM、字幕代替配音）——小团队可借鉴「有 key 用模型、没 key 用程序化兜底」的双轨资产策略。
5. **发行管线前置进工具链**：9:16 playable ad 模式（首帧即玩、新手手引、结尾 CTA）、一键 web 分享、本地目录发布；微信小游戏/抖音/TikTok 打包脚本列在 Roadmap（未兑现，勿当已有能力）。

## 三、原文全文存档（逐字）

> 以下为 2026-12-02 经 web_reader 抓取的 GitHub 仓库页 README 逐字内容（Markdown，含图片引用链接；图片本体未入库）。

![Image 1: OpenGame](https://github.com/nexu-io/opengame/raw/main/docs/readme/opengame-logo.svg)

__The First Super Game Agent — Open-Source Full-Stack AI Game Studio__

![Image 2: OpenGame — The First Super Game Agent. Remix, re-style, test, and publish playable 3D, anime, pixel, and 9:16 mini-games from 25 built-in playable templates across 22 local AI agents.](https://github.com/nexu-io/opengame/raw/main/docs/readme/opengame-hero.webp)

![Image 3: Node.js 22.18+](https://github.com/nexu-io/opengame/raw/main/docs/readme/badges/node.svg)
![Image 4: Apache 2.0 license](https://github.com/nexu-io/opengame/raw/main/docs/readme/badges/license.svg)
![Image 5: Built by OpenDesign](https://github.com/nexu-io/opengame/raw/main/docs/readme/badges/built-by-opendesign.svg)

![Image 6: OpenDesign Go model subscriptions](https://github.com/nexu-io/opengame/raw/main/docs/readme/badges/opendesign-go.svg)
![Image 7: Join the OpenGame Discord](https://github.com/nexu-io/opengame/raw/main/docs/readme/badges/discord.svg)
![Image 8: Join the OpenGame Feishu group](https://github.com/nexu-io/opengame/raw/main/docs/readme/badges/feishu.svg)
![Image 9: OpenDesign on X (@OpenDesignHQ)](https://github.com/nexu-io/opengame/raw/main/docs/readme/badges/x-opendesignhq.svg)
![Image 10: OpenDesign Developers on X (@OpenDesignDevs)](https://github.com/nexu-io/opengame/raw/main/docs/readme/badges/x-opendesigndevs.svg)
![Image 11: OpenDesign on YouTube](https://github.com/nexu-io/opengame/raw/main/docs/readme/badges/youtube.svg)

Quick Start · Agents · Playable Templates · Why OpenGame · Publish & Monetize · Setup & MCP · Community

## Introducing OpenGame

OpenGame is __the first open-source Super Game Agent__ — turning __DeepSeek (DSH)__, __Claude Code__, __Codex__, or any of your local coding agents into an AI Unreal Engine / Unity and full-stack game studio. Go from a single idea to __AAA-grade 3D worlds__ or __monetization-ready viral mini-games__ in one end-to-end pipeline.

- 🚀 __Build AAA-Grade 3D Games with Your Agent.__ Drive full-stack 3D gameplay, art, music, and voice straight from __DeepSeek (DSH)__, __Claude__, __Codex__, or __Gemini__ — from one prompt to playable 3D action, racing, and open-world games.
- 🎮 __One-Click Remix & Re-style Any Game.__ Start from __25 built-in playable templates__ (3D, voxel, anime, pixel & 9:16 hits) with full editable source — keep proven mechanics while swapping characters, worlds, and art styles in minutes.
- 💰 __Build Games That Earn: Create → Verify → Monetize.__ Automated logic checks, balance simulation, headless playtesting, covers, and gameplay trailers — ship live web links, export single-file __9:16 Playable Ads__, and connect publishing paths for __WeChat Mini Games__, __TikTok__, and __Douyin__.
- 🔓 __Full-Stack Open Source (BYOA + BYOK).__ Code, art, video, music, voice, SFX, and Three.js 3D are all open source — plug in your favorite local agent and own API keys, or connect OpenDesign Go (Black Friday lowest-ever discount, with free access to __DeepSeek V4.1 Flash__, __Seedream__, and more).

## ⚡ Quick Start

### 1. Give one prompt to your local Agent

Paste this instruction into __DeepSeek TUI / Harness__, __Claude Code__, __Codex__, __WorkBuddy__, __Cursor__, __Gemini CLI__, or any of the 22 supported local agents:

```
Follow https://github.com/nexu-io/opengame/blob/main/docs/opengame-setup.md to connect OpenGame to this agent and open the Game Studio template gallery.
```

### 2. Install the Main OpenGame Skill with Skills CLI

Install the main `opengame` entry Skill (which guides local setup and routes into `openmotion-game` + 18 game craft, 3C, animation, playable-ad, and QA reference handbooks) with the Skills CLI:

```
npx skills add https://github.com/nexu-io/opengame/tree/skills --skill opengame
```

> Installing the Skill copies the OpenGame entry instructions into your agent (you can also install `--skill openmotion-game` directly). Complete the local Studio & MCP setup below so your agent can call the 12 `openmotion_game_*` tools and open Game Studio.

### 3. Run OpenGame Studio locally from source

Requires __Git__, __Git LFS__, __npm__, and __Node.js 22.18+__ (CI pins Node.js 26.11.1). Browse the catalog immediately after startup. Playing or remixing a template downloads its assets on first use. Tidebreaker works offline.

```
git -c filter.lfs.process= -c filter.lfs.smudge= -c filter.lfs.required=false clone --depth 1 --single-branch --branch main https://github.com/nexu-io/opengame.git
cd opengame
git lfs install --local --skip-smudge
npm ci
npm run build:studio
npm start
```

__Works with 22 local agents (BYOA)__ · Choose your agent

![Image 12: WorkBuddy, Codex CLI, Claude Code, OpenCode, Hermes, Antigravity, Gemini CLI, Grok Build, Kimi CLI, Cursor Agent, Qwen Code, Qoder CLI, GitHub Copilot, Pi, Kiro CLI, Kilo, Mistral Vibe, DeepSeek TUI, Reasonix, Aider, Devin, Trae CLI](https://github.com/nexu-io/opengame/raw/main/docs/readme/agents/local-agents.png)

## 🕹️ Playable Game Templates & Showcase

OpenGame ships with __25 ready-to-play games__ right inside `templates/games/` — complete with playable HTML5 / Three.js source, artwork, controls, and localization. Play them locally in Game Studio, __Remix__ any title with one click, or __Re-style__ it into your own IP, theme, or brand.

### 3D, Voxel & Action Games (16:9)

|  |  |
| --- | --- |
| Image 13: Tidebreaker — 3D storm archipelago speedboat racing  __Tidebreaker__ · `3D · Racing · Three.js`  Race a speedboat through a storm-lashed archipelago, jump wave crests, dodge reefs, and beat the tide across eight checkpoints.  Inspect source & DESIGN.md → | Image 14: Starlight Bastion — Voxel space crystal wave shooter  __Starlight Bastion__ · `Voxel · Shooter · Upgrades`  Defend a luminous crystal against five escalating waves of voxel invaders, choosing roguelite upgrades between waves.  Inspect source & DESIGN.md → |
| Image 15: Skyline Courier — 3D cyberpunk rooftop parkour platformer  __Skyline Courier__ · `3D · Platformer · Cyberpunk`  Run, leap, and wall-kick across rain-soaked cyberpunk skyscrapers to deliver three final parcels in 90 seconds.  Inspect source & DESIGN.md → | Image 16: Neon Drift — 3D synthwave night highway racer  __Neon Drift__ · `3D · Racing · Cyberpunk`  Weave through rain-slick neon highway traffic, chain near-misses to recharge boost, and chase a new distance record.  Inspect source → |
| Image 17: Comet Guard — Orbital defense space shooter  __Comet Guard__ · `Shooter · Space`  Pilot an orbital interceptor in a painted starfield, shatter molten comets, and defend the station through escalating waves.  Inspect source → | Image 18: Harbor Skirmish — 3D first-person island shooter  __Harbor Skirmish__ · `3D FPS · Grapple & Slide`  A stylized 3D first-person shooter on a curved island with double-jump, slide, dash, and grappling-hook mobility.  Inspect source → |

### Stylized, Narrative & Atmospheric Games (16:9)

### Viral Portrait Mini-Games & Playable Ads (9:16)

Built for mobile thumbs, instant first-frame engagement, short high-retention loops, and __mini-game / playable-ad monetization__:

__Browse all 25 built-in playable game templates__

| Game | Genre | Style | Format | Summary | Source |
| --- | --- | --- | --- | --- | --- |
| __Castle Crush__ | Casual | Anime | 9:16 Portrait | Slingshot physics siege across four timber-and-stone stages | castle-crush |
| __Comet Guard__ | Shooter | Minimal | 16:9 Landscape | Orbital interceptor defending a starfield station from molten comets | comet-guard |
| __Drift Dash__ | Racing | Voxel | 9:16 Portrait | One-thumb retro circuit drifting against three AI rivals | drift-dash |
| __Gate Legion__ | Casual | Pixel | 9:16 Portrait | Viral arithmetic-gate squad multiplier & boss clash | gate-legion |
| __Glyph Garden__ | Casual | Anime | 16:9 Landscape | Cascading fantasy match-3 bloom puzzle | glyph-garden |
| __Harbor Skirmish__ | Shooter | 3D | 16:9 Landscape | Stylized 3D FPS with double-jump, slide, dash, and grapple | harbor-skirmish |
| __Jingyang Ridge__ | Casual | Anime | 16:9 Landscape | Ink-wash martial arts boss duel — read tells, dodge lanes, punish | jingyang-ridge |
| __Lane Turret__ | Shooter | Pixel | 9:16 Portrait | Auto-turret wave defense with upgrade cards | lane-turret |
| __Lantern Hop__ | Platformer | Pixel | 16:9 Landscape | Moonlit rooftop fox endless double-jump runner | lantern-hop |
| __Last Light__ | Horror | Minimal | 16:9 Landscape | Flashlight survival escape through an abandoned school | last-light |
| __Lighthouse Log__ | Visual novel | Anime | 16:9 Landscape | Seven stormy nights of fuel rationing & branching radio choices | lighthouse-log |
| __Merge Bakery__ | Casual | Anime | 9:16 Portrait | Bake, merge pastries, and clear timed customer orders | merge-bakery |
| __Neon Drift__ | Racing | 3D | 16:9 Landscape | Rain-slick synthwave highway traffic weaving & boost | neon-drift |
| __Night Train Letters__ | Visual novel | Minimal | 16:9 Landscape | Intimate branching story of three unsent letters on a night train | night-train |
| __Periscope Depth__ | Shooter | Minimal | 16:9 Landscape | Submarine patrol: torpedo carriers on periscope, dodge sonar depth charges | periscope-depth |
| __Pin Rescue__ | Casual | Minimal | 9:16 Portrait | Pull-the-pin lava, water, and gold physics puzzles | pin-rescue |
| __Rooftop Roast__ | Casual | Minimal | 16:9 Landscape | Brandable café promo drone game — edit one `SHOP` object to rebrand | rooftop-roast |
| __Sky Runner__ | Racing | 3D | 9:16 Portrait | Cyberpunk 3D hoverboard lane runner with coins & boost | sky-runner |
| __Skyline Courier__ | Platformer | 3D | 16:9 Landscape | 3D rooftop parkour & wall-kicks against a 90-second timer | skyline-courier |
| __Slime Swell__ | Casual | Minimal | 9:16 Portrait | City-devouring growth arena against three rival slimes | slime-swell |
| __Sort Stack__ | Casual | Minimal | 16:9 Landscape | Five-stage ring-sorting logic puzzle with undo | sort-stack |
| __Stack the Moon__ | Casual | Minimal | 16:9 Landscape | One-tap moonlit observatory tower stacker | stack-the-moon |
| __Starlight Bastion__ | Shooter | Voxel | 16:9 Landscape | Five-wave crystal defense with roguelite upgrades | starlight-bastion |
| __Tidebreaker__ | Racing | 3D | 16:9 Landscape | Storm archipelago 3D speedboat racing & wave jumps | tidebreaker |
| __Tilt Temple__ | Casual | 3D | 9:16 Portrait | 3D floating labyrinth — tilt, collect the key, reach the portal | tilt-temple |

## ✨ Why OpenGame

### 1. One-Click Remix & Re-style — Powered by Game-as-Code

Building a polished game from a blank prompt is hard for any model. OpenGame solves this by separating __verified game engineering__ from __theme, art direction, and content__:

- __Every game is clean, inspectable source__: `index.html`, deterministic `logic.js`, vendored Three.js for 3D titles, plus structured design docs (`design/plan.md`, `design/style.md`, `design/assets.csv`, `design/verification.md`).
- __Remix in one click__: Click __Remix__ on any of the 25 templates in Game Studio (or ask your agent to remix it) to fork an owned, editable draft with full controls, tuning knobs, and automated test hooks already wired up.
- __Re-style into any universe__: Swap genre dressing, characters, palette, sprites, textures, and music without breaking physics or win/loss rules — ideal for fast iteration with affordable models like __DeepSeek__, or pushing AAA-grade 3D & shader ambition with __Claude Fable 5.2__, __Opus__, __Codex__, and __Gemini__.

__Try these prompts in your connected Agent:__

```
# 1. One-click Remix & Re-style (great for DeepSeek / fast models)
Use openmotion-game to remix the "Lantern Hop" template into a cyberpunk rain-city cat runner. Keep the double-jump physics and endless scoring loop, replace the fox and lanterns with a neon cyber-cat and holo-batteries, generate new key art and synthwave BGM, then validate, playtest, and capture a fresh cover.
```

```
# 2. Build a 9:16 Playable Ad ready for mobile campaigns
Use openmotion-game to create a portrait 9:16 playable ad (playableAd: true) for a medieval tower-defense mobile game: instant first-frame interaction with a hand tutorial, a 25-second escalating wave battle, and an end card with an App Store / Google Play CTA. Validate, simulate, playtest at 390x844, and bundle as a single-file HTML.
```

```
# 3. Original 3D Game from Scratch (great for Claude Fable 5.2 / Opus / Codex / Gemini)
Use openmotion-game to create a 3D wuxia boss-duel game (style: "3d") set on a misty bamboo cliff at dusk. Include parry timing, dodge i-frames, stamina management, and two boss phases. Run 3-tier simulation, headless Chromium playtest, capture a 1280x720 cover, and record a gameplay trailer.
```

### 2. Full-Stack Multimodal Game Creation (BYOK)

A real game needs more than code — it needs key art, character sprites, seamless 3D textures, music loops, voice lines, and crisp sound effects. OpenGame's __Model Gateway__ wires multimodal generation directly into the game project while keeping your API keys local and separate from game source.

![Image 19: GPT Image](https://github.com/nexu-io/opengame/raw/main/docs/readme/opengame/models/gpt-image.svg)
![Image 20: Seedream](https://github.com/nexu-io/opengame/raw/main/docs/readme/opengame/models/seedream.svg)
![Image 21: Nano Banana 2](https://github.com/nexu-io/opengame/raw/main/docs/readme/models/nano-banana.svg)
![Image 22: FLUX](https://github.com/nexu-io/opengame/raw/main/docs/readme/models/flux.svg)
![Image 23: Codex Image](https://github.com/nexu-io/opengame/raw/main/docs/readme/models/codex.svg)  
![Image 24: Seedance](https://github.com/nexu-io/opengame/raw/main/docs/readme/models/seedance.svg)
![Image 25: Wan](https://github.com/nexu-io/opengame/raw/main/docs/readme/models/wan.svg)
![Image 26: Suno](https://github.com/nexu-io/opengame/raw/main/docs/readme/models/suno.svg)
![Image 27: ElevenLabs](https://github.com/nexu-io/opengame/raw/main/docs/readme/models/elevenlabs.svg)
![Image 28: BytePlus Voice](https://github.com/nexu-io/opengame/raw/main/docs/readme/opengame/models/byteplus.svg)

| Game Asset Layer | Recommended Models (when configured in Model Gateway) | Zero-Key / Built-in Fallback |
| --- | --- | --- |
| __🖼️ Key art, portraits, sprites & textures__ | `GPT Image 2.6` (edits & transparent PNGs), `Seedream 5.5` / `5.0 Flash`, `Nano Banana 2`, `FLUX`, `Codex Image` | Crisp procedural Canvas/SVG sprites & procedural textures |
| __🎵 Background music (menu, stage, boss)__ | `ElevenLabs Music v2` (`no vocals` loops), `Suno v4` | Procedural Web Audio synthesized soundtrack |
| __🎙️ Character voice & announcer lines__ | `ElevenLabs v3` (English & multilingual), `BytePlus TTS 2` (Chinese), `Kokoro` | Styled dialogue captions & subtitle UI |
| __🎬 Intro cutscenes & motion clips__ | `Wan 2.7`, `Seedance 2.5` (short I2V clips) | In-engine animated intro camera & title sequence |
| __🔊 Impact SFX (hits, jumps, coins, UI)__ | Synthesized directly in game code via the Web Audio API | Same (zero latency, zero external files) |
| __🧊 3D scenes & models__ | Vendored __Three.js__ + bundled CC0 kits + reserved 3D gateway slot (auto-discovered when connected) | Procedural Three.js geometry, lighting & shaders |

> OpenGame charges no software subscription for the local open-source stack. Use your own provider keys in __Model Settings__, connect OpenDesign Go for unified multi-model access, or build 100% code-generated zero-API-cost games. Model catalog · Provider setup

### 3. Automated Game QA, Balance Simulation & Auto-Trailers

Agents shouldn't just output code and hope it runs. OpenGame enforces an automated engineering verification loop before marking any game __ready__:

1. __Static & 50-Tick Logic Validation (`openmotion_game_validate`)__ — Verifies `index.html`, allowed asset/CDN policies, required deterministic exports, and runs a 50-tick smoke test (`< 5 ms` per tick).
2. __3-Tier Deterministic Balance Simulation (`openmotion_game_simulate`)__ — Executes bounded headless routes without a browser to verify that a skilled `reference` route reaches a real win milestone, a degraded weak route struggles, and an `idle` player loses cleanly (`< 2500` ticks).
3. __Headless Chromium Playtesting (`openmotion_game_playtest`)__ — Drives real keyboard/mouse/touch controls across 1–4 clients, checking 3C responsiveness, `390×844` mobile layout integrity, media URL loads, and zero console/network errors.
4. __Game-Only Cover Capture (`openmotion_game_capture_cover`)__ — Captures a clean `1280×720` PNG directly from the game canvas in isolated headless Chrome.
5. __Automated Gameplay Trailer (`openmotion_game_trailer`)__ — Records three real 5-second headless gameplay clips at `1280×720`, composes an editable ~19-second title + highlights + Play Now trailer, and renders an MP4 ready for social launch.

## 🚀 End-to-End Distribution & Monetization

Turn playable prototypes into real games people can play, share, and pay for.

| Stage | Available Today | Roadmap (In Progress) |
| --- | --- | --- |
| __Play & Local Catalog__ | Publish straight to your local OpenGame Studio market (`openmotion_game_publish`) with play tracking, favorites, and 1-click Remix | __Top 100 Profitable Mini-Game Templates__ curated by genre & revenue mechanics for instant remixing |
| __Instant Web Share__ | One-click static bundle & live web share link via OpenDesign Cloud (`openmotion_assets_use action="web_publish"`), rewriting local media URLs and compressing assets automatically | Custom domain & embeddable game widget cards |
| __Mobile Playable Ads__ | Built-in __9:16 Playable Ad mode__ (`playableAd: true`): first-frame instant play, hand tutorial, rich short-level progression, looping BGM, and App Store / Google Play end-card CTA | Direct ad-network packaging presets (AppLovin, Unity Ads, Meta, TikTok) |
| __Mini-Game Platforms & Monetization__ | Clean self-contained HTML5/JS project exports ready for manual platform wrapping, plus auto-recorded gameplay trailers for launch marketing | __L1–L4 Guided Platform Publishing__ (packaging scripts, checklists & Skills) for __WeChat Mini Games (微信小游戏)__, __Douyin Mini Games (抖音小游戏)__, __TikTok__, __Xiaohongshu Mini-Tools__, and __itch.io / Poki / CrazyGames__ |
| __AI Game Playground__ | Local single-player & existing room-based playtesting | __Multi-Model Live Game Arena__ — pit multiple frontier LLMs against each other inside live games in real time |

## 🛠️ Setup & MCP Tools

### Connect Your Local Agent

Choose your agent to connect the local OpenGame MCP server and Skills:

![Image 29: DeepSeek TUI / Harness](https://github.com/nexu-io/opengame/raw/main/docs/readme/agents/deepseek-badge.svg)
![Image 30: Claude Code](https://github.com/nexu-io/opengame/raw/main/docs/readme/agents/claude-code-badge.svg)
![Image 31: Codex CLI](https://github.com/nexu-io/opengame/raw/main/docs/readme/agents/codex-badge.svg)
![Image 32: WorkBuddy](https://github.com/nexu-io/opengame/raw/main/docs/readme/agents/workbuddy-badge.svg)
![Image 33: OpenCode](https://github.com/nexu-io/opengame/raw/main/docs/readme/agents/opencode-badge.svg)
![Image 34: Hermes](https://github.com/nexu-io/opengame/raw/main/docs/readme/agents/hermes-badge.svg)
![Image 35: Antigravity](https://github.com/nexu-io/opengame/raw/main/docs/readme/agents/antigravity-badge.svg)
![Image 36: Gemini CLI](https://github.com/nexu-io/opengame/raw/main/docs/readme/agents/gemini-badge.svg)
![Image 37: Grok Build](https://github.com/nexu-io/opengame/raw/main/docs/readme/agents/grok-build-badge.svg)
![Image 38: Kimi CLI](https://github.com/nexu-io/opengame/raw/main/docs/readme/agents/kimi-badge.svg)
![Image 39: Cursor Agent](https://github.com/nexu-io/opengame/raw/main/docs/readme/agents/cursor-badge.svg)
![Image 40: Qwen Code](https://github.com/nexu-io/opengame/raw/main/docs/readme/agents/qwen-badge.svg)
![Image 41: Qoder CLI](https://github.com/nexu-io/opengame/raw/main/docs/readme/agents/qoder-badge.svg)
![Image 42: GitHub Copilot](https://github.com/nexu-io/opengame/raw/main/docs/readme/agents/copilot-badge.svg)
![Image 43: Pi](https://github.com/nexu-io/opengame/raw/main/docs/readme/agents/pi-badge.svg)
![Image 44: Kiro CLI](https://github.com/nexu-io/opengame/raw/main/docs/readme/agents/kiro-badge.svg)
![Image 45: Kilo](https://github.com/nexu-io/opengame/raw/main/docs/readme/agents/kilo-badge.svg)
![Image 46: Mistral Vibe](https://github.com/nexu-io/opengame/raw/main/docs/readme/agents/vibe-badge.svg)
![Image 47: Reasonix](https://github.com/nexu-io/opengame/raw/main/docs/readme/agents/reasonix-badge.svg)
![Image 48: Aider](https://github.com/nexu-io/opengame/raw/main/docs/readme/agents/aider-badge.svg)
![Image 49: Devin](https://github.com/nexu-io/opengame/raw/main/docs/readme/agents/devin-badge.svg)
![Image 50: Trae CLI](https://github.com/nexu-io/opengame/raw/main/docs/readme/agents/trae-cli.svg)

- __DeepSeek TUI / Harness__ · Install the `openmotion-game` skill and connect the local MCP tools via Cordis configuration, or run `node integrations/dsh/install.ts` from the checkout. DeepSeek Harness guide
- __Claude Code__ · Add the stdio MCP entry below, install the `openmotion-game` skill, and run `/mcp` to verify the tools are active.
- __Codex CLI__ · Run `bash scripts/install-motion.command` from the checkout to register the local plugin and MCP server automatically.
- __WorkBuddy__ · Import the connector or paste the `mcp.json` configuration below. WorkBuddy guide

#### Manual stdio MCP configuration (works in any MCP client)

```
{
  "mcpServers": {
    "openmotion": {
      "command": "/absolute/path/to/node",
      "args": ["--experimental-strip-types", "/absolute/path/to/opengame/mcp.ts"],
      "env": {
        "MOTION_DATA_DIR": "/absolute/path/to/opengame-data"
      }
    }
  }
}
```

> Keep `MOTION_DATA_DIR` outside the git checkout so your games, generated assets, and provider keys stay cleanly separated from repository updates. See the full setup guide and architecture reference.

### 12 Dedicated Game MCP Tools

OpenGame exposes a complete game-engineering tool surface over local stdio MCP (using the shared `openmotion_game_*` namespace so existing hosts and adapters stay 100% compatible):

| MCP Tool | Purpose |
| --- | --- |
| `openmotion_game_create` | Create a new game draft (2D, 3D with vendored Three.js, or 9:16 `playableAd`) and return the complete agent brief |
| `openmotion_game_get` | Read a game card, lifecycle status, and full file inventory |
| `openmotion_game_read_file` | Read any source or design file inside a game project |
| `openmotion_game_write_files` | Batch-write cohesive game source and design files (up to 100 text files / 8 MiB per owned game) |
| `openmotion_game_update_meta` | Merge title, description, controls, cover path, and localized metadata (`zh-CN`, etc.) |
| `openmotion_game_validate` | Check `index.html`, CDN policy, deterministic logic exports, and run a 50-tick smoke test |
| `openmotion_game_simulate` | Run bounded 3-tier deterministic headless simulations (`reference` win / weak / `idle` loss) |
| `openmotion_game_playtest` | Launch isolated headless Chrome (1–4 clients) to test real input controls, `390×844` layout, and console cleanliness |
| `openmotion_game_capture_cover` | Capture a clean `1280×720` PNG directly from the game canvas into `assets/cover.png` |
| `openmotion_game_trailer` | Record real headless gameplay clips and render an editable ~19-second MP4 trailer |
| `openmotion_game_set_status` | Transition lifecycle status (`building`, `ready`, `failed`) |
| `openmotion_game_publish` | Revalidate and publish the game into the local Game Studio catalog |

Plus __`openmotion_media_use`__ (discover & inspect configured BYOK multimodal models) and __`openmotion_assets_use`__ (generate images/music/voice/video and run `action: "web_publish"` for one-click cloud share links). Full MCP contract

### Game Engineering Skill & 18 Reference Handbooks

Every connected agent can read `skills/openmotion-game/SKILL.md` (or `openmotion://workflow/game/start` via MCP resources) along with 18 specialized engineering handbooks:

| Domain | Reference Guides |
| --- | --- |
| __Game Design & Structure__ | Brief Standard · Genres & Core Loops · Design System · Reference Lookup |
| __3C, Controls & Game Feel__ | 3C Modules · Game Feel & Craft · Production Flow |
| __Visuals, 2D/3D & Audio__ | Stylization · Textures · 2D Animation · 3D Animation · Procedural Motion · Audio & Web Audio |
| __Playable Ads & Quality Gates__ | Playable Ad Spec · Quality Gates · Review Rubric |

### Tech Stack & Source Map

| Layer | Technology | Entry Points |
| --- | --- | --- |
| __OpenGame Studio UI__ | React 19, TypeScript 5.9, Vite 6, Tailwind CSS 4, Zustand | GameStudio.tsx · gameCatalog.ts |
| __Game Runtime & QA__ | Node.js, native HTTP, Puppeteer Core / Chrome, deterministic simulator | game-projects.ts · shared/game-contract.ts · server.ts |
| __MCP & Agent Skills__ | Local stdio MCP server, `opengame` entry Skill, `openmotion-game` workflow & 18 handbooks | mcp.ts · skills/opengame/SKILL.md · skills/openmotion-game/ |
| __Multimodal Gateway__ | BYOK model discovery, job polling, asset library & web publish | gateway/service.ts · gateway/catalog.ts · docs/assets.md |
| __Playable Templates__ | 25 standalone HTML5 / Canvas / Three.js games with covers & metadata | templates/games/ |
| __Trailer Pipeline__ | Headless gameplay capture + HTML composition + FFmpeg MP4 export | docs/usage.md · scripts/verify-export.ts |

## 🤝 Build Games Together

Share a playable game template, a remixable mini-game genre kit, an art-style guide, a platform publishing script (WeChat / Douyin / TikTok / itch.io), or a Game Studio improvement.

| Contribution | What to include |
| --- | --- |
| __A playable game template__ | Self-contained folder under `templates/games/<id>/` with `index.html`, `game.json`, `cover.webp`, and optional `DESIGN.md` |
| __A genre or playable-ad recipe__ | Clear 3C rules, balance invariants, and reference verification notes |
| __Platform publishing adapters__ | Packaging scripts, manifest generators, or submission checklists for mini-game & web portals |
| __Agent & model integrations__ | Host setup adapters or BYOK multimodal provider support |

Contribute · Repository Guidelines · Report an Issue

## 🙏 Acknowledgements & Open-Source Attribution

OpenGame is built on and inspired by the open-source game, creative tooling, and AI agent community.

### Core Foundations & Major Inspirations

| Project | License | How OpenGame Builds On / References It |
| --- | --- | --- |
| __Higgsfield AI Skills__ | MIT | Source of several ported and adapted game craft handbooks under skills/openmotion-game/ (PROVENANCE.md · LICENSE-HIGGSFIELD) |
| __HeyGen Hyperframes__ | Apache-2.0 | Upstream Studio editor foundation (studio/LICENSE) and automated gameplay trailer composition & MP4 rendering engine |
| __DSH Game Studio__ & __dsh-games__ (by @FiniYang) | Open Source | Early open-source inspiration and reference for DeepSeek Harness (DSH) AI-native game creation workflows, automated playtesting, and playable game walls |
| __OpenDesign__ & __OpenMotion__ | Apache-2.0 | Shared open-source design system, multimodal Model Gateway, workspace architecture, and MCP tool contracts |
| __Three.js__ | MIT | Vendored offline 3D rendering engine and model/skeleton loaders powering 3D templates and agent-built 3D games (LICENSE-three.txt) |
| __KayKit Adventurers Character Pack__ (by Kay Lousberg) | CC0 | Bundled offline rigged 3D characters (Mage & Knight) under templates/game-kits/characters/ (LICENSE-KayKit.txt) |
| __Cocos Creator / Cocos Engine__ | MIT | Open-source game engine runtime powering offline-playable mini-game templates |
| __Model Context Protocol (MCP) SDK__ & __Vercel Skills CLI__ | MIT / Apache-2.0 | Standard protocol for connecting 22 local AI agents and lightweight Skill distribution |

We also thank the broader open-source ecosystem powering our stack: __Puppeteer & Chrome for Testing__, __FFmpeg__, __Dockview__, __CodeMirror 6__, __Lexical__, __React__, __Vite__, __Tailwind CSS__, __Zustand__, __Electron__, __GSAP__, __DiceBear__ (Micah avatar style, CC BY 4.0, attribution), and open-source fonts (__Albert Sans__, __IBM Plex Mono__, __Instrument Serif__, SIL OFL 1.1).

### Community Game Showcase Credits

Special thanks to the creators whose publicly shared AI browser games are featured as inspiration links in Game Studio (click any tile to visit the creator's original post):

（此处为 27 张社区游戏截图的图片引用列表，含 @felixrieseberg Saltline、@Saccc_c The Little Prince: Star Journey、@jonesiller Sky Reach、@edwinarbus Antikythera Dive、@bridgemindai Turbo Kart Rally、@BubuStd Voxel Musou、@ebbyamir Starry Nightrider、@ViktorKav Uno com Escada、@kevin_t_ngo What the Water Keeps / Evensong / Gilt & Gutter、@mattshumer_ Mirror Earth、@photonstorm Tennis (Go Wild)、@op7418 Mist-Locked Mountain Gate、@__morse omw: Castle Valley、@loktar00 LANTERNFALL、@Andrew_Blumson MAAD MAXXING、@xikhar Papertrails、@AravSrinivas VICE '86 / HADAL、@FuSheng_0306 Starfall、@aniketjart Goku: Four-Star Road、@noclipepe Rug Racers / Dino Run: Locked In、@emollick I Would Have Gotten Away With It、@petergyang Turbo Tails——逐字 Markdown 图片链接见抓取原文，为省重复仅列作者与作品名）

> __Notice:__ Community games link directly to their creators' original pages and remain the sole property of their respective authors — no third-party source code is copied. If you are a creator and would like your work updated, credited differently, or removed, please open an issue and we will address it promptly.

## Contributors

Thanks to everyone who has taken part — code, game templates, skills, docs, feedback, and issues.

![Image 77: OpenGame contributors](https://camo.githubusercontent.com/f0aa93955d39f968132fb531c66185bd877d372dc25b22ed21913b6beba20be7/68747470733a2f2f636f6e747269622e726f636b732f696d6167653f7265706f3d6e6578752d696f2f6f70656e67616d65266d61783d35303026636f6c756d6e733d323026616e6f6e3d31)

## Star History

![Image 78: OpenGame Star History](https://camo.githubusercontent.com/4bd5babae69d7b1173560373d8946e9a60697b3097858368a8cadd766d57cab4/68747470733a2f2f6170692e737461722d686973746f72792e636f6d2f7376673f7265706f733d6e6578752d696f2532466f70656e67616d6526747970653d44617465)

---

本文档为研究用途的原文存档，版权归原方。
