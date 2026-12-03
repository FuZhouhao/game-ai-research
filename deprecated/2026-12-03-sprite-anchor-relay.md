# 源文归档｜sprite-anchor-relay — Aseprite→Godot 动画状态切换时保持支撑脚不动的锚点工作台（0★ 新仓库）

- **标题**：sprite-anchor-relay
- **原始 URL**：https://github.com/Master-626/sprite-anchor-relay
- **抓取日期**：2026-12-03
- **类型**：GitHub 仓库（Python，MIT，0★，12-02 创建）
- **存档目的**：防源页失效（link rot），保留可复用细节
- **归档方式**：GitHub API 抓取 raw README 全文原样入档

## 借鉴要点
1. 打真实痛点：逐帧检视 Aseprite trim/pivot、选固定锚点，产出无脚本 Godot 工程，解决动画状态切换时角色支撑脚漂移。
2. 流程纪律可抄：坐标台账 + 手动校正 + 审批后导出 ZIP；build 对原始输入字节校验；无浏览器 CLI（relay.py review/build/restore，--overrides decisions.json 如 {"3":[31,51]}）。
3. 成熟度低（0★、v0.1.0、Godot 4.5.1、有中文 README）：思路值得借鉴，代码不宜直接生产使用。

## 原文全文存档

> 版权归原方所有，仅供团队内部研究使用。以下为 GitHub API 抓取的 README 原样（https://github.com/Master-626/sprite-anchor-relay，抓取 2026-12-03）。

# Sprite Anchor Relay

**Keep a character's planted foot still when a Godot animation changes state.** Inspect the trim and pivot of each Aseprite frame, choose what should stay fixed, and deliver a script-free Godot project plus the untouched source pair.

[中文](README.zh-CN.md) · [Home & recorded walkthrough](https://master-626.github.io/sprite-anchor-relay/) · [Download the workstation](https://github.com/Master-626/sprite-anchor-relay/releases) · [Geometry and limitations](docs/GUIDE.md)

![The actual registration desk with original Lantern Courier art](docs/media/cover.png)

## First handoff

1. Extract the **workstation** ZIP into an empty directory. With Python 3.12, create and activate a virtual environment; run `python -m pip install -r requirements.txt` then `python serve.py`.
2. Open **http://127.0.0.1:8767/studio/**. In the original Lantern Courier demo, register to **foot**. Compare the source and baked views; switch **idle → depart** and step through the reverse departure. The artwork is the same; its frame of reference changes. Selecting the other slice deliberately changes what is held still.
3. In **Coordinate ledger and manual corrections**, inspect the inherited slice key or enter a source-canvas coordinate for an individual frame. Approve the final mapping and export the project ZIP.
4. Unzip the project into a fresh directory. Import `project.godot` in Godot 4.5.1 and run the main scene. To put the animation in another scene, preserve the exported non-centered sprite placement relative to its parent. Changing only its SpriteFrames resource on a centered sprite discards that relationship.
5. For recovery, keep the original project ZIP and use **Recover the original sources**. The recovery ZIP contains the exact JSON and PNG bytes. This does not reconstruct an artist's layered .aseprite document from a flattened export.

## Repeat it without a browser

Start in the extracted workstation directory. Use fresh output names; the CLI does not overwrite.

```sh
python relay.py review --json examples/lantern-courier/courier.json --png examples/lantern-courier/courier.png --slice foot --out review.json
python relay.py build --json examples/lantern-courier/courier.json --png examples/lantern-courier/courier.png --review review.json --out playback.zip
python relay.py restore --project playback.zip --out recovered.zip
```

For explicit corrections, pass `--overrides decisions.json` to **review**; for example `{"3":[31,51]}` selects frame index 3 in the untrimmed source canvas. Build checks the whole review against the original input bytes. Review again after **any** input or choice changes.

## What to expect

The supplied six poses have different trim origins and durations. The foot review produces **41 × 49** output frames with the same anchor at **(17,48)**; departure uses source frames **5,4,3**, held for **210,145,95 ms**. The independent known answers are in [oracle.json](examples/lantern-courier/oracle.json). The [recorded interface](https://master-626.github.io/sprite-anchor-relay/media/walkthrough.mp4) is a coordinate review; the Godot verification independently opens the exported resources in the real engine.

**Read the two traces, not just the sprite.** The source trail joins the selected attachment point in playback order. In the registered view those coordinates collapse to one point; the changing scarf and lantern remain animated. Use Still mode, frame buttons or the scrubber to inspect a cut without motion.

![Native Godot Movie Maker frames from the generated scene, not the browser preview](docs/media/native-playback.png)

## Scope and provenance

Single-sheet, unrotated, unscaled Aseprite JSON Array + 8-bit RGBA PNG; named looping tags, integer pivots. No .aseprite parser, layer compositor, atlas repacker or runtime plug-in. This addresses [state-change jitter reported by a Godot developer](https://github.com/godotengine/godot-proposals/issues/665). For editor import or packing rather than a reviewable handoff, see [Aseprite Wizard](https://github.com/viniciusgerevini/godot-aseprite-wizard) or [TexturePacker](https://www.codeandweb.com/texturepacker/documentation/user-interface-overview). No affiliation.

[MIT](LICENSE) covers this project's code and original pixel art. No outside game sprites or stand-in screenshots. Pages shows a demonstration; local files are processed by the loopback workstation, not uploaded to the public site.

Development note: AI-assisted code and original procedural pixel artwork; the screenshots, pixel checks and recording come from the running product.

---

- **关联条目**：daily/2026-12-03.md 条目 3；详尽版 daily/details/2026-12-03-open-toolchain.md
