# 源文归档｜mob-ase-pipeline：逐动画 spritesheet → 带标签 .ase → Godot SpriteFrames 的可校验流水线

## 元信息

- **原始URL**：https://github.com/akintekk/mob-ase-pipeline
- **README 原文**：https://raw.githubusercontent.com/akintekk/mob-ase-pipeline/HEAD/README.md
- **抓取日期**：2026-12-02（curl 直取 raw README 逐字；页面框架未存）
- **GitHub API 元数据**（2026-12-02 核查）：创建于 2026-11-30T12:56:07Z，最后 push 2026-11-30T13:12:57Z，stars 0
- **License**：未在本次抓取内容中逐字核实（不标注）
- **类型**：开源仓库 / Python CLI 资产流水线（stdlib-only，依赖 Aseprite CLI + ImageMagick）
- **关联条目**：2026-12-02 详尽「AI 应用实践与开源工具链」条目 48
- **窗口口径**：仓库创建 2026-11-30，在本日窗口内
- **存档目的**：防 link rot；README 全文逐字存档供后续检索与 Aseprite→Godot 资产校验规约参考

## 借鉴要点

1. 管线四步、工具三个 CLI：build_ase.py（manifest 校验/装配/verify，`--force` 先改 `.ase.bak`）→ ase_builder.lua（Aseprite batch）→ build_frames.py（.ase manifest → SpriteFrames `.tres`，无需 Aseprite 只需 magick，AtlasTexture region `Rect2(i*frame.w,0,frame.w,frame.h)`，fps=1000/frame_duration_ms）→ create_mobs.py（specs → MobCreator 场景，Godot headless 每个 240s，`--dry-run` 支持）。
2. 校验不变量清单可直接搬进本团队 settle_gate：每帧 100ms、单层名 `Sprite Sheet`、RGB+alpha、帧逐像素源序、tag forward 无重复；verify 逐 tag 用 raw RGBA 对源图裁切比对。
3. 失败语义干净：退出码 0/1/2；失败打印 `RAFA_ASE_<MODE>: FAIL <mob> <sheet-or-tag>: <reason>`，失败绝不打 PASS 标记；Aseprite 找不到或 `--version` 失败 exit 2 并带解析路径。
4. 尾部全透明格=padding 裁掉；前部/内部全透明格=报错；裁后格数必须精确等于 `expect_frames`——实例：Big Worm appear-atk 文件名说 29 帧实含 30 非空格，判定「manifest 和像素赢」。
5. 关键规约：tag 不带 AsepriteWizard `_` loop 前缀——项目设 `aseprite/animation/loop/enabled=false`，`_` 前缀会反转 loop 行为；loopability 是导入期决定，不编码进 tag 名。加 pack 只加 `packs/<pack>.json` 不改工具；拒绝 `*all animations*` 表。

## 原文全文存档（逐字）

> 以下为 2026-12-02 curl 直取 raw README 逐字内容；页面框架（HTML、徽章、图片渲染）未存档。
# Rafa mob `.ase` pipeline

Turns each Rafa Epic RPG mob's per-animation spritesheets into one Aseprite
`.ase` source per playable visual variant, tagged with the Godot-facing
animation names (`idle_E`, `run_E`, `melee_E`, `hurt_E`, `death_E`, ...).

Design document: `design_docs/rafa-mob-ase-pipeline.md` (locked).

## Layout

```
tools/rafa_mobs/
├── build_ase.py    # CLI: manifest validation, assembly, verification
├── ase_builder.lua # Aseprite batch script: sheet cells -> .ase
├── build_frames.py # CLI: .ase manifest -> SpriteFrames .tres per mob
├── create_mobs.py  # CLI: mob specs -> MobCreator scenes via Godot
├── packs/          # one JSON manifest per pack
├── mob_specs/      # one MobCreator spec group per JSON file
└── README.md
```

Source PNGs under `Tiled Files/` are read-only input. The `.ase` outputs are
built artifacts: never hand-edit them; rebuild with `--build --force`.

## Prerequisites

- Python 3 (stdlib only)
- Aseprite 1.3.18.6, resolved from `ASEPRITE_BIN`, else the `aseprite` shim on
  `PATH` (`~/.local/bin/aseprite`). If neither is found, or `aseprite -b
  --version` fails, the tool exits 2 with the resolved path.
- ImageMagick `magick` (sheet inspection and pixel verification)

## Operator workflow

Run from the repo root. `--pack` is required; the manifest is
`tools/rafa_mobs/packs/<pack>.json`. `--mob NAME` is repeatable and selects a
subset by exact manifest name; omit it for all mobs.

1. Preflight-validate the manifest and its sheets:

   ```
   python3 tools/rafa_mobs/build_ase.py --pack crypt --list
   ```

   Prints one line per mob, then `RAFA_ASE_LIST: PASS (<mobs> mobs,
   <animations> animations, <frames> frames)`.

2. Build (refuses to overwrite an existing `.ase` unless `--force`; with
   `--force` the existing file is renamed to `<name>.ase.bak` first):

   ```
   python3 tools/rafa_mobs/build_ase.py --pack crypt --build [--force]
   ```

   Prints one line per written file, then `RAFA_ASE_BUILD: PASS (<files>
   files, <frames> frames)`. `--out-root DIR` overrides the manifest's
   `output_root` for smoke builds into `/tmp`.

3. Verify every built file against the manifest:

   ```
   python3 tools/rafa_mobs/build_ase.py --pack crypt --verify
   ```

   Prints one line per verified mob, then `RAFA_ASE_VERIFY: PASS (<mobs> mobs,
   <tags> tags, <frames> frames)`.

Exit codes: `0` pass; `1` validation/build/pixel-mismatch failure; `2` missing
environment or bad arguments. On failure the mode marker prints
`RAFA_ASE_<MODE>: FAIL <mob> <sheet-or-tag>: <reason>`; a PASS marker is never
printed on a failure.

## SpriteFrames `.tres` writer

`build_frames.py` reads the same pack manifests as `build_ase.py` (it reuses
that file's `load_manifest`, `check_manifest`, `collect_animations`, and
`out_path`) and writes one `SpriteFrames` resource per mob. It does not need
Aseprite, only `magick` for sheet inspection.

```
python3 tools/rafa_mobs/build_frames.py --pack <pack> --list
python3 tools/rafa_mobs/build_frames.py --pack <pack> --build [--mob NAME]... [--force] [--out-root DIR]
python3 tools/rafa_mobs/build_frames.py --pack <pack> --verify [--mob NAME]... [--out-root DIR]
```

Output naming: the manifest `output` with `.ase` replaced by `_frames.tres`,
under the same `output_root` (so `Big Worm 1/big_worm_1.ase` becomes
`Big Worm 1/big_worm_1_frames.tres`). Each frame is an `AtlasTexture` whose
region is `Rect2(i * frame.w, 0, frame.w, frame.h)`. Animations follow manifest
order, use the tag as the name, run at `1000.0 / frame_duration_ms`, and loop
only when the tag starts with `idle` or `run`. `--force` renames an existing
`.tres` to `.tres.bak` before writing.

Markers: `RAFA_FRAMES_LIST: PASS (...)`, `RAFA_FRAMES_BUILD: PASS (...)`, and
`RAFA_FRAMES_VERIFY: PASS (...)`. Failures print `RAFA_FRAMES_<MODE>: FAIL ...`
and exit 1; a missing `magick` exits 2.

The `.tres` files are generated artifacts: never hand-edit them. Change the
manifest or `build_frames.py` and rebuild. Re-saving one in the editor is
harmless (Godot only adds a UID), but the manifest stays the source of truth.

## Mob specs and batch creation

`mob_specs/<group>.json` holds MobCreator specs, one group per file:

```json
{
  "group": "crypt",
  "mobs": [
    { "name": "Big Worm 1", "...": "MobCreator spec" }
  ]
}
```

Each entry is exactly the shape `addons/mobcreator/tools/create_mob_from_json.gd`
accepts, plus `sprite_scale`, `body_radius`, and `body_height`. `sprite_path`
points at the generated `_frames.tres`. Groups: `crypt`, `humanoids`, `beasts`. A
group's `--mob NAME` selection is repeatable and matches the display name.

```
python3 tools/rafa_mobs/create_mobs.py --group <group> [--mob NAME]... [--dry-run] [--force]
```

The runner refuses `res://mobs/<name>/` when it exists unless `--force` is
passed, then invokes Godot headless per mob (binary from `GODOT_BIN`, else
`godot`, 240 s each) and stops at the first failure. `--dry-run` prints one line
per mob and `RAFA_MOBS_CREATE: DRY_RUN (<n> mobs)`; success prints
`RAFA_MOBS_CREATE: PASS (<n> mobs)`; failure prints
`RAFA_MOBS_CREATE: FAIL <mob>: <reason>` and exits 1. A missing Godot exits 2.

## Build order

Per pack, always:

1. `build_ase.py --build` — sheets to `.ase` sources.
2. `build_frames.py --build` — `.ase` manifest to `SpriteFrames` `.tres`.
3. `create_mobs.py --group` — specs to MobCreator scenes and `mobs_db.json`.

The scene step only tracks the specs; it never edits old mob scenes. Existing
mobs get the idle fallback through `tools/mob_idle_migrate.gd` instead (see
`design_docs/rafa-mobs-and-idle-migration.md`).

## Invariants

- Every frame lasts 100 ms (`frame_duration_ms` in the manifest).
- Exactly one layer, named `Sprite Sheet`; RGB colour mode (with alpha).
- Canvas equals the mob's native frame size; frames are copied pixel-for-pixel
  in source order, one cel per frame, animations contiguous, no untagged
  frames, tags run `forward` with no repeat count.
- Verification (`--verify`) re-checks all of the above: layer name, frame
  count, per-frame durations, tag names/order/ranges, and per-tag raw RGBA
  equality against the source sheet cropped to the expected frames.

## Trailing-empty-cell rule

A fully transparent **trailing** cell is padding and is trimmed. A fully
transparent leading or interior cell is an error: the frame size is wrong or
the sheet has a gap. After trimming, the cell count must equal the manifest's
`expect_frames` exactly — this catches re-downloaded sheets whose frame counts
differ (e.g. the Big Worm `appear-atk` sheet says "29 frames" in its filename
but contains 30 non-empty cells; the manifest and the pixels win).

## Tag convention

Tags are plain canonical names (`idle_E`, `run_E`, `melee_E`, `hurt_E`,
`death_E`, plus the Big Worm's extra `retreat_E`), matching the names the
project already imports (`mobs/Brigand/Brigand_frames.tres`).

**Warning:** tags carry **no** AsepriteWizard `_` loop prefix. The project has
`aseprite/animation/loop/enabled = false`, so a `_` prefix would invert loop
behaviour on import. Loopability is an import-time decision for the scene
milestone — do not encode it in the tag names here.

## Adding a pack

Adding a pack means adding `packs/<pack>.json` — no tool changes. Copy the
schema from `packs/crypt.json`:

- `pack`: the manifest name (must match `--pack`).
- `source_root` / `output_root`: repo-relative (repo root = parent of
  `tools/`). Sheet paths are relative to `source_root`; output paths relative
  to `output_root`.
- `frame_duration_ms`: `100`.
- `mobs`: one entry per playable visual variant, each with unique `name` and
  `output`, a pinned `frame` size (no auto-detection), and an `animations`
  list in tag declaration order. Each animation needs a unique non-empty
  `tag`, an exact sheet path (spaces and capitalisation matter), and an
  `expect_frames` count.

Then run the workflow above with `--pack <pack>`. The tool never hard-codes a
mob, pack, or frame size. Sheets named `*all animations*` are rejected; only
per-animation sheets may be referenced.

---

本文档为研究用途的原文存档，版权归原方。
