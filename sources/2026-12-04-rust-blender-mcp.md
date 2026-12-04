# 源文归档｜rust-blender-mcp：Rust 重写的 Blender MCP（26 个类型化工具 + 事务化编辑，宣称 20x 提速）

## 元信息

- **原始URL**：https://github.com/EL4CTEO/rust-blender-mcp
- **README 原文**：https://raw.githubusercontent.com/EL4CTEO/rust-blender-mcp/HEAD/README.md
- **抓取日期**：2026-12-04（curl 直取 raw README 逐字；页面框架、图片未存）
- **GitHub API 元数据**（2026-12-04 核查）：创建于 2026-12-03T19:33:16Z，最后 push 2026-12-03T21:54:05Z，stars 26，Rust，Apache-2.0，topics：3d / 3d-modeling / ai-agents / blender / blender-addon / claude / claude-code / gamedev / llm / mcp / mcp-server / model-context-protocol / pyo3 / rendering / rust
- **License**：Apache-2.0
- **类型**：开源仓库 / MCP server（Blender 桥；npm 分发 + Blender addon）
- **关联条目**：daily/2026-12-04.md 条目 4；详尽版 daily/details/2026-12-04-open-toolchain.md
- **窗口口径**：仓库本身创建于 2026-12-03T19:33:16Z，全部活动在窗口内，新建仓库即锚点
- **收录边界**：要求 Blender 4.2+（README 称在 5.3 上测试）——团队 apt 版需先对照 runbook 确认；基准数字（20x 提速）为作者自测（对比对象 ahujasid/mcp-for-blender 2.4.1），未独立复测；`--exec` 默认关闭、guarded 模式为默认
- **存档目的**：防 link rot；MCP 安全设计样本（默认 guarded / `--exec` 关 / `--read-only`、事务化编辑=一个 undo 步骤+场景 diff+失败回滚），对应团队规约 mcp-and-headless.md §3「只传参数、禁任意 Python」边界的工程实现

## 借鉴要点

1. 安全默认落在规约边界内：默认 guarded 执行策略、`--exec` 显式开启才放开任意 Python、`--read-only` 只读模式——比 mcp-and-headless.md §3 一行约束更具体的参考实现，团队自建薄 MCP 可抄其开关设计。
2. 事务化编辑是亮点：一次修改=一个 undo 步骤、回复附带场景 diff、失败自动回滚——「agent 改场景要可撤销可审计」的现成范式，同作者 godot-skills 的「通过引擎本体改场景」理念在 Blender 侧落地。
3. 基准数字（作者自测，docs/bench.mjs 可复现）：启动 15ms vs 1.0s、单行 Python 往返 2.6ms vs 53ms、场景读 0.3ms vs 53ms、视口截图 50ms vs 424ms——采用前按 §7 高内存守则先小样复测，不照搬宣传值。
4. 26 个类型化工具 + vision 截图工具 + 4 个预设 prompt（含 game_asset 资产链）+ doctor 诊断——工具面覆盖建模/材质/场景查询，预设 prompt 可直接试 game_asset 工作流。
5. 安装路径：`npm i -g @el4cteo/rust-blender-mcp` → `rust-blender-mcp install`（装 Blender addon）→ `claude mcp add --scope user blender -- rust-blender-mcp`；落地提醒：先确认 apt Blender ≥4.2，CPU-only 下视口截图类 vision 工具耗时需实测。

## 原文全文存档（逐字）

> 以下为 2026-12-04 curl 直取 raw README 逐字内容；页面框架（徽章、图片渲染）未存档。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/EL4CTEO/rust-blender-mcp/main/docs/wordmark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/EL4CTEO/rust-blender-mcp/main/docs/wordmark-light.png">
    <img src="https://raw.githubusercontent.com/EL4CTEO/rust-blender-mcp/main/docs/wordmark.png" alt="rust-blender-mcp" width="520">
  </picture>
</p>

<p align="center"><b>Blender MCP, in Rust. 20x faster tool calls.</b></p>

<p align="center">
  <a href="https://github.com/EL4CTEO/rust-blender-mcp/actions/workflows/ci.yml"><img src="https://github.com/EL4CTEO/rust-blender-mcp/actions/workflows/ci.yml/badge.svg" alt="ci"></a>
  <a href="https://crates.io/crates/rust-blender-mcp"><img src="https://img.shields.io/crates/v/rust-blender-mcp?color=ce412b" alt="crates.io"></a>
  <a href="https://www.npmjs.com/package/@el4cteo/rust-blender-mcp"><img src="https://img.shields.io/npm/v/%40el4cteo%2Frust-blender-mcp?color=ce412b" alt="npm"></a>
  <img src="https://img.shields.io/badge/Blender-4.2%2B-265787" alt="Blender 4.2+">
  <img src="https://img.shields.io/badge/license-Apache--2.0-blue" alt="Apache-2.0">
</p>

- **26 typed tools** for modelling, materials, UVs, baking, animation, rendering and export, so the model rarely has to write Python.
- **Every change is a transaction**: one undo step, a diff of the scene in the reply, and a rollback if it fails.
- **It can see**: one image with labelled angles, the camera, the viewport, wireframe, or a texture.
- **Safe by default**: Python runs under a guarded policy, or not at all with `--exec off`.
- Windows, Linux and macOS. Blender 4.2 or newer.

## Speed

<p align="center"><img src="https://raw.githubusercontent.com/EL4CTEO/rust-blender-mcp/main/docs/speed.gif" width="760" alt="Startup 15 ms against 1.0 s, a line of Python 2.6 ms against 53 ms, reading the scene 0.3 ms against 53 ms, a viewport screenshot 50 ms against 424 ms"></p>

Measured against [mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) 2.4.1 with both servers on the same Blender 5.3 (Windows 11). Reproduce it with [`docs/bench.mjs`](docs/bench.mjs).

## Install

```sh
npm install -g @el4cteo/rust-blender-mcp   # or: cargo install rust-blender-mcp
rust-blender-mcp install                   # adds the extension to Blender
claude mcp add --scope user blender -- rust-blender-mcp
```

Any other client: `{"mcpServers": {"blender": {"command": "rust-blender-mcp"}}}`.

Open Blender and ask for something. `rust-blender-mcp doctor` checks the whole chain.

## Tools

| | |
|---|---|
| See | `scene` `inspect` `look` `measure` `check` `docs` |
| Build | `object` `modifier` `mesh_edit` `mesh_get` `mesh_set` `set` |
| Shade | `material` `nodes` `uv` `bake` `assets` (Poly Haven) |
| Animate and render | `animate` `stage` `render` |
| Files | `export` `import` `file` `undo` `session` |
| Anything else | `exec` (Python, as a transaction) |

Also four prompts (`game_asset`, `product_render`, `print_ready`, `review_scene`) and three resources (`blender://scene`, `blender://file`, `blender://instances`).

## Options

| Flag | Env | |
|---|---|---|
| `--exec off\|guarded\|full` | `BMCP_EXEC` | What scripts may do (default `guarded`) |
| `--read-only` | `BMCP_READ_ONLY` | Refuse anything that changes the scene or writes files |
| `--blender <path>` | `BLENDER_PATH` | Blender executable to use |
| `--pid <n>` | | Talk only to this Blender process |

## Build

```sh
cargo build --release
cargo test
cargo test --release -p rust-blender-mcp --test e2e -- --ignored   # needs Blender
```

## License

Apache-2.0. Not affiliated with the Blender Foundation; Blender is a trademark of the Blender Foundation.

---

本文档为研究用途的原文存档，版权归原方。
