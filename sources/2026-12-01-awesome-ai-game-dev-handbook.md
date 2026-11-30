# 源文归档｜awesome-ai-game-dev：给 AI agent 读的游戏开发手册

- **原始 URL**：https://github.com/borsuczyna/awesome-ai-game-dev
- **抓取日期**：2026-12-01
- **类型**：GitHub 仓库（知识库 / handbook）
- **关联条目**：条目 13（daily/details/2026-12-01-open-toolchain.md）
- **存档目的**：防源页失效（link rot），保留可复用细节
- **归档方式**：GitHub API 抓取 raw README 全文原样入档

## 借鉴要点
1. 「不是链接列表，是给 AI agent 读并执行的指令集」：ai/ 项目规则层（Unity + Blender + MCP）+ handbook/ 28 篇主题指南 + GAME_BRIEF_TEMPLATE 记录共识决策 + ai/INDEX.md 按任务映射文件——agent 可执行知识库的组织范式。
2. 诚实的可信度自标：check_repo.py 只查链接/结构/长度/引用清单，「都不证明建议是对的」；[Illustrative] 样例注明未编译运行；START_HERE 工作流注明未经从零游戏验证——知识库自我声明可信边界的写法值得抄进 docs/research。
3. 引擎无关层（handbook）与引擎绑定层（ai/）显式分离，换引擎只换 ai/ 和 AGENTS.md 的 Unity 部分——我们要做 Godot 版团队规约可直接沿用分层。

## 原文全文存档

> 版权归原方所有，仅供团队内部研究使用。以下为 GitHub API 抓取的 README 原样（https://github.com/borsuczyna/awesome-ai-game-dev，抓取 2026-12-01）。

# awesome-ai-game-dev

A handbook for making games with AI: guides for developers, and instructions, references and tools for AI agents.

This repo is not a list of links. It is a set of instructions that your AI agent reads and follows, so that it builds your game with you step by step instead of trying to generate everything from one prompt.

## Two layers

| Folder | What it is | Engine |
|---|---|---|
| [ai/](ai/START_HERE.md) | **project rules** the agent must follow | written for **Unity + Blender + AI over MCP** |
| [handbook/](ai/INDEX.md) | **28 topic guides** with a short rule file for agents and a longer guide | engine-agnostic where possible, with engine notes |
| [references/](references/library.md) | sources with licence notes and honest gaps | any |
| [examples/](examples/) | small runnable examples that check themselves | any (Python) |
| [tools/](tools/) | repository checks and the reference list generator | any (Python) |

If you use another engine, keep the handbook and adapt the Unity parts of `ai/` and `AGENTS.md`.

## The stack of the project rules

| Part | Role |
|---|---|
| Unity | game engine |
| Blender | 3D modelling |
| AI agent | planning, code, driving both editors |
| MCP (Model Context Protocol) | the connection that lets the agent work in Unity and Blender |

You need an MCP server for Blender and one for Unity, connected to an agent that supports MCP. Read the [security note](ai/modelling-guide/07-blender-mcp.md#security) before you connect one.

## How to use it

**Just ask your AI to install it.** It will know how.

1. Open your AI agent in your game project folder.
2. Say: "Install this into my project: https://github.com/borsuczyna/awesome-ai-game-dev"
3. When it has finished, start a new conversation and say what you want to make, for example: "Make me a survival game about a lighthouse keeper."

**AI agents:** to install, follow [INSTALL.md](INSTALL.md).

The agent should not start building everything. It should explain how the process works, ask you about the game and its art style, and then make the first small batch of models.

Agents don't need to read the whole repository: [ai/INDEX.md](ai/INDEX.md) maps each kind of task to the few files it needs.

## Project rules

- [ai/START_HERE.md](ai/START_HERE.md): the main workflow the AI must follow
- [ai/GAME_BRIEF_TEMPLATE.md](ai/GAME_BRIEF_TEMPLATE.md): where the agreed decisions are written down
- [ai/modelling-guide/](ai/modelling-guide/README.md): how the AI should model in Blender and bring assets into Unity
- [ai/coding-guide/](ai/coding-guide/README.md): how the AI should write modular C# and shaders and check them over Unity MCP

| File | Topic |
|---|---|
| [world-building.md](ai/world-building.md) | Maps: POIs, roads, junctions, terrain |
| [lighting.md](ai/lighting.md) | Lighting, volumetric fog and quality modes |
| [open-world.md](ai/open-world.md) | Building open worlds |
| [debugging.md](ai/debugging.md) | A method for fixing bugs and lag |
| [animation.md](ai/animation.md) | Character animation from real references |
| [review.md](ai/review.md) | Subagent review of models and animations |

## Handbook

| Area | Topics |
|---|---|
| Working with AI | [AI workflow](handbook/ai-workflow/guide.md) · [MCP and automation](handbook/mcp-automation/guide.md) · [AI anti-patterns](handbook/ai-anti-patterns/guide.md) |
| Engineering | [Game architecture](handbook/game-architecture/guide.md) · [Coding](handbook/coding/guide.md) · [Optimization](handbook/optimization/guide.md) · [Editor tooling](handbook/editor-tooling/guide.md) · [Debugging](handbook/debugging/guide.md) · [Testing and validation](handbook/testing-validation/guide.md) · [Multiplayer](handbook/multiplayer/guide.md) · [Physics and simulation](handbook/physics-simulation/guide.md) |
| World and visuals | [Level design](handbook/level-design/guide.md) · [World building](handbook/world-building/guide.md) · [Modelling](handbook/modelling/guide.md) · [Texturing and materials](handbook/texturing-materials/guide.md) · [Shaders](handbook/shaders/guide.md) · [Lighting](handbook/lighting/guide.md) · [VFX](handbook/vfx/guide.md) · [Animation](handbook/animation/guide.md) |
| Design and story | [Game design](handbook/game-design/guide.md) · [Narrative design](handbook/narrative-design/guide.md) · [Dialogue and cinematics](handbook/dialogue-cinematics/guide.md) · [NPC behaviour](handbook/npc-behaviour/guide.md) · [UI/UX](handbook/ui-ux/guide.md) |
| Sound | [Audio design](handbook/audio-design/guide.md) · [Music composition](handbook/music-composition/guide.md) |
| Shipping and sources | [Production](handbook/production/guide.md) · [Reference library](handbook/reference-library/guide.md) |

## Examples and checks

Python 3, standard library only:

```text
python examples/deterministic_scatter.py
python examples/timeline_fit.py
python tools/check_repo.py
```

The first two check the stated properties of their own algorithms. The third checks links, section structure, file lengths and that the reference list is up to date. **None of them proves that the advice is right** or that any engine code sample works.

## Status

Work in progress.

- The modelling rules come from a real project: a stylized, low poly game world with low-resolution textures, made with Blender and Unity.
- Advice for voxel, mid poly and high poly is much less tested.
- The workflow in `START_HERE.md` is new and has not yet been tested on a game from scratch.
- The handbook is new. Its advice has not been tested as a whole on a game, and the effect of its agent rules and prompts has not been measured.
- C#, JSON, engine and Blender samples marked **[Illustrative]** have not been compiled or run. See the [example labels](ai/INDEX.md#example-labels).
- Not every topic has a verified source. Each guide says so under **Sources**, and the [reference library](references/library.md) lists its gaps and which entries are only partly checked.

## Licence

Code, including code samples, is under **MIT**. Documentation and the reference list are under **CC BY 4.0**. Linked third-party sources keep their own terms. Details and how to give credit: [licenses/README.md](licenses/README.md).
