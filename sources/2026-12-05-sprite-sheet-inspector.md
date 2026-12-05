# 源文归档｜sprite-sheet-inspector：100% 离线的 sprite 表 QA + Godot .tres 导出扩展（窗内新建）

## 元信息

- **原始URL**：https://github.com/spriteai-org/sprite-sheet-inspector
- **抓取日期**：2026-12-05（curl 直取 raw README 逐字 + GitHub core API 元数据，无鉴权公开端点）
- **GitHub API 元数据**（仓库类必填，2026-12-05 核查）：创建于 2026-12-04T05:28:07Z，最后 push 2026-12-04T05:28:22Z（创建与 push 同分钟，首日发布），stars 0，JavaScript，MIT，topics：aseprite, chrome-extension, fnf, gamedev-tools, gif-exporter, godot4, pixel-art, sparrow-xml, sprite-sheet, sprite-slicer
- **License**：MIT（字体 Geist/Geist Mono/Pixelify Sans 为 OFL，gifenc 依赖 MIT，随仓库分发）
- **类型**：开源仓库 / Chrome Side Panel 扩展（100% 本地运行）
- **关联条目**：daily/2026-12-05.md 条目 22；详尽版 daily/details/2026-12-05-academic-art-audio.md
- **窗口口径**：2026-12-04T05:28Z 创建，全活动在严格窗口内，新建即锚点
- **收录边界**：stars 0、发布首日仓库，成熟度与维护意愿未知；Chrome Web Store 上架链接（扩展 ID hhcfpjadcakdminnbaaddcnbbaeildjp）未核验；导出格式清单以 README 自述为准未实测；姊妹项目 spriteai-unity-importer（C#，无 license 字段）不随本条收录
- **存档目的**：防 link rot；团队 sprite 动画 QA（脚步基线抖动、白边光晕）与「裁切→直接出 Godot 4 SpriteFrames .tres」的离线工具链补位，且零上传特性契合「未发布素材不外传」红线

## 借鉴要点

1. 脚步基线抖动检测（Baseline guide）是本工具的核心差异化：逐帧检查角色脚底是否相对基线垂直漂移，点击坏帧从循环中剔除后再导出——手绘或 AI 生成的行走/攻击动画最常见的错帧问题有了具体机器辅助检查，而不是靠肉眼逐帧盯。
2. 导出面直通团队管线：**Godot 4 `SpriteFrames`（.tres）** / TexturePacker JSON / Aseprite JSON（frameTags）/ Sparrow XML（FNF/HaxeFlixel，含 trimmed 与 rotated subtextures）/ 透明循环 GIF / 编号 PNG zip / 整表 PNG；且导出尊重实时循环编辑（剔除帧、Reverse、Ping-Pong）。.tres 可直接进 Godot 4.7.2。
3. 隐私架构干净：零服务器上传、零登录、零分析、**不申请任何 host 权限**；CORS 受限时给一步到位的粘贴/拖放引导而不是扩权限——处理未发布素材可放心，符合团队资产红线。
4. 洋红预览背景一键切换（棋盘/暗/亮/洋红）查白边光晕（halo/fringe）——AI 出图去底后的边缘污染检查手段，配合 Pixel Refiner 的去底流程成对使用。
5. 快速 QA 预设：4 向/8 向、像素条带、32×32/48×48 RPG Maker 网格一键套用，最近邻 1×/2×/4× 缩放——多方向角色表的网格校验成本降到秒级。

## 原文全文存档（逐字）

> 以下为 2026-12-05 抓取的 README 逐字文本（raw.githubusercontent 直取），正文未作任何改写。

# Sprite Sheet Inspector (`sprite-sheet-inspector`)

A free, **100% offline Chrome Side Panel extension** for slicing sprite sheets, checking **foot-baseline animation jitter**, unpacking animated GIFs locally, and exporting **transparent GIF**, **numbered PNG frames (`.zip`)**, **Friday Night Funkin' / HaxeFlixel Sparrow XML**, **TexturePacker / Aseprite Atlas JSON**, and **Godot 4 `SpriteFrames` (`.tres`)**—with **zero server uploads, zero login, zero analytics, and zero website host permissions**.

- **Chrome Web Store:** [Install SpriteAI.io Sprite Sheet Inspector](https://chromewebstore.google.com/detail/hhcfpjadcakdminnbaaddcnbbaeildjp)
- **Browser tools (no extension needed):** [Sprite Sheet Slicer](https://spriteai.io/sprite-sheet-slicer) · [GIF to Sprite Sheet](https://spriteai.io/gif-to-sprite) · [Video to Sprite Sheet](https://spriteai.io/video-to-sprite-sheet) · [Pixel Art Editor](https://spriteai.io/pixel-editor)

Maintained by **[SpriteAI.io](https://spriteai.io)** (independent from `sprite-ai.art` and `spriteai.art`).

---

## Problems This Extension Solves Offline

| Developer Pain Point | How Sprite Sheet Inspector Handles It Locally |
| --- | --- |
| **Attack / walk animation foot jitter** | Built-in **Baseline guide** flags every frame whose feet drift vertically up or down; click any bad frame to drop it from the loop before exporting |
| **Friday Night Funkin' (FNF) Sparrow XML slicing & export** | Reads and exports **Sparrow XML** (including trimmed and rotated subtextures) with instant animation playback |
| **Unpacking GIFs or uneven sprite atlases without uploading** | Drag, paste (`Ctrl/⌘+V`), or right-click PNG, WebP, JPG, animated GIF/WebP, TexturePacker JSON, Aseprite JSON (`frameTags`), or Sparrow XML—100% on-device |
| **Quick RPG Maker & multi-direction QA** | One-click presets for 4-direction, 8-direction, pixel strips, and `32×32` / `48×48` RPG Maker grids with crisp 1×/2×/4× nearest-neighbor zoom |
| **Checking white halos / fringes** | Switch instantly between checkerboard, dark, light, and magenta preview backgrounds |

---

## Offline Export Formats

Every export respects your live loop edits (dropped frames, Reverse, and Ping-Pong):

- **Transparent looping GIF**
- **Numbered PNG frames (`.zip`)**
- **Godot 4 `SpriteFrames` (`.tres`)**
- **Sparrow XML** (Friday Night Funkin' / HaxeFlixel)
- **Atlas JSON** (TexturePacker / Phaser, with Aseprite-style `frameTags`)
- **Full sprite sheet as PNG**

---

## Privacy & Minimal Permissions

| Permission | Purpose | Uploads / Tracking |
| --- | --- | --- |
| `sidePanel` | Displays the inspector inside Chrome's native side panel | None |
| `contextMenus` | Adds one image right-click entry: *"Inspect Sprite Sheet (SpriteAI.io)"* | None |
| `storage` | Passes the clicked image URL in session memory and saves local UI preferences (FPS, zoom, grid) | None |
| `host_permissions` | **Not requested** (no `<all_urls>`, no `activeTab`, no content scripts) | None |

If a website blocks cross-origin pixel reads (CORS), the panel shows one-step paste (`Ctrl/⌘+V`) or drag-and-drop instructions instead of requesting intrusive host permissions.

---

## Build & Load Unpacked Locally

Requires **Node.js 20+**.

```bash
# Run unit tests & package integrity checks
npm test
npm run check
```

1. Open `chrome://extensions/` and enable **Developer mode**.
2. Click **Load unpacked** and choose the `src/` directory in this repository.
3. Click the **SpriteAI.io** toolbar icon and click **"Try a sample"** (includes pixel strip, FNF Sparrow XML atlas, and loose sprites).

---

## FAQ

**How do I check why my 6-frame attack animation jitters vertically before importing into Godot or Unity?**  
Drop the sheet into the side panel, toggle the **Baseline** guide on, step frame-by-frame with `←` and `→`, spot frames shifted up/down relative to the baseline, exclude broken frames, and export clean PNG frames or `.tres`.

**Can I convert an animated GIF or local MP4 clip to a sprite sheet without uploading it to any server?**  
Yes—drop an animated GIF directly into this extension, or use our free local browser tools at [spriteai.io/gif-to-sprite](https://spriteai.io/gif-to-sprite) and [spriteai.io/video-to-sprite-sheet](https://spriteai.io/video-to-sprite-sheet). Both process frames locally in your browser.

**Does this extension generate AI sprites?**  
No. This extension is strictly an offline inspector, slicer, and exporter. For web-based sprite generation and engine exports, see [spriteai.io](https://spriteai.io).

---

## Related Links

- [SpriteAI.io Browser Sprite Sheet Slicer](https://spriteai.io/sprite-sheet-slicer)
- [SpriteAI Unity Importer (`.unitypackage`)](https://github.com/spriteai-org/spriteai-unity-importer)

---

## License

Extension source code is released under the [MIT License](LICENSE). Bundled fonts (`Geist`, `Geist Mono`, `Pixelify Sans`) retain their OFL licenses in `src/fonts/`, and `gifenc` retains its MIT license in `src/vendor/gifenc/LICENSE.md`.

