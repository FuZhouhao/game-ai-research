# 源文归档｜blender-skills（EL4CTEO）：28 个经真实 Blender 测试的 agent skills（3D 全流程，4670★）

## 元信息

- **原始URL**：https://github.com/EL4CTEO/blender-skills
- **README 原文**：https://raw.githubusercontent.com/EL4CTEO/blender-skills/HEAD/README.md
- **抓取日期**：2026-12-04（curl 直取 raw README 逐字；页面框架、图片未存）
- **GitHub API 元数据**（2026-12-04 核查）：创建于 2026-10-14T19:08:14Z，最后 push 2026-12-03T20:19:19Z，stars 4670，Python，MIT，topics：3d / agent-skills / ai-agents / blender / blender-python / bpy / claude-code / claude-skills / codex / game-assets / gemini-cli / godot / mcp / pbr / rigging / roblox / unity / unreal-engine
- **Release**：1.4.1，发布于 2026-12-03T19:59:12Z（窗口内发布，窗口锚点）
- **License**：MIT
- **类型**：开源仓库 / AI 编码代理 skills 包（Blender bpy 工作流；Claude Code / Codex / Cursor / Gemini CLI 等）
- **关联条目**：daily/2026-12-04.md 条目 3；详尽版 daily/details/2026-12-04-open-toolchain.md
- **窗口口径**：2026-10-14 创建的仓库；窗口内 Release 1.4.1（2026-12-03T19:59:12Z）+ push（2026-12-03T20:19:19Z）为收录锚点
- **收录边界**：要求 Blender 5.2 LTS+（README 以 5.3 实测背书）——团队 apt 版 Blender 需先 `blender --version` 对照 runbook，版本不足只能借鉴其 skill 组织方法；3D 为主，2D 管线仅经 export-pipelines 间接相关
- **存档目的**：防 link rot；「skills 带可复跑测试」方法论样本（79 个无头 Blender 测试 + 公开对比页），其 blender-export-pipelines 含 Godot 导出、blender-asset-qa 与团队资产审计互补；团队 Blender 用量低但 CPU-only headless 场景匹配其无 MCP 后台模式

## 借鉴要点

1. 28 个 skill 覆盖 3D 全管线：blender-core（5.x API 规则）、modeling / rigging / shading（PBR）/ rendering（Cycles/EEVEE/batch）/ export-pipelines（Roblox/Unity/Unreal/**Godot**/web/USD）/ asset-qa（z-fighting、悬浮面、法线、权重、贴图检查）/ game-optimization（预算、LOD、draw call）——asset-qa 可与团队 settle_gate 资产审计互补。
2. 与 MCP 解耦：有 MCP 时在打开的 Blender 里干活，没有 MCP 则后台无头跑——匹配规约「薄 MCP 只传参数」与 runner CPU-only 无 GPU 的现实；团队低频 Blender 任务可只装 skill 不挂 MCP。
3. 安装三条路：`/plugin marketplace add EL4CTEO/blender-skills` + `/plugin install`；`npx @el4cteo/blender-skills`（`--agent claude|...|all`、`--project DIR`、`--skills a,b` 按需装）；或 install.sh——`--skills` 支持只挑 blender-core + export-pipelines 最小接入。
4. 质量背书可自验：每个脚本经真实 Blender 测试，仓库带 `python tools/validate_skills.py`、`python tools/run_tests.py`（79 个无头 Blender 测试），另有公开对比页 el4cteo.github.io/blender-skills/comparison/——「skill 不写注释信代码、带可复跑测试」是团队自制 skill 的直接范式。
5. 版本门槛先行：要求 Blender 5.2 LTS+，团队 apt 版（runbook 在案）接入前先 `blender --version` 确认；不够则只读其 SKILL.md 学结构，不实装。

## 原文全文存档（逐字）

> 以下为 2026-12-04 curl 直取 raw README 逐字内容；页面框架（徽章、图片渲染）未存档。

<p align="center"><img src="assets/banner.png" width="420" alt="Blender Agent Skills"></p>

<p align="center">28 tested Blender skills for AI coding agents: Claude Code, Codex, OpenCode, Gemini CLI, Copilot, Cursor.</p>

<p align="center"><a href="https://trendshift.io/repositories/309530" target="_blank"><img src="https://trendshift.io/api/badge/trendshift/repositories/309530/daily?language=Python" alt="EL4CTEO/blender-skills on Trendshift" style="width: 250px; height: 55px;" width="250" height="55"/></a></p>

<p align="center">
  <a href="https://github.com/EL4CTEO/blender-skills/releases"><img src="https://img.shields.io/github/v/release/EL4CTEO/blender-skills" alt="release"></a>
  <a href="https://github.com/EL4CTEO/blender-skills/actions/workflows/ci.yml"><img src="https://github.com/EL4CTEO/blender-skills/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://www.npmjs.com/package/@el4cteo/blender-skills"><img src="https://img.shields.io/npm/v/@el4cteo/blender-skills?color=cb3837&label=npm" alt="npm"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/EL4CTEO/blender-skills" alt="MIT"></a>
</p>

The full 3D pipeline as Agent Skills: modeling, UVs, texturing, baking, rigging, animation, clothing, hair, environments, toon, optimization, export, rendering, video, weather, simulation and QA. Every script is tested in a real Blender.

**Requires** Blender 5.2 LTS or newer (verified on 5.3). A Blender MCP server is optional: with one, agents work in your open Blender; without, they run Blender in the background.

## Install

**Claude Code**
```
/plugin marketplace add EL4CTEO/blender-skills
/plugin install blender-agent-skills@blender-agent-skills
```

**Codex**

```bash
codex plugin marketplace add EL4CTEO/blender-skills
codex plugin add blender-agent-skills@blender-agent-skills
```

**npm** (any agent, no clone)
```bash
npx @el4cteo/blender-skills                      # Claude Code + ~/.agents/skills
npx @el4cteo/blender-skills --agent all          # every agent below
npx @el4cteo/blender-skills --project . --skills blender-core,blender-asset-qa
npx @el4cteo/blender-skills uninstall
```
Options: `--agent claude|agents|codex|opencode|gemini|copilot|cursor|all`, `--project DIR`, `--skills a,b`; `list` prints the skills.

**Any agent**
```bash
git clone https://github.com/EL4CTEO/blender-skills
./blender-skills/install/install.sh        # macOS / Linux
.\blender-skills\install\install.ps1       # Windows
```
Installs to `~/.claude/skills` and `~/.agents/skills` (read by Codex, OpenCode, Gemini CLI, Copilot, Cursor). Options: `--agent claude|codex|opencode|gemini|copilot|cursor|all`, `--project DIR`, `--skills a,b`, `--uninstall` (PowerShell: `-Agent`, `-Project`, `-Skills`, `-Uninstall`).

## Skills

| Skill | What it does |
|---|---|
| `blender-core` | Start here: runs code, routes tasks, 5.x API rules |
| `blender-scene-setup` | Units, naming, collections, asset libraries |
| `blender-hardsurface-modeling` | Bevels, booleans, weighted normals |
| `blender-sculpting` | Organic sculpting |
| `blender-retopology-uv` | Retopology, UVs, texel density |
| `blender-pbr-materials` | Correct PBR materials from textures |
| `blender-texturing` | Edge wear, grime, decals, trim sheets |
| `blender-texture-baking` | Normal, AO, curvature, ORM |
| `blender-geometry-nodes` | Procedural modeling from JSON |
| `blender-character-rigging` | Rigify, skinning, game skeletons |
| `blender-facial-shapekeys` | ARKit 52 blendshapes, visemes |
| `blender-animation` | Actions, mocap retargeting, loop checks, root motion |
| `blender-clothing` | Clothes that follow the body without clipping |
| `blender-hair-grooming` | Hair, fur, game hair cards |
| `blender-game-optimization` | Budgets, LODs, draw calls |
| `blender-export-pipelines` | Roblox, Unity, Unreal, Godot, web, USD |
| `blender-rendering` | Cycles, EEVEE, batch rendering |
| `blender-lighting-lookdev` | Studio lighting, HDRI, turntables |
| `blender-stylized-npr` | Toon/anime shading, outlines |
| `blender-environment-kits` | Terrain, forests, modular kits |
| `blender-video-editing` | Video editing, camera tracking |
| `blender-simulation` | Rigid bodies, cloth, fluids |
| `blender-time-of-day` | Golden hour, night, fog, mood lighting |
| `blender-weather-fx` | Rain, snow, wet streets, puddles, lightning |
| `blender-addon-development` | Blender extensions |
| `blender-pipeline-automation` | Batch jobs, file conversion |
| `blender-asset-qa` | Z-fighting, floating parts, normals, weights, textures |
| `blender-workflow-recipes` | Complete asset playbooks |

## Try it

> "Make a game-ready crate for Unreal with baked normals and LODs."
> "Rig this character with Rigify and export it to Unity with a walk cycle."
> "Make this street a rainy night with puddles and lightning."

## With vs without skills

Same model, same prompts: **[see the comparison](https://el4cteo.github.io/blender-skills/comparison/)**.

<a href="https://el4cteo.github.io/blender-skills/comparison/"><img src="docs/comparison/media/preview.jpg" alt="Concrete wall: without skills (left) vs with skills (right)"></a>

## Development

```bash
python tools/validate_skills.py   # spec + token budget checks
python tools/run_tests.py         # 79 headless Blender tests (BLENDER_EXE to override)
```

## Star History

<a href="https://star-history.com/#EL4CTEO/blender-skills&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=EL4CTEO/blender-skills&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=EL4CTEO/blender-skills&type=Date" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=EL4CTEO/blender-skills&type=Date" />
  </picture>
</a>

## Contributors

<a href="https://github.com/EL4CTEO/blender-skills/graphs/contributors"><img src="https://contrib.rocks/image?repo=EL4CTEO/blender-skills" alt="Contributors"></a>

## Sponsors

Free and open source. If it saves you time, [sponsoring](https://github.com/sponsors/EL4CTEO) keeps it maintained. Company sponsors get a logo and link here, no paid recommendations.

MIT License

---

本文档为研究用途的原文存档，版权归原方。
