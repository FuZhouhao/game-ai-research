# 源文归档｜godot-skills（EL4CTEO）：面向 Godot 4.7.2 的 27 个 agent skills（Claude Code 插件市场可装）

## 元信息

- **原始URL**：https://github.com/EL4CTEO/godot-skills
- **README 原文**：https://raw.githubusercontent.com/EL4CTEO/godot-skills/HEAD/README.md
- **抓取日期**：2026-12-04（curl 直取 raw README 逐字；页面框架、图片未存）
- **GitHub API 元数据**（2026-12-04 核查）：创建于 2026-11-19T11:20:38Z，最后 push 2026-12-03T19:50:59Z，stars 64，Python，MIT，topics：agent-skills / ai-agents / claude-code / codex / csharp / cursor / dotnet / gamedev / gdscript / gemini-cli / github-copilot / godot / godot-engine / godot4 / llm
- **Release**：1.1.2，发布于 2026-12-03T19:50:58Z（窗口内发布，窗口锚点）
- **License**：MIT
- **类型**：开源仓库 / AI 编码代理 skills 包（Godot 4.7 工作流；Claude Code / Codex / Cursor / Gemini CLI 等）
- **关联条目**：daily/2026-12-04.md 条目 2；详尽版 daily/details/2026-12-04-open-toolchain.md
- **窗口口径**：2026-11-19 创建的新仓库；窗口内 Release 1.1.2（2026-12-03T19:50:58Z）为收录锚点
- **收录边界**：面向 Godot 4.7+，全部代码示例在 4.7.2 上编译验证；同时覆盖 GDScript 与 C#/.NET（团队只用 GDScript，C# 部分忽略）；前置要求 Godot 4.7+ 与 Python 3.9+（agent 从已装引擎查 API，需本机有引擎）
- **存档目的**：防 link rot；团队引擎版本 4.7.2 与该包验证版本精确一致，是「让 agent 按真实引擎 API 写 Godot 代码」的直接落地件，与今日另档 stackproof（拦旧语法）互补

## 借鉴要点

1. 版本精确匹配团队栈：badge 标 Godot 4.7.2，README 声明每个代码示例都由测试套件在 Godot 4.7.2 上真实编译——相比泛泛的「Godot 4.x 知识」，直接缓解 agent 写旧版 GDScript API 的问题。
2. agent 与引擎的三个动作定义：从**已安装引擎**查 API（不靠训练记忆）、**通过 Godot 本体**改场景、用真实编译/测试/导出验证结果——「对着引擎写」而非「凭记忆写」，这套范式可平移到团队自制 skill。
3. 27 个 skill 中团队直接用得上的：godot-2d（TileMapLayer、Parallax2D、pixel art）、godot-game-feel（screen shake、hit-stop）、godot-narrative（任务/剧情）、godot-migration（版本迁移）、godot-addons（4.7 插件精选清单）、godot-export-ci。
4. 安装三选一：`/plugin marketplace add EL4CTEO/godot-skills` 后 `/plugin install`；`npx @el4cteo/godot-skills`（装到 `~/.claude/skills` 与 `~/.agents/skills`，多 agent 通用）；或 install.sh 脚本；支持 `--project .` 项目级安装与 `--skills a,b` 按需选择。
5. 接入提醒：要求 Godot 4.7+ 与 Python 3.9+（团队本机满足）；C#/.NET 与 web export 相关内容对团队（非 .NET）忽略；装完先在 exp 分支小任务上试（符合「实验先行」规约）。

## 原文全文存档（逐字）

> 以下为 2026-12-04 curl 直取 raw README 逐字内容；页面框架（徽章、图片渲染）未存档。

<p align="center"><img src="assets/banner.png" alt="Godot Skills" width="640"></p>

<p align="center">
  <a href="https://www.npmjs.com/package/@el4cteo/godot-skills"><img alt="npm" src="https://img.shields.io/npm/v/@el4cteo/godot-skills?logo=npm"></a>
  <a href="https://github.com/EL4CTEO/godot-skills/releases"><img alt="Release" src="https://img.shields.io/github/v/release/EL4CTEO/godot-skills"></a>
  <a href="https://github.com/EL4CTEO/godot-skills/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/EL4CTEO/godot-skills/actions/workflows/ci.yml/badge.svg"></a>
  <img alt="Godot 4.7.2" src="https://img.shields.io/badge/Godot-4.7.2-478cbf?logo=godotengine&logoColor=white">
  <img alt="GDScript and C#" src="https://img.shields.io/badge/GDScript%20%7C%20C%23-supported-478cbf">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-green"></a>
</p>

# Godot Agent Skills

27 Godot **4.7** skills for AI coding agents (Claude Code, Codex, OpenCode, Gemini CLI, Copilot, Cursor), GDScript and C#/.NET.

Agents look up exact APIs from **your installed engine**, edit scenes safely through Godot itself, and verify with real compile, test and export runs. Every code example is compiled on Godot 4.7.2 by the test suite.

**Tip:** use Godot .NET with C# if you can: models know C# better and the compiler catches mistakes early. Pick GDScript if you need web export (not supported for C# in 4.x).

## Install

**Claude Code** (plugin):
```
/plugin marketplace add EL4CTEO/godot-skills
/plugin install godot-agent-skills@godot-agent-skills
```

**Codex**

```bash
codex plugin marketplace add EL4CTEO/godot-skills
codex plugin add godot-agent-skills@godot-agent-skills
```

**npm** (any agent):
```bash
npx @el4cteo/godot-skills
```

**Any agent** (clone, then run the installer):
```bash
git clone https://github.com/EL4CTEO/godot-skills
./godot-skills/install/install.sh          # macOS / Linux
.\godot-skills\install\install.ps1         # Windows
```
Installs to `~/.claude/skills` and `~/.agents/skills` (read by Codex, OpenCode, Gemini CLI, Copilot, Cursor). Options: `--agent claude|codex|opencode|gemini|copilot|cursor|all`, `--project DIR`, `--skills a,b`, `--uninstall` (PowerShell: `-Agent`, `-Project`, `-Skills`, `-Uninstall`).

**Requirements:** Godot 4.7+ (standard or .NET) and Python 3.9+. For C#, the .NET 8+ SDK. If Godot isn't found automatically, set `GODOT_EXE`.

## Skills

| Skill | What it does |
|---|---|
| `godot-core` | Start here: API lookup, headless runs, scene editing, what's new |
| `godot-gdscript` | Typed GDScript, signals, await, compile check |
| `godot-csharp` | .NET setup, signals, interop, build errors |
| `godot-architecture` | Project structure, autoloads, Resources, saves |
| `godot-2d` | TileMapLayer, Parallax2D, cameras, pixel art |
| `godot-3d-rendering` | Renderers, lighting, GI, materials, import |
| `godot-physics` | Jolt, character controllers, raycasts, ragdolls |
| `godot-ui` | Menus, themes, gamepad focus, localization |
| `godot-input` | Rebinding, gamepads, gyro, touch |
| `godot-animation` | AnimationTree, Tweens, root motion, IK |
| `godot-shaders-vfx` | Shaders, particles, post effects, shader check |
| `godot-audio` | Buses, 3D sound, adaptive music |
| `godot-networking` | Multiplayer, RPCs, replication, HTTP |
| `godot-performance` | Profiling, MultiMesh, threads |
| `godot-export-ci` | Exports, signing, GitHub Actions |
| `godot-editor-tooling` | Tool scripts, editor plugins, importers |
| `godot-testing-debug` | GdUnit4, gdUnit4Net, debugging |
| `godot-xr` | OpenXR VR/AR |
| `godot-navigation-ai` | Pathfinding, avoidance, enemy AI, behavior trees |
| `godot-3d-gameplay` | Third-person cameras, GridMap and CSG levels |
| `godot-procedural` | Noise, dungeons, caves, terrain meshes, chunks |
| `godot-migration` | Godot 3 or older 4.x to 4.7, Unity porting, API scanner |
| `godot-mobile-web` | Safe areas, app lifecycle, purchases, Web hosting |
| `godot-narrative` | Dialogue, choices, quests, cutscenes |
| `godot-modding-dlc` | Mod loading, PCK packs, DLC, patches |
| `godot-game-feel` | Screen shake, hit-stop, juice, trailer capture |
| `godot-addons` | Vetting and installing plugins, curated 4.7 list |

## Try it

> "Add a player with coyote-time jumping and a camera that shakes on landing."
> "My C# build fails after upgrading to 4.7, fix it."
> "Add enemies that patrol, spot the player and chase them around obstacles."

## Development

```bash
python tools/validate_skills.py --strict   # spec, token budgets, links
python tools/trigger_check.py              # skill routing
python tools/run_tests.py                  # real-engine tests (set GODOT_EXE if needed)
```

## Contributors

<a href="https://github.com/EL4CTEO/godot-skills/graphs/contributors"><img src="https://contrib.rocks/image?repo=EL4CTEO/godot-skills" alt="Contributors"></a>

## Credits

Godot logo by Andrea Calabró, licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

---

本文档为研究用途的原文存档，版权归原方。
