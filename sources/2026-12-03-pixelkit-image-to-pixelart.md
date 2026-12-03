# 源文归档｜pixelkit：零依赖 TypeScript「调色板优先投票」图像转像素画库（OKLab 量化 + 逐格投票 + 清理）

## 元信息

- **原始URL**：https://github.com/TechByPixel/pixelkit
- **README 原文**：https://raw.githubusercontent.com/TechByPixel/pixelkit/HEAD/README.md（仓库根）+ https://raw.githubusercontent.com/TechByPixel/pixelkit/HEAD/packages/pixelkit/README.md（npm 子包，本文存档主体）
- **抓取日期**：2026-12-03（curl 直取 raw README 逐字；页面框架未存）
- **GitHub API 元数据**（2026-12-03 核查）：创建于 2026-12-02T03:44:49Z，最后 push 2026-12-02T06:42:21Z，stars 1，TypeScript，MIT，topics：color-quantization / dithering / gamedev / image-processing / image-to-pixel-art / oklab / palette / pixel-art / pixelate / pixelization / sprite / typescript / zero-dependency；npm 包 `@techbypixel/pixelkit` 0.1.0
- **License**：MIT
- **类型**：开源库 / 美术管线工具（高细节图 → 像素画 sprite 转换，浏览器/Node 双端）
- **关联条目**：daily/2026-12-03.md 条目 23；详尽版 daily/details/2026-12-03-academic-art-audio.md
- **窗口口径**：仓库创建 2026-12-02T03:44:49Z（北京时间 11:44），在 12-02 晨扫后的本日窗口内
- **收录边界**：仅实测 AI 生成角色/武器图，扁平矢量/照片/3D 渲染未测；尚无动画支持（逐帧 + 共享 palette）；定位"干净初稿"不替代画师修脸眼；团队管线为 Aseprite + Godot，此库属"参考图/AI 产出 → 像素化"的入管线前环节。
- **存档目的**：防 link rot；README 全文逐字存档，其 OKLab 调色板优先 + 投票 + 清理的算法参数（analysisFactor/colours/cleanup/dither 基准数据）可直接指导团队做参考图转 sprite 的小样

## 借鉴要点

1. 算法路径五步：`frameSubject`（按 alpha 抠主体，linear light + premultiplied alpha 重采样到 analysisFactor× 输出尺寸，默认 8、范围 1–16）→ `quantizeOklab`（OKLab 直方图加权 k-means，确定性方差截断起步）→ `downsamplePaletteVote`（每输出像素取所在 cell 的投票胜者，格心样本权重更高，覆盖率 ≥1/2 才可见）→ `cleanupPixels`（≤8 轮迭代至不动点）→ 可选 1px 外描边。全程无随机数，同输入同引擎逐字节复现。
2. 基准数据（9 条管线同图对比，脚本在 `apps/benchmark`）：单色 cell 类（nearest / k-centroid / voting+cleanup）保留源图明暗对比 92–102%，而 box 平均只有 73–83%（64–96px）；cleanup 是单步增益最大的一步——voting 管线的 1–2 像素碎簇像素占比从 41–64% 降到 5–24%。
3. 直接可用的参数结论：`convert(image, { height: 128, colours: 32 })`；height 5–1024（含四周 2px 透明边）；实测 **24–32 色足够 128px 角色，48/64 无可见增益**（肖像要多些）；`analysisFactor: 4` 比 8 快 1.2–1.8× 观感几乎一致；dither 用 bayer-4/8 可保持动画帧间稳定；cleanup.contrast 提到 0.2 更干净、调低保留纹理。
4. 动画帧一致性官方方案：尚无动画支持 → 用 `frameSubject + quantizeOklab + paletteToHex` 从首帧建一次共享调色板，之后每帧 `convert(..., { palette: shared })`（palette 索引 i 即颜色 i，含顺序与重复）——这套"先定量调色板再逐帧映射"对团队的 Aseprite 逐帧工作流同样适用。
5. CPU/内存口径：约 16 B/源像素（4092² 图约 +270 MB，与输出尺寸无关），超大图先缩小再转——符合团队高内存守则；纯 CPU 计算、零运行时依赖、Node 18+/浏览器/Worker 皆可，CI 里也能跑。已知边界：alpha 只出 0/255；细于约半个输出像素的线会投票失败而消失；ESM-only、类型声明需 TS 5.7+。

## 原文全文存档（逐字）

> 以下为 2026-12-03 curl 直取 raw README（packages/pixelkit 子包）逐字内容；仓库根 README 与页面框架未存档。

# @techbypixel/pixelkit

Turn a high-detail picture (concept art, an AI-generated character, a render) into a clean pixel-art sprite, in the browser or in Node.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)
![TypeScript](https://img.shields.io/badge/types-included-blue.svg)
![Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)

Most "pixelate" filters shrink the picture by averaging colours, then reduce the palette. The result is a blurry, washed-out small image. PixelKit picks the palette first, at high resolution, and lets every output pixel **vote** for one palette colour. Nothing is averaged after that, so edges stay crisp, shading keeps its contrast, and every pixel is a palette colour. A cleanup pass then removes the lone pixels and tiny specks that make a sprite look noisy.

- **One call:** `convert(image, { height: 128 })`.
- **Exact constraints:** the requested height, at most the requested number of colours (plus the outline colour if you ask for one), alpha only 0 or 255.
- **Deterministic:** no random numbers; the same input and options give the same pixels on the same JavaScript engine.
- **Local:** pure TypeScript, no DOM, no dependencies, no network. Works in a page, a Web Worker or Node.
- **Composable:** the steps `convert()` is made of are exported too.

What it is not: PixelKit gives you a clean first draft at game resolution. It does not replace a pixel artist. Faces, eyes and very fine ornament usually still need a few pixels placed by hand.

## Install

```bash
npm install @techbypixel/pixelkit
```

The package is ESM only and ships its TypeScript declarations, which need TypeScript 5.7 or later.

## Quick start

### In the browser

```ts
import { convert } from "@techbypixel/pixelkit";

const bitmap = await createImageBitmap(file);
const canvas = new OffscreenCanvas(bitmap.width, bitmap.height);
const context = canvas.getContext("2d")!;
context.drawImage(bitmap, 0, 0);
const source = context.getImageData(0, 0, bitmap.width, bitmap.height);

const { image, palette, metrics } = convert(source, { height: 128, colours: 32 });

const sprite = new OffscreenCanvas(image.width, image.height);
sprite.getContext("2d")!.putImageData(new ImageData(image.data, image.width, image.height), 0, 0);
```

Run it in a Web Worker for large pictures so the page stays responsive. Show the sprite with `image-rendering: pixelated` when you enlarge it. A canvas stores colours premultiplied by alpha, so semi-transparent edge pixels can come back from `getImageData` a few levels off; fully opaque pixels are exact.

### In Node

PixelKit works on raw RGBA bytes, so use any PNG decoder. With [`fast-png`](https://github.com/image-js/fast-png):

```ts
import { readFileSync, writeFileSync } from "node:fs";
import { decode, encode } from "fast-png";
import { convert } from "@techbypixel/pixelkit";

const png = decode(readFileSync("hero.png")); // expects an 8-bit RGBA PNG
const { image } = convert({ width: png.width, height: png.height, data: png.data as Uint8Array }, { height: 96 });
writeFileSync("hero-96px.png", encode({ width: image.width, height: image.height, data: new Uint8Array(image.data.buffer), channels: 4, depth: 8 }));
```

## Options

| Option | Default | Meaning |
|---|---|---|
| `height` | required | Height of the output frame in pixels, 5–1024, including a transparent 2-pixel margin on every side. The width follows the subject's proportions. |
| `colours` | `32` | Colours of the palette built from the picture: 2–256, or 2–255 with an outline. |
| `palette` | — | A fixed palette of `"#rrggbb"` colours to map onto instead; `colours` is then ignored. It is kept exactly as given, order and duplicates included, so palette index *i* is your colour *i*. |
| `analysisFactor` | `8` | Source pixels sampled per output pixel side, 1–16. Lowered automatically when the source is smaller. `4` was 1.2–1.8× faster in our measurements and looks almost the same. |
| `cleanup` | `{ contrast: 0.15, maxClusterSize: 2 }` | See [Cleanup](#cleanup). `true` uses the defaults, `false` turns it off. `contrast` 0–1, `maxClusterSize` 1–64. |
| `dither` | `"none"` | `"bayer-4"` or `"bayer-8"`: a cell split between two colours alternates between them in an ordered pattern. Stable across animation frames. |
| `ditherStrength` | `1` | 0–1. At 1 a cell alternates in proportion to the second colour's share of the votes. |
| `outline` | `false` | `{ colour: "#1a1626" }` draws a 1-pixel outline around the subject. The colour is added at the end of the palette unless the palette already has it. |

Invalid options throw a `TypeError` or `RangeError` that names the option and the value, and so do unknown option names: `colors: 8` fails with *Did you mean "colours"?*. A frame wider or taller than 1024 px (`MAX_FRAME_SIDE`) throws a `RangeError` before any work is done; a very wide subject at a large height can reach that limit on width alone.

### Cleanup

Cleanup works on the palette indices after the vote and repeats until nothing changes, at most 8 passes:

1. Opaque specks detached from the main subject are removed when they are smaller than 6 pixels or than 0.4% of the largest piece, whichever is larger. This step ignores contrast.
2. A pixel with no neighbour of its own colour, and at least 5 opaque neighbours, takes the commonest neighbouring colour when the two are closer than `contrast` (OKLab distance). A lone pixel that contrasts more, such as an eye glint, is kept, and so are pixels on the silhouette's edge, which have fewer opaque neighbours.
3. A cluster of up to `maxClusterSize` pixels, touching at least 3 pixels of other colours, joins the closest of them when it is closer than 0.8 × `contrast`.

## Result

```ts
interface ConvertResult {
  image: Raster;            // { width, height, data: Uint8ClampedArray } RGBA, alpha 0 or 255
  indexed: IndexedImage;    // the same sprite as palette indices (-1 = transparent) plus the palette
  palette: string[];        // "#rrggbb": dark to light when built, as given when you passed one; a new outline colour comes last
  analysisFactor: number;   // the factor actually used
  metrics: QualityMetrics;  // colours, opaquePixels, semiTransparent, orphanPct, tinyClusterPct, clustersPer1000
}
```

The metrics count how fragmented the sprite is. They are not a quality score: a flat blob with no detail scores perfectly. Look at the image.

## Tips

- **Pick the size for the detail.** A detail smaller than about one and a half output pixels cannot survive any conversion. If a 64 px result looks noisy, the picture has more ornament than 64 px can hold: try 96 or 128, or simplify the source.
- **24–32 colours** were enough for a detailed 128 px character in our tests; 48 and 64 added nothing visible. Portraits benefit from more.
- **Raise `cleanup.contrast`** (for example to 0.2) for flatter, cleaner areas; lower it to keep more texture.
- **An outline** makes a sprite stand out from busy backgrounds.
- **Same palette for many sprites:** build it once and pass it to every call (see below).

## Building blocks

`convert()` runs these steps in order. They are exported for callers who want to run them separately. Unlike `convert()`, they do not check their arguments.

| Function | Step |
|---|---|
| `frameSubject(image, { targetHeight, analysisFactor })` | Crops to the visible subject and resamples it to `analysisFactor` × the output size, in linear light with premultiplied alpha. |
| `quantizeOklab(raster, colours)` | Builds a palette by weighted k-means over a colour histogram in OKLab, started from a deterministic variance cut. |
| `downsamplePaletteVote(grid, palette, options)` | Each output pixel takes the palette colour that wins a vote of the pixels in its cell, weighted towards the cell centre. |
| `cleanupPixels(indexed, { contrast, maxClusterSize })` | The [cleanup](#cleanup) pass. |
| `addOuterOutline(indexed, "#rrggbb")` | Adds a 1-pixel outline. |
| `renderIndexed(indexed)`, `measureQuality(raster)` | Turns indices back into RGBA; counts colours and fragments. |

Colour helpers are exported as well: `srgbToOklab`, `oklabToSrgb`, `srgbToLinear`, `paletteFromRgb`, `paletteToHex`, `parseHex`, `nearestLab` and others.

One palette for a set of sprites, built from the first one:

```ts
import { convert, paletteToHex, quantizeOklab, frameSubject } from "@techbypixel/pixelkit";

const framed = frameSubject(heroFront, { targetHeight: 128, analysisFactor: 8 });
const shared = paletteToHex(quantizeOklab(framed.analysis, 32));
const sprites = [heroFront, heroBack, heroSide].map((picture) => convert(picture, { height: 128, palette: shared }));
```

## How it works

1. **Frame.** The subject is cut out by its alpha channel and resampled to `analysisFactor` times the output size, so each output pixel owns a square cell of source samples.
2. **Palette.** Colours are clustered in OKLab, a colour space where equal distances look roughly equally different, on a histogram of the framed subject.
3. **Vote.** Every analysis sample is matched to its nearest palette colour. Each output pixel takes the colour with the most votes in its cell; samples near the cell centre count more. A cell is visible when at least half of it is covered.
4. **Cleanup.** Low-contrast specks, lone pixels and tiny clusters are absorbed by their surroundings (see [Cleanup](#cleanup)).
5. **Outline** (optional).

These choices come from a benchmark of nine pipelines on the same pictures: nearest neighbour, channel median, box averages in sRGB and linear light, detail-weighted averaging (DPID), k-centroid, a contrast-based pick with outline expansion, and two voting variants. With cleanup on, nearest neighbour, k-centroid and voting, which choose one colour per cell, kept 92–102% of the source's light-dark contrast, while plain box averaging kept 73–83% at 64–96 px. Cleanup made the largest difference of any single step: it brought the share of pixels in clusters of one or two from 41–64% down to 5–24% for voting. The [benchmark page and scripts](https://github.com/TechByPixel/pixelkit/tree/main/apps/benchmark) are in the PixelKit repository.

## Limits

- Tested so far on detailed AI-generated character and weapon art. Other styles (flat vector art, photographs, 3D renders) have not been measured yet.
- A line thinner than about half an output pixel can lose the vote and disappear.
- Memory grows with the source picture: about 16 bytes per pixel of the subject's bounding box while framing, so a 4096 × 4096 picture needs roughly 270 MB extra whatever the output size. Scale very large pictures down before converting.
- No animation support yet: convert frames one by one with a shared `palette` to keep colours consistent.
- Results are reproducible byte for byte from the same decoded RGBA bytes on the same JavaScript engine. Bit-identical results across browser engines have not been tested yet, and different image decoders can give slightly different bytes for semi-transparent pixels of the same file.

## Compatibility

ES2022 JavaScript modules that use no DOM or Node APIs, so they run in modern browsers, Web Workers and Node.js 18 or later. Tested on Node.js 24 and Chromium. The type declarations need TypeScript 5.7 or later.

## License

[MIT](./LICENSE) © TechByPixel

---

本文档为研究用途的原文存档，版权归原方。
