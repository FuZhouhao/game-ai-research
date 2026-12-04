# 源文归档｜purplemaple-bgm：开源免版税二次元游戏无缝循环 BGM 库（30 首 OGG，CC0/CC BY 4.0）+ maple-looper 切循环 CLI

## 元信息

- **原始URL**：https://github.com/tbpfs/purplemaple-bgm
- **README 原文**：https://raw.githubusercontent.com/tbpfs/purplemaple-bgm/HEAD/README.md
- **在线曲库**：https://bgm.ai-purplemaple.com/ ；机器可读目录：https://bgm.ai-purplemaple.com/catalog.json
- **抓取日期**：2026-12-04（curl 直取 raw README 逐字；页面框架、徽章图片未存）
- **GitHub API 元数据**（2026-12-04 核查）：创建于 2026-12-03T23:54:55Z（北京时间 12-04 07:54），最后 push 2026-12-04T00:14:32Z，stars 0，Python，MIT，topics：anime / bgm / cc0 / game-audio / godot / indie-game-assets / royalty-free-music / rpg-maker / seamless-loop / unity
- **音频许可**：20 首 CC0 1.0（无需署名商用）+ 10 首 CC BY 4.0（需署名 "Music by AI王紫楓 (Purple Maple) — https://bgm.ai-purplemaple.com"）；代码 MIT
- **类型**：开源音频素材库 + Python CLI 工具 / 音频管线（AI 生成 BGM → 引擎就绪无缝循环）
- **关联条目**：daily/2026-12-04.md 条目 21；详尽版 daily/details/2026-12-04-academic-art-audio.md
- **窗口口径**：仓库创建 2026-12-03T23:54:55Z（UTC），晚于窗口起点 2026-12-03T01:00Z，窗内收录
- **收录边界**：音频本体是二次元风格 AI 生成（ACE-Step 1.5，本地 MIT 权重、逐曲披露来源），不是人工作曲；Wave 1 仅 30 首 10 曲风；下载 ZIP/OGG 属大资产，按团队纪律只记条目、不入 Git（如采用走 MinIO）；Steam 上线需按其模板做"预生成 AI 内容"披露
- **存档目的**：防 link rot；README 全文逐字存档，供「团队音频基建为零、需要低成本商用 BGM」与「AI 生成音频的许可与披露流程」参考

## 借鉴要点

1. 直击"免费 BGM 库在引擎里不好用"的三个老问题并给出工程解：流媒体响度（-14 LUFS）MP3、淡出结尾导致循环卡顿、压过对白——该库统一 **-16.0 LUFS / ≤ -1.0 dBTP** 游戏混音母带，beat 同步自相似矩阵对齐 + 48kHz 等功率交叉淡化 + 严格截断到 loop_end。
2. 双格式交付对接不同引擎：`<id>.ogg` 带 Vorbis 流级 `LOOPSTART`/`LOOPLENGTH` 标签（RPG Maker MV/MZ 与 **Godot 4** 即插即用），`<id>-loop.ogg` 纯循环体（Unity/Ren'Py 零代码 `AudioSource.loop = true`）——团队 Godot 4.7.2 侧选带标签版本即可。
3. `maple-looper` CLI 依赖极轻：只需 Python 3.10+ / NumPy / FFmpeg（无 librosa、无 numba 编译），`maple-looper cut raw.wav --bpm 156 --license CC0-1.0` 一条命令把任意 wav/mp3 变成带 LOOPSTART 标签、-16 LUFS、接缝咔哒 QA 的游戏就绪 OGG——与团队 runner 上已有 ffmpeg 的工具链零冲突，可作为自产/外购 BGM 的规范化步骤。
4. AI 生成音频的许可与披露样板：逐曲披露 ACE-Step 1.5 本地生成来源 + 一键 Steam「预生成 AI 内容」披露模板 + 双层许可（CC0 走公共领域、旗舰曲 CC BY 显式署名）——对团队未来任何 AI 生成音频入库（含 MinIO research-media）是现成的合规流程参照。
5. 面向 AI 编码代理的 `/catalog.json` 机器可读目录 + 逐曲直链 + 曲风 ZIP 包——素材库"可被代理检索"的接口设计值得借鉴（团队 MinIO 资产清单同理）。
6. 落地路径：先抽 1-2 首 CC0 曲（如 Anime Chiptune & Pixel 包）在 Godot 4.7.2 冒烟验证 LOOPSTART 循环是否无缝，再决定整包进 MinIO `exp-export`/正式桶。

## 原文全文存档（逐字）

> 以下为 2026-12-04 curl 直取 raw README 逐字内容；页面框架（徽章、图片渲染）未存档。

# Purple Maple Anime Game BGM & `maple-looper`

[![Live Library](https://img.shields.io/badge/Live%20Library-bgm.ai--purplemaple.com-d63356)](https://bgm.ai-purplemaple.com/)
[![Dataset](https://img.shields.io/badge/Hugging%20Face-Audio%20Dataset-2486d6)](https://huggingface.co/datasets/AI-Purple-maple/purplemaple-anime-game-bgm)
[![Code License: MIT](https://img.shields.io/badge/Code-MIT-1f232c)](./LICENSE)
[![Audio License](https://img.shields.io/badge/Audio-CC0%201.0%20%26%20CC%20BY%204.0-2b8a3e)](./LICENSES-AUDIO.md)

**Open-source, royalty-free anime game BGM library (Wave 1: 30 seamless-loop OGG tracks across 10 genres) + zero-bloat Python auto-looper CLI (`maple-looper`) by [Purple Maple (AI王紫楓)](https://ai-purplemaple.com/).**

繁體中文・日本語・English・한국어 四語系免費商用二次元遊戲無縫循環 BGM 開源素材庫與自動切循環引擎。

---

## Why This Exists

Most free game BGM portals distribute streaming-loudness (`-14 LUFS`) MP3s with fade-out endings that stutter in game engines and overpower dialogue. Every track in **Purple Maple Anime Game BGM** is:

1. **Mathematically Verified Seamless Loop**: Bar-aligned via beat-synchronous Self-Similarity Matrix (`maple-looper`), equal-power crossfaded at 48 kHz, and strictly truncated at `loop_end` (zero outro gap in Godot 4).
2. **Engine-Ready Out of the Box**:
   - `<id>.ogg`: Full track with natural intro + stream-level `LOOPSTART` / `LOOPLENGTH` Vorbis tags (plug-and-play in **RPG Maker MV/MZ** and **Godot 4**).
   - `<id>-loop.ogg`: Pure loop body (zero-code `AudioSource.loop = true` in **Unity** and **Ren'Py**).
3. **Game-Mix Mastered**: Calibrated to **`-16.0 LUFS / <= -1.0 dBTP`** so combat SFX and character dialogue stay clear.
4. **Dual-Tier Transparent Licensing & Steam AI Disclosure**:
   - **20 Standard Tracks (`CC0 1.0`)**: Public domain commercial use with zero attribution required.
   - **10 Flagship Tracks (`CC BY 4.0`)**: Curated centerpiece tracks requiring credit: `Music by AI王紫楓 (Purple Maple) — https://bgm.ai-purplemaple.com`.
   - Every track discloses local MIT-licensed **ACE-Step 1.5** provenance and provides a 1-click **Steam Pre-Generated AI Content** disclosure template.

---

## Install & Use `maple-looper` (Zero-Bloat NumPy + FFmpeg)

Turn any raw `.wav`/`.mp3` into a game-ready seamless OGG with RPG Maker `LOOPSTART`/`LOOPLENGTH` tags, `-16 LUFS` loudness, waveform peaks, and mathematical seam click QA:

```bash
pip install git+https://github.com/tbpfs/purplemaple-bgm.git

maple-looper cut raw_battle.wav \
  --out-dir ./rendered \
  --id my-boss-01 \
  --bpm 156 \
  --key "D Minor" \
  --license CC0-1.0
```

Only requires **Python 3.10+**, **NumPy**, and **FFmpeg/FFprobe** — no `librosa` or `numba` compilation headaches.

---

## AI Coding Agent Quick-Fetch (`/catalog.json`)

Point **Cursor**, **Claude Code**, or **Antigravity** to our machine-readable catalog:

```text
Catalog URL: https://bgm.ai-purplemaple.com/catalog.json
Download Full (Intro + Loop Tags): https://bgm.ai-purplemaple.com/dl/<track-id>.ogg
Download Loop-Only (Unity/HTML5):  https://bgm.ai-purplemaple.com/dl/<track-id>-loop.ogg
Download Genre ZIP Pack:           https://bgm.ai-purplemaple.com/packs/<pack-id>.zip
```

---

## 10 Anime Game Genre Packs (Wave 1: 30 Tracks)

| # | Pack | URL | Licenses |
| :-: | :--- | :--- | :--- |
| 01 | JRPG Battle | [bgm.ai-purplemaple.com/packs/jrpg-battle/](https://bgm.ai-purplemaple.com/packs/jrpg-battle/) | 2× CC0 1.0 + 1× CC BY 4.0 |
| 02 | Anime Boss & Dark Castle | [bgm.ai-purplemaple.com/packs/anime-boss/](https://bgm.ai-purplemaple.com/packs/anime-boss/) | 2× CC0 1.0 + 1× CC BY 4.0 |
| 03 | Mecha & Orbital Action | [bgm.ai-purplemaple.com/packs/mecha-action/](https://bgm.ai-purplemaple.com/packs/mecha-action/) | 2× CC0 1.0 + 1× CC BY 4.0 |
| 04 | Cyberpunk & Midnight City | [bgm.ai-purplemaple.com/packs/cyberpunk-city/](https://bgm.ai-purplemaple.com/packs/cyberpunk-city/) | 2× CC0 1.0 + 1× CC BY 4.0 |
| 05 | Wagakki & Sakura Fantasy | [bgm.ai-purplemaple.com/packs/wagakki-fantasy/](https://bgm.ai-purplemaple.com/packs/wagakki-fantasy/) | 2× CC0 1.0 + 1× CC BY 4.0 |
| 06 | Fantasy Town & Tavern | [bgm.ai-purplemaple.com/packs/fantasy-town/](https://bgm.ai-purplemaple.com/packs/fantasy-town/) | 2× CC0 1.0 + 1× CC BY 4.0 |
| 07 | Visual Novel Daily & VTuber | [bgm.ai-purplemaple.com/packs/vn-daily/](https://bgm.ai-purplemaple.com/packs/vn-daily/) | 2× CC0 1.0 + 1× CC BY 4.0 |
| 08 | Visual Novel Emotional | [bgm.ai-purplemaple.com/packs/vn-emotional/](https://bgm.ai-purplemaple.com/packs/vn-emotional/) | 2× CC0 1.0 + 1× CC BY 4.0 |
| 09 | Anime Chiptune & Pixel | [bgm.ai-purplemaple.com/packs/anime-chiptune/](https://bgm.ai-purplemaple.com/packs/anime-chiptune/) | 2× CC0 1.0 + 1× CC BY 4.0 |
| 10 | Mystery, Dungeon & Title | [bgm.ai-purplemaple.com/packs/mystery-system/](https://bgm.ai-purplemaple.com/packs/mystery-system/) | 2× CC0 1.0 + 1× CC BY 4.0 |

---

## Creator Ecosystem
- **Official Hub**: [ai-purplemaple.com](https://ai-purplemaple.com/)
- **Vocal Discography & Custom Commissions**: [ai-purplemaple.com/music.html](https://ai-purplemaple.com/music.html)
- **Instant Commission Quote Calculator**: [quote.ai-purplemaple.com](https://quote.ai-purplemaple.com/)
- **X (Twitter)**: [@tbpfs1](https://x.com/tbpfs1)

---

本文档为研究用途的原文存档，版权归原方。
