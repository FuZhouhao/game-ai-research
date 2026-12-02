# 源文归档｜music-skill v0.10.0：Surge 补丁「持续音」字符词与 1323 补丁重测（昨日 v0.7.0 之后的增量）（GitHub 发布页）
- **原始 URL**：https://github.com/owoevan-dev/music-skill/releases/tag/v0.10.0
- **抓取日期**：2026-11-28（原文发布/创建：2026-11-26）
- **类型**：发布页
- **作者/发布方**：owoevan-dev
- **关联条目**：daily/2026-11-28.md 条目 25；详尽版 daily/details/2026-11-28-audio-publishing-tools.md
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点
（以下要点为本团队提炼，细节以文末「原文全文存档」为准；关键引语保留英文原句。）
- 昨日条目记录为 v0.7.0，本版为 v0.10.0（2026-11-26T21:57Z 发布），属同仓新版本号增量，符合收录规则。
- Surge 补丁新增 "held-note" 字符词族：decays / darkens / brightens / pitch blip / pitch steps / level swings / pitch swings / brightness swings / inharmonic——把长音的时域演化变成可文字声控的维度。
- 新 CLI 过滤：sounds --character 与 sounds --without，按角色特征筛音色。
- 1323 个补丁在"该声部实际听到的八度"重测 brightness / attack / tail / width 四参数。
- 命名规范化：start 以 surge:<id> / synth:<preset> 引用音色；FluidSynth 升至 2.6.3。

## 原文全文存档

> 以下为 2026-11-28 经 GitHub API /releases/tags/v0.10.0 抓取发布正文 的原文正文存档，尽量保留原文结构与措辞；版权仍归原发布方，仅供团队内部研究借鉴，完整原文以上方 URL 为准。

Choosing sounds by what a held note does, the Surge catalog measured where a part plays a patch, and FluidSynth 2.6.3.

- **What a held note does, for every Surge patch.** Nine words: `decays`, `darkens`, `brightens`, `pitch blip`, `pitch steps`, `level swings`, `pitch swings`, `brightness swings` and `inharmonic`. `sounds --character` finds them, and `sounds --without` leaves them out, as for a pad meant to hold still.
- **The catalog measures each patch where a part plays it.** The patches built an octave from their key (1,323 measured) had been measured an octave away; their brightness, attack, tail, width and held-note words are now those of the octave a part hears.
- **`start` names any sound a part plays**, the way `audition --sounds` writes it (`surge:<id>`, `synth:<preset>`, `soundfont:<bank>:<n>:<program>`), and writes the first `song.json` itself instead of running `compose.py`.
- **`review` asks when a part's notes and its sound disagree:** notes too short for a slow attack, long held notes on a sound that dies away. It does not ask where the sustain pedal, a macro or the mod wheel changes how the patch plays, nor on a patch whose envelopes a note's velocity or key moves.
- **A later session finds the configuration** through `MUSIC_SKILL_CONFIG` when `--config` is left out.
- **Files from elsewhere.** The composition script imports nothing from its own folder, the setup runs pip and finds system programs without the working folder, `words` tells a record it finds as its record has it, and a configuration inside a piece's folder is named in a warning. The READMEs name every host the setup downloads from.
- **FluidSynth 2.6.3 on Windows**, with its security fixes.

What may ask something of an existing setup: renders differ slightly from 0.9.3's under FluidSynth 2.6.3, and a setup run again synthesizes every part again once, as its cache key names the FluidSynth build. Where Surge XT is missing, a part on one of 59 basses that names no fallback now falls back to the other built-in preset. `sounds` may list other patches for the same query, as the catalog's figures changed.

The [changelog](https://github.com/owoevan-dev/music-skill/blob/main/CHANGELOG.md) has the details.


## 存档说明
本文为团队研究存档：上方「原文全文存档」为抓取时点的正文快照（GitHub API /releases/tags/v0.10.0 抓取发布正文），「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。
