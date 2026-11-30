# 源文归档｜pixel_drawer + pixelpad-mcp：AI 与人同画布协作的像素编辑器

- **原始 URL**：https://github.com/NgnPhcHung/pixel_drawer ＋ https://github.com/Giel981327w6/pixelpad-mcp
- **抓取日期**：2026-12-01
- **类型**：GitHub 仓库（两条，同品类合并归档）
- **关联条目**：条目 8（daily/details/2026-12-01-open-toolchain.md）
- **存档目的**：防源页失效（link rot），保留可复用细节
- **归档方式**：GitHub API 抓取 raw README 全文原样入档

## 借鉴要点
1. 「AI 画 + 人精修」同画布协作编辑器本周出现三个独立实现（cosprite / pixelpad / pixel_drawer），说明 agent 产出像素画后由人接手微调已是独立品类，不再是单体编辑器的附属功能。
2. pixel_drawer 的架构样板：MCP Streamable HTTP → Vercel → Redis 中继 → 浏览器 long-poll，agent 无头、画布在浏览器，批量操作 all-or-nothing 且只算一步撤销——无头 agent 与有头画布解耦的参考实现。
3. pixelpad 的画图纪律：`draw` 每像素一行文本行（调色板槽位 0-9/a-v），按 pass 迭代（参考→调色板/色阶→图层→大形→平涂→光→描边→细节），每个 pass 后 `view` 回看——可直接改写进我们的像素画 skill。

## 原文全文存档

> 版权归原方所有，仅供团队内部研究使用。以下为 GitHub API 抓取的 README 原样（https://github.com/NgnPhcHung/pixel_drawer，抓取 2026-12-01）。

# Pixel Drawer

A free pixel art editor in your browser, where your AI can draw with you.

Live site: https://pixeldrawer-e2ke.vercel.app

## The idea

Pixel Drawer is a pixel editor that runs in the browser. You draw by hand, and your AI (Claude) can draw on the same canvas, live. It is your own canvas, on your own page.

There is nothing to install. Click Connect AI, paste one link into Claude, and ask it to draw.

## Features

- Drawing tools: pencil, eraser, line, rectangle, fill, and color picker.
- Layers: add layers and rename them (up to 8 layers).
- Color palette.
- Undo and redo.
- Save and open: save your drawing as a JSON file and open it again later.
- Export to PNG with a scale option.
- Autosave: your drawing is saved in your browser and comes back when you return. It keeps only one drawing.
- Connect AI: let Claude draw on your canvas.

## How to use

### Draw by hand

Open the live site. Pick a tool and a color, and draw on the canvas. Use Save to download your drawing, or Export PNG to get an image.

### Let Claude draw (hosted, no install)

1. Click Connect AI on the page. A help box opens with your private link.
2. Click Copy link.
3. On claude.ai, open Customize > Connectors and add a custom connector.
4. Paste the link as the URL and save. You do this only once.
5. Keep the Pixel Drawer tab open. Ask Claude to draw.

The badge next to the button shows "Waiting for AI". It changes to "AI connected" after the first AI call.

The link is private. Anyone who has it can draw on your page.

### Claude Code users

There are two ways.

Hosted link. Copy your link from the app, then run:

```
claude mcp add --transport http pixel-drawer <your link>
```

Local helper. Run this inside the project folder:

```
claude mcp add pixel-drawer -- pnpm -s --filter @pixel-drawer/mcp-server start
```

The `-s` flag is needed because the pnpm banner breaks stdio. In the app, tick "Use the local helper app (Claude Code)" and click Connect AI. Your browser may ask to allow access to devices on your local network. Choose Allow.

If you use the helper with the hosted site, start the helper with `PIXEL_DRAWER_ORIGINS` set to the site address. By default it only accepts localhost.

### Example prompts

- "Draw a red apple with a green leaf on my canvas."
- "Fill the background with dark blue and add a few yellow stars."
- "Look at what I drew and add a simple shadow under it."

## How it works

```mermaid
flowchart LR
  A[AI client] -->|"POST /api/mcp/token (MCP Streamable HTTP)"| B[Vercel function]
  B -->|push request| R[(Redis list)]
  T[Browser tab] -->|long-poll /api/relay/poll| R
  T -->|run the tool on the canvas| T
  T -->|POST /api/relay/reply| R
  R -->|reply| B
  B --> A
```

The MCP tools:

- `get_document_info`: returns the canvas size, palette, and layers.
- `get_region`: reads a rectangle of pixels from one layer.
- `apply_ops`: draws with pixels, line, rect, and fill operations. A batch is all-or-nothing and is one undo step.

Main limits:

- Canvas: up to 256 x 256 pixels.
- Layers: up to 8. Layer name: up to 32 characters.
- Palette: up to 256 colors.
- One `apply_ops` batch: up to 1,000 operations and 65,536 points in total.
- `get_region`: up to 64 x 64 pixels.
- File size limit: 10,000,000 bytes.

## Development

Requirements: Node 24 or newer, and pnpm 10.34.3 (set in `packageManager`).

```
pnpm install
pnpm --filter web dev
```

Other commands:

```
pnpm test
pnpm lint
pnpm typecheck
pnpm build
```

Project structure:

- `apps/web`: the web app (editor, export, and the AI bridge).
- `packages/contract`: shared schemas, tool definitions, and limits.
- `packages/mcp-server`: the local helper app for Claude Code.
- `api`: the Vercel functions (`/api/mcp/<token>` and the `/api/relay` endpoints).

## Deploy your own

1. Create a Vercel project from this repository. `vercel.json` sets the install and build commands.
2. Add a Redis database and set its URL in the `REDIS_URL` environment variable. `KV_URL` and `DRAW_PIXEL_REDIS_URL` are also accepted.

```
REDIS_URL=rediss://default:<password>@<host>:<port>
```

The URL must start with `redis://` or `rediss://`.

## Privacy and limits

- Your drawing stays in your browser. It is saved there (autosave) and is never stored on a server.
- Tool calls and their replies pass through Redis for a short time and expire after 60 seconds. Replies can include pixels the AI reads with get_region.
- Your private link token is kept in your browser's localStorage.
- Anyone with your link can draw on your page, so keep it private.


> 版权归原方所有，仅供团队内部研究使用。以下为 GitHub API 抓取的 README 原样（https://github.com/Giel981327w6/pixelpad-mcp，抓取 2026-12-01）。

# PixelPad

A tiny pixel-art editor that AI agents and people draw in together, like the Blender MCP but for sprites.
Connect Claude Code, Codex or any MCP client; whatever the AI draws appears live in the app window, and you can edit the same canvas by hand.

- Zero dependencies: plain Node.js (18+) and one HTML page. Opens instantly, no login, no start screen, nothing saved between runs.
- Built for AI: draw with text rows, look with a ruler-and-grid `view`, shade along palette ramps, compare with a reference image, animate frame by frame.

<p>
  <img src="examples/knight@8x.png" height="200" alt="48x48 knight">
  <img src="examples/dragon@4x.png" height="200" alt="256x256 dragon">
  <img src="examples/campfire.gif" height="200" alt="animated campfire">
  <img src="examples/knight-run.gif" height="120" alt="8-direction run cycle">
</p>

*All examples were drawn by Claude through the MCP.*

## Connect an AI

**Claude Code**

```
claude mcp add --scope user pixelpad -- npx -y pixelpad-mcp
```

**Codex** – add to `~/.codex/config.toml`:

```toml
[mcp_servers.pixelpad]
command = "npx"
args = ["-y", "pixelpad-mcp"]
```

**Claude Desktop / other MCP clients** – add to the client's MCP config:

```json
{ "mcpServers": { "pixelpad": { "command": "npx", "args": ["-y", "pixelpad-mcp"] } } }
```

The first tool call starts the app and opens its window (Edge, Chrome, Brave or Vivaldi app window, else your default browser).
Then just ask: *"make a 48x48 knight sprite"*, *"animate a campfire"*, *"recreate this image"*.

## Run it yourself

```
npx -p pixelpad-mcp pixelpad          # open the app
npx -p pixelpad-mcp pixelpad --stop   # quit it
```

Or clone this repo and run `node pixelpad.js` (Windows: double-click `PixelPad.cmd`). The app keeps running in the background until you stop it.

## AI tools

| Group | Tools |
|---|---|
| Canvas | `new_canvas`, `resize_canvas`, `set_palette` (32 slots + ramps), `undo`, `redo`, `save`, `open` |
| Drawing | **`draw`** (text rows), `set_pixels`, `shape`, `fill`, `replace_color`, `erase` |
| Detail | `auto_shade` (light direction), `shade` (ramp steps), `outline` (selective, auto color), `dither` (checker/bayer/gradient), `scatter` (texture), `flip` / mirror, `copy` / move |
| Layers | `layer` (list, add, set, delete, move, merge) |
| Reference | `reference` (open/fit/clear any image), `get_reference`, `palette_from_reference` |
| Animation | `frame` (list, add copy/blank, set, delete, move, fps), `frame` option on every drawing tool, `split_sheet`, `export_gif`, `save` with `sheet: true` |
| Looking | `view` (PNG with numbered rulers + grid, zoom by region, `mode: compare` side by side with the reference, `mode: frames` all frames in a grid), `get_canvas` |

`draw` takes one text row per pixel row:

```
rows: ["..00..",
       ".0110.",
       "011110"]      0-9 a-v = palette slot, "." = skip, "_" = erase
```

Colors anywhere can be a palette slot (`0`-`31` or one char `"0"`-`"v"`), `"#rrggbb"`, or `null` for transparent.
The palette is 32 slots grouped into ramps (dark → light); shading tools step along the ramps.
The MCP tells the AI to work in passes: reference → palette/ramps → layers → big shapes → flats → light → outline → details, looking with `view` after each pass.

## Animation

Every layer has one picture per frame. The timeline at the bottom shows a thumbnail per frame:
click to select, **+ Copy** duplicates the current frame, **+ Blank** adds an empty one, ◀ ▶ reorder.
**Play** (or Space) plays it at the fps you set; **Onion** shows the previous frame faintly while you draw.
**Sheet** saves all frames as one sprite sheet, **GIF** saves an animated GIF (both use the export scale).

## Keys

B pencil · E eraser · G fill · I pick color · L line · R rectangle · O ellipse · X replace color
0-9 pick a swatch · , / . previous / next frame · Space play · H grid · +/- zoom · Ctrl+Z / Ctrl+Y undo/redo · Ctrl+S save · Ctrl+O open
Right-click erases. Ctrl+wheel zooms. Drop a PNG to open it; drop any other image to import it into the active layer.
The side panel has the palette (each row is a ramp), layers (click to select, double-click to rename, checkbox to hide) and a reference image you can trace over (opacity slider).

## Files

- `pixelpad.js` – server, canvas state, PNG read/write, launcher
- `index.html` – the editor
- `raster.js` – line/rect/ellipse shapes (shared)
- `mcp.js` – MCP bridge (stdio)

Port 7777. Set `PIXELPAD_PORT` to change it.
