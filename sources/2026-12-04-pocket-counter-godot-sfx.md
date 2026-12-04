# 源文归档｜pocket-counter-godot：Godot 4 一次性音效播放插件（按动作名播放 + 变化取 + 有界 voice pool，附 headless 冒烟测试）

## 元信息

- **原始URL**：https://github.com/VpitonAI/pocket-counter-godot
- **README 原文**：https://raw.githubusercontent.com/VpitonAI/pocket-counter-godot/HEAD/README.md
- **音效试听**：https://pocket-counter.vincentpiton.workers.dev/
- **抓取日期**：2026-12-04（curl 直取 raw README 逐字；页面框架、图片未存）
- **GitHub API 元数据**（2026-12-04 核查）：创建于 2026-12-03T23:37:53Z（北京时间 12-04 07:37），最后 push 2026-12-04T00:34:04Z，stars 0，GDScript，MIT，topics：game-audio / gdscript / godot / godot-addon / sound-effects
- **License**：MIT（GDScript 与文档）；作者 6 个演示 WAV 另有单独商用许可（可嵌入商业游戏并修改，保留音频的独立再分发）
- **类型**：开源 Godot 4 addon / 音频管线（one-shot SFX 播放器）
- **关联条目**：daily/2026-12-04.md 条目 22；详尽版 daily/details/2026-12-04-academic-art-audio.md
- **窗口口径**：仓库创建 2026-12-03T23:37:53Z（UTC），晚于窗口起点 2026-12-03T01:00Z，窗内收录
- **收录边界**：README 实测版本为 Godot 4.6.2（团队 4.7.2 需自行冒烟）；演示音频只有 6 个动作各 1 take，完整库（24 动作 × 3 take）是作者另一产品，不在本仓库；音频为 AI 辅助程序化合成（无第三方录音）
- **存档目的**：防 link rot；README 全文逐字存档，供「团队音频基建为零时 SFX 播放层的最小可复用实现」参考——特别是"按语义动作名播放 + 自动变化取"这一封装思路与 headless 测试写法

## 借鉴要点

1. 封装抽象值得抄：`PocketCounterPlayer` 节点 + `PocketCounterGesture`（Id + Takes 数组），代码里 `foley.play_gesture(&"page_turn")` 按动作名触发——把"同一动作多个变体轮换"做成了数据配置而非手写随机逻辑，`play_gesture()` 返回选中的 `AudioStream`（未知/空手势返回 null），可直接接事件系统。
2. 三个播放规则都有明确语义：单 take 手势可每次点击都重触发；每手势独立历史（不连续重复同一 take）；重复引用同一 stream 算同一 take；**voice pool 有上限，满了复用最旧 player**——正是一次性音效（点击/拾取/金币）最常见的三件套需求，代码量很小。
3. **headless 测试范式与团队 CI 完全对口**：`godot --headless --path . --import` + `godot --headless --path . --script res://tests/smoke.gd`，测试加载 6 个 WAV、触发垫与键盘控制、检查 shuffle 历史/缺失流/voice 上限——团队 runner（无 GPU、有 godot 4.7.2）可直接照抄进 settle_gate/experiment 流水线。
4. 音频资产许可分层清楚：代码 MIT、演示 WAV 单独许可（可商用嵌入、禁独立再分发）+ 全程披露 AI 辅助与程序化合成来源——团队若自建 SFX 库可参照这种"代码/音频分开授权 + 来源披露"的结构。
5. 落地路径：不建议直接引完整插件（小而新、0 star），但可把其 gesture/takes/voice-pool 数据结构与播放规则移植进自己的 AudioStreamPlayer 封装；演示 WAV 仅 6 条、license 允许商用嵌入，可作为临时占位音效，正式素材仍走自产或 CC0 库。

## 原文全文存档（逐字）

> 以下为 2026-12-04 curl 直取 raw README 逐字内容；页面框架（徽章、图片渲染）未存档。

# Pocket Counter for Godot

Play inventory and shop sounds by action name. Give an action two or more different audio streams and the player chooses a different stream on the next trigger. Rapid clicks can overlap. The voice pool reuses its oldest player when it reaches the limit.

![The Godot demo shows six playable shop sounds, with the Three coins button selected and its playback confirmed below the controls.](docs/preview.png)

## Try the sound shelf

Download the **demo ZIP** from the [latest release](https://github.com/VpitonAI/pocket-counter-godot/releases/latest), extract it, import `project.godot` and press **F5**. The example was tested with Godot 4.6.2.

| Key | Shop gesture |
| --- | --- |
| 1 | Set down a wooden tray |
| 2 | Turn a ledger page |
| 3 | Put down a potion vial |
| 4 | Count three coins |
| 5 | Open a canvas pouch |
| 6 | Confirm a sale |
| R | Play one of the six at random |

Each numbered pad plays one original take. **R** demonstrates the selection rule across all six sounds. The six WAV sources are stereo 48 kHz, 24-bit PCM. The complete *Pocket Counter — Inventory & Shop Foley* library has three takes for each of 24 gestures. [Hear the collection](https://pocket-counter.vincentpiton.workers.dev/)

## Use the player in a project

1. Unzip the **addon ZIP** from the release into your project root. You should have `res://addons/pocket_counter/pocket_counter_player.gd`.
2. In the scene tree, add a `PocketCounterPlayer` node. In its **Gestures** array, create a `PocketCounterGesture`, set its **Id** to `page_turn` and drag your audio streams into **Takes**. Use a distinct ID for each gesture.
3. Attach this script to a `Button` with the player as its child. Give the child the name `PocketCounterPlayer`.

```gdscript
extends Button

@onready var foley: PocketCounterPlayer = $PocketCounterPlayer

func _ready() -> void:
    pressed.connect(_turn_page)

func _turn_page() -> void:
    foley.play_gesture(&"page_turn")
```

`play_gesture()` returns the selected `AudioStream`, or `null` for an unknown or empty gesture. A one-take gesture can retrigger on every click. Each gesture keeps its own history, and duplicate references to a stream count as one take. Set **Bus** to an audio bus in your project and **Max Voices** to cap simultaneous playback. **Volume Db** sets the gain of newly triggered sounds. Call `stop_all()` to silence every active voice.

## Reproduce the check

```sh
godot --headless --path . --import
godot --headless --path . --script res://tests/smoke.gd
```

The included test loads the six WAVs, triggers the pads and keyboard controls, and checks shuffle history, missing streams and voice limits.

## Licenses and production

The GDScript and project documentation use the [MIT license](LICENSE). The author's six demo WAVs have a [separate commercial-use license](demo/audio/LICENSE.txt). You can embed them in commercial games and modify them. The license reserves standalone redistribution of the audio.

The code and sounds were created with AI assistance. The WAVs were synthesized procedurally for *Pocket Counter*. The sound shelf contains no third-party recordings.

---

本文档为研究用途的原文存档，版权归原方。
