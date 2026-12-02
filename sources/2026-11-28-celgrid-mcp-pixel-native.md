# 源文归档｜Celgrid MCP：像素原生的 AI 精灵工坊（锁定调色板 + 引擎无损导出包）（GitHub 仓库）
- **原始 URL**：https://github.com/kallehiitola/celgrid-mcp
- **抓取日期**：2026-11-28（原文发布/创建：2026-11-25）
- **类型**：github仓库
- **作者/发布方**：kallehiitola（Celgrid）
- **关联条目**：daily/2026-11-28.md 条目 1；详尽版 daily/details/2026-11-28-art-pixel-3d-pipeline.md
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点
（以下要点为本团队提炼，细节以文末「原文全文存档」为准；关键引语保留英文原句。）
- 定位反扩散：生成 4x4~64x64 精确 1:1 索引整数像素网格并锁定游戏调色板（apollo/sweetie16/endesga16/pico8/slso8/gameboy、既有资产取色或自定义 hex），配 3-pass Vision 自检；卖点原句 "zero mixels, zero blurry anti-aliasing, zero semi-transparent alpha fringe"。
- 10 个 MCP 工具：celgrid_guide / celgrid_library 免费；celgrid_generate / celgrid_revise / celgrid_propagate_edit 走积分或 BYOK；celgrid_edit_pixels / celgrid_timing / celgrid_export 0 积分。propagate_edit（AI Ripple Edit）把单帧手改扩散到全部帧与最多 6 条关联动画。
- 无损引擎导出 pack.zip：Godot 4（animation.tres + sprite.tscn，Nearest 过滤）、Unity C# 导入脚本、Phaser 3（atlas.json + 动画 json）、Aseprite JSON。
- 接入两条路：托管 Streamable HTTP（claude mcp add celgrid --transport http https://celgrid.ai/mcp）或 stdio（npx -y github:kallehiitola/celgrid-mcp，Node>=18，纯标准库零依赖）；BYOK 传 X-Anthropic-Key，Celgrid 抽 15% 编排费。
- MIT 许可；已入官方 MCP Registry（ai.celgrid/celgrid）；$0 浏览器 Studio 支持人工单帧修 + AI 批量传播。

## 原文全文存档

> 以下为 2026-11-28 经 curl + GitHub API / raw.githubusercontent.com 抓取 README 的原文正文存档，尽量保留原文结构与措辞；版权仍归原发布方，仅供团队内部研究借鉴，完整原文以上方 URL 为准。

# Celgrid MCP Server (`celgrid-mcp`)

[![kallehiitola/celgrid-mcp MCP server](https://glama.ai/mcp/servers/kallehiitola/celgrid-mcp/badges/score.svg)](https://glama.ai/mcp/servers/kallehiitola/celgrid-mcp)
[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-ai.celgrid%2Fcelgrid-blue)](https://registry.modelcontextprotocol.io/v0/servers?search=ai.celgrid%2Fcelgrid)

Pixel-native AI sprite studio and animation **Model Context Protocol (MCP)** server for **Claude Code, Cursor, OpenAI Codex, Windsurf, and Cline** backed by [Celgrid](https://celgrid.ai).

Built for both human game developers and AI coding agents making 2D games: instead of blurry diffusion images full of mixels and dirty alpha halos, Celgrid generates **exact 1:1 indexed integer pixel grids (4x4 to 64x64)** on locked color palettes with 3-pass Vision self-critique, paired with a **$0 browser pixel editor**, **AI Ripple Edit** across frames/animations, and lossless engine packs for **Godot 4, Unity, Phaser 3, and Aseprite**.

## Why Celgrid MCP?

- **Exact 1:1 Indexed Pixel Grids:** Zero mixels, zero blurry anti-aliasing, zero semi-transparent alpha fringe.
- **Locked Game Palettes:** Built-in `apollo`, `sweetie16`, `endesga16`, `pico8`, `slso8`, `gameboy`, existing-asset palette locking, or custom hex ramps.
- **Turnkey Engine Packs (`pack.zip`):** Ready-to-drop Godot 4 (`animation.tres` + `sprite.tscn` with Nearest filter), Unity C# (`UnityCelgridImporter.cs.txt`), Phaser 3 (`atlas.json` + `phaser-animations.json`), and Aseprite JSON.
- **Hybrid Human + AI Control:** Open any generated sprite in the $0 browser Studio (`https://celgrid.ai/studio`), edit one frame by hand, and run `celgrid_propagate_edit` (AI Ripple Edit) to apply that edit across every frame and linked animation.
- **Zero Dependencies:** Pure Node.js standard library (`>= 18`), clean audit surface.

## Connect Celgrid MCP

Start in Claude Code with the hosted Streamable HTTP server. You can call `celgrid_guide` and `celgrid_library` without signing in.

```sh
claude mcp add celgrid --transport http https://celgrid.ai/mcp
```

For account tools, create a [personal API key](https://celgrid.ai/settings#api-keys). Verified Starter, Indie, and Studio accounts can create keys, including customers using only a prepaid credit pack or BYOK wallet. Configure the hosted connection with `Authorization: Bearer <key>` or `X-API-Key: <key>`. Store the key in your client's secret settings.

For BYOK generation, use your saved Anthropic key from Settings or pass `X-Anthropic-Key` alongside the Celgrid key. Anthropic bills your account directly. Celgrid deducts a 15% orchestration fee from your prepaid fee wallet.

### Stdio fallback

Use Node.js 18 or later. Claude Code can install the public GitHub package directly.

```sh
claude mcp add celgrid -- npx -y github:kallehiitola/celgrid-mcp
```

For other stdio clients, use command `npx` with arguments `-y` and `github:kallehiitola/celgrid-mcp`. Pass `CELGRID_API_KEY` and optionally `ANTHROPIC_API_KEY` through the client's environment. `CELGRID_URL` defaults to `https://celgrid.ai`.

## Available MCP Tools (10)

| Tool | Cost | Description |
| :--- | :--- | :--- |
| `celgrid_guide` | Free | Read the live Celgrid agent guide and exact schema rules |
| `celgrid_library` | Free | Search and list public starter packs and your saved library sprites |
| `celgrid_create_blank` | 0 cr | Create a clean transparent 4x4 to 64x64 pixel canvas (1 to 16 frames) |
| `celgrid_generate` | Credits / BYOK | Generate an exact indexed sprite or multi-frame animation (`source_asset` locks character identity) |
| `celgrid_revise` | Credits / BYOK | Surgical AI repair on 1 frame (or draw next frame) with optional Allow/Lock pixel mask |
| `celgrid_propagate_edit` | Credits / BYOK | AI Ripple Edit: propagate a single-frame manual edit across all frames and up to 6 linked animations |
| `celgrid_edit_pixels` | 0 cr | Patch exact integer pixel rows on a frame as a new immutable version |
| `celgrid_rename` | 0 cr | Update sprite display title |
| `celgrid_timing` | 0 cr | Change playback and export FPS (0.5 to 60) without redrawing |
| `celgrid_export` | 0 cr | Get validated metadata and lossless `pack.zip`, `spritesheet.png`, and `frame.png` URLs |

## Pricing & Free Tier
- **Manual Browser Editor & Lossless Exports:** $0 forever at `https://celgrid.ai/studio`
- **Starter:** 25 one-time AI credits and $0.50 BYOK fee credit for eligible verified accounts. 2 personal keys and 20 hosted MCP requests per minute. Free managed AI usage is subject to the Starter cap.
- **Indie:** $19/mo, 750 credits per month, 5 personal keys, and 60 hosted MCP requests per minute.
- **Studio:** $49/mo, 2,200 credits per month, 90-day rollover, priority jobs, pipeline cost telemetry, 20 personal keys, and 120 hosted MCP requests per minute.
- **One-time packs and BYOK:** Use a personal key on your verified account. A subscription is optional.

## License
MIT License - Ludoitte Oy. See [LICENSE](./LICENSE).

## Playable MIT Engine Starters (Pre-Wired with Celgrid Sprites & MCP Rules)

- **Godot 4.3+:** [kallehiitola/celgrid-mcp-godot-starter](https://github.com/kallehiitola/celgrid-mcp-godot-starter) (native `SpriteFrames` `.tres`, `sprite.tscn`, integer pixel viewport)
- **Unity 2D:** [kallehiitola/celgrid-mcp-unity-starter](https://github.com/kallehiitola/celgrid-mcp-unity-starter) (one-click `Assets/Editor/CelgridImporter.cs` `.anim` importer + `CryptboundPlayer2D.cs`)
- **Phaser 3:** [kallehiitola/celgrid-mcp-phaser-starter](https://github.com/kallehiitola/celgrid-mcp-phaser-starter) (playable dungeon room in 10 seconds with `pixelArt: true`)


## 存档说明
本文为团队研究存档：上方「原文全文存档」为抓取时点的正文快照（curl + GitHub API / raw.githubusercontent.com 抓取 README），「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。
