# 源文归档｜godot-starter-gda：gda CLI 三合一（MCP + GDScript LSP + 命令行，知识库按引擎 SHA 钉死）

## 元信息

- **原始URL**：https://github.com/javdhu/godot-starter
- **README 原文**：https://raw.githubusercontent.com/javdhu/godot-starter/HEAD/README.md
- **抓取日期**：2026-12-03（curl 直取 raw README 逐字；页面框架未存）
- **GitHub API 元数据**（2026-12-03 核查）：创建于 2026-12-02T21:20:34Z，最后 push 2026-12-02T21:44:03Z，stars 0
- **License**：未标注（API license=None，仓库无 LICENSE）——借鉴机制与数据口径，不直接引入代码
- **类型**：开源仓库 / agent 工具链 CLI（gda：MCP server + stdio GDScript LSP + 检查/运行/批编辑 + RAG 知识库）
- **关联条目**：已存档未收录（有意不立条；见 daily/2026-12-03.md 检索覆盖·已存档未收录候选清单）
- **窗口口径**：仓库创建 2026-12-02T21:20:34Z，在本日窗口内
- **收录边界**：目标 Godot master nightly（团队在 4.7.2 stable，兼容性需自验）；无 LICENSE；0 star 新仓库、建仓到 push 仅 24 分钟，成熟度低
- **存档目的**：防 link rot；README 全文逐字存档供后续 agent 知识库构建、检索评测与桥接安全设计参考

## 借鉴要点

1. 一个 CLI 覆盖 agent 三种接入：gda 既是 MCP server（gda mcp）、又是 stdio GDScript LSP（gda lsp）、又是命令行工具——比三套桥省维护。
2. 知识库按引擎 SHA 钉死（~/.local/share/godot-kb/<engine-sha>/）：26,909 个 API 符号（较 4.7 新增 649）、3,866 手册节、2,618 demo 片段/11,951 用法行、1,677 重命名行；索引 57MB + 向量 18MB——「知识库版本 = 引擎版本」防 API 漂移。
3. 检索评测口径可直接复用：25 条 agent 真实查询上，hybrid（FTS5 BM25 + RRF 融合 + EmbeddingGemma 2 向量）hit@5=0.88 / MRR=0.74，纯 BM25 仅 0.68/0.53——自建游戏知识库拿这套数字当基准线。
4. 工程数字：gda check 暖态 ~50ms（每项目常驻 headless editor daemon）；gda run 帧精确场景；.tscn 批编辑 hash 校验 all-or-nothing 原子提交。
5. 桥接安全清单：一次性 192-bit session token、仅 loopback TCP、.gda/*.json 权限 600、fails closed、OS.is_debug_build() 保证 release 导出里完全惰性——headless 桥的安全底线模板。

## 原文全文存档（逐字）

> 以下为 2026-12-03 curl 直取 raw README 逐字内容；页面框架（HTML、徽章、图片渲染）未存档。
# godot-starter

Agent tooling and a project template for building Godot games quickly on the Godot master nightly. Three parts:

- **`gda`** (`bin/gda`, Python in `tools/gda/`): the CLI that agents and humans use. It is also an MCP server (`gda mcp`) and a stdio GDScript LSP (`gda lsp`).
- **Knowledgebase**: a pinned index of the engine's class reference, the manual, the official demos, release notes since 2023 and `kb/notes/`. It lives in `~/.local/share/godot-kb/<engine-sha>/` and is rebuilt by `gda kb build`.
- **`template/`**: an agent-ready project with typed GDScript enforced, the `GdaBridge` runtime autoload, the editor RPC plugin, a scene generator, an input map built in code, a third-person player and a passing scenario. `gda init` copies it.

`plugin/` is the Claude Code plugin: the godot skill, the GDScript LSP and the MCP server. It's installed from this repo as the local marketplace `godot-starter`.

## Commands

| | |
|---|---|
| `gda nightly update` / `status` | Install the newest green master CI editor build as `~/.local/bin/godot-nightly`, check out the matching source, refresh docs, demos and website, then rebuild and embed the KB |
| `gda api Class[.member]` | Exact API for the pinned build: signature, version it arrived in, deprecation, docs, demo usages. Walks the inheritance chain |
| `gda kb search "..." [--in api,manual,demo,blog,note]` | Hybrid search: FTS5 BM25 fused (RRF) with EmbeddingGemma 2 vectors from an embedding service. Falls back to BM25 when none is reachable |
| `gda kb renames <name>`, `gda kb src Class.method`, `gda kb show <id>` | 3→4 renames from the engine converter tables; where the C++ lives; one full doc |
| `gda kb build` / `embed` / `eval` / `stats` | Rebuild the index; add vectors through the embedding service (about 2.5 min on a GPU); retrieval eval on `kb/evals.json` |
| `gda init <dir>` / `--existing` | New project from the template, or install the addons into an existing project |
| `gda check [paths]` | GDScript diagnostics through a per-project headless editor (daemon; about 50 ms when warm) |
| `gda lint3 <paths>` | Godot 3 syntax and API |
| `gda import`, `gda scene build <gen.gd>` | Import pass; run a scene generator, then import |
| `gda run <scenario.json>` | Frame-exact scenario: input replay, asserts, evals, screenshots, perf budgets |
| `gda capture` | Movie Maker frames plus a contact sheet |
| `gda play start [--paused --seed N]` / `step N` / `reset` / `inspect` / `set` / `snapshot` / `release` / `tree` / `ui` / `shot` / `input` / `eval` / `perf` / `log` | Live session through GdaBridge: token-authenticated loopback TCP, counted physics stepping, typed property access |
| `gda editor open/tree/inspect/set/add/remove/undo/redo/save` | Live edits in the daemon's editor through UndoRedo |
| `gda scene show/edit --expect <hash> --ops ...` | Offline batched `.tscn` edits: all-or-nothing, hash-checked, staged and atomically renamed, then the open editor reloads the scene |
| `gda asset find/add/sync` | Owned assets by meaning through an external `know` search CLI (optional), copied into `assets/lib/` and tracked in `assets/manifest.json` |
| `gda daemon start/stop/status`, `gda lsp`, `gda mcp` | Editor daemon; stdio LSP bridge; MCP server |

## Setup on a new machine

Clone into `~/Projects/godot-starter` (the plugin's skill refers to that path), then:

```bash
ln -sf ~/Projects/godot-starter/bin/gda ~/.local/bin/gda
cd ~/Projects/godot-starter/tools/gda && uv venv -q --python 3.13 .venv && uv pip install -q --python .venv/bin/python numpy
gda nightly update
claude plugin marketplace add ~/Projects/godot-starter && claude plugin install godot@godot-starter
```

Without numpy or a reachable embedding service, search runs BM25 only. `gh` must be authenticated so `nightly update` can download CI artifacts.

Optional environment:

| Variable | Meaning |
|---|---|
| `GDA_EMBED_HOST` | SSH host running the EmbeddingGemma service on port 7385; gda tunnels to it when no local service answers |
| `GDA_EMBED_PORT` | Local tunnel port (default 17385) |
| `GDA_ASSET_ARCHIVE` | Canonical asset archive root recorded in manifests (default `~/Archives/assets`) |
| `GDA_ASSET_HOSTS` | Comma-separated SSH hosts holding the same archive, tried in order for files missing locally |

## Knowledgebase numbers (engine 81ab961f9, 2026-10-18)

There are 26,909 API symbols, 649 of them new since 4.7; 3,866 manual sections; 2,618 demo chunks with 11,951 usage rows; 2,175 blog sections; and 1,677 rename rows. The index is 57 MB plus 18 MB of vectors.

Retrieval on `kb/evals.json` (25 agent-style queries) gives hit@5 = 0.88 and MRR = 0.74 with hybrid search, and 0.68 and 0.53 with BM25 only. Run `gda kb eval` after any change to the index or ranking.

## Design

`docs/research/` holds the engine gap survey that shaped the template.

gda absorbed the earlier `godot-agent` Codex plugin (2026-10-18): its session-token auth, pause and counted stepping, typed Variant codec, live editor edits with undo, and hash-checked offline scene edits now live in GdaBridge, `addons/gda_editor` and `tools/gda/engine/scene_tool.gd`. Its Node MCP server is retired. `tools/gda/tests/integration.py` covers its arena checks on gda (28 checks).

## Security model

Bridges listen only on 127.0.0.1. Each session gets a fresh 192-bit token, passed to Godot through the environment and stored in `.gda/*.json` (mode 600). A request with the wrong token is answered once and disconnected. A missing token means no server: it fails closed. GdaBridge is also inert in release exports (`OS.is_debug_build()`). `eval` runs arbitrary GDScript, by design: the bridge is for your own projects, and the caller already has shell access.

---

本文档为研究用途的原文存档，版权归原方。
