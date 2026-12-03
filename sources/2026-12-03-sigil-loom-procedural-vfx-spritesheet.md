# 源文归档｜sigil-loom：6 种 seedable 2D 法术特效程序化生成（浏览器离线 Canvas 2D，导出 Godot 4 / Aseprite / Phaser / PNG 序列）

## 元信息

- **原始URL**：https://github.com/sar1241/sigil-loom
- **README 原文**：https://raw.githubusercontent.com/sar1241/sigil-loom/HEAD/README.md
- **抓取日期**：2026-12-03（curl 直取 raw README 逐字；页面框架未存）
- **GitHub API 元数据**（2026-12-03 核查）：创建于 2026-12-02T23:52:38Z，最后 push 2026-12-03T00:14:39Z，stars 0，JavaScript，MIT，topics：aseprite / canvas2d / game-assets / game-development / godot / magic / phaser / procedural-generation / sprite-sheet / unity / visual-effects
- **License**：MIT（README 明确：**生成的法术美术可用于个人与商业项目**）
- **类型**：开源仓库 / 美术管线工具（程序化 VFX 帧生成工作台，GitHub Pages 在线版 https://sar1241.github.io/sigil-loom/）
- **关联条目**：daily/2026-12-03.md 条目 24；详尽版 daily/details/2026-12-03-academic-art-audio.md
- **窗口口径**：仓库创建 2026-12-02T23:52:38Z（北京时间 12-03 07:52），在本日窗口内
- **收录边界**：仅 6 种预设法术类型（orrery/cinder/glacier/tempest/bloom/rift），自定义需改 spells.js；程序化几何风格与手绘像素特效有风格差；浏览器 Canvas 2D 渲染（CPU-friendly，但无头导出路径 README 未写明，需自验）。
- **存档目的**：防 link rot；README 全文逐字存档，供"缺 VFX 美术的 2D 像素小队零成本产出法术特效帧 + recipe.json 参数化复现"参考

## 借鉴要点

1. 形态：纯前端离线工作台（Canvas 2D，仓库解压直接开 index.html 即用），6 种 seedable 法术特效；Remix 换 seed、自选 ink 颜色；Loop（循环）与 One-shot（起止均在透明帧的施法动作）两种模式；帧数/帧率/瓦片尺寸自选。
2. 导出直连团队引擎：**Godot 4 = PNG + .tscn（内含 AnimatedSprite2D，PNG 与 .tscn 同目录、拖进 2D 关卡即播）**；另有 Unity（.aseprite 走 2D Aseprite Importer）、Phaser 3（atlas JSON + .phaser.json）、PNG 序列（Paper 2D 等）、通用 sprite sheet（atlas JSON 记录每帧左上坐标/尺寸/毫秒时长，先行后列）。
3. 参数化资产而非一次性出图：每次导出 ZIP 都带 `recipe.json`，可用 Open recipe 复开继续调——"配方文件 + 可重放"正是团队「实验先行、沉淀收敛」想要的资产形态；运行时 API `SigilLoom.recipe({spell, seed, ink})` + `SigilLoom.draw(ctx, bloom, time/2000, size)`，phase 每 +1 完成一圈，可直接嵌进网页或自建工具。
4. 许可友好且罕见地覆盖**生成物**：MIT，生成法术美术可商用——对没有 VFX 画师的 2D 像素小队，这是零成本、无授权风险的法术特效帧来源；纯 Canvas 2D 无 GPU 依赖，符合 CPU-only 约束。
5. 与团队管线衔接的注意点：通用 sprite sheet 的 atlas JSON 是自定义格式，进 Godot 时直接用 Godot 4 导出（.tscn）最省事；要进 Aseprite 二改的话走 Unity 的 .aseprite 导出格式；风格偏简洁几何法术，若团队是手绘像素特效风，可只取其"seed + recipe 可复现"的思路。

## 原文全文存档（逐字）

> 以下为 2026-12-03 curl 直取 raw README 逐字内容；页面框架未存档。

# Sigil Loom

Make animated 2D spell effects in your browser. Pick a spell, tune its colors and seed, then export transparent frames for your game. The workbench runs offline and uses the browser's Canvas 2D API.

**[Open the spell workbench](https://sar1241.github.io/sigil-loom/)**

## Make your first spell

1. Open the workbench, or download the repository, extract it, and open `index.html` in your browser.
2. Select **Astral Orrery** for orbiting rings, **Cinder Vortex** for a fire spiral, or one of the four other spells. Use **Remix** to try another seed.
3. Select **Loop** for a continuous effect or **One-shot** for a cast that starts and ends on a transparent frame. Scrub the timeline to inspect the motion.
4. Choose your frame count, frame rate and tile size. Select a format under **Export for** and click **Export spell**. Every ZIP includes a `recipe.json` you can reopen with **Open recipe**.

## Bring it into your game

| Target | How to use the export |
| --- | --- |
| Unity | Install **2D Aseprite Importer** in Package Manager and copy the `.aseprite` file into `Assets`. Select **Animated Sprite** import mode with **Animation Clips** and **Model Prefab** enabled. Drag the prefab into your scene. |
| Phaser 3 | In `preload()`, load the PNG and atlas JSON with `this.load.atlas()`, then load the `.phaser.json` with `this.load.animation()`. Open **Field guide** in the workbench for the exact keys and loader calls for your current spell. |
| Godot 4 | Keep the PNG beside its `.tscn` in the project. Drag the scene into a 2D level to play its `AnimatedSprite2D`. |
| Unreal Paper 2D and other image-sequence tools | Export **PNG sequence**. Import the numbered images in filename order and set the frame rate from `recipe.json`. In Paper 2D, create sprites from the textures and assemble them into a Flipbook. |
| Custom renderer | Export **Universal sprite sheet**. The atlas JSON gives each frame's top-left pixel coordinates, dimensions and duration in milliseconds. Frames run left to right, then top to bottom. |

## Draw a spell directly

Copy `spells.js` beside an HTML file with the following code to animate a Wisp Bloom. The final two arguments to `draw` are the phase in turns and the tile size in pixels. Advancing the phase by one completes a cycle.

```html
<canvas id="spell" width="192" height="192"></canvas>
<script src="spells.js"></script>
<script>
  const canvas = document.getElementById("spell");
  const ctx = canvas.getContext("2d");
  const bloom = SigilLoom.recipe({ spell: "bloom", seed: 1502, ink: "#66e5b4" });

  function paint(time) {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    SigilLoom.draw(ctx, bloom, time / 2000, canvas.width);
    requestAnimationFrame(paint);
  }
  requestAnimationFrame(paint);
</script>
```

Available spell IDs are `orrery`, `cinder`, `glacier`, `tempest`, `bloom` and `rift`. Use `SigilLoom.catalog` to read their display names and default palettes.

## License

Sigil Loom is MIT-licensed. You can use the generated spell artwork in personal and commercial projects. [MIT license](LICENSE)

---

本文档为研究用途的原文存档，版权归原方。
