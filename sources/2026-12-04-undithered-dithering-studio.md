# 源文归档｜Undithered：Rust + LÖVE2D 非破坏抖动/谱磷光/信号处理/多轨视频工作室（53 种抖动算法 + CPU 无头 CLI，GPL-3.0）

## 元信息

- **原始URL**：https://github.com/subsurfmod/Undithered
- **README 原文**：https://raw.githubusercontent.com/subsurfmod/Undithered/HEAD/README.md
- **抓取日期**：2026-12-04（curl 直取 raw README 逐字；页面框架、图片未存）
- **GitHub API 元数据**（2026-12-04 核查）：创建于 2026-12-03T12:48:11Z（北京时间 20:48），最后 push 2026-12-03T18:16:57Z，stars 1，Rust，GPL-3.0，topics：creative-coding / crt / dithering / ffmpeg / glitch-art / halftone / image-processing / love2d / lua / nle / nvenc / pixel-art / pixel-sorting / retro / rust / rutt-etra / video-editor
- **License**：GPL-3.0
- **类型**：开源桌面工具（GUI 工作室 + Rust 无头 CLI）/ 美术管线（抖动/降色/复古信号特效）
- **关联条目**：daily/2026-12-04.md 条目 18；详尽版 daily/details/2026-12-04-academic-art-audio.md
- **窗口口径**：仓库创建 2026-12-03T12:48:11Z（UTC），晚于窗口起点 2026-12-03T01:00Z，窗内收录
- **收录边界**：GUI 视频多轨 NLE、导出队列等工作室功能远超团队所需，团队关注点仅为其抖动核心与无头 CLI；`h264_nvenc` 导出需 NVIDIA GPU（团队 runner 无 GPU，走非 NVENC 路径）；README 未给 CLI 的完整参数表，`--algo`/`--palette` 取值以仓库内注册表为准
- **存档目的**：防 link rot；README 全文逐字存档，供「像素画降色/抖动的算法参考实现清单（53 种）」与「CPU-only CI 上可跑的 dither 批处理」参考

## 借鉴要点

1. 53 种抖动算法的完整分类法可直接当"选型目录"用：Ordered & Blue Noise 16 种（含 64×64 void-and-cluster 蓝噪声、时序 R2 蓝噪声）、Error Diffusion 16 种（Floyd-Steinberg / Atkinson / Ostromoukhov / 带扫描序与边界策略配置）、Halftone/Print/Stipple 10 种、Spectral Phosphor & Signal 11 种——团队已归档 imersa-dithering-guide（理论）与 dotflare（工具），这里是第三块拼图：可执行参考实现。
2. **CPU 无头 CLI 正对口团队无 GPU runner**：`./rust-core/target/release/dither-cli image input.png output.png --algo Bayer4 --palette mono_1bit`，另有 `benchmark 640 800` 模式可先测性能——降色/抖动属于纯 CPU 图像处理，批量跑进 CI 没有障碍。
3. **GPL-3.0 红线处理**：按团队规约只能做进程边界隔离——把它当独立 CLI 工具调用（输入文件 → 输出文件），绝不把其 Rust/Lua 代码链接或移植进 MIT 的工程代码；产物 PNG 归团队，源码改动若分发需开源。
4. 调色板工程与 Aseprite 生态兼容：多调色板组合（OkLab / CIELAB / Linear / sRGB / Redmean 五种匹配度量）+ Median-Cut / OkLab K-Means 提取 + `.gpl` / `.hex` / `.pal` 读写——与团队自研 aseprite-reduce-colors-oklab 用同一套 GIMP 调色板文件格式，可以直接共用团队已有 `.gpl` 资产。
5. 致谢里写明数学来源：ordered dithering 数学、64×64 void-and-cluster 蓝噪声掩码、位交织 Bayer 矩阵参考 Krita；多轨 NLE 架构参考 Shotcut——查抖动实现细节时可顺藤摸瓜到这两个更权威的源码库。
6. 1 star 新仓库，先小样验证：README 声称的"非破坏层/关键帧/导出队列"等 GUI 能力与团队无关，只验证 `dither-cli` 三条命令是否如宣称工作即可，GUI（需 LÖVE 11.5 + zenity）不用装。

## 原文全文存档（逐字）

> 以下为 2026-12-04 curl 直取 raw README 逐字内容；页面框架（居中 logo 图片、徽章）未存档。

<p align="center">
  <img src="love-ui/assets/icon.png" alt="Undithered" width="220" />
</p>

<h1 align="center">Undithered</h1>

<p align="center">
  <strong>Non-destructive Rust + LÖVE2D dithering, spectral phosphor synthesis, signal-processing, and multi-track video editing studio.</strong>
</p>

---

## Features

### Four Unified Workspaces + Visual Gallery
- **`IMAGE` Workspace (Non-Destructive Layers & FX Stack)**: Edit single images or multi-layer compositions (`Media`, `Text`, `Solid`, `Gradient`, `Generator`, `Adjustment`, `Group`) with W3C linear-light premultiplied compositing, per-layer FX stacks, Master FX, per-layer masks (`LumaRange`, `Ellipse`, `Rectangle`), independent palettes per Dither pass, and live diagnostic Scopes (`Histogram`, `Luma Waveform`, `RGB Parade`, `Vectorscope`).
- **`VIDEO` Workspace (Multi-Track NLE)**: Rational-time multi-track video (`V1..Vn`) and 48 kHz audio (`A1..An` with waveform peaks, mute/solo/lock/pan/equal-power fades), Clip / Track / Adjustment / Master FX scopes, SMPTE drop-frame & non-drop-frame timecode, markers, work-area In/Out ranges, 10 timed two-input transitions (including monotonic `Ordered Bayer Dissolve`, `Palette Morph`, `Pixel Dissolve`, `Signal Tear`, `Datamosh Bridge`, `Halftone Wipe`, `CRT Power Cycle`), and professional NLE edit tools (`Split`, `Ripple`, `Roll`, `Slip`, `Slide`, `Insert`, `Overwrite`, `Lift/Extract`, `Rate Stretch`, `Freeze Frame`).
- **`PRESET LAB` (Editable Versioned Recipes & Macros)**: Every built-in and user preset opens as an inspectable multi-pass `.undither-preset.json` (v2) recipe. Edit stages, macro knobs, gradients, and masks in an isolated preview workspace without mutating your open project, fork built-ins into `$XDG_DATA_HOME/undithered/presets` with atomic saves, and append or replace stacks per workspace.
- **`EXPORT Q` (Immutable Snapshot Export Queue)**: Queue multiple delivery variants (`MP4 H.264 4:2:0`, `MP4 H.264 4:4:4`, lossless `MKV FFV1 bgr0`, `PNG Sequence`, `Animated GIF`, `48 kHz WAV Audio`) with work-area range scheduling, temporal preroll, multi-track audio mixdown, cancellation, and automatic `ffprobe` stream verification.
- **`DITHER GALLERY`**: Full-canvas live visual browser rendering all **53 algorithms** on the studio test image without wiping existing FX passes.

### 53 Dithering, Spectral Phosphor, Print & Signal Modes
- **Ordered & Blue Noise (16)**: 64×64 Void-and-Cluster Blue Noise, Temporal R2 Blue Noise (with locked/animated/loop policies), Bayer 2×2 / 4×4 / 8×8 / 16×16, Clustered Dot 4×4 & 8×8, Diagonal / Horizontal / Vertical / Crosshatch matrices, Interleaved Gradient Noise, Custom Pattern Tile, Nearest Quantize, and Raw Bypass.
- **Error Diffusion (16)**: Floyd-Steinberg, False Floyd-Steinberg, Jarvis-Judice-Ninke, Stucki, Atkinson, Burkes, Sierra, Sierra Two-Row, Sierra Lite, Stevenson-Arce, Fan, Shiau-Fan 4 & 5, Ostromoukhov, Zhou-Fang, Stochastic Error Diffusion — with configurable scan order, border policy, error limiter, and exact vs. LUT quantization.
- **Halftone, Print & Stipple (10)**: Riemersma Hilbert curve (`2..128` queue, locked/animated seeds), White Noise 2D, area-calibrated Halftone Screen (7 spot shapes), optical-density CMYK 4-Plate Halftone (`15° / 75° / 0° / 45°`, misregistration & plate previews), Knuth Dot Diffusion, 2×2 & 3×3 Patterning, scalable multi-charset ASCII Mosaic, Variable-Width Line Engraving (symmetric arbitrary angles, organic wobble, multiplicative crosshatch), and Voronoi / Weighted Centroidal Stippling.
- **Spectral Phosphor & Signal / Temporal FX (11)**:
  - **Spectral Phosphor Modulation**: Linear-light emission renderer separating carrier geometry (`DualCarrier`, `PhaseContours`, true integrated `AdaptiveFm`, `RgbSpectral`), physical pixel trace widths, Nyquist-triggered supersampling, 3 independent seeded noise streams (wander / jitter / dropout), reference-space stipple, editable multi-stop RGB/OkLab gradients, soft-knee 3-scale Gaussian glow, tone mapping, alpha policies, and 7 diagnostic views.
  - **Modular Signal & Temporal Suite**: Legacy Modulation Wave (preserved bit-identically), true 3D perspective Rutt/Etra Terrain, BT.709/601 Chroma/Luma Delay (real 4:4:4/4:2:2/4:2:0/4:1:1 subsampling), multi-oscillator FM/AM Wave, stable multi-key Pixel Sorting (H/V/Angle/Radial), orthonormal 4/8/16 JPEG/DCT Blocks, exact 8-bit Bit-Plane XOR/AND/Rotate, Gray-Scott Turing Reaction-Diffusion (snapshot & CFL-guarded live modes), Optical-Flow / Block-Match Datamosh, and Per-Layer Slit-Scan Time Displacement.

### 31 Schema-Driven Keyframeable FX Layers + Procedural Drivers
- Authoritative Rust parameter registry (`schema_version = 2`) driving both UI controls (Basic/Advanced, units, log sliders, conditional visibility, hover tooltips) and validation across all **31 composable FX layers** — including `SpectralPhosphor`, linear-light `Bloom`, `CRT & Scanlines` (aperture grille / slot / shadow dot + halation), `VHS Analog Warp`, `Color Grade`, `Gradient / Duotone`, `Video Feedback`, `RGB Time Split`, and `Frame Hold / Strobe`.
- **Per-Layer Temporal Isolation & Checkpoints**: 120 MiB exact byte-budgeted history store with per-layer state, same-frame slider idempotency, backward-seek reset, and periodic checkpoints for deterministic range exports.
- **Keyframes & Procedural / Audio-Reactive Drivers**: `Linear`, `EaseIn`, `EaseOut`, `EaseInOut`, `Step`, and solved `Cubic Bezier` easing plus deterministic LFO, Seeded Noise, Marker Pulse, and Hann-windowed FFT Audio Band (`Bass`, `Mid`, `High`, `RMS`, `Peak`, `Onset`) modulation drivers.
- **27 Built-in Presets**: Including **6 Spectral Phosphor recipes** (`Spectral Floral Phosphor`, `Amber Oscilloscope`, `Electric FM Engraving`, `RGB Signal Interference`, `Violet Phosphor`, `Coarse Analog Broadcast`), plus `Phosphor Modulation`, `1-Bit Retro Print`, `Broken Broadcast`, `Liquid Data`, and more.
- **16-Entry LRU Palette Cache**: Multi-palette compositions (`OkLab`, `CIELAB`, `Linear`, `sRGB`, `Redmean`) without cache thrashing, plus Median-Cut / OkLab K-Means extraction and `.gpl` / `.hex` / `.pal` I/O.

---

## Quick Start

### Requirements
- **Rust** (`cargo`, `rustc`)
- **LÖVE 11.5** (`love`)
- **FFmpeg / ffprobe** (for video/audio decoding & export; `h264_nvenc` supported on NVIDIA GPUs)
- **zenity** (native Linux file dialogs)

### Build & Run
```bash
git clone https://github.com/subsurfmod/Undithered.git
cd Undithered
./run.sh
```

Rebuild the Rust core after code changes:
```bash
./run.sh --rebuild
```

### Headless CLI
```bash
./rust-core/target/release/dither-cli benchmark 640 800
./rust-core/target/release/dither-cli image input.png output.png --preset spectral_phosphor_floral_v1
./rust-core/target/release/dither-cli image input.png output.png --algo Bayer4 --palette mono_1bit
```

### Shortcuts
| Key | Action |
|---|---|
| `Ctrl+Z` / `Ctrl+Shift+Z` | Undo / Redo |
| `Ctrl+N` / `Ctrl+Shift+O` / `Ctrl+Shift+S` | New / Open / Save `.undither` project |
| `Ctrl+O` / `Ctrl+S` | Add media / Save image or project |
| `Ctrl+1` / `Ctrl+2` / `Ctrl+3` | Switch `IMAGE` / `VIDEO` / `PRESET LAB` workspace |
| `Space` / `,` / `.` | Play-Pause / Step -1f / Step +1f |
| `S` / `Delete` | Split clip at playhead / Delete clip |
| `I` / `O` / `M` | Set Work Area In / Out / Add Timeline Marker |
| `[` / `]` | Cycle dithering algorithm on selected Dither instance |
| `C` / `H` / `Shift+S` | Split compare / Toggle Scopes / Cycle Scope (`Hist/Wave/RGB/Vec`) |
| `1` / `F` / `B` | 1:1 pixel zoom / Fit canvas / Cycle backdrop (`checker/dark/black/white`) |

---

## Credits

- **[Krita](https://github.com/kde/krita)** — Reference inspiration for ordered dithering math, 64×64 void-and-cluster blue noise mask, bit-interleaved Bayer matrices, non-destructive filter layers/masks, and gradient/palette mapping.
- **[Shotcut](https://www.shotcut.org/)** — Architectural inspiration for the multi-track NLE timeline, filter scopes, attached effect-layer stack, and keyframe workflow.

本文档为研究用途的原文存档，版权归原方。
