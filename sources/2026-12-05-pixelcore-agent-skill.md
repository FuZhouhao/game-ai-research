# 源文归档｜pixelcore：光照「算出来而非画出来」的像素游戏 Agent Skill（窗内 push 锚点）

## 元信息

- **原始URL**：https://github.com/xikhar/pixelcore
- **抓取日期**：2026-12-05（curl 直取 raw.githubusercontent.com/HEAD/README.md 逐字 + GitHub core API 元数据，均为无鉴权公开端点；README 落盘 scoutC 会话工作区后解析）
- **GitHub API 元数据**（仓库类必填，2026-12-05 核查）：创建于 2026-12-04T00:52:37Z，最后 push 2026-12-04T01:06:22Z，stars 252，JavaScript，MIT，topics 未设置
- **License**：MIT
- **类型**：开源仓库 / Claude Agent Skill（SKILL.md + references + 零依赖 WebGL2 引擎约 145 个 ES 模块 + Node 无头脚本集）
- **关联条目**：daily/2026-12-05.md 条目 20；详尽版 daily/details/2026-12-05-academic-art-audio.md
- **窗口口径**：创建于 2026-12-04T00:52:37Z，在严格窗口起点（>2026-12-04T01:00:00Z）前约 8 分钟；首批 push 01:06:22Z 落在窗口内，且发布首日即 252 star——按「窗内可核查的活跃锚点」收录
- **收录边界**：gallery 效果图/GIF 为仓库内资产，未抓取（免费阅读≠可转载，图片本体不进本仓库）；「约 145 个 ES 模块」「静帧约 45 分钟/循环约 90 分钟」为发布方自述，未实测；headless Chrome 下 WebGL2（SwiftShader）可用性未验证；作者用户名 xikhar 与 12-02 已归档 Papertrails 条目作者一致（同名观察，未深核）
- **存档目的**：防 link rot；这是「像素美术 AI 化」目前最完整的 Agent Skill 形态样本——帧不是从 sprite sheet 抠的，而是由深度平面/材质/光算子/运动算子组合计算渲染，2D 光是算出来的不是画出来的；其方法论、预算时钟与 QC 脚本对团队美术管线直接可试装

## 借鉴要点

1. 方法论核心可整段借用：一切帧由通用原语组合——深度平面（带视差/雾）；表面 = 形状×形体×材质（`paintSurface(shape, form, material)` 一口 API）；光算子（key/fill/lamps/cast+contact shadow/haze/reflection/gloss/light through/bloom）；运动算子可作用于任意绘制的形状。光照由引擎实时计算后 palette snap 到既定调色板——对手绘像素光照流程是结构性替代思路。
2. Agent Skill 工程形态：`npx skills add xikhar/pixelcore` 一条命令装入（或手动拷 `skills/pixelcore/` 到 `~/.claude/skills/pixelcore/`）；SKILL.md 教方法、references 分专题、assets/engine 零依赖、scripts 全是 Node 无头工具（new-project/serve/refkit/round/shot/record/look/rigid/node-run/build-single/harness/selftest）——「方法文档+引擎+QC 脚本」三件套是自建内部 skill 的模板。
3. 预算时钟纪律：无声明预算时静帧约 45 分钟、循环/影片/小游戏约 90 分钟；`round.mjs` 每轮把成品框与目标并列 + 局部放大裁切 + 剩余时间 + NEXT 块；**到约 80% 预算即交付并明确说「查了什么、没查什么」，agent 永不等钟**——agent 工作流的时间纪律可直接抄进团队规约。
4. 无缝循环 QC 有判定器：`record.mjs` 出帧步进 MP4/GIF 时带 seam and boil verdict（接缝与抖动判定）——与团队音频侧「无缝循环硬要求」的验收思路同构，可做成美术侧循环动画的机器判定参考。
5. 依赖极轻、CPU 可跑：Node 22+（无头驱动用内置 WebSocket）+ Chrome/Chromium，可选 ffmpeg；无 npm 包/打包器/CDN。本机工具链满足（runbook：Node v22.22.2 在位）；唯一待验证点是 CPU-only 机器上 headless Chrome 的 WebGL2 软渲染路径——试装第一步先跑 `node skills/pixelcore/scripts/selftest.mjs`。

## 原文全文存档（逐字）

> 以下为 2026-12-05 抓取的 README 逐字文本（raw.githubusercontent 直取），正文未作任何改写。

# pixelcore

An Agent Skill for making lit, layered, living pixel art: games, films and seamless loops, stills, posters, UI
screens and animated characters, for any subject, from whatever you bring (words alone, a photo, a painting, pixel
art, a rough sketch, a screenshot of your own game, a clip), at any frame size and aspect. Nothing is drawn from
sprite sheets. Every frame is composed from a small set of general primitives: depth planes; surfaces with a shape,
a form and a material; light operators (key, fill, lamps, cast and contact shadow, haze, reflection, gloss, light
through, bloom); and motion operators for any painted shape. A bundled zero-dependency WebGL2 engine computes the
light, so it is never painted in, and snaps the lit frame to a deliberate palette. The skill teaches the method and
ships the engine plus headless tools for planning from a reference, capturing, recording and checking the work. The
subject, palette, layout and size always come from your prompt.

<p>
  <img src="skills/pixelcore/assets/gallery/made-with-engine/glasshouse-afternoon-loop.gif" alt="A glasshouse in afternoon sun, 6 second loop" width="42%">
  <img src="skills/pixelcore/assets/gallery/made-with-engine/clocktower-interior-dusk-loop.gif" alt="A clock tower interior at dusk, 6 second loop" width="56%">
</p>
<sub><b>Made with the engine</b>: each was made by one agent from a short brief, using only the shipped engine and scripts (6 s seamless loops).</sub>

## Install

```sh
npx skills add xikhar/pixelcore            # into the current project
npx skills add xikhar/pixelcore -g         # for your user, every project
npx skills add xikhar/pixelcore -a claude-code
```

Manual install: copy the folder `skills/pixelcore/` to `~/.claude/skills/pixelcore/` (Claude Code) or to your
agent's skills folder (for example `.agents/skills/pixelcore/`).

## What you get

| part | where | what |
|---|---|---|
| guidance | `SKILL.md`, `references/*.md` | what a frame is made of (planes, shapes, forms, materials, light operators, motion operators) and how to choose each by a thing's properties; one method from any input to a plan, a blockout and region checks; how to animate any shape; the look's laws with their reasons; a clocked process with look rounds; formats, figures, sound, measurable checks; worked examples, fenced as examples |
| engine | `assets/engine/` | about 145 plain ES modules, WebGL2 + Web Audio, no dependencies. Primitives: a layer stack with depth, parallax and haze per plane; one `paintSurface(shape, form, material)` for any surface on any plane (tilted planes with their own coordinates, round and relief forms, patterns that foreshorten and drop out when small); recipes and receding fields so nothing is stamped twice; material light props (receive, gloss, light through, reflect, unlit); deferred 2D light with a key set by two angles, lamps, bounce, cast and baked contact shadow, haze, shafts, spills from emitters, reflection about a line, bloom and a palette snap; fields, pivoted parts, warps, described and measured motions, cycles and states. Also: a figure kit with body plans and views, physics, cameras, an autopilot, a UI kit, audio with synth voices, an app framework with scripted input and a scriptable page contract. Every default length scales with the frame |
| starter | `assets/starter/` | a deliberately plain grey demo scene; every placeholder is marked `REPLACE ME` |
| scripts | `scripts/` | Node tools: `new-project` (any `--size WxH`), `serve`, `refkit` (a plan from a picture or a brief, a blockout, region-by-material and repeated-object checks, grid, palette, crop, sheet, compare), `round` (one look round: the budget clock and its verdict, the frame beside its target with crops, warnings, and a short NEXT block), `shot` (settled PNGs, one debug view per light operator, light sweeps, moments of one run), `record` (frame-stepped MP4 / GIF with scripted input and sound, a seam and boil verdict), `look` (style metrics), `rigid` (background-light check), `node-run` (bake and step a page in Node), `build-single` (one HTML file), `harness` (headless Chrome driver), `selftest` |
| gallery | `assets/gallery/` | engine renders, frames made with the engine, and generated images, each labelled; `references/gallery.md` says what each one teaches |

## Gallery

None of these is a default. They show range and quality; your brief decides what gets made.

**Engine render**: real frames from a game built on this engine, at the size they were captured (640×360; the engine runs at any size).

| | | |
|---|---|---|
| ![Daylight fog layers](skills/pixelcore/assets/gallery/source/daylight-fog-layers.png) | ![A vertical shaft with a light column](skills/pixelcore/assets/gallery/source/vertical-shaft-light-column.png) | ![An interior lit by lamps](skills/pixelcore/assets/gallery/source/warm-interior-lamplight.png) |
| ![Many small warm windows](skills/pixelcore/assets/gallery/source/cave-village-warm-windows.png) | ![Darkness with one warm pool](skills/pixelcore/assets/gallery/source/dark-cave-single-warm-light.png) | ![A large lit actor with an emitter](skills/pixelcore/assets/gallery/source/arena-creature-emitter.png) |

![The debug views of one frame: albedo, normal, depth, emissive, light, final](skills/pixelcore/assets/gallery/source/render-passes-sheet.png)
<sub><b>Engine render</b>, debug views of one frame: the albedo is flat mid-tone material and the light view carries the structure.</sub>

**Made with the engine**: stills from the two loops above.

| | |
|---|---|
| ![Clock tower interior at dusk](skills/pixelcore/assets/gallery/made-with-engine/clocktower-interior-dusk@2x.png) | ![Glasshouse in afternoon sun](skills/pixelcore/assets/gallery/made-with-engine/glasshouse-afternoon@2x.png) |

**Generated**: made with an image model using engine renders as style-only inputs, then snapped to their pixel grid.
These are pictures, not engine output; no light was computed. They show the style on subjects far from the engine
renders.

| | | |
|---|---|---|
| ![Night street in the rain](skills/pixelcore/assets/gallery/generated/rain-neon-night-street@2x.png) | ![A courtyard in late sun](skills/pixelcore/assets/gallery/generated/desert-courtyard-late-sun@2x.png) | ![A submerged station with floodlights](skills/pixelcore/assets/gallery/generated/underwater-station-floodlights@2x.png) |
| ![A domed interior on a snowy night](skills/pixelcore/assets/gallery/generated/snowy-dome-interior@2x.png) | ![Windowsill still life](skills/pixelcore/assets/gallery/generated/windowsill-still-life@3x.png) | ![Isometric floating teahouse](skills/pixelcore/assets/gallery/generated/isometric-floating-teahouse@3x.png) |
| ![Inventory screen](skills/pixelcore/assets/gallery/generated/inventory-screen-ui@2x.png) | ![Creature turnaround sheet](skills/pixelcore/assets/gallery/generated/creature-turnaround-sheet@2x.png) | ![Lighthouse in a storm, poster](skills/pixelcore/assets/gallery/generated/storm-lighthouse-poster@2x.png) |

## How to use

Ask your agent for the work in plain words. The skill triggers on pixel art, retro visuals, 2D games, platformers,
pixel animation, parallax and 2D lighting. Bring what you have: words alone are enough, and a photo, a painting,
pixel art, a sketch, a screenshot of your own game or a clip each steer a different part of the result. Say what
matters to you (subject, mood, palette, size, length, how much time to spend) and leave the rest to the agent.
Examples:

- "A 480×270 side-scrolling platformer screen: a hillside lumber camp at noon with hard shadows, one controllable
  character, and a single HTML file I can share."
- "A 6-second seamless pixel loop of a cable-car station at dusk, its cars moving and its lamps coming on. Give me
  an MP4 and a GIF."
- "A 270×480 pixel-art poster of a quarry lift in fog at night, lit by its work lamps."
- "Design a small fox-like wanderer in pixel art: a sheet with front, three-quarter, side and back views, plus idle
  and walk loops as GIFs."
- "Here is a photo of my street. Build a still of it at dawn in pixel art." / "Here is my sketch of the layout."
- "Here is a screenshot of my game (256×224, top-down). Add a boiler room in exactly this style."

The agent starts a budget clock and turns your input into a plan: one row per visible thing, naming its plane,
shape, form, material, light and motion, in fractions of the frame. It loads the plan as a first lit blockout, proves
one surface through every light operator on a test strip, then builds the surfaces, the light (one operator at a
time) and the motion. Most of the time goes to look rounds: `scripts/round.mjs` puts the frame beside its target
(your picture, or the plan when there is none) with close-up crops and prints the time left and the next step, and
`scripts/refkit.mjs regions` checks each region for what it is made of, not only its tone. The agent never waits for
the clock; it captures and hands over at about 80 % of the budget and says what it checked and what it did not.
Without a stated budget it plans about 45 minutes for a still or a UI screen and 90 for a loop, a film or a small
game, and tells you so.

## Requirements

- To view the work: any browser with WebGL2.
- To run the scripts: Node.js 22 or newer (the headless driver uses Node's built-in WebSocket) and Chrome or
  Chromium. They are found automatically; set `CHROME=/path/to/chrome` to override.
- Optional: `ffmpeg` for MP4 and GIF output, found on `PATH` or in the usual install folders (`PX_FFMPEG` overrides;
  without it, `record` writes PNG frames).
- Nothing to install: no npm packages, bundlers or CDNs. `node skills/pixelcore/scripts/selftest.mjs` checks a machine.

## Repo layout

```text
README.md                 this file
LICENSE                   MIT
skills/pixelcore/         THE SKILL: everything in it is installed
  SKILL.md                entry point: what a frame is made of, the laws, the method, which reference to read
  references/             detail, one topic per file
  assets/engine/          the engine (entry: pixelcore.js)
  assets/starter/         index.html + main.js + DECISIONS.md, copied by scripts/new-project.mjs
  assets/gallery/         source/ (engine renders), made-with-engine/, generated/
  scripts/                Node tools (+ lib/, selftest/)
```

## License

MIT. See [LICENSE](LICENSE).

