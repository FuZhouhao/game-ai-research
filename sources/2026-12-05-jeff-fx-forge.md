# 源文归档｜Jeff-FX-forge：33 个代码绘制像素战斗特效，CLI 直出引擎可用 sprite 表（窗内 push 锚点）

## 元信息

- **原始URL**：https://github.com/jeffstudio-dev/Jeff-FX-forge ；在线调参展示 https://jeffstudio-dev.github.io/Jeff-FX-forge/
- **抓取日期**：2026-12-05（curl 直取 raw README 逐字 + GitHub core API 元数据，无鉴权公开端点）
- **GitHub API 元数据**（仓库类必填，2026-12-05 核查）：创建于 2026-10-21T20:56:21Z，最后 push 2026-12-04T08:22:33Z，stars 106，JavaScript，MIT，topics：gamedev, javascript, particles, pixel-art, sprite-sheet, vfx
- **License**：MIT（代码/特效预设/文档，Copyright (c) 2026 Jeff Studio）；demo hero（武侠少年，3D 骨架代码绘制）为 CC0 1.0；技术参考的三个开源项目均为 MIT 且未复制文件（见 NOTICE.md）
- **类型**：开源仓库 / 特效资产库 + 浏览器展示站 + Node CLI 导出工具
- **关联条目**：daily/2026-12-05.md 条目 23；详尽版 daily/details/2026-12-05-academic-art-audio.md
- **窗口口径**：既有项目（2026-10-21 创建，窗外）；窗口锚点为 2026-12-04T08:22:33Z 窗内 push。版本史：2.0（2026-11-29，窗外）纯 JS 无依赖化 + CI 逐帧校验；2.1（2026-11-30，窗外）加 demo hero 与草靶人；README badge 记 v2.1.0。Godot 4 插件（1.x，129 效果）独立在 godot 分支，v1.1 未变
- **收录边界**：README 内效果数两说并存（badge「31 effects」与效果库「33 effects」——2.1 增补后 badge 未同步）；Godot 分支插件内容未核查；跨 lane 归属说明：godot 分支的 Godot 插件本体属 lane ①（Godot 工具）范围，本条按主仓库（特效资产 + 通用导出管线）归美术线收录；效果截图为 README 内相对路径资产未抓取
- **存档目的**：防 link rot；2D 战斗特效是像素团队最贵的美术工时之一，本项目「特效=参数化数据预设、代码逐帧绘制、同 seed 同像素、CLI 直出 Aseprite 格式 sprite 表」是零手绘 VFX 供给的完整样板

## 借鉴要点

1. 特效即数据：每个效果是纯数据预设（canvas/时序/调色板 + 数层模块：粒子/光/冲击环/龙/投掷武器），层可独立开关/换色/改时序/调参；Soaring Dragon 拆 12 层三组就是完整示例——程序化 VFX 的结构化组织方式可直接套用到团队自研特效。
2. 确定性渲染：同 seed 同像素（`makeJob("grenade_frost", { globals: { seed: 7 } })`），`job.frame(f).pixels` 逐帧给 RGBA——生成式资产的复现性问题被 seed 参数化解决，配合黄金摘要回归就是完整工程闭环。
3. CLI 直出团队可用产物：`node tools/render.mjs <id> --seed 7 --cols 10` → 透明 PNG sprite 表 + **Aseprite hash JSON**（`meta.jeff_fx` 附 fps/loop/帧尺寸/pivot）→ Godot/Unity/GameMaker/Phaser 最近邻导入；`--frames` 单帧 PNG、`--flip` 镜像、`--scale` 整体缩放（重绘放大非像素拉伸）。本机 Node 22 满足要求。
4. 黄金摘要防回归：`tools/check.mjs` 渲染所有效果与 demo，逐帧与 tools/golden.json 的 digest 比对，改动像素必须显式 `--update` 否则 CI 失败——「生成式像素资产不许意外变化」的回归纪律样本。
5. 效果清单对味：33 个 = 武侠&忍者 11（飞龙/双龙/龙爪/苦无/三连手里剑/闪电手里剑/飞镖/镖雨/闪电突进/风刃珠/太极阵）+ 重火力 4（加特林弹幕/烈焰/冰霜/雷霆榴弹）+ 烟花 16 + 魔法 2——2D 动作/武侠题材直接挑货；demo hero CC0 可白嫖当测试角色。

## 原文全文存档（逐字）

> 以下为 2026-12-05 抓取的 README 逐字文本（raw.githubusercontent 直取），正文未作任何改写。

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/brand/logo-reverse.svg">
  <source media="(prefers-color-scheme: light)" srcset="./docs/brand/logo.svg">
  <img alt="Jeff FX logo" src="./docs/brand/logo.svg" width="96" height="96">
</picture>

# Jeff FX

**Open-source pixel-art battle effects in plain JavaScript.**<br>
33 effects (wuxia & ninja moves, heavy firepower, fireworks, magic). Tune them live in the browser and export sprite sheets for any engine.

<a href="#support"><img src="https://img.shields.io/badge/%E2%98%95%20Support%20the%20author-d9f45f?style=for-the-badge" alt="☕ Support the author" height="32"></a>

**English** | [中文](README_CN.md)

[![Showcase](https://img.shields.io/badge/Showcase-live%20tuning-d9f45f)](https://jeffstudio-dev.github.io/Jeff-FX-forge/) [![China mirror](https://img.shields.io/badge/China%20mirror-jeffstudio.work-24231f)](https://jeffstudio.work/) <a href="#community"><img src="https://img.shields.io/badge/WeChat%20group-07C160?logo=wechat&logoColor=white" alt="WeChat group" height="20"></a> <a href="#community"><img src="https://img.shields.io/badge/QQ%20group%202-679543950-12B7F5?logo=tencentqq&logoColor=white" alt="QQ group 2 679543950" height="20"></a>

[![GitHub stars](https://img.shields.io/github/stars/jeffstudio-dev/Jeff-FX-forge)](https://github.com/jeffstudio-dev/Jeff-FX-forge/stargazers)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Version 2.1.0](https://img.shields.io/badge/version-2.1.0-d9f45f)](CHANGELOG.md)
[![Check](https://github.com/jeffstudio-dev/Jeff-FX-forge/actions/workflows/check.yml/badge.svg)](https://github.com/jeffstudio-dev/Jeff-FX-forge/actions/workflows/check.yml)
[![JavaScript, no dependencies](https://img.shields.io/badge/JavaScript-no%20dependencies-f7df1e?logo=javascript&logoColor=black)](src/index.js)
[![Godot version on the godot branch](https://img.shields.io/badge/Godot%204-godot%20branch-478cbf?logo=godotengine&logoColor=white)](https://github.com/jeffstudio-dev/Jeff-FX-forge/tree/godot)

<img src="./docs/readme/cover.webp" width="100%" alt="Five effects playing at once: Soaring Dragon, Blaze Grenade, Heart firework, the demo hero using Lightning Lunge on a straw target, Bullet Storm Gatling">

[**▶ See all 31 in the showcase**](https://jeffstudio-dev.github.io/Jeff-FX-forge/) · [**China mirror**](https://jeffstudio.work/)

</div>

## What it is

Dragons, thrown blades, lightning, grenades, a gatling gun, fireworks: every effect is drawn frame by frame by code.
Every parameter can be changed, and **the same seed always draws the same pixels**.

These are not stock images or video clips. Each effect is a preset made of plain data: canvas, timing, palettes, and a
few layers of modules (particles, light, shock rings, dragon, thrown weapons…) with their parameters. The renderer draws
RGBA pixels from the preset, so you can tune an effect in the browser and export a sprite sheet, or render it live in your
own game.

**An effect is a stack of layers**

<img src="./docs/readme/layers.webp" width="100%" alt="Soaring Dragon taken apart into three groups of layers, then the whole effect">

<sub>Soaring Dragon's 12 layers in three groups: <b>summoning circle · aura · gathering qi · rising air</b> (4 layers) + <b>the dragon</b> (1 layer) + <b>ground light · shockwave · aftershock · dust wave · rubble · sparks · golden mist</b> (7 layers) = the whole Soaring Dragon. Every layer can be switched off, recoloured, retimed and tuned on its own.</sub>

## What's new

> [!IMPORTANT]
> ### 🥋 2026-11-30 · 2.1 Demo hero and straw target
> The shuriken, darts, Lightning Lunge and Wind Blade Orb are now played by a demo hero on a straw target: the hero
> charges, strikes or dashes, and the target rocks, flashes, takes the element's tint and sheds straw. The showcase is
> wider and every preview sits on a transparent checkerboard.

- **2026-11-29 · 2.0 Plain JavaScript.** No dependencies, runs in browsers and Node. All 31 effects match the renderer
  they were ported from pixel for pixel, and CI checks every frame on every commit.
- **The Godot plugin (1.x)** lives on the [`godot` branch](https://github.com/jeffstudio-dev/Jeff-FX-forge/tree/godot);
  the v1.1 release is unchanged.
- Full history in [CHANGELOG.md](CHANGELOG.md).

## Quick start

Nothing to install. Open the [showcase](https://jeffstudio-dev.github.io/Jeff-FX-forge/) (or the
[China mirror](https://jeffstudio.work/)) and click any effect.

| You want to | Do this |
|---|---|
| Look around and tweak | Open an effect in the showcase: parameters, palettes, seed, 0.25×–1× speed, 1–4× zoom |
| Use it in Godot / Unity / GameMaker / Phaser | "Export" in the showcase, or `node tools/render.mjs <id>`: transparent PNG + Aseprite-style JSON |
| Render it live in a web game | `import { makeJob } from ".../src/index.js"` and read RGBA pixels frame by frame ([below](#in-javascript)) |
| Send your settings to someone | "Copy share link" puts the parameters in the URL |
| Make your own variant | `get(id)` gives you the preset; change layers and parameters, then pass it to `makeJob` |

To export from the command line:

```bash
git clone https://github.com/jeffstudio-dev/Jeff-FX-forge.git
cd Jeff-FX-forge
node tools/render.mjs --list
node tools/render.mjs grenade_frost --seed 7
```

## Effect library

33 effects in four categories; search, filter and tune all of them in the
[showcase](https://jeffstudio-dev.github.io/Jeff-FX-forge/). The id under each one goes straight into `makeJob` or
`tools/render.mjs`.

<table>
<tr>
<td align="center" width="50%"><b>Wuxia & Ninja</b> · Twin Dragons<br><img src="./docs/readme/fx/double_dragon.webp" width="100%" alt="Twin Dragons: a gold and a silver dragon rise in a double helix and strike down"><br><sub><code>double_dragon</code>: a gold and a silver dragon spiral up together and crash down side by side</sub></td>
<td align="center" width="50%"><b>Wuxia & Ninja</b> · Dragon Claw<br><img src="./docs/readme/fx/dragon_claw.webp" width="100%" alt="Dragon Claw: a golden claw forms and grips the target"><br><sub><code>dragon_claw</code>: a golden claw shoots out, grips the target and bursts into light</sub></td>
</tr>
<tr>
<td align="center" width="50%"><b>Wuxia & Ninja</b> · Wind Blade Orb<br><img src="./docs/readme/fx/wind_blade_orb.webp" width="100%" alt="Wind Blade Orb: the demo hero charges a wind orb and fires it at the straw target"><br><sub><code>wind_blade_orb</code>: wind pours into the palm, spins into an orb and bursts on impact</sub></td>
<td align="center" width="50%"><b>Wuxia & Ninja</b> · Taiji Formation<br><img src="./docs/readme/fx/taiji_formation.webp" width="100%" alt="Taiji Formation: a jade taiji circle unfolds on the ground"><br><sub><code>taiji_formation</code>: a jade taiji circle unfolds, taiji and trigrams turning in opposite directions</sub></td>
</tr>
<tr>
<td align="center" width="50%"><b>Heavy Firepower</b> · Frost Grenade<br><img src="./docs/readme/fx/grenade_frost.webp" width="100%" alt="Frost Grenade: a white ice flower bursts, frost fog turns from cyan to deep blue"><br><sub><code>grenade_frost</code>: a white ice flower, then frost fog from cyan to deep blue</sub></td>
<td align="center" width="50%"><b>Heavy Firepower</b> · Thunder Grenade<br><img src="./docs/readme/fx/grenade_thunder.webp" width="100%" alt="Thunder Grenade: a white-hot ball with sixteen forked bolts"><br><sub><code>grenade_thunder</code>: a white-hot ball and sixteen forked bolts</sub></td>
</tr>
<tr>
<td align="center" width="50%"><b>Fireworks</b> · Willow<br><img src="./docs/readme/fx/firework_willow.webp" width="100%" alt="Willow firework: long golden trails drooping slowly"><br><sub><code>firework_willow</code>: long golden trails drooping like willow branches</sub></td>
<td align="center" width="50%"><b>Fireworks</b> · Saturn<br><img src="./docs/readme/fx/firework_saturn.webp" width="100%" alt="Saturn firework: a purple ball inside a flat golden ring"><br><sub><code>firework_saturn</code>: a purple ball inside a flattened golden ring</sub></td>
</tr>
</table>

<details>
<summary><b>All 33 effects and their ids</b></summary>

| Category | Effects |
|---|---|
| Magic (2) | Bipolar Void `bipolar_void` · Angel Guard `angel_guard` |
| Wuxia & Ninja (11) | Soaring Dragon `flying_dragon` · Twin Dragons `double_dragon` · Dragon Claw `dragon_claw` · Kunai `kunai` · Triple Shuriken `shuriken` · Lightning Shuriken `shuriken_lightning` · Dart `feibiao` · Dart Volley `feibiao_volley` · Lightning Lunge `lightning_lunge` · Wind Blade Orb `wind_blade_orb` · Taiji Formation `taiji_formation` |
| Heavy Firepower (4) | Bullet Storm Gatling `gatling_storm` · Blaze Grenade `grenade_blaze` · Frost Grenade `grenade_frost` · Thunder Grenade `grenade_thunder` |
| Fireworks (16) | Sphere `firework_sphere` · Willow `firework_willow` · Palm `firework_palm` · Ring `firework_ring` · Saturn `firework_saturn` · Crossette `firework_crossette` · Multi-break `firework_multibreak` · Crackle `firework_crackle` · Strobe `firework_strobe` · Heart `firework_heart` · Star `firework_star` · Smiley `firework_smile` · Text `firework_text` · Ground Fountain `firework_fountain` · Fan Volley `firework_fan` · Waterfall `firework_waterfall` |

`node tools/render.mjs --list` prints them too.

</details>

## Showcase: live tuning

Click any effect to open the tuning dialog: a live preview on the left, the global and per-layer parameters on the
right, redrawn as you change them.

<img src="./docs/readme/tuning-en.webp" width="100%" alt="The showcase tuning dialog: a live Lightning Lunge preview on the left, global parameters and layers on the right">

- **Preview**: pause, replay, 0.25×–1× speed, 1–4× zoom, transparent / dark / ground / sky / light / black backdrops.
- **Demo**: the shuriken, darts, Lightning Lunge and Wind Blade Orb are played by the demo hero on a straw target;
  switch it off to see the effect alone.
- **Export**: download a sprite sheet with the current settings (transparent PNG + Aseprite-style JSON). Sheets contain
  the effect only, never the hero or the target.
- **Share**: "Copy share link" puts your settings in the URL.

## What you get

| Output | Details |
|---|---|
| Sprite sheet PNG | Transparent, every frame on a grid (`--cols` sets the columns) |
| Sprite sheet JSON | Aseprite "hash" format: frame rectangles and durations in ms; `meta.jeff_fx` adds fps, loop, frame size and the pivot |
| Single frames | `tools/render.mjs <id> --frames`, one PNG per frame |
| Live pixels | `job.frame(f).pixels`: an RGBA `Uint8ClampedArray`, ready for `putImageData` |
| Demo animation | `renderDemo(id)`: the demo hero uses the effect on a straw target, for showing it |

Sheets import into Godot, Unity, GameMaker and Phaser: nearest-neighbour filtering, no compression, pivot from
`meta.jeff_fx.pivot`, fps from `meta.jeff_fx.fps`.

## In JavaScript

No dependencies; works in browsers and Node. Copy `src/` into your project or import it from the showcase:

```js
import { list, makeJob } from "https://jeffstudio-dev.github.io/Jeff-FX-forge/src/index.js";

const job = makeJob("grenade_frost", { globals: { seed: 7 } });
for (let f = 0; f < job.frameCount; f++) {
  const { pixels } = job.frame(f); // Uint8ClampedArray, RGBA, job.w × job.h
}
// job.fps, job.loop, job.origin (pivot in pixels), job.durations (per-frame duration multipliers)
```

Overrides: `{ globals: {...}, layers: { 0: { params: {...} } } }`, or take a preset with `get(id)`, change it and pass it
to `makeJob`.

**Demo hero and straw target**: `renderDemo(id, overrides)` has the demo hero (a wuxia youth) use the effect on a straw
target. Available for Triple Shuriken, Lightning Shuriken, Dart, Dart Volley, Lightning Lunge and Wind Blade Orb (check
with `hasDemo(id)`).

```js
import { renderDemo } from "./src/index.js";

const d = renderDemo("feibiao_volley");
// d.w × d.h, d.frames[i] is RGBA, d.ms[i] its milliseconds, d.feet where the hero stands
```

## Command line

```bash
node tools/render.mjs --list                                     # all 31 effects
node tools/render.mjs dragon_claw --seed 3 --out out/dragon_claw # sprite sheet PNG + JSON
node tools/render.mjs firework_heart --frames                    # one PNG per frame
node tools/render.mjs kunai --flip --cols 10                     # mirrored, 10 frames per row
```

Also: `--scale k` scales the whole effect (drawn bigger, not upscaled pixels).

## Requirements

| Needs | For |
|---|---|
| A modern browser | The showcase and live rendering on the web |
| Node.js 18 or newer | Command-line export and the self-check (CI uses Node 22) |
| Python 3 + Pillow | Only to build the showcase and the README animations (animated WebP packing) |

<details>
<summary><b>Repository structure</b></summary>

| Path | What it is |
|---|---|
| `src/core/` | Renderer core: random numbers, canvas, particles, post-processing (outline, soft glow, additive light), parameter tables |
| `src/modules/` | Effect modules (what to draw and how it moves) |
| `src/schema/` | Parameter descriptions per module (names, ranges, when they show) |
| `src/presets/` | The 31 presets |
| `src/stage/` | Demo stage: hero atlas, straw target, how each effect is staged |
| `tools/` | Export, self-check, showcase and README animation builders |
| `site/` | Showcase source |
| `docs/` | README logo and animations, community and sponsorship QR codes |

</details>

<details>
<summary><b>Self-check: the pixels never change by accident</b></summary>

`node tools/check.mjs` renders every effect and demo and compares them with the per-frame digests in
`tools/golden.json`. If a code change alters the pixels, CI fails; when the change is intended, update the digests with
`node tools/check.mjs --update`.

Pushing to `main` runs the check, builds the showcase and publishes it to `gh-pages`; the China mirror syncs every
10 minutes. Rebuild the README animations with `node tools/readme_media.mjs`.

</details>

## Godot version

Jeff FX 1.x, the Godot 4 plugin with 129 effects, lives on the
[`godot` branch](https://github.com/jeffstudio-dev/Jeff-FX-forge/tree/godot); the v1.1 release is unchanged.

## License and credits

- Code, effect presets and docs: [MIT](LICENSE), Copyright (c) 2026 Jeff Studio.
- The demo hero (a wuxia youth) is an original character drawn by code from a 3D skeleton, released under
  **CC0 1.0**: use it freely.
- Some effects follow techniques from these open-source projects (no files copied, code written independently):
  [pixelfx](https://github.com/patch-gg/pixelfx) (particles, fireworks, hit sparks, lightning, muzzle flashes, tracers,
  grenades), [Sprite Fusion pixel-art VFX](https://www.spritefusion.com/pixel-art-vfx) (explosion, muzzle flash, impact
  and energy recipes) and [Hollow Crown](https://github.com/rehan-remade/hollow-crown) (the straw target's hit reactions).
  All MIT; see [NOTICE.md](NOTICE.md).

<a id="support"></a>

## ☕ Support the author

If Jeff FX helped you, you're welcome to buy the author a coffee and support new effects and maintenance.

<a href="https://buymeacoffee.com/jeff.studio"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy the author a coffee on Buy Me a Coffee" height="40"></a>

One-time tip on [Buy Me a Coffee](https://buymeacoffee.com/jeff.studio). In mainland China? Use Alipay below:

<img src="docs/support/alipay.png" alt="Alipay sponsorship QR code" width="280">

Scan with Alipay; any amount is appreciated. On a phone, save the image and pick it from your album in Alipay's Scan.

Sponsorship is entirely optional. A star, [an issue report](https://github.com/jeffstudio-dev/Jeff-FX-forge/issues) or
sharing the showcase with game-dev friends helps just as much. Sponsorship does not change this project's license.

## Star history

<a href="https://www.star-history.com/#jeffstudio-dev/Jeff-FX-forge&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=jeffstudio-dev/Jeff-FX-forge&type=Date&theme=dark">
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=jeffstudio-dev/Jeff-FX-forge&type=Date">
    <img alt="Star history chart" src="https://api.star-history.com/svg?repos=jeffstudio-dev/Jeff-FX-forge&type=Date">
  </picture>
</a>

<a id="community"></a>

## 💬 Community

| WeChat · Jeff Studio beta group | QQ group 2 · Jeff Studio plugins |
|---|---|
| Scan the QR code below with WeChat. | Group 1 is full. Scan the QR code below, or search for group 2, **679543950**, in QQ. |
| <a href="docs/community/wechat-group-20261129.png"><img src="docs/community/wechat-group-20261129.png" alt="Jeff Studio beta WeChat group QR code" width="280"></a> | <a href="docs/community/qq-group-2.jpg"><img src="docs/community/qq-group-2.jpg" alt="Jeff Studio group 2 QQ QR code, group 679543950" width="280"></a> |

The WeChat QR code is valid before **2026-12-06** (subject to WeChat's notice). If it has expired, join the QQ group
for the latest way in.

