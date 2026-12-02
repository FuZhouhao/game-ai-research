# 源文归档｜iamnbutler/world-kit（俯视像素风模块化 3D 建筑套件：Blender 脚本→GLB+元数据）

## 一、元信息

- **原始 URL**：https://github.com/iamnbutler/world-kit
- **抓取日期**：2026-12-02
- **类型**：开源仓库（README 全文，经 GitHub API `Accept: application/vnd.github.raw+json` 逐字抓取）
- **关联条目**：2026-12-02 详尽情报条目 37（daily/details/2026-12-02-game-practices.md）
- **存档目的**：原文全文存档防 link rot；1,143 件套的俯视像素小镇套件（代码 MIT / 模型贴图 CC0），每件由 Python 构建脚本在 Blender 内生成 GLB 并携带 slot/hole/fits/attach/layer 等结构化元数据，供生成器或关卡编辑器程序化拼装——与本团队「Blender 无头导出→MinIO→Godot」管线同构，方法论价值高

## 二、借鉴要点

1. **一套写死相机与像素管线的数值规范**：正交相机、地平线上 32°、34 屏幕像素/世界单位、45° 整数步旋转（每件四向全完工）；低分辨率渲染 + 每材质独立五步色阶 ramp 量化；贴图 32 texels/单位、nearest、无 mipmap、只画明暗阶值不画最终色。
2. **GLB 元数据即拼装协议**：`slot`（frame/insert/roof/line_span/ground_tile…）、`hole`/`fits`（墙洞互配）、`open`（可连接侧）、`decor`/`attach`（挂点）、`layer`/`occludes`/`fade_box`（角色遮挡切割/淡出）、`slice`/`run`（端件+平铺中段填任意宽度）、`colourways`、`sway`/`loop`、`lights`——程序化生成城镇（`gen/` 按种子建围郭集市镇）全靠这套协议。
3. **字节级可复现构建**：强制 Blender 5.3.0 精确版本（其他版本改变所有 GLB 字节）；`make check` 全套件对照 CONVENTIONS 校验；`make preview` 在游戏相机 rig 上预览件表/单件/组合配方。
4. **原点与朝向约定**：墙件外脸朝 −Z；墙/线件原点在外脸底部中心、地面件在底心、屋顶在屋脊墙面顶平面、附件在其安装点、地面砖在顶面中心——引擎内免变换直接对拼。
5. **材质名 = 色阶名**（`wood`、`stone.001`…），贴图内含该 ramp 五个阶值，可直接按 ramp 重映射到自己的调色板——与像素画调色板工作流天然兼容。

## 三、原文全文存档

> 口径说明：**README 逐字全文**（GitHub API raw Markdown，2026-12-02 抓取）。

---

**【原文开始】**

# world-kit

world-kit is a modular 3D building kit for top-down pixel-art games: half-timbered houses, fences and walls, streets and ground, props, things fixed to buildings, landmarks and plants. Every piece is a small Python build script that runs in Blender and writes a GLB model with metadata, so a generator or a level editor can snap pieces together without a hand-written table. The pieces are drawn for one camera and one pixel pass, so a whole town built from them reads as one game.

![A town built from world-kit pieces](https://world-kit-media.nate.rip/readme/town.png)

[Browse every piece](https://world-kit.nate.rip).

## The look

- **Camera:** orthographic, 32° above the horizon, 34 screen pixels per world unit. It turns in 45° steps, so every piece is finished on all sides.
- **Pixel pass:** each frame is rendered at low resolution and every material is quantised onto its own five-step palette ramp.
- **Textures:** drawn as pixel art, 32 texels per unit, sampled nearest with no mipmaps. Drawings hold values (ramp steps 0–4), not final colours.
- **Scale:** a wall bay is 2.5 wide, a ground storey 3.30 tall, roofs 40°; the hero is about 2.4 tall.
- **Values:** large surfaces (roofs, walls, roads, grass) stay quiet; contrast and colour go at edges, openings and props.

## What's in the kit

| Family | Pieces | What |
|---|---|---|
| houses | 222 | Walls, openings, corners, storeys, roofs, chimneys, shop fronts, extensions, house styles |
| lines | 143 | Fences, low and dry-stone walls, hedges, the town wall: spans, posts, corners, ends, gates, towers |
| ground | 287 | Cobble, path and flag tiles, kerbs, edges, steps, aprons, fields and crops, banks, bridges, docks |
| props | 221 | Barrels, crates, sacks, carts, stalls, a well, street furniture, trade yards, animals, boats |
| attachments | 120 | Lanterns, signs, window boxes, awnings, downpipes, ivy, bunting, roof clutter |
| landmarks | 72 | Windmill, watermill, chapel and church parts, towers, market hall, ruins, ships |
| vegetation | 78 | Bushes, ferns, heather, tufts, reeds, rocks, heaps, logs, tub trees, tall pines |

1,143 pieces in all. More trees are being rebuilt and will join vegetation.

## Quick start

### A. Use the models

The models are already built and committed; you need nothing else.
- `export/<family>/*.glb`: one GLB per piece.
- `export/<family>/kit.json`: each family's metadata.
- `make index` merges them into `export/kit.json`, the whole kit's index (generated, not committed). To pin a version, use `releases/kit-<version>.json`.

### B. Make a piece

You need **Blender 5.3.0 exactly** (other versions change every GLB's bytes), on your `PATH` as `blender` or passed as `BLENDER=…`, and **Python 3**. To preview, you also need [Bun](https://bun.sh).

```sh
make build FAMILY=props    # build one family, rebuild the index, run the check
make check                 # check the whole kit against CONVENTIONS
bun install                # once, for the preview
make preview               # open the rig at the game camera on a family sheet (FAMILY=…) or one piece (PIECE=…)
```

Then read [adding a piece](docs/guides/adding-a-piece.md).

### C. See how pieces compose

[Recipes](recipes/README.md) are common compositions built from kit pieces: a half-timbered house, a shop front, a terrace, a market corner, a fenced yard, a well square, a chapel, a bridge over a stream, a town gate and a few small scenes. Open one with `make preview SCENE=recipe:timber-house`, or browse them on the gallery's Recipes tab.

## Using the GLBs in your own engine

The GLBs work in any glTF loader (Godot, Unity, three.js and others).
- **Frame:** Y up, 1 unit = 1 world unit, no node transforms. Wall-like pieces face −Z (their outer face), with "left" and "right" as seen from outside.
- **Origins:** walls, lines and slices at the bottom centre of the outer face; ground-standing pieces at the bottom centre; inserts at the bottom centre of their hole; roofs on the ridge line at the wall-top plane; attachments at their mounting point; ground tiles at the centre of the top face.
- **Materials:** each is named after a palette ramp (`wood`, `stone`, `stone.001` …), and its texture holds that ramp's five steps. Use the drawn colours as they are, or map each ramp onto your own palette.
- **Filtering:** set textures to nearest, with no mipmaps, or the drawings blur.
- **Metadata** (`kit.json`, per piece; full list in [CONVENTIONS](CONVENTIONS.md#metadata-exportfamilykitjson-merged-into-exportkitjson)):
  - `slot`: what kind of part it is (`frame`, `insert`, `roof`, `line_span`, `ground_tile`, `prop_ground`, `prop_attached` …);
  - `size` [width, height], and `footprint` on loose pieces;
  - `hole` (the hole a wall piece has) or `fits` (the hole or piece it fills);
  - `open`: the sides that join a neighbour;
  - `decor`: decoration points, each a `name`, an `at` position and a `facing` vector, where other pieces attach;
  - `attach`: the points or places a piece may go;
  - `layer` (`ground`, `upper`, `roof`, `crown`, `whole`), `occludes` and `fade_box`, for cutting away or fading what hides a character;
  - `slice`, `slice_set`, `module`, `run`: spanning pieces built as ends and a tiling middle, to fill any width;
  - `colourways`: named recolourings, each a map from materials to ramps;
  - `sway` and `loop`: ambient motion (wind, birds, floating things) for your renderer to play;
  - `lights`: point lights on lamps and lanterns.

## Docs

- [CONVENTIONS.md](CONVENTIONS.md): every number and rule.
- [docs/](docs/README.md): design rationale, the style guide, camera and visibility, slices, trees, guides, and a prompt for AI coding assistants.
- [rig/README.md](rig/README.md): the preview renderer.

## Town generator

`gen/` builds a walled market town from a seed, using only kit pieces. See [docs/generator.md](docs/generator.md).

## Licence

| Paths | Licence |
|---|---|
| Code: `shared/`, `families/`, `rig/`, the `Makefile` and every other script | MIT ([LICENSE](LICENSE)) |
| Models, drawings and Blender files: `export/`, `textures/`, `blend/` | CC0 1.0 ([LICENSE-ASSETS](LICENSE-ASSETS)) |
| Images in `docs/` | CC0 1.0 ([LICENSE-ASSETS](LICENSE-ASSETS)) |

You can use the models in any project, commercial or not, with no credit required.

## Credits and contributing

- [CREDITS.md](CREDITS.md): tools, reference kits and inspiration.
- [CONTRIBUTING.md](CONTRIBUTING.md): how to add or change a piece and open a pull request.
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) and [SECURITY.md](SECURITY.md).

**【原文结束】**

---

本文档为研究用途的原文存档，版权归原方（代码 MIT；模型/画稿/文档图片 CC0 1.0）。
