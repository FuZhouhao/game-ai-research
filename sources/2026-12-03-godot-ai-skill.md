# 源文归档｜godot-ai-skill：godot-docs 430+ 页 .rst 逐字打包 Agent Skill（CI 日更、链接失效即红）

## 元信息

- **原始URL**：https://github.com/marceloeatworld/godot-ai-skill
- **README 原文**：https://raw.githubusercontent.com/marceloeatworld/godot-ai-skill/HEAD/README.md
- **抓取日期**：2026-12-03（curl 直取 raw README 逐字；页面框架未存）
- **GitHub API 元数据**（2026-12-03 核查）：创建于 2026-12-02T23:58:10Z，最后 push 2026-12-02T23:58:17Z，stars 0
- **License**：仓库未放 LICENSE 文件（API license=None）；内容授权按 README：godot-docs 正文 CC BY 3.0（每页附 4 行出处头：源 URL / commit / license），class ref MIT
- **类型**：开源仓库 / Agent Skills 知识包（SKILL.md + 430+ 份 .rst 逐字拷贝 + GitHub Actions 日更）
- **关联条目**：已存档未收录（有意不立条；见 daily/2026-12-03.md 检索覆盖·已存档未收录候选清单）
- **窗口口径**：仓库创建 2026-12-02T23:58:10Z，在本日窗口末段
- **收录边界**：新建仓库 0 star、尚无 CI 运行记录可查证；文档对应 Godot stable 版本由 Actions 追最新 tag 决定；版权形态是「逐字拷贝 + 出处头 + 原许可沿用」，转载边界依赖 CC BY 3.0 署名条款
- **存档目的**：防 link rot；README 全文逐字存档供后续自建 Godot 知识库 / 文档技能包设计参考

## 借鉴要点

1. 文档进上下文的稳妥形态：430+ 页 godot-docs .rst 逐字进仓库，每页只加 4 行头（源 URL、commit、license）——AI 读本地 .rst 比现场抓网页稳定且可 diff。
2. 体积取舍样板：class ref（1000+ 类、~27MB）不拷贝，SKILL.md 教 agent 按需从 raw GitHub 拉 classes/class_<name>.rst——「高频内容进包、长尾内容按需取」。
3. 「文档失效即 CI 红」：日更 Actions 找最新 stable Godot tag → sparse-clone 对应 docs 分支 → 拷贝 getting_started/tutorials/about → 任一 SKILL.md 链接的页面消失即 fail → 提交；.docs-version 记录当前版本——自建知识库可直接照抄这套防腐机制。
4. 安装即 git clone 到 ~/.claude/skills/godot——Agent Skills 标准（SKILL.md）做团队知识包分发的最小实现，与规约「文档只存文字」天然契合。

## 原文全文存档（逐字）

> 以下为 2026-12-03 curl 直取 raw README 逐字内容；页面框架（HTML、徽章、图片渲染）未存档。
# Godot AI Skill

Auto-updated [Godot Engine](https://godotengine.org/) documentation for AI coding assistants.

Uses the open [Agent Skills](https://agentskills.io) standard (SKILL.md). Works with **33+ AI coding assistants** including Claude Code, Cursor, Windsurf, GitHub Copilot, OpenAI Codex, Gemini CLI, Amp, OpenCode, Cline, Aider, Goose, Roo Code, and [many more](https://agentskills.io/clients).

References are **auto-generated** daily from the official [godot-docs](https://github.com/godotengine/godot-docs) repository via GitHub Actions. The script follows the latest stable Godot release on its own: when Godot 4.8 ships, the next run switches to the `4.8` docs branch.

## Install

### Quick start

Clone into whichever directory your AI tool reads context from:

```bash
# Cursor
git clone https://github.com/marceloeatworld/godot-ai-skill.git .cursor/skills/godot

# Windsurf
git clone https://github.com/marceloeatworld/godot-ai-skill.git .windsurf/skills/godot

# GitHub Copilot
git clone https://github.com/marceloeatworld/godot-ai-skill.git .github/skills/godot

# Cline
git clone https://github.com/marceloeatworld/godot-ai-skill.git .cline/skills/godot

# Claude Code (global, all projects)
git clone https://github.com/marceloeatworld/godot-ai-skill.git ~/.claude/skills/godot

# Claude Code (project-local)
git clone https://github.com/marceloeatworld/godot-ai-skill.git .claude/skills/godot

# OpenCode
git clone https://github.com/marceloeatworld/godot-ai-skill.git .opencode/skills/godot

# Aider
git clone https://github.com/marceloeatworld/godot-ai-skill.git .aider/skills/godot

# Amp
git clone https://github.com/marceloeatworld/godot-ai-skill.git .amp/skills/godot

# Gemini CLI
git clone https://github.com/marceloeatworld/godot-ai-skill.git .gemini/skills/godot

# OpenAI Codex
git clone https://github.com/marceloeatworld/godot-ai-skill.git .agents/skills/godot

# Cross-agent standard (works with any Agent Skills compatible tool)
git clone https://github.com/marceloeatworld/godot-ai-skill.git .agents/skills/godot
```

### With the install script

```bash
curl -fsSL https://raw.githubusercontent.com/marceloeatworld/godot-ai-skill/main/install.sh | bash -s -- --claude
curl -fsSL https://raw.githubusercontent.com/marceloeatworld/godot-ai-skill/main/install.sh | bash -s -- --cursor
curl -fsSL https://raw.githubusercontent.com/marceloeatworld/godot-ai-skill/main/install.sh | bash -s -- --windsurf
curl -fsSL https://raw.githubusercontent.com/marceloeatworld/godot-ai-skill/main/install.sh | bash -s -- --copilot
curl -fsSL https://raw.githubusercontent.com/marceloeatworld/godot-ai-skill/main/install.sh | bash -s -- --opencode
curl -fsSL https://raw.githubusercontent.com/marceloeatworld/godot-ai-skill/main/install.sh | bash -s -- --amp
curl -fsSL https://raw.githubusercontent.com/marceloeatworld/godot-ai-skill/main/install.sh | bash -s -- --custom /path/you/want
```

Run `./install.sh --help` for all options.

## Update

```bash
git -C <install-path> pull
```

GitHub Actions refreshes the references every day, so `git pull` gets you the current docs.

## What it covers

| Category | Topics |
|----------|--------|
| **Getting started** | Nodes and scenes, signals, first script, full 2D and 3D game tutorials |
| **Scripting** | GDScript reference, static typing, exports, style guide, C#/.NET, GDExtension (C++), autoloads, scene tree, debugging |
| **Multiplayer** | High-level multiplayer (ENet, RPCs, authority), WebSocket, WebRTC, HTTP, TLS, dedicated servers |
| **Export** | Android, iOS, web, Windows, macOS, Linux, feature tags, PCK files, command-line export |
| **2D and 3D** | TileMaps, sprites, particles, lights, materials, global illumination, procedural geometry |
| **Engine systems** | Physics (Jolt, interpolation), input, UI, animation, audio, shaders, navigation, rendering, localization, asset import |
| **Help** | Performance, troubleshooting, FAQ, migrating from Godot 3 and between 4.x versions |

The class reference (1,000+ classes, about 27 MB) is not copied. `SKILL.md` tells the AI how to fetch one class page from raw GitHub when it needs the exact API.

## How it works

```
User asks about Godot
        |
        v
AI reads matching reference file from references/
        |
        v
Needs a class API? -> fetch classes/class_<name>.rst from raw.githubusercontent.com
        |
        v
Answer with Godot 4 syntax for the docs branch in references/.docs-version
```

`SKILL.md` acts as a routing table: it maps topics to reference files and gives URL patterns for live fetching. It also carries a short Godot 4 quick reference, including a Godot 3 to 4 table, because a lot of code online still uses Godot 3 syntax.

The `references/` directory holds the original `.rst` pages from godot-docs, not summaries. The only change is a four-line comment header at the top of each file with the source URL, docs commit and license.

## How references stay up to date

A [GitHub Actions workflow](.github/workflows/update-references.yml) runs daily:

1. Finds the latest stable Godot release from the tags of `godotengine/godot`
2. Sparse-clones the matching `godotengine/godot-docs` branch (`.rst` files only, no images)
3. Copies `getting_started/`, `tutorials/` and `about/` into `references/`
4. Fails if any page that `SKILL.md` links to has disappeared upstream, so the routing table never points at missing files
5. If anything changed, commits and pushes

You can also regenerate manually:

```bash
bash scripts/generate-references.sh
DOCS_BRANCH=4.6 bash scripts/generate-references.sh   # pin an older docs branch
```

## Structure

```
godot-ai-skill/
├── SKILL.md                              # Main instruction file (topic -> reference map)
├── install.sh                            # Multi-tool install script
├── scripts/
│   └── generate-references.sh            # Fetches godot-docs and generates references
├── .github/workflows/
│   └── update-references.yml             # Daily auto-update from godot-docs
└── references/                           # Auto-generated from godot-docs (430+ pages)
    ├── .docs-version                     # Docs branch, release and commit tracker
    ├── getting_started/                  # Introduction, step by step, 2D and 3D tutorials
    ├── tutorials/
    │   ├── scripting/                    # GDScript, C#, GDExtension, debugging
    │   ├── networking/                   # High-level multiplayer, WebSocket, WebRTC, HTTP
    │   ├── export/                       # Android, iOS, web, desktop, dedicated server
    │   ├── platform/                     # Android and iOS plugins, web
    │   ├── 2d/, 3d/, physics/, ui/, ...  # Engine systems
    │   └── migrating/                    # Upgrading from Godot 3 and between 4.x versions
    └── about/                            # Features, system requirements, FAQ, licenses
```

## Compatibility

Built on the open [Agent Skills](https://agentskills.io) standard (SKILL.md). Compatible with [33+ AI coding tools](https://agentskills.io/clients):

| Tool | Install path |
|------|-------------|
| **Cross-agent standard** | `.agents/skills/godot` |
| Claude Code (global) | `~/.claude/skills/godot` |
| Claude Code (project) | `.claude/skills/godot` |
| Cursor | `.cursor/skills/godot` |
| Windsurf | `.windsurf/skills/godot` |
| GitHub Copilot / VS Code | `.github/skills/godot` |
| OpenAI Codex | `.agents/skills/godot` |
| Gemini CLI | `.gemini/skills/godot` |
| Amp | `.amp/skills/godot` |
| OpenCode | `.opencode/skills/godot` |
| Cline | `.cline/skills/godot` |
| Aider | `.aider/skills/godot` |
| Goose | `.goose/skills/godot` |
| Roo Code | `.roo/skills/godot` |

For tools not listed, clone into whichever directory your tool reads context/rules from.

## Examples

```
> How do I sync player positions in a Godot 4 multiplayer game?
> Convert this Godot 3 script to Godot 4
> What do I need to export my Godot game to Android?
> How do I make a top-down character move with CharacterBody2D?
> Set up an autoload for game state that survives scene changes
> How do I export a headless dedicated server build?
> Why does my RPC fail with a checksum error?
> How do I save and load game data to user://?
```

## License and credits

- [Godot Engine](https://godotengine.org/) by Juan Linietsky, Ariel Manzur and the Godot community
- The files in `references/` come from [godot-docs](https://github.com/godotengine/godot-docs) and are licensed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), attributed to "Juan Linietsky, Ariel Manzur and the Godot community". Each file keeps its original content; a comment header with the source URL, commit and license was added at the top.
- The class reference that the skill fetches live comes from the same repository and is MIT licensed.

---

本文档为研究用途的原文存档，版权归原方。
