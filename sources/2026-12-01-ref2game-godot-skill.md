# 源文归档｜ref2game-godot：参考图→Blender→Godot 4.7 可玩切片的 Claude Code 技能

- **原始 URL**：https://github.com/nik48rus/ref2game-godot
- **抓取日期**：2026-12-01
- **类型**：GitHub 仓库
- **关联条目**：条目 5（daily/details/2026-12-01-open-toolchain.md）
- **存档目的**：防源页失效（link rot），保留可复用细节
- **归档方式**：GitHub API 抓取 raw README 全文原样入档

## 借鉴要点
1. 参考图→Blender 建模/绑骨/动画→.glb→Godot 4.7 可玩切片的全自动管线，与我们 Blender CLI + Godot 4.7.2 技术栈几乎一比一对口。
2. Godot 无头自动 QA（scripts/qa.sh + game/qa.gd）：每个游戏状态定帧渲染、量脚滑/循环缝/比例/帧耗/UI 裁切，`--audio-driver Dummy` 静音批量跑——可直接改造成 settle_gate 的快照验证。
3. `references/pitfalls.md` 记录真实上线踩坑（touch 双触发、glTF UV 方向、web-only depth shader 等）——教训回写文档与我们的 runbook 文化一致。

## 原文全文存档

> 版权归原方所有，仅供团队内部研究使用。以下为 GitHub API 抓取的 README 原样（https://github.com/nik48rus/ref2game-godot，抓取 2026-12-01）。

# ref2game-godot

A Claude Code skill that turns a reference (screenshot, gameplay video, key art, concept art) into a playable **3D** game slice:
**Blender** authors every model, rig and animation (live through the Blender MCP or headless), **Godot 4.7** runs the game.
Automatic QA renders every game state and measures foot slide, loops, scale and frame cost; critic agents review the result.

## Source

This is a fork of **[ref2game](https://github.com/studioigor/ref2game)** by **studioigor**, licensed under MIT (see `LICENSE`).

- Forked from upstream commit [`da2978f`](https://github.com/studioigor/ref2game/commit/da2978f8beb5d9f6fed48b1cf53184e952796081) (2026-10-15), adapted on 2026-10-25.
- Upstream builds **2D** games on its own WebGL2 engine with a hot-reloading browser preview.
  This fork replaces that engine with a Blender → `.glb` → Godot pipeline and keeps the upstream method:
  study the reference, ask instead of guessing, a style bible, AI-generated art, critics at gates, measured QA.
- Everything we changed is listed in [`CHANGES.md`](CHANGES.md), including fixes found while shipping a real
  mobile + web game with it.

## What's different from upstream

**Reworked**
- 2D WebGL2 engine and browser preview → **Blender** (models, kits, terrain, armatures, authored actions, bakes; live via Blender MCP or headless) exporting `.glb` into **Godot 4.7** (level from data, gameplay, physics, camera, IK/look-at/spring bones, shaders, particles, HUD).
- 2D cut-out rig scripts → Blender armatures with authored actions (`-loop` suffix = looping animation) and a rigged placeholder mannequin, so the slice is playable from minute one.
- `SKILL.md` and every reference rewritten for 3D; new `references/godot.md` and `references/blender.md` describe who owns what.
- Godot project template (`templates/godot/`) with an event bus for juice, a camera rig, level-as-data and web + desktop export presets.

**Added on top**
- **Automated QA in Godot** (`scripts/qa.sh` + `game/qa.gd`): runs every game state at fixed fps, saves frames and `report.json`, measures foot slide, loop seams, player scale, missing/non-looping animations, frame cost, and clipped or off-screen UI text.
- **Silent QA**: runs with `--audio-driver Dummy`, so dozens of states don't play sound while you work.
- **Web renderer QA** (`--compat`): catches shader bugs that appear only in the browser build.
- **Strict runs**: script/engine errors, crashes and timeouts fail QA; assets re-import before each run.
- **Game hooks** `qa_stats()` / `qa_check(state)` for game-specific numbers and checks; works for games without a character (city builders, puzzles).
- **Lessons from shipping a real mobile + web game** in `references/pitfalls.md`: touch double-fire, pinch zoom, build-vs-pan on phones, undo/demolish, glTF UV direction, web-only depth shaders, transparent water flicker, settings menus, localization and more.

Full list: [`CHANGES.md`](CHANGES.md).

## Install

```bash
cp -R ref2game-godot ~/.claude/skills/ref2game
```

Then in Claude Code: give it a reference image and ask for a game "like this". The skill triggers by name/description (`SKILL.md`).

## Requirements

- Godot 4.7 (`GODOT` env, `godot` in PATH, or `/Applications/Godot.app`)
- Blender 4.x/5.x (`BLENDER` env, `blender` in PATH, or `/Applications/Blender.app`); Blender MCP recommended for live authoring
- python3 with Pillow, numpy, scipy — or `uv` (`scripts/py` runs the tools with them)
- ffmpeg (optional, for video references)
- An image generator of your choice (see `references/generators.md`)

## Quick start

```bash
bash scripts/setup.sh my-game --ref ref.png   # Godot project + placeholder hero
cd my-game
bash <skill>/scripts/qa.sh                     # render every QA state, silent, report in frames/qa/
bash <skill>/scripts/qa.sh --compat            # same with the web (gl_compatibility) renderer
bash <skill>/scripts/run.sh                    # play
bash <skill>/scripts/pack.sh                   # build
```

## Layout

```
SKILL.md                 the skill (workflow, principles, gates)
references/              godot, blender, animation, art, styles, effects, gamefeel, genres, critics, pitfalls…
scripts/                 setup / qa / run / pack (bash), study / gen / compare / sheet / slice (python)
scripts/blender/         export_glb.py, mannequin.py (placeholder rigged hero)
templates/godot/         project template: main.gd, level.gd, player.gd, camera_rig.gd, hud.gd, bus.gd, qa.gd
```
