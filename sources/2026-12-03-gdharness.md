# 源文归档｜gdharness：Godot 运行时状态 MCP server（读屏幕文字/点按钮/收报错，2026-12-02 一日三发）

## 元信息

- **原始URL**：https://github.com/Aureliolo/gdharness
- **README 原文**：https://raw.githubusercontent.com/Aureliolo/gdharness/HEAD/README.md
- **抓取日期**：2026-12-03（curl 直取 raw README 逐字；页面框架未存）
- **GitHub API 元数据**（2026-12-03 核查）：创建于 2026-09-08T20:59:23Z，最后 push 2026-12-02T22:50:34Z，stars 107
- **License**：MIT
- **类型**：开源仓库 / MCP server + 4 个 Godot addon（Node 22+，兼容 Bun 1.4）
- **关联条目**：已存档未收录（有意不立条；见 daily/2026-12-03.md 检索覆盖·已存档未收录候选清单）
- **窗口口径**：v1.4.11（07:38:41Z）/ v1.4.12（15:04:22Z）/ v1.4.13（20:12:22Z）三个 release 均发布于 2026-12-02 窗口内（v1.4.10 01:08Z 在切线前，不计）
- **收录边界**：非窗口内新建仓库（2026-09-08 建），入选依据是一日三个 patch release + 与团队 Godot 4.7.2 逐版对齐；要求 Godot 4.7+，4.7 以下未测试
- **存档目的**：防 link rot；README 全文逐字存档供后续 Godot MCP 选型与工具契约设计参考

## 借鉴要点

1. 核心回路直击 agent「看不见运行中的游戏」痛点：editor_run(start) → runtime_inspect(find, says:"Buy") 按屏幕文字找控件 → runtime_input(click) → runtime_inspect(text) 读面板现状 → editor_output 收错误与回溯；编辑器内跑游戏可下断点看作用域变量。
2. 工具契约红线：「写入类工具返回引擎事后真实状态，绝不回显请求；答不上来的工具必须说明自己处于什么状态、什么操作能改变它」——自建 MCP 工具时可整段照抄。
3. 工具面：32 工具全部 domain_verb 命名 + 4 个 godot:// 资源 + 3 prompts；35 个 harness 场景随项目配置落位；skill 写 .agents/skills 并复制适配 Claude Code/Kiro/Cline；agent 安装入口 https://aureliolo.github.io/gdharness/agent.md。
4. CI 纪律：每个工具都在 Godot 4.7.2 上于 Windows/Linux/macOS 三平台实跑验证后才发布；发布链 Sigstore 签名 + SPDX SBOM + SLSA Build L3 + OpenSSF Baseline——开源工具链供应链发布的完整范式。
5. 出身链：GoPeak v2.3.9（HaD0Yun，MIT）fork ← Coding-Solo/godot-mcp；与 IvanMurzak/Godot-MCP（C#/外连架构）、javdhu/godot-starter（KB 钉引擎 SHA）同日可比，选型时三方对照。

## 原文全文存档（逐字）

> 以下为 2026-12-03 curl 直取 raw README 逐字内容；页面框架（HTML、徽章、图片渲染）未存档。
# gdharness

[![CI](https://github.com/Aureliolo/gdharness/actions/workflows/ci.yml/badge.svg)](https://github.com/Aureliolo/gdharness/actions/workflows/ci.yml)
[![Scorecard](https://api.scorecard.dev/projects/github.com/Aureliolo/gdharness/badge)](https://scorecard.dev/viewer/?uri=github.com/Aureliolo/gdharness)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/14619/badge)](https://www.bestpractices.dev/projects/14619)
[![OpenSSF Baseline](https://www.bestpractices.dev/projects/14619/baseline)](https://www.bestpractices.dev/projects/14619)
[![SLSA Build 3](https://img.shields.io/badge/SLSA-Build%20L3-2f6f4e?style=flat)](.github/release-process.md#slsa)
[![SBOM](https://img.shields.io/badge/SBOM-SPDX-2f6f4e?style=flat)](.github/release-process.md#what-a-release-carries)
[![Signed releases](https://img.shields.io/badge/releases-Sigstore%20signed-2f6f4e?style=flat)](.github/release-process.md#verifying-a-release)
[![npm](https://img.shields.io/npm/v/gdharness?logo=npm&logoColor=white&label=npm&color=cb3837)](https://www.npmjs.com/package/gdharness)
[![Release](https://img.shields.io/github/v/release/Aureliolo/gdharness?display_name=tag&sort=semver)](https://github.com/Aureliolo/gdharness/releases)
[![MCP server](https://badge.mcpx.dev?type=server 'MCP Server')](https://modelcontextprotocol.io/introduction)
[![MCP 2026-07-28](https://img.shields.io/badge/MCP-2026--07--28-2f6f4e?style=flat)](https://modelcontextprotocol.io/specification/2026-07-28)
[![Made for Godot 4.7+](https://img.shields.io/badge/Made%20for-Godot%204.7%2B-478CBF?style=flat&logo=godot%20engine&logoColor=white)](https://godotengine.org)
[![Node](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FAureliolo%2Fgdharness%2Fmain%2Fpackage.json&query=%24.engines.node&label=node&color=5fa04e&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Bun](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FAureliolo%2Fgdharness%2Fmain%2Fpackage.json&query=%24.engines.bun&label=bun&color=f9f1e1&logo=bun&logoColor=black)](https://bun.sh/)
[![Licence](https://img.shields.io/github/license/Aureliolo/gdharness)](LICENSE)

An agent cannot see a running game. It reads your scripts and guesses at the rest: whether the
button is on screen, whether the panel updated, whether that error mattered.

gdharness is an MCP server and four Godot addons. Through them the agent asks the open editor and
the running game what the screen says and where a control is. It can also ask what a property holds
now, what the console printed, and what broke on which line.

## Install

Hand this to your agent:

```text
Install gdharness here by following https://aureliolo.github.io/gdharness/agent.md,
then tell me what it asked you to recommend back to me.
```

Or do it yourself, and pick your harness:
[aureliolo.github.io/gdharness](https://aureliolo.github.io/gdharness).

## The loop it exists for

```jsonc
editor_run      { "op": "start", "projectPath": "C:/games/shop" }
runtime_inspect { "op": "find", "says": "Buy" }              // the button, by the word on it
runtime_input   { "op": "click", "nodePath": "/root/Shop/Ledger/BuyButton" }
runtime_inspect { "op": "text", "nodePath": "/root/Shop/Ledger" }   // what the panel says now
editor_output   { "projectPath": "C:/games/shop" }           // errors and warnings, with backtraces
```

The open editor plays the game, so you can set a breakpoint and read the variables in scope when it
stops.

Writes answer with what the engine holds afterwards, never an echo of the request. A tool that
cannot answer says which state it is in and what would change it.

## At a glance

|           |                                                                                      |
| --------- | ------------------------------------------------------------------------------------ |
| Needs     | Godot 4.7 or newer, Node 22 or newer. Runs under Bun 1.4 too.                        |
| Surface   | 32 tools named `domain_verb`, 4 `godot://` resources and 3 prompts                   |
| Reaches   | The editor that is open, a game it is playing, and the project on disk               |
| Harnesses | 35, written inside the project wherever the harness has a project config             |
| Skill     | Written to `.agents/skills`, with a copy for Claude Code, Kiro and Cline             |
| Install   | npm, or a Sigstore-signed archive with an SBOM, SLSA Build Level 3                   |
| Proven    | Every tool driven against Godot 4.7.2 in CI, on Windows, Linux and macOS             |
| Status    | 1.x: every release is a patch. [What a bump means](.github/CONTRIBUTING.md#versions) |

Godot before 4.7 is not tested.

## Documentation

[aureliolo.github.io/gdharness](https://aureliolo.github.io/gdharness): installing it, how the
parts connect, and every tool, op and argument.

[SECURITY.md](.github/SECURITY.md) is how to report a security fault.
[CONTRIBUTING.md](.github/CONTRIBUTING.md) is what a change has to clear.

## Project

Fork of [GoPeak](https://github.com/HaD0Yun/Doyunha-Gopeak) v2.3.9, September 2026, MIT. The
original MCP server is [godot-mcp](https://github.com/Coding-Solo/godot-mcp) by
[Solomon Elias](https://github.com/Coding-Solo), and GoPeak is by
[HaD0Yun](https://github.com/HaD0Yun).

Not affiliated with the Godot Foundation.

---

本文档为研究用途的原文存档，版权归原方。
