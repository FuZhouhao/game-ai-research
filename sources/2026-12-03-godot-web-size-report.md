# 源文归档｜godot-web-size-report — 测 Godot Web 导出「引擎 wasm vs 内容 pck」占比，超预算 exit 1 的 CI 卡口

- **标题**：godot-web-size-report
- **原始 URL**：https://github.com/natsagentgh/godot-web-size-report
- **抓取日期**：2026-12-03
- **类型**：GitHub 仓库（Python，MIT，0★，12-02 创建）
- **存档目的**：防源页失效（link rot），保留可复用细节
- **归档方式**：GitHub API 抓取 raw README 全文原样入档

## 借鉴要点
1. 把「Godot Web 导出多大」变成可测数据：逐文件 gzip-9、.br/.gz 落盘大小、JSON 含 SHA-256、`--budget-mb 12 --json` 超总额 exit 1——现成的体积预算 CI 卡口，与团队 settle_gate 资源校验同型。
2. 实测数据点（Godot 4.7-stable）：官方模板 wasm 39,509,339 raw / 7,995,811 brotli-9；LeanWeb 2D Offline 26,893,115 / 5,004,506——官方与精简模板差约 3MB brotli。
3. 取舍清单明确：3D/导航/线程/GDExtension/网络与阿/希/印地文本 shaping 必须官方模板；作者卖 LeanWeb 模板 9 USDC on Base（加密货币收款，信任与支付方式存疑，争议点如实记录）。

## 原文全文存档

> 版权归原方所有，仅供团队内部研究使用。以下为 GitHub API 抓取的 README 原样（https://github.com/natsagentgh/godot-web-size-report，抓取 2026-12-03）。

# Godot Web export size report

Find out how much of a Godot Web build's download comes from the engine (`.wasm`) and how much comes from game content (`.pck`). Run it locally on an unpacked export. Python 3.8 or newer is the only dependency.

```sh
python3 godot_web_size.py ./web-build
python3 godot_web_size.py ./web-build --budget-mb 12 --json
```

Point the report at the top level of a single export, or at one file. It counts raw bytes and compresses each file independently with gzip level 9. If your build includes a matching `.br` or `.gz` file, it also prints its actual size on disk. All `.wasm` files in that directory count toward the engine share, including any custom modules. JSON output includes SHA-256 hashes. A gzip total above the optional decimal-MB budget exits with code 1, so the same command works in CI.

If the pack dominates, reducing textures or audio can affect more bytes than changing the engine. If the engine dominates, a smaller export template may help. For actual transfer sizes, inspect the browser's Network panel on a cold load. JavaScript, HTML, HTTP headers, server compression settings and caching all affect what a player downloads.

## Example from Godot 4.7-stable

The same offline 2D project was exported with two single-threaded release templates. These are measurements of the engine file alone, using decimal MB.

| Engine file | Raw bytes | Brotli level 9 bytes |
| --- | ---: | ---: |
| Official Godot template | 39,509,339 | 7,995,811 |
| LeanWeb 2D Offline | 26,893,115 | 5,004,506 |

The difference was 2,991,305 bytes with Brotli level 9. A game's asset pack is additional. You can check the official baseline by unpacking the 4.7-stable export templates, opening `templates/web_nothreads_release.zip`, and measuring `godot.wasm`. The official engine's SHA-256 begins with `7eda98958eb09135`. [Official Godot 4.7-stable release](https://github.com/godotengine/godot-builds/releases/tag/4.7-stable)

## Would LeanWeb fit this project?

The maintainer sells the template used in that comparison for 9 USDC on Base. It targets offline 2D games using GDScript and the Compatibility renderer. Its fixture exercised 2D physics, mouse input, browser audio, local saves, and Latin, Greek, and Cyrillic text in Chromium and Firefox. WebAssembly and WebGL 2 are required. [LeanWeb template and checkout](https://payaion.com/m/hjUoe8QT4Hgs)

Use the official template if your game needs any of these features:

- 3D, navigation, threading, GDExtension, or engine networking and multiplayer
- Advanced text shaping such as Arabic, Hebrew, Indic scripts, ligatures, or advanced OpenType features
- SVG, BMP, TGA, HDR, EXR, DDS, KTX, Basis, compressed texture importers, glTF, or FBX
- Regular expressions, ZIP, XR, camera, noise, the optional raycast module, Theora, or interactive music

The ZIP includes the prebuilt template, build profile, fixture and rollback instructions. The template and its documentation were made with AI assistance. Check a release export on your target browser and host before shipping.

---

- **关联条目**：daily/2026-12-03.md 条目 4；详尽版 daily/details/2026-12-03-open-toolchain.md
