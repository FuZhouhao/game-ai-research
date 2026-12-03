# 源文归档｜tilemaplayer-47tile-autotile：Godot 4 TileMapLayer 47-tile blob 位掩码规范化 + 批量盒碰撞

## 元信息

- **原始URL**：https://github.com/Aa8601213213/godot4-tilemaplayer-47tile-autotile
- **README 原文**：https://raw.githubusercontent.com/Aa8601213213/godot4-tilemaplayer-47tile-autotile/HEAD/README.md
- **抓取日期**：2026-12-03（curl 直取 raw README 逐字；页面框架未存）
- **GitHub API 元数据**（2026-12-03 核查）：创建于 2026-12-02T10:06:09Z，最后 push 2026-12-02T10:06:19Z，stars 0
- **License**：MIT
- **类型**：开源仓库 / Godot 4.3–4.6 TileMapLayer 工具脚本（bitmask 规范化 + 批量碰撞）
- **关联条目**：已存档未收录（有意不立条；见 daily/2026-12-03.md 检索覆盖·已存档未收录候选清单）
- **窗口口径**：仓库创建 2026-12-02T10:06:09Z，在本日窗口内
- **收录边界**：建仓到 push 仅 10 秒、无 release 无 CI；声明覆盖 4.3–4.6（团队 4.7.2 需自验，位掩码算法本身版本无关）；README 部分内容为 itch.io 付费 Pro 资源包导流，收录仅限开源工具本体
- **存档目的**：防 link rot；README 全文逐字存档供后续 2D 地形 autotile 与 tileset 批处理参考

## 借鉴要点

1. 47-tile blob bitmask 规范化实现：Blob47Bitmask.sanitize_mask() 洗成规范位掩码 + mask_to_tile_index() 查表，含对角拐角 gating——Godot 4 TileMapLayer 地形连接的标准算法参考实现，2D 像素项目直接可用。
2. apply_box_collisions_to_tileset()：从 Project→Tools 菜单一键给整个 tileset 批量加盒碰撞——美术摆完地形后补碰撞的省时工具，可抄进团队 exp-template 工具菜单。
3. 样例 .tres 为 format=3，贴 Godot 4.x 资源格式；声明支持 4.3–4.6，算法层与 4.7 通配、工程层需自验。

## 原文全文存档（逐字）

> 以下为 2026-12-03 curl 直取 raw README 逐字内容；页面框架（HTML、徽章、图片渲染）未存档。
# Godot 4 TileMapLayer 47-Tile Autotile & Collision Helper

Lightweight open-source **Godot 4.3–4.6 `TileMapLayer`** editor plugin & GDScript utility for standard **47-tile blob bitmask autotiling** and batch physics collision polygon setup.

> **Want the full offline visual 47-Tile Blob Collision & `.tres` Generator + VRAM Matrix?**
> Check out the complete Pro Toolkit & interactive demo on itch.io:
> - **Godot 4 TileMapLayer 47-Tile Autotile & Collision Generator (Pro Kit):** https://yjynkiaw.itch.io/godot4-tilemaplayer-47tile-autotile-collision
> - **More Godot 4 Indie Dev Tools, Shaders & Pixel Art Packs:** https://yjynkiaw.itch.io/

---

## Features

- **Godot 4.3–4.6 `TileMapLayer` Ready**: Built for the modern `TileMapLayer` workflow (replacing deprecated `TileMap` multi-layer APIs).
- **Canonical 47-Tile Blob Bitmask Table**: Includes `Blob47Bitmask.sanitize_mask()` and `Blob47Bitmask.mask_to_tile_index()` with proper diagonal corner gating.
- **One-Click Batch Collision Polygon Setup**: Select any `TileMapLayer` in the Godot Editor and run `Project -> Tools -> Generate 47-Tile Blob Collision Template` to populate physics layer box polygons across your `TileSetAtlasSource`.
- **Clean Godot 4 `format=3` `.tres` Sample**: Includes `examples/sample_dungeon_47tile.tres` as a reference template.

## Installation

1. Copy the `addons/autotile_47_helper` folder into your Godot 4 project's `res://addons/` directory.
2. Open **Project -> Project Settings -> Plugins**.
3. Enable **TileMapLayer 47-Tile Autotile Helper**.

## Quick Usage (GDScript)

```gdscript
# Compute canonical 47-tile index from 8-neighbor bitmask
var raw_mask := Blob47Bitmask.BIT_N | Blob47Bitmask.BIT_E | Blob47Bitmask.BIT_NE
var tile_index := Blob47Bitmask.mask_to_tile_index(raw_mask)

# Batch-generate collision polygons for all tiles in a TileSet
var updated := Blob47Bitmask.apply_box_collisions_to_tileset($TileMapLayer.tile_set)
print("Updated collision polygons: ", updated)
```

## Upgrade to Pro Offline Generator & More Godot 4 Tools

If you need unlimited atlas sizes (no 240x240px cap), visual interactive 47-tile polygon editing, one-click `.tres` export, and VRAM optimization worksheets, grab the full toolkit on itch.io:

- **Pro Generator & VRAM Workbook:** https://yjynkiaw.itch.io/godot4-tilemaplayer-47tile-autotile-collision
- **Godot 4 2D Combat & Retro Shader Suite:** https://yjynkiaw.itch.io/godot4-2d-combat-shader-suite
- **Full Indie GameDev Storefront:** https://yjynkiaw.itch.io/

## License

MIT License — free for commercial and non-commercial Godot 4 projects.

---

本文档为研究用途的原文存档，版权归原方。
