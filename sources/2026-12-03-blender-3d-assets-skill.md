# 源文归档｜blender-3d-assets-skill：headless Blender 低多边形资产生成器 Claude Code skill（风格 JSON 驱动）

## 元信息

- **原始URL**：https://github.com/adiawk/blender-3d-assets
- **README 原文**：https://raw.githubusercontent.com/adiawk/blender-3d-assets/HEAD/README.md
- **抓取日期**：2026-12-03（curl 直取 raw README 逐字；页面框架未存）
- **GitHub API 元数据**（2026-12-03 核查）：创建于 2026-12-02T07:29:41Z，最后 push 2026-12-02T07:29:48Z，stars 0
- **License**：MIT
- **类型**：开源仓库 / Claude Code skill（headless Blender 生成脚本 kit + 风格档案 JSON）
- **关联条目**：已存档未收录（有意不立条；见 daily/2026-12-03.md 检索覆盖·已存档未收录候选清单）
- **窗口口径**：仓库创建 2026-12-02T07:29:41Z，在本日窗口内
- **收录边界**：Blender 4.2+（实测 5.2）；预览渲染走 EEVEE——团队 CPU-only runner 上 EEVEE 仅显式指定时可用，kit 生成/导出本体无 GPU 依赖；风格面为低多边形卡通（不含手绘贴图/PBR/voxel）
- **存档目的**：防 link rot；README 全文逐字存档供后续 Blender headless 资产管线与风格参数化参考

## 借鉴要点

1. 风格即数据：edge finish / palette / material / outline / light / camera / export 轴向 / 三角预算全在 art_style.json，同一套生成脚本换 profile 即换风格；"extends" 继承只写覆盖项——团队 Blender headless 管线可直接照抄这套参数化。
2. 生成纪律：palette atlas 只追加不改动（每个 UV 指向 cell index）；1u=1m、正面朝 −Y、Z up、pivot 底部中心；导出轴随 export.target（unity/godot/unreal）。
3. 审校回路：tools/blend.py headless 找 Blender + 注入 kit path 跑脚本；tools/compare_grid.py 出新旧/风格对比拼图（Pillow）——人工评审点落在一张拼图上，契合「人是第一责任人」。
4. 生成即自检：K.report() 输出 tris vs 预算、尺寸、pivot 检查——可接 CI 资产审计的现成钩子。
5. 骨骼复用：kit/rig.py 用 Mixamo 骨名（chibi/stylized/adult 预设），引擎 humanoid rig 自动映射；bake_and_join 按风格 finish（bevel_smooth/faceted/flat/soft）收边。

## 原文全文存档（逐字）

> 以下为 2026-12-03 curl 直取 raw README 逐字内容；页面框架（HTML、徽章、图片渲染）未存档。
# blender-3d-assets

A [Claude Code](https://claude.com/claude-code) skill for building stylized low-poly game assets as **headless
Blender generator scripts**: characters, vehicles, buildings, props and world tiles, in **any art style**.

The workflow stays the same in every project: one script per asset, render, look, compare, export. A swappable
**style profile** (JSON) decides the look: edge finish, palette, material, outline, light, camera, export axes and
triangle budgets. Change the profile and the same scripts render in a different style.

![The same three scripts rendered under four style profiles](docs/styles.png)

*The same prop, vehicle and character scripts under `toy`, `lowpoly_faceted`, `flat_lowpoly` and `soft_organic`.*

## What's inside

| Path | What |
|---|---|
| `SKILL.md` | What Claude reads: when to use the skill, the asset loop, kit cheat sheet, rules |
| `kit/asset_kit.py` | Core kit: palette atlas, beveled primitives and hulls, bake/join with the style's finish, pivot, report, FBX/GLB export, EEVEE preview renders |
| `kit/rig.py` | Humanoid skeleton with Mixamo bone names (`chibi`, `stylized`, `adult` presets), rigid skinning |
| `kit/lowpoly.py` | Ring-by-ring builder for hand-cut faceted pieces |
| `styles/` | `toy`, `lowpoly_faceted`, `flat_lowpoly`, `soft_organic`, and `_template.json` for your own |
| `tools/blend.py` | Finds Blender and runs a script headless with the kit on the path |
| `tools/compare_grid.py` | Side-by-side review sheets (old vs new, style A vs B) |
| `tools/face_atlas.py` | Painted face expression atlas (8 expressions × 2) for cartoon heads |
| `examples/` | A food cart, a city car, a rigged character, and a style calibration scene |
| `references/` | Setting up a new style, the polish checklist, engine import notes (Unity, Godot, Unreal) |

## Requirements

- [Blender](https://www.blender.org/download/) 4.2 or newer (tested on 5.2)
- Python 3.9+ to run the tools; [Pillow](https://pypi.org/project/pillow/) for `compare_grid.py` and `face_atlas.py`
- Claude Code, if you want Claude to drive it (the kit also works on its own)

## Install

Personal skill (available in every project):

```bash
git clone https://github.com/adiawk/blender-3d-assets ~/.claude/skills/blender-3d-assets
```

On Windows (PowerShell):

```powershell
git clone https://github.com/adiawk/blender-3d-assets "$env:USERPROFILE\.claude\skills\blender-3d-assets"
```

Project skill (shared with everyone on that repo): clone into `<project>/.claude/skills/blender-3d-assets` instead.
Update later with `git pull` in that folder.

## Use it with Claude Code

Open your game project and ask, for example:

- "Use blender-3d-assets to set up a 3D art style from the references in `References/`"
- "Model a small kiosk and a scooter in our style and wire them into Unity"
- "Remake the bench in the faceted style and show me old vs new"

If the project has no `art_style.json` yet, Claude studies your references and renders a calibration scene under
2-3 candidate styles. After you pick one, it writes `art_style.json` and a style rules doc before modelling anything.

## Use it without Claude

```bash
# render the examples in a style
python tools/blend.py examples/example_vehicle.py /path/to/project --style toy
python tools/blend.py examples/calibration.py /path/to/project --style soft_organic

# compare styles side by side
python tools/compare_grid.py sheet.png --cols toy soft_organic --rows game front34 \
    --pattern "/path/to/project/docs/concept/renders/calib_{col}_{row}.png"
```

A minimal asset script:

```python
import asset_kit as K

K.setup()                                     # loads <project>/art_style.json, or --style, or "toy"
parts = [
    K.box("seat", -.6, -.2, .4, 1.2, .4, .08, "coffee"),
    K.box("leg_l", -.55, -.15, 0, .08, .3, .4, "coffee_dark"),
    K.box("leg_r", .47, -.15, 0, .08, .3, .4, "coffee_dark"),
]
ob = K.bake_and_join(parts, "SM_Prop_Bench")  # applies the style's finish
K.set_pivot(ob)
K.export([ob], "SM_Prop_Bench", "Props")      # FBX for the engine + GLB
K.report(ob, "prop")                          # tris vs budget, size, pivot check
K.setup_render()
K.render_views(ob, "SM_Prop_Bench")           # 3/4, side and game-camera renders
```

Outputs go where the profile's `paths` say (default `Assets/Art/Models`, `Assets/Art/Textures`,
`docs/concept/renders`).

## Your own style

Copy `styles/_template.json` to `<project>/art_style.json`, keep `"extends": "toy"` (or another bundled profile)
and override only what differs. `references/new-style.md` walks through the reference study and calibration.

```json
{
  "name": "my_game",
  "extends": "lowpoly_faceted",
  "render": { "sun_color": "FFD9B0", "world_color": "E8D8C8" },
  "export": { "target": "godot" }
}
```

Finishes: `bevel_smooth` (soft rounded edges), `faceted` (single chamfers, flat shading), `flat` (no bevels),
`soft` (wobble + subdivision). Hand-painted textures, PBR realism and voxels fall outside the kit, but the
workflow still applies: add a project helper for the missing part.

**Palette rule:** swatches are append-only once models exist, because every UV points at a cell index.

## Conventions

1 unit = 1 m, front faces −Y, Z up, pivot bottom-centre. Export axes follow `export.target` (`unity`, `godot`,
`unreal`). Characters use Mixamo bone names, so engine humanoid rigs map them automatically.

## License

[MIT](LICENSE)

---

本文档为研究用途的原文存档，版权归原方。
