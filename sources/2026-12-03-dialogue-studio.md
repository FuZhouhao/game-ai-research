# 源文归档｜dialogue-studio：剧本优先 .dlg 对话编辑器/运行时（跨文件 Fact Atlas 静态校验）

## 元信息

- **原始URL**：https://github.com/vortechU/dialogue-studio
- **README 原文**：https://raw.githubusercontent.com/vortechU/dialogue-studio/HEAD/README.md
- **抓取日期**：2026-12-03（curl 直取 raw README 逐字；页面框架未存）
- **GitHub API 元数据**（2026-12-03 核查）：创建于 2026-12-02T10:58:15Z，最后 push 2026-12-02T11:40:38Z，stars 0
- **License**：MIT
- **类型**：开源仓库 / Godot 4 addon（对话编辑器 + 运行时 + drop-in UI prefab）
- **关联条目**：已存档未收录（有意不立条；见 daily/2026-12-03.md 检索覆盖·已存档未收录候选清单）
- **窗口口径**：仓库创建 2026-12-02T10:58:15Z，在本日窗口内
- **收录边界**：0 star 新仓库（发布后 42 分钟未再 push）；UI prefab 为 Control 系，2D 像素项目可直接用；作者同日另有 UnrealToGodot 迁移工具（未入选）
- **存档目的**：防 link rot；README 全文逐字存档供后续团队对话管线与文本格式静态校验设计参考

## 借鉴要点

1. 对话内容走纯文本 .dlg（UTF-8）：经 ResourceFormatLoader/Saver 直接加载为 DialogueConversation 资源，进 Git 可 diff；往返保留 # 注释——「对话脚本当代码管」的版本化形态。
2. 跨文件 Fact Atlas 静态校验器：断链 ->、孤儿节点、未知 effect、拼错 fact 全部静态报错——把对话当编译单元检查，可直接移植进团队 settle_gate 的资源校验步。
3. 格式字段设计：@speaker/@portrait/@mood/@audio/@learn/@do 标记 + [once] 单次门 + {variable} 插值；泳道（swimlane）图 barycenter 布局。
4. 交付分层：游戏无关 DialogueConfig .tres + drop-in DialogueBox prefab（打字机、1-9 选项键）+ runner.save_state()/load_state()——内容与表现解耦的参考切法。
5. 无头测试即 CI：godot --headless --script res://tests/run_tests.gd——与团队 runner（godot 4.7.2 headless 实跑）同构，验收方式现成。

## 原文全文存档（逐字）

> 以下为 2026-12-03 curl 直取 raw README 逐字内容；页面框架（HTML、徽章、图片渲染）未存档。
# Dialogue Studio for Godot 4

[![Download on itch.io](https://img.shields.io/badge/Download-itch.io-FA5C5C)](https://vortech-ue.itch.io/dialogue-studio)

A clean, modular, screenplay-first **Dialogue Editor, Runtime & Drop-In UI** for Godot 4 (`addons/dialogue_studio/`).

Write conversations visually in a **swimlane node graph**, in a **zero-syntax node inspector**, or directly in human-readable **`.dlg` plain-text screenplay files** — all synchronized in real time alongside a **clickable cross-file Fact Atlas**, **static validator**, **live playtest simulator**, and **drop-in `DialogueBox` UI prefab**.

---

## Key Features

- **Native `.dlg` Screenplay Format**: Plain UTF-8 text files that Godot loads natively as `DialogueConversation` resources (`ResourceFormatLoader` / `ResourceFormatSaver`). Diff-friendly in Git, preserves `#` comments on roundtrip, and editable in any text editor.
- **Rich, Lightweight Authoring**:
  - Multi-speaker scenes (`@speaker:`), portraits & custom metadata (`@portrait:`, `@mood:`, `@audio:`), and node-entry `@learn:` / `@do:` triggers.
  - Sequential cutscene beats (`-> next_node`) without fake "Continue" choices.
  - Parameterized effects (`do: give_item(transit_pass, 2)`), `{variable}` text interpolation, and `[once]` one-shot choices.
- **Neat Swimlane & Barycenter Node Graph**:
  - Automatically separates the default opening flow, conditional entry branches, one-shot standalone openings, and orphans into clean horizontal swimlanes with zero card overlaps.
  - Right-click context menus (*Playtest From Here*, *Duplicate*, *Set as Default Opening*, *Delete*), drag-wire-to-empty-canvas node creation, **Compact / Detailed** card toggle, **Fit** framing, and neighbor focus dimming.
- **Zero-Syntax Node & Conversation Inspector**: Edit lines, replies, tones, one-shot flags, conditions, learned facts, effects, priority openings, node metadata, and journal notes with pickers and dropdowns — backed by 50-step Undo/Redo and unsaved-changes protection.
- **Clickable Cross-File Fact Atlas & Static Validator**: Scans nested dialogue subfolders recursively, catches broken `->` targets, orphan nodes, unknown effects, empty lines, and typoed facts, and lets you click any fact reader/writer to jump straight to its file and node.
- **Live Playtest Simulator**: Play through conversations from the start or any selected node inside the editor, toggle live context flags (including config-driven mid-conversation interrupts), inspect locked choices, and undo steps without launching your game.
- **Drop-In `DialogueBox` UI Prefab**: Ready-to-use `addons/dialogue_studio/ui/dialogue_box.tscn` with typewriter reveal, Space/Click skip, 1–9 number-key shortcuts, keyboard/gamepad focus, portrait slots, and optional locked-choice display.
- **Game-Agnostic `DialogueConfig` & `DialogueRunner`**: Define your own effects, context flags, system facts, tones, and starter templates in a `.tres` resource — zero hardcoded game logic.

---

## Installation

1. Download the addon ZIP (or copy `addons/dialogue_studio/`) into your Godot 4 project's `addons/` folder.
2. Enable **Dialogue Studio** in **Project → Project Settings → Plugins**.
3. Configure your dialogue folder and optional `DialogueConfig` `.tres` in **Project Settings → Dialogue Studio** (`dialogue_studio/dialogue_dir` and `dialogue_studio/config_path`).
4. Click the **Dialogue** tab in the top main-screen bar (or double-click any `.dlg` file in the FileSystem dock).

---

## Quick Start (Runtime)

### Option A: Drop-in `DialogueBox` UI

Instance `res://addons/dialogue_studio/ui/dialogue_box.tscn` in your scene, wire it to a `DialogueRunner`, and start any `.dlg` resource:

```gdscript
@export var briefing: DialogueConversation # Assign courier_briefing.dlg in the Inspector, or load() at runtime

@onready var dialogue_box: DialogueBox = $DialogueBox
var runner := DialogueRunner.new()

func _ready() -> void:
	add_child(runner)
	dialogue_box.bind_runner(runner)

	runner.set_variable("player_name", "Alex")
	runner.register_context("armed", func() -> bool: return player.is_weapon_drawn)
	runner.register_effect("give_item", func(ctx: Dictionary) -> void:
		inventory.add(ctx.arg))

	var conv := briefing if briefing != null else load("res://examples/dialogues/courier_briefing.dlg") as DialogueConversation
	runner.start(conv)
```

### Option B: Custom UI via Signals

```gdscript
var runner := DialogueRunner.new()
add_child(runner)

runner.register_context("has_pass", func() -> bool: return inventory.has("transit_pass"))
runner.register_effect("grant_access", func(_ctx: Dictionary) -> void: gate.unlock())

runner.node_entered.connect(func(_node_id: String, meta: Dictionary) -> void:
	ui.set_portrait(meta.get("portrait", "")))
runner.line_shown.connect(func(speaker: String, place: String, _node_id: String, text: String, choices: Array[Dictionary]) -> void:
	ui.show_line(speaker, place, text, choices))
runner.ended.connect(func(_conv: DialogueConversation, _reason: String) -> void:
	ui.close())

var guard_dlg := load("res://examples/dialogues/gate_guard.dlg") as DialogueConversation
runner.start(guard_dlg)
```

### Saving & Loading Dialogue State

```gdscript
# Save facts, journal notes, said-choice history, and variables:
var state: Dictionary = runner.save_state()

# Restore later:
runner.load_state(state)
```

---

## `.dlg` Format At A Glance

```text
# Header comments are preserved across visual edits
speaker: Dispatcher
place: Harbor Dispatch · Radio Desk

when briefed -> follow_up
note briefed: Check with Mara at the Lantern Tavern about a courier pass.

=== opening ===
@portrait: calm
@learn: briefed
Good evening, {player_name}. The upper district locked down an hour ago.
-> handoff

=== handoff ===
@speaker: Dock Runner
@portrait: urgent
@do: start_quest(upper_district_pass)
Ask Mara at the Lantern Tavern. She keeps spare courier passes under the bar.
- What's in the upper district? [id: ask_district, once, tone: ask] -> district_info
- Any gear before I head out? [id: ask_gear, once, do: give_item(lantern_oil)] -> gear_given
- On my way. [id: leave, tone: leave, do: leave]
```

See the full **[.dlg Syntax & Export Reference](docs/DLG_SYNTAX.md)** for every directive, attribute, and export tip.

---

## Project Layout

- `addons/dialogue_studio/runtime/` — Self-contained runtime (`DialogueConversation`, `DialogueScript`, `DialogueConfig`, `DialogueRunner`, `DialogueValidator`, `.dlg` loader/saver).
- `addons/dialogue_studio/ui/` — Drop-in `DialogueBox` prefab (`dialogue_box.tscn` / `dialogue_box.gd`).
- `addons/dialogue_studio/editor/` — Godot main-screen editor plugin (`DialogueStudio`, `DialogueGraphView`, `DialogueNodeInspector`, `DialogueSimulator`, `DialogueHighlighter`, `DialogueStudioTheme`).
- `examples/` — Playable demo scene (`demo.tscn`), custom `demo_config.tres`, and three cross-linked `.dlg` scripts.
- `docs/DLG_SYNTAX.md` — Complete `.dlg` syntax & export guide.
- `tests/run_tests.gd` — Headless verification suite (`godot --headless --path . --script res://tests/run_tests.gd`).
- `scripts/package_release.ps1` — Builds clean itch.io addon & demo release ZIPs into `dist/`.

---

## License

MIT License — see [LICENSE](LICENSE).

---

本文档为研究用途的原文存档，版权归原方。
