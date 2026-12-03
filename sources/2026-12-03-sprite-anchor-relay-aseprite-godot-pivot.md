# 源文归档｜sprite-anchor-relay：Aseprite 逐帧 trim/pivot 台账 → 固定 origin 的 Godot SpriteFrames（可逆交接）

## 元信息

- **原始URL**：https://github.com/Master-626/sprite-anchor-relay
- **README 原文**：https://raw.githubusercontent.com/Master-626/sprite-anchor-relay/HEAD/README.md
- **抓取日期**：2026-12-03（curl 直取 raw README 逐字；页面框架、图片未存）
- **GitHub API 元数据**（2026-12-03 核查）：创建于 2026-12-02T11:49:24Z，最后 push 2026-12-02T11:50:20Z，stars 0，Python，MIT，topics：2d-animation / aseprite / game-development / godot / pixel-art / sprite-animation / spritesheet / tools
- **License**：MIT（覆盖代码与原创像素画；不含任何外部游戏素材）
- **类型**：开源仓库 / 美术管线工具（Aseprite JSON Array → Godot SpriteFrames 的锚点复查工作站 + CLI）
- **关联条目**：daily/2026-12-03.md 条目 3；详尽版 daily/details/2026-12-03-open-toolchain.md（本仓库曾另有一份重复归档 sources/2026-12-03-sprite-anchor-relay.md，因内容与本档重合，已于 2026-12-03 移入 deprecated/ 存档，不再保留双份）
- **窗口口径**：仓库创建 2026-12-02T11:49:24Z（北京时间 19:49），在 12-02 晨扫后的本日窗口内
- **收录边界**：输入限定单 sheet、未旋转未缩放的 Aseprite JSON Array + 8-bit RGBA PNG、命名 loop tag、整数 pivot；不做 .aseprite 解析/图层合成/图集重排/运行时插件；恢复不重建分层 .aseprite。 Godot 实测版本 4.5.1（团队 4.7.2 需自行冒烟）。
- **存档目的**：防 link rot；README 全文逐字存档，供「Aseprite 导出 → Godot 动画 origin 漂移（脚底滑动）」这一具体管线痛点的方法参考

## 借鉴要点

1. 解决的痛点非常具体：Aseprite 逐帧 trim 后各帧 origin 不同，Godot 换动画状态时"落地的脚"会滑动（对应 godotengine/godot-proposals#665）。工作流 = 逐帧检查 trim/pivot → 选定保持不动的锚点（demo 选 foot）→ 输出**固定 origin、无脚本**的 SpriteFrames + 未改动的源图对。
2. 双形态交付：GUI 工作站 ZIP（Python 3.12 venv + `serve.py` → `http://127.0.0.1:8767/studio/`，本地 loopback 处理、不上传公网）+ 无浏览器 CLI `relay.py review/build/restore`；build 会把整个 review 对照**原始输入字节**复查，输入或选择任一变化都要求重新 review——把"人工确认坐标映射"做成了管线步骤而非口头约定。
3. 实测基准（Lantern Courier demo，6 姿势 trim origin 各异）：foot 锚定输出 41×49 帧、统一锚点 (17,48)；depart 序列取源帧 5,4,3、持续 210/145/95 ms；已知正确答案独立放在 oracle.json；坐标台账支持逐帧手工修正，如 `{"3":[31,51]}`（未裁剪源画布坐标）。
4. 可逆性设计：Recover 输出与源字节完全一致的 JSON + PNG（不尝试从扁平导出重建分层 .aseprite）——"源图永不改动、产物可再生"正好符合团队「正式资产不覆盖、大资产走 MinIO」的纪律。
5. 对团队的落地路径：Aseprite（自编译版）导出 JSON Array + PNG 后直接进 review→build；Godot 侧注意导出的 sprite 是**非居中放置**，若换成 centered sprite 只替换 SpriteFrames 资源会丢掉锚点关系；与 Aseprite Wizard / TexturePacker 定位互补（那边管导入与打包，这边管跨状态锚点复查）。

## 原文全文存档（逐字）

> 以下为 2026-12-03 curl 直取 raw README 逐字内容；页面框架（徽章、图片渲染）未存档。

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

本文档为研究用途的原文存档，版权归原方。
