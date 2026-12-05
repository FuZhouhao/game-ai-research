# 源文归档｜Pixel Refiner v1.1.3：AI 生成像素图的浏览器内清洁流水线（v1.1.3 窗内发布）

## 元信息

- **原始URL**：https://github.com/HappyOnigiri/PixelRefiner ；在线服务 https://pixel-refiner.app/
- **抓取日期**：2026-12-05（curl 直取 raw README 逐字 + GitHub core API / releases / commits 元数据，无鉴权公开端点）
- **GitHub API 元数据**（仓库类必填，2026-12-05 核查）：创建于 2026-02-09T04:19:55Z，最后 push 2026-12-05T01:10:09Z，stars 300，TypeScript，MIT，topics：ai-generated-art, anti-aliasing, background-removal, color-quantization, dithering, gamedev, image-processing, palette-converter, pixel-art, retro-gaming, sprite-editor, typescript, vite, web-worker
- **License**：MIT
- **类型**：开源仓库 / Web 工具（Vite + TS，浏览器内 Web Worker 处理；可自托管）
- **关联条目**：daily/2026-12-05.md 条目 21；详尽版 daily/details/2026-12-05-academic-art-audio.md
- **窗口口径**：**v1.1.3 发布于 2026-12-05T01:06:37Z（GitHub Releases published_at，窗内硬锚点）**；对应合并提交 347c671b（2026-12-05T01:06:23Z）。上一版 v1.1.2 为 2026-10-28。项目本体创建于 2026-02（窗外），本次以窗内版本发布为锚点收录
- **收录边界**：v1.1.3 的 release notes 正文未抓取，变更内容仅有「发布存在」的证据链（releases JSON + 提交信息 `release: v1.1.3`）；工具效果未实测；质量报告页（quality/latest）内容未存档
- **存档目的**：防 link rot；团队 AI 出图流入像素管线的第一站痛点（抗锯齿糊边/网格错位/不透明底）在此有完整自动化方案，且其「每次合并自动重发质量报告」的工程纪律是工具类项目样本

## 借鉴要点

1. 针对性极准的清洁流水线：去抗锯齿（糊边锐回干净像素）→ 智能网格检测（Auto/Hint/Force/Off 四模式 + turbo 快速预览；低置信时列出候选网格尺寸而非强猜）→ 背景去除（整图边界估计/角点取色/吸管/内部孔洞填充，容差可调）→ Oklab 色彩空间 + K-means 量化 → 抖动（Floyd-Steinberg/Bayer 2x2·4x4·8x8/Ordered）→ 描边（8 向圆角/4 向直角 + 任意描边色）→ x2–x32 放大导出/批量 ZIP。AI 出图→清洁→进 Godot 的整段流程现成。
2. 复古调色板内置：NES、Game Boy、SNES、PC-9801、MSX1、PICO-8 等——团队做风格收敛与色彩数约束时可直接对照，量化目标不必自建。
3. 工程纪律样本：`make report` 与基线对比；**每次合并 main 自动重新生成质量报告并发布**（每案例对固定目标图 + 上一 minor tag 的输出双基准，见 happyonigiri.github.io/PixelRefiner/quality/latest/）——图像处理工具「效果可回溯、版本间可对比」的做法值得抄。
4. 定位边界自觉：README 明确「只做自动转换与优化，不做逐像素手绘编辑」——与团队 Aseprite 手工精修流程是互补关系（自动清洁在前，手工修在最后 5%），不构成替代。
5. 接入方式：在线直接用；或 Node 24 + pnpm 自托管；重度使用点在批量化（批量上传/会话管理/ZIP 批量下载/统一缩放），Web Worker 保证 UI 不卡。

## 原文全文存档（逐字）

> 以下为 2026-12-05 抓取的 README 逐字文本（raw.githubusercontent 直取），正文未作任何改写。

# Pixel Refiner

[Japanese version](./README.ja.md) | [Simplified Chinese version](./README.zh-CN.md)

![Pixel Refiner Demo](.github/assets/demo.webp)

### 🚀 Try it now: <a href="https://pixel-refiner.app/" target="_blank">pixel-refiner.app</a>

**Pixel Refiner** is a web-based tool that cleans up pixel art — especially AI-generated pixel art — and turns it into high-quality assets and icons.
It removes anti-aliasing, auto-detects pixel grids, makes backgrounds transparent, and supports batch processing of multiple images — all running fast in the browser.

![License](https://img.shields.io/badge/license-MIT-blue)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue)
![Vite](https://img.shields.io/badge/Vite-5.0-646CFF)

## ✨ Features

AI-generated pixel art often comes with blurry edges (anti-aliasing artifacts), misaligned grids, and opaque backgrounds. Pixel Refiner fixes all of that.

- **Anti-aliasing removal** — Sharpens blurry edges back into clean, crisp pixels.
- **Intelligent Grid Detection** — Automatically detects the pixel grid size and resamples to the optimal resolution.
  - **Grid Candidate Selection** — Displays multiple candidates for the best grid size; manually select the one that fits perfectly.
  - **Flexible Modes** — Choose from **Auto**, **Hint (Pixel + Auto)**, **Force (Pixel only)**, or **Off (1:1)**.
  - **High-Resolution Support** — Enhanced accuracy for large images and complex pixel patterns.
  - **Fast estimation** — A turbo mode for quick previews, even on large images.
- **Smart background removal**:
  - **Auto mode (default)** — Estimates the background from the whole image border, covering gradients and light noise
  - Corner-color transparency (manual selection)
  - **Eyedropper tool** — Click to pick the exact background color
  - Adjustable tolerance
  - Interior hole filling (e.g. the inside of a donut shape)
  - Safe logical-pixel noise cleanup with Off, Light (Keep Details), Auto, and Strong modes
- **Color reduction & palette mapping**:
  - **Retro console palettes** — NES, Game Boy, SNES, PC-9801, MSX1, PICO-8, and more.
  - **Custom quantization** — High-quality color reduction using Oklab color space and K-means clustering.
  - **Dithering** — Supports Floyd-Steinberg, Bayer (2x2, 4x4, 8x8), and Ordered dithering.
- **Outline generation** — Automatically adds an outline (stroke) to the sprite.
  - **Styles** — Rounded (8-way) or Sharp (4-way).
  - **Custom color** — Choose any color for the outline.
- **Auto-centered settings** — Start with purpose-based controls for processing, detail, colors, background, dithering, and outline; technical controls remain available under Advanced Settings.
- **Purpose presets** — Choose Auto, Crisp Sprite, Keep Fine Details, Transparent Icon, Limited Colors, or Photo to Pixel, and save custom configurations for reuse.
- **Auto trim** — Strips transparent margins and crops to content bounds.
- **Forced resize** — Resizes to an exact pixel dimension you specify.
- **Scaled export** — Download at x2, x4, … up to x32 for use in game engines and other tools.
- **Multi-image processing**:
  - **Batch upload** — Drag and drop multiple files at once.
  - **Session management** — Manage multiple images, remove unwanted ones, or clear all.
  - **Batch download** — Process all images and download them as a single ZIP file.
  - **Batch scaling** — Apply a specific scale factor to all images in the ZIP export.
- **Non-blocking processing** — Heavy image processing runs in a Web Worker so the UI stays responsive.
- **Toast notifications** — Real-time feedback for actions like saving presets or completing downloads.

## 📖 Usage

1. Open the app (locally or on a deployed instance).
2. Drag & drop images onto the drop zone (or click to browse). Multiple images are supported.
3. Use the **"Images"** list to switch between uploaded images.
4. Hit **"Process"** (or enable **"Auto"**) to generate optimized pixel art sprites.
5. Start with a purpose preset or adjust **Processing**, **Detail**, **Colors**, **Background**, **Dithering**, **Outline**, and **Auto Trim**.
6. Open **Advanced Settings** only when you need exact grid, palette, tolerance, connectivity, or forced-size controls.
7. Check the detected image type, selected route, and confidence beside the result size. Alternative pixel sizes are listed below the result only when grid confidence is low.
8. Use the **"Compare"** view to check the difference between the original and processed image with a slider.
9. When you're happy with the result, click **"Download"** (use the ▼ dropdown to choose a scale factor).
10. For multiple images, use **"Download All (ZIP)"** to export all processed sprites at once.

## 🛠️ Development

Requires Node.js 24.x and pnpm.

```bash
pnpm install # Install dependencies
pnpm dev     # Start the dev server at http://localhost:5173
pnpm build   # Create a production build
pnpm test    # Run tests
```

### Auto pipeline

Auto is the default processing pipeline. It classifies each image and selects
grid refinement, continuous-tone conversion, or safe preservation when the
result is uncertain. Low-confidence grid results list alternative pixel sizes
below the output instead of forcing an extreme reduction.

Run `make report` to compare the current output with the base
baseline. Pull requests publish the quality-gate result and the comparison
summary in GitHub Actions.

### Quality report

Every merge into `main` regenerates the report and publishes it here:

<https://happyonigiri.github.io/PixelRefiner/quality/latest/>

The report measures each case against its fixed target image and against the
output of the previous release, which is taken from the last tag of the previous
minor version. Add `?locale=ja&theme=dark` to open it in a specific language and
color theme.

## Note

Please note that this tool is designed primarily for automatic image conversion and optimization. Therefore, we do not plan to implement manual pixel-by-pixel editing features similar to paint software.

## License

This project is licensed under the [MIT License](./LICENSE).

