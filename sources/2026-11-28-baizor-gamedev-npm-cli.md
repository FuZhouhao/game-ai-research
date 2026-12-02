# 源文归档｜@baizor/gamedev v0.32.9：npm 上的引擎感知 AI 游戏开发 CLI（Claude Agent SDK 驱动）（npm 包发布页）
- **原始 URL**：https://www.npmjs.com/package/@baizor/gamedev
- **抓取日期**：2026-11-28（原文发布/创建：2026-11-27）
- **类型**：发布页
- **作者/发布方**：baizor（ai-game.dev）
- **关联条目**：daily/2026-11-28.md 条目 9；详尽版 daily/details/2026-11-28-dev-tools-engine.md
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点
（以下要点为本团队提炼，细节以文末「原文全文存档」为准；关键引语保留英文原句。）
- 包描述："AI Game Dev CLI — the AI game developer in your terminal. An engine-aware AI coding agent for Unity, Godot, and Unreal, powered by the Claude Agent SDK"。
- v0.32.9 发布于 2026-11-27；伴生核心包 @baizor/gamedev-cli-core v0.13.0。
- 依赖 @anthropic-ai/claude-agent-sdk、sharp、@napi-rs/keyring（凭据收口到系统钥匙环）。
- 主页 ai-game.dev；npm 元数据无 repository 字段、无公开源码仓库——代码不可审计，本归档以 npm README 为准。
- 信号意义：Claude Agent SDK 被第三方封装为跨引擎（Unity/Godot/Unreal）商业 CLI 的趋势样本。

## 原文全文存档

> 以下为 2026-11-28 经 npm registry API（registry.npmjs.org）抓取包元数据与 README 的原文正文存档，尽量保留原文结构与措辞；版权仍归原发布方，仅供团队内部研究借鉴，完整原文以上方 URL 为准。

<div align="center">

<h1>AI Game Dev — CLI</h1>

[![npm](https://img.shields.io/npm/v/@baizor/gamedev?label=CLI&color=BE185D&logo=npm&style=for-the-badge&labelColor=0F172A&logoColor=white)](https://www.npmjs.com/package/@baizor/gamedev) [![Downloads](https://img.shields.io/npm/dm/@baizor/gamedev?label=downloads&color=2F6F9F&style=for-the-badge&labelColor=0F172A&logoColor=white)](https://www.npmjs.com/package/@baizor/gamedev) [![Node.js >= 22](https://img.shields.io/badge/Node.js-%3E%3D22-0E7490?logo=nodedotjs&style=for-the-badge&labelColor=0F172A&logoColor=white)](https://nodejs.org/) [![Website](https://img.shields.io/badge/site-ai--game.dev-2F6F9F?style=for-the-badge&labelColor=0F172A&logoColor=white)](https://ai-game.dev) [![Stand with Ukraine](https://raw.githubusercontent.com/IvanMurzak/IvanMurzak/main/images/ukraine/flag-badge.svg)](https://stand-with-ukraine.pp.ua)

</div>

**The AI game developer in your terminal.** `gamedev` is the command-line agent from [ai-game.dev](https://ai-game.dev): it understands your game project and drives your engine (**Unity**, **Godot**, **Unreal**) from a chat in the terminal. It is the terminal companion of the [AI Game Dev desktop app](https://ai-game.dev/download), built on the Claude Agent SDK.

## Features

<p>
✅ <b>Engine-aware</b> — detects Unity, Godot and Unreal projects, installs the plugin, opens editors<br>
✅ <b>Real agentic coding</b> — reads and edits your project, runs tools, checks its own work<br>
✅ <b>Shared with the desktop app</b> — same account, chats and settings on the same computer<br>
✅ <b>Headless mode</b> — <code>gamedev --print</code> for scripts and CI<br>
✅ <b>ACP agent</b> — <code>gamedev acp</code> for Agent Client Protocol clients such as Zed<br>
✅ <b>Cross-platform</b> — Windows, macOS and Linux, as a prebuilt binary
</p>

## Quick start

```bash
npm install -g @baizor/gamedev
cd path/to/your/game
gamedev
```

Or run it without installing: `npx @baizor/gamedev`.

> **Requirements:** [Node.js](https://nodejs.org/) >= 22. On first launch, sign in with your [ai-game.dev](https://ai-game.dev) account.

## Usage

```bash
gamedev [<project-dir>]            # chat in a project (default: current folder)
gamedev --print "<prompt>"         # one-shot, streams the answer to stdout
gamedev --resume <id>              # continue a previous chat
gamedev update                     # update the engine plugin, extensions and the CLI
gamedev remote | daemon | pkg      # remote access, background service, packages
gamedev --help                     # everything else
```

Inside a chat, type `/help` for the list of slash commands.

## Engines

| Engine | Plugin | Plugin CLI |
|---|---|---|
| Unity | [Unity-MCP](https://github.com/IvanMurzak/Unity-MCP) | [`unity-mcp-cli`](https://www.npmjs.com/package/unity-mcp-cli) |
| Godot | [Godot-MCP](https://github.com/IvanMurzak/Godot-MCP) | [`godot-cli`](https://www.npmjs.com/package/godot-cli) |
| Unreal | [Unreal-MCP](https://github.com/IvanMurzak/Unreal-MCP) | [`unreal-mcp-cli`](https://www.npmjs.com/package/unreal-mcp-cli) |

## Links

[ai-game.dev](https://ai-game.dev) · [desktop app](https://ai-game.dev/download) · [documentation](https://ai-game.dev/docs) · [terms](https://ai-game.dev/legal/terms)


## 存档说明
本文为团队研究存档：上方「原文全文存档」为抓取时点的正文快照（npm registry API（registry.npmjs.org）抓取包元数据与 README），「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。
