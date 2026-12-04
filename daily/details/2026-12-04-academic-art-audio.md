# 2026-12-04 详尽情报｜学术与美术音频管线（条目 16~22）

> 速览索引：../2026-12-04.md 第三节（条目 16~22）；本文是侦察完整报告的归档展开；源文原文归档见 sources/ 下 2026-12-04-*.md（本 lane 共 7 份，全部为美术/音频管线工具，无论文）。
> 纪律：抓取窗口 ≥2026-12-03T01:00Z（UTC）；每条附原始 URL + 抓取日期（2026-12-04）；引文一律从 sources 归档「原文全文存档（逐字）」区照录（保留原样含 markdown 标记，条目 19 中文原文照录）；只录侦察时实际抓到的内容，缺失处明确写「未及抓取」，禁止编造补齐。

本日 lane ③ 结构与 12-03 相反：12-03 是学术 7 篇论文 + 美术音频 2 条（pixelkit / sigil-loom），本日学术 0 + 美术音频 7。两条主线：其一，像素管线「生成 → 图集 → 后处理 → 中间帧」补环——sprite32 补原生 32×32 生成、sprite-atlas-kit 补生图到可切图集的规格层、undithered 补降色/抖动后处理、spritesmear 补快速运动中间帧；其二，音频基建零起步的最小闭环——purplemaple-bgm 给无缝循环 BGM 库与循环验证 CLI、pocket-counter-godot 给按动作播 SFX 的播放层、spritefy 以远程 MCP 形态覆盖美术+音频生成（仅存档）。建议等级分布：5 条 ★ 可直接试装 + 1 条值得深挖 + 1 条仅存档。

---

## 条目 16｜sprite32：文本生成 32×32 像素画的开源扩散模型（★ 可直接试装）

- **类型**：开源扩散模型 + 权重 + 数据集文档（文本 → 32×32 RGBA 像素画）
- **来源 URL**：https://github.com/danemarguglio/sprite32（权重 HuggingFace danemarguglio/sprite32；在线试用 sprite32.com）
- **抓取日期**：2026-12-04

### 背景定位
repo 本体创建于 2026-11-16（窗外），本条锚定窗内 2026-12-03T14:16Z 的 HN Show HN（id 50746026）收录。定位：不从大模型输出缩小凑数，而是从零训练、直接在 32×32 像素网格上工作的专用扩散模型——像素画生成被当成一等公民对待。Apache-2.0。

### 机制与数据
UNet 直接作用像素、无 VAE：1.0 为 143M 参数，1.1 为 160M；文本编码用冻结的 Qwen3-4B。1.0 base 需 35 步两段（生成 + 引导精修）；1.0 fast 是同一 UNet 再训一段，一次 pass 出引导后结果、12 步搞定，CPU 实测 0.70 s/张、峰值 2.6 GiB（16 核口径）。1.1 训练集扩到 2,630,077 张（1.0 为 654k 张无 AI 图）：57.5% 曝光权重（600,585 张）来自 1.0 人工精选图，11.5%（1,405,308 张）为 AI 生成 16×16（Angais/pixel-art-atlas-1.4m，卡面 CC0 但生成模型许可条款仍适用，已加权降权）。代价：FID 8.15 比 1.0 的 6.83 差，文字拼写 74% 对 41% 大幅改善。配套 SOURCES.md / attribution.tsv.gz / NOTICE.md / DATASHEET.md 数据分账四件套；consistent.py 同噪声共享做多图一致性。

### 原文引文
> Text in, 32x32 RGBA sprite out: pixel art, icons, emoji and short bits of text.

（译：文本进，32×32 RGBA 精灵出：像素画、图标、emoji 和一小段文字。）

> **1.0 fast** is 1.0's UNet, trained a little further so that it gives the guided result in one pass instead of two, and it gets by on 12 steps instead of 35.

（译：1.0 fast 是 1.0 的 UNet 再多训了一点，让它不用两段而是一次 pass 就给出引导后的结果，并且 12 步就够、不再需要 35 步。）

### 团队关联
团队像素管线生成环节目前靠生图模型 + 缩小，真 32×32 原生输出直接补这个环。CPU 推理 2.6 GiB 峰值落在 8 核无 GPU runner 能力内——但官方 0.70 s/张是 16 核实测，本机 8 核预期更慢，时间预估按更慢口径。Apache-2.0 无许可负担；训练数据分账四件套是 AI 生成资产披露的现成样板，Steam AI 披露可直接对照。

### 建议动作
exp 小样：装依赖、从 HF 拉 1.0 fast 权重，跑 10 条团队常用 prompt（图标/物品/表情类），`/usr/bin/time -v` 记录峰值内存——通过标准：≤3 GiB、批量可完成、抽检文字可读。可用再评 1.1 与 consistent.py。注意：sprite32.com 在线试用与权重下载本日均未验（未及抓取），小样时先补。

---

## 条目 17｜spritesmear（SpriteSmear）：像素动画 smear frames 生成器（★ 可直接试装）

- **类型**：CLI + Electron GUI 工具（像素动画中间帧/残影帧生成）
- **来源 URL**：https://github.com/Jason-Bloomer/SpriteSmear
- **抓取日期**：2026-12-04

### 背景定位
repo 2026-12-03T15:22:35Z 窗内。smear frames（残影/拉伸帧）是逐帧动画表现快速运动的经典手法，手工画费时；本工具自动化它：量测精灵各部件在帧间的运动，找出快到肉眼跟不上的位移，在那里加 smear。MIT。

### 机制与数据
block matching 逐部件估运动矢量（非整帧单一位移）；「fast = 位移超过自身厚度」判定驱动 smear 生成；弧线运动做旋转拟合。像素纪律三件套：Palette lock 锁定输出色板、淡化用抖动而非半透明、OKLab 色彩空间。CLI 与 GUI 同引擎（src/core 无 DOM 纯 JS），可无头批跑；导出 Aseprite hash/array JSON 且每帧带 `smear` 字段；中间帧可借时间（output.timing=split）；支持 .gpl/.pal/.hex 调色板文件。

### 原文引文
> Sprite Smear generates **smear frames** for pixel-art sprite animations.

（译：Sprite Smear 为像素画精灵动画生成残影帧。）

> With **Palette lock** on, every generated pixel is a color from your sprite (or from a palette file you load). Fades use dithering instead of semi-transparency, so the output is still clean pixel art.

（译：开启 Palette lock 后，每个生成像素都取自你的精灵（或你加载的调色板文件）。淡化用抖动而不是半透明，所以输出仍然是干净的像素画。）

### 团队关联
与团队 Aseprite 自编译版工作流直接咬合：Aseprite JSON 导出 + 每帧 smear 标记，导入后可在 Aseprite 里继续修；.gpl 与团队已有调色板资产同格式。CLI 无头形态符合 runner 批处理心智（薄 MCP「只传参数」边界内的候选形态）。smear 帧是像素动画质感的低成本杠杆，动画产能瓶颈处收益最直接。

### 建议动作
exp 小样：npm 装 CLI，取团队现成 4~8 帧动画（如挥砍）生成 smear 中间帧并导出 Aseprite JSON，在 Aseprite 里核对：色板未溢出、每帧有 smear 标记、帧序正确。通过标准：输出可直接当动画帧用、无需手工重绘。GUI/Electron 部分不装不测（GUI 实测与 CI 产物下载均未及抓取）。

---

## 条目 18｜undithered（Undithered）：53 种抖动算法工作室 + CPU 无头 CLI（值得深挖）

- **类型**：开源桌面工具（LÖVE GUI 工作室 + Rust 无头 CLI）
- **来源 URL**：https://github.com/subsurfmod/Undithered
- **抓取日期**：2026-12-04

### 背景定位
repo 2026-12-03T12:48:11Z 窗内，1 star 新仓库。定位是「非破坏 Rust + LÖVE2D 抖动、谱磷光合成、信号处理与多轨视频编辑工作室」，功能面远超团队所需——团队只取两块：53 种抖动算法分类法（当选型目录）+ CPU 无头 dither-cli（当 CI 批处理工具）。GPL-3.0。

### 机制与数据
53 算法四组：Ordered & Blue Noise 16（含 64×64 void-and-cluster 蓝噪声、时序 R2 蓝噪声）、Error Diffusion 16（Floyd-Steinberg / Atkinson / Ostromoukhov 等，扫描序与边界策略可配）、Halftone/Print/Stipple 10、Spectral Phosphor & Signal 11。调色板工程：OkLab / CIELAB / Linear / sRGB / Redmean 五种匹配度量 + Median-Cut / OkLab K-Means 提取 + .gpl/.hex/.pal 读写。dither-cli 三命令：`benchmark 640 800`、`image input.png output.png --preset spectral_phosphor_floral_v1`、`image input.png output.png --algo Bayer4 --palette mono_1bit`。依赖 Rust + LÖVE 11.5 + FFmpeg + zenity（CLI 只需 Rust 编译产物 + FFmpeg 解码）。

### 原文引文
> <strong>Non-destructive Rust + LÖVE2D dithering, spectral phosphor synthesis, signal-processing, and multi-track video editing studio.</strong>

（译：非破坏的 Rust + LÖVE2D 抖动、谱磷光合成、信号处理与多轨视频编辑工作室。）

> - **`DITHER GALLERY`**: Full-canvas live visual browser rendering all **53 algorithms** on the studio test image without wiping existing FX passes.

（译：DITHER GALLERY：全画布实时浏览器，在工作室测试图上渲染全部 53 种算法，且不抹掉既有 FX pass。）

### 团队关联
GPL-3.0 红线按规约处理：只做进程边界隔离——当独立 CLI 调用（输入文件 → 输出文件），其 Rust/Lua 代码绝不链接或移植进 MIT 工程，产物 PNG 归团队。.gpl 与团队 aseprite-reduce-colors-oklab 同格式，已有调色板资产直接复用。与已归档 imersa-dithering-guide（理论）、dotflare（工具）互补：这里是第三块拼图——可执行参考实现。GUI/视频 NLE 与团队无关（h264_nvenc 需 GPU，runner 无 GPU 走非 NVENC 路径）。

### 建议动作
深挖小样：只编译 rust-core（跳过 GUI），跑 `benchmark 640 800` 记录 8 核耗时，再对一张团队 64×64 精灵跑 `--algo Bayer4 --palette mono_1bit`，与 Aseprite 手工降色并排比对。通过标准：CLI 三命令如宣称工作、输出像素级干净。注意 `--algo`/`--palette` 完整取值表 README 未给，以仓库注册表为准（未及抓取）。

---

## 条目 19｜sprite-atlas-kit：生图 → 引擎就绪图集的提示词工程套件（★ 可直接试装）

- **类型**：提示词工程套件（规格 JSON + prompt 模板 + 布局参考图清单，零运行时）
- **来源 URL**：https://github.com/one241/sprite-atlas-kit
- **抓取日期**：2026-12-04

### 背景定位
repo 2026-12-03T06:24:18Z 窗内。用生图模型做角色动画的三大失败——每帧不像同一角色、帧数说不清、出图不能切——本套件拆开各治一条，产出 1 角色 9 动画 57 帧的 8×9 图集（单元格 192×208，整图 1536×1872，背景键 cyan `#00FFFF` 供去背）。纯文本仓库 MIT，无代码无大资产。

### 机制与数据
三条对策：身份一致性 → canonical base 角色基准图 + identity lock（prompt 明禁重设角色）；帧数确定性 → 规格落成数据 `spec/atlas.json`（每状态帧数、格子位置、安全边距写死，prompt 只是把规格念给模型）；可切性 → 每次出图附 layout guide（帧数、槽位间距、居中、留白），输出保持等宽等高横条。`spec/jobs.json` 写成 10 任务 DAG（1 base + 9 行，带 depends_on 与并行标记）。四段式 prompt：身份锁 → 风格契约（粗 1-2px 阶梯描边、有限色板、平涂赛璐璐 + 明确禁止项清单）→ 帧数与排布 → 输出约束。示例是宠物/吉祥物类（Codex 桌面宠物格式），换人物或道具需重写 `pet_notes` 与风格契约，流程不变。

### 原文引文
> - **base 决定上限**。base 里含糊的地方（耳朵形状、眼睛高光、尾巴）会在 9 行里被放大 9 次。

（中文原文照录。）

> - 生图模型对“精确 8 帧”这类计数只能近似，仍需人工或脚本复核帧数与对齐。

（中文原文照录。）

### 团队关联
图集拼合与抠背脚本不在仓库——团队 runner 已有 magick，cyan 抠背 + 192×208 网格切图各一条命令，缺口正好补上。10 任务 DAG 与团队 CI 心智一致（base 是关键路径、9 行动画可并行），可映射到 exp 分支批量生图脚本。「失败模式分解 + 规格即数据」框架可整体搬进团队任何生图管线。

### 建议动作
exp 小样：fork 进 exp 分支当 prompt 模板库；只跑 1 base + 1 行（idle 6 帧），出图后用 magick 按 192×208 切图 + cyan 抠背，人工复核帧数与对齐（生图对精确帧数只能近似）。通过标准：切出的 6 帧无需手工修即可入 Godot SpriteFrames。示例图集 PNG（1536×1872）未下载（大资产纪律）、README.en.md 未抓（未及抓取）。

---

## 条目 20｜spritefy：AI 游戏资产生成的远程托管 MCP 服务目录（仅存档）

- **类型**：远程托管 MCP 服务的公开目录仓库（SaaS，无本地代码）
- **来源 URL**：https://github.com/spritefy-dev/spritefy-mcp（服务文档 https://spritefy.com/mcp；端点 https://mcp.spritefy.com/mcp）
- **抓取日期**：2026-12-04

### 背景定位
repo 2026-12-03T14:25:55Z 窗内，纯文档仓库（stars 0）。它本身不是工具，是 Spritefy 生成服务的 MCP 接口 listing：一条远程 MCP 覆盖美术+音频（精灵与精灵动画、瓦片集、UI、背景、PS1 风格低模、VFX、音乐、语音），并按 Unity / Unreal / Godot / GameMaker / 纯文件给导出清单。仓库文档 MIT，服务本体商业条款，生成消耗付费 credits。

### 机制与数据
9 工具：`generate_visual_asset`（`modelStyle: "psx"` 出 PS1 低模）、`generate_animation_asset`、`generate_audio_asset`、`get_generation_result`（轮询）、`list_asset_exports`（列全部可下载物）、`get_asset_export_manifest`（按引擎出导入计划）、`pixelate_vfx_export`（VFX 精确切 16/32/64 帧）、`list_asset_library`、`get_asset`；另 6 个 prompts（`character_with_walk_cycle`、`tileset_for_level`、`pixel_vfx`、`psx_model`、`game_music`、`export_for_engine` 命名工作流）+ 4 resources。接入：Streamable HTTP，OAuth 或 `x-spritefy-mcp-key` 头鉴权。

### 原文引文
> Make game assets from your AI app: sprites and sprite animations, tilesets, UI, backgrounds, 3D models (including PS1-style low-poly characters and props), VFX, music and voice. Then export them for Unity, Unreal, Godot, GameMaker or as plain files.

（译：用你的 AI 应用做游戏资产：精灵与精灵动画、瓦片集、UI、背景、3D 模型（含 PS1 风格低模角色与道具）、VFX、音乐与语音。然后导出给 Unity、Unreal、Godot、GameMaker 或作为纯文件。）

> - `pixelate_vfx_export` turns a VFX spritesheet into exact 16×16, 32×32 or 64×64 pixel frames.

（译：pixelate_vfx_export 把一张 VFX spritesheet 精确切成 16×16、32×32 或 64×64 像素帧。）

### 团队关联
数据边界红线：prompt、参考图、生成结果全部出境第三方云；API key 属凭证，按规约只放运行机环境变量、绝不进仓库文件；团队 MCP 白名单不含此类 SaaS 生成服务——形态虽与薄 MCP「只传参数」相似，但出境 + 商业 SaaS 需先过人工评审，故仅存档。零成本可借鉴两点：`get_asset_export_manifest` 的「manifest 即文档」交付设计，可对照改进团队 MinIO 产物清单；云侧像素精确切帧可当团队 magick 切图脚本的互为校验基准。

### 建议动作
不接入。仅记入观察名单：(1) 跟踪「资产生成 SaaS 全链路 MCP 化」的接口形态演化；(2) 若未来确需评估，先过数据边界人工评审 + 查 pricing，再谈小样。服务未连接、未生成、未查价（均未及抓取，能力为 README 自述）。

---

## 条目 21｜purplemaple-bgm：30 首无缝循环二次元 BGM 库 + maple-looper CLI（★ 可直接试装）

- **类型**：BGM 资产库（30 首 OGG）+ Python CLI 工具（循环定位/验证）
- **来源 URL**：https://github.com/tbpfs/purplemaple-bgm（在线试听 bgm.ai-purplemaple.com/ 与 /catalog.json）
- **抓取日期**：2026-12-04

### 背景定位
repo 2026-12-03T23:54:55Z 窗内。切入点是免费 BGM 门户的通病：流媒体响度、结尾带淡出，进引擎循环打磕碰、还压对白。本库全部按游戏循环 BGM 标准制作：ACE-Step 1.5 AI 生成（已披露）+ 数学验证的无缝循环。许可：20 首 CC0 + 10 首 CC BY。

### 机制与数据
循环保证三步：beat 同步自相似矩阵找最佳循环点（maple-looper 实现）、48 kHz 等功率交叉淡化、严格在 `loop_end` 截断（Godot 4 零尾部空隙）。交付：Vorbis 流级 `LOOPSTART` / `LOOPLENGTH` 注释，Godot 4 导入即插即用。响度 −16.0 LUFS、真峰值 ≤ −1.0 dBTP。maple-looper：Python 3.10+ / NumPy / FFmpeg，无 librosa / numba 依赖。附带 Steam AI 披露模板。

### 原文引文
> Most free game BGM portals distribute streaming-loudness (`-14 LUFS`) MP3s with fade-out endings that stutter in game engines and overpower dialogue.

（译：多数免费游戏 BGM 门户分发的是流媒体响度（-14 LUFS）、结尾带淡出的 MP3——在游戏引擎里循环会打磕碰，还会盖过对白。）

> 1. **Mathematically Verified Seamless Loop**: Bar-aligned via beat-synchronous Self-Similarity Matrix (`maple-looper`), equal-power crossfaded at 48 kHz, and strictly truncated at `loop_end` (zero outro gap in Godot 4).

（译：数学验证的无缝循环：经 beat 同步自相似矩阵（maple-looper）对齐小节，48 kHz 等功率交叉淡化，并严格在 loop_end 截断（Godot 4 中零尾部空隙）。）

### 团队关联
团队音频基建为零，本条是「最小闭环」素材：CC0 部分无署名负担可直接进 exp demo；流程价值大于资产价值——循环点算法 + Vorbis 流注释 + LUFS 口径，是团队自建 BGM 管线的现成参考实现。响度差一档：库是 −16 LUFS（对白友好口径），团队 Music 目标 −20 LUFS，导入后需再降约 −4 LU 并复验峰值 ≤ −1 dBFS。

### 建议动作
exp 小样：取 3 首 CC0 曲目，Godot 4.7.2 里各建循环播放跑 10 分钟，核对无缝（无磕碰、无渐弱）；FFmpeg 验证 `LOOPSTART` 注释在位。通过标准：三首全部无感循环。30 首 OGG 本体与 /catalog.json 未抓、循环未实测（未及抓取），小样时补。

---

## 条目 22｜pocket-counter-godot：Godot 一次性音效播放插件（gesture/takes/voice pool）（★ 可直接试装）

- **类型**：Godot addon（GDScript，一次性音效/SFX 播放管理）
- **来源 URL**：https://github.com/VpitonAI/pocket-counter-godot（在线 demo：pocket-counter.vincentpiton.workers.dev/）
- **抓取日期**：2026-12-04

### 背景定位
repo 2026-12-03T23:37:53Z 窗内。解决 UI / 库存 / 商店音效的老三样痛点：同名音效重复播放的叠音、随机变体的组织、并发上限。作者用「gesture（动作）→ takes（变体）→ voice pool（声部池）」三层模型收口。代码 MIT；附带 6 个演示 WAV 单独许可（可商用但条款独立）；README 披露 AI 程序化合成。

### 机制与数据
`PocketCounterPlayer` + `PocketCounterGesture`（Id + Takes）：一个 gesture 挂多个 take（变体），每次触发选一条不同音频流——重复引用同一 take 算同一份；每个 gesture 保持独立历史；voice pool 满时复用最旧的 player；`stop_all()` 静掉全部活动声部；Bus / Max Voices / Volume Db 可配。返回值可判空做分支。附 headless 冒烟测试（`--import` + `--script res://tests/smoke.gd`），Godot 4.6.2 实测通过。

### 原文引文
> Play inventory and shop sounds by action name. Give an action two or more different audio streams and the player chooses a different stream on the next trigger.

（译：按动作名播放库存与商店音效。给一个动作两条以上不同音频流，播放器下次触发就会换一条。）

> `play_gesture()` returns the selected `AudioStream`, or `null` for an unknown or empty gesture.

（译：play_gesture() 返回选中的 AudioStream，手势未知或为空时返回 null。）

### 团队关联
正补团队音频基建第一块短板：团队 LUFS 目标体系（SFX −20 / Voice −16 / Music −20 / Ambience −24，峰值 ≤ −1 dBFS）要先有「按动作播 SFX + 变体轮换 + 并发上限」的播放层，本插件是这个层的小而完整实现。headless 冒烟测试与 runner CI 心智一致，可直接挂进 exp_pipeline。非 .NET 纯 GDScript，与团队 Godot 4.7.2（2D、非 .NET）栈兼容；但作者实测 4.6.2，4.7.2 未验证——小样第一步就是版本验证。

### 建议动作
exp 小样：addon 拷进团队 exp 工程，注册 2 个 gesture（各 3 takes），headless 跑其 smoke.gd，再写 5 行脚本连续触发 10 次验证变体轮换与 pool 复用。通过标准：4.7.2 下 smoke 全绿、连续触发无同 take 连放、pool 满后复用最旧行为符合预期。demo ZIP 未下载未听（未及抓取）。

---

## 检索覆盖

### 学术线负发现（arXiv：9 组查询 291 条解析，0 窗内）
arXiv 9 组查询（gr / sd / levelgen / procgen / procgen2 / pixelart / gametest / gameagent / videogame）全部完成：291 条解析，0 条窗内（V1-IN 与 V2-REPL 均零）。各查询最新 v1 时间戳：gr 2026-12-02T16:51Z、sd 2026-12-02T16:56Z、levelgen 2026-11-30、pixelart 2026-11-29、videogame 2026-11-30、gameagent 2026-11-27、gametest 2026-10-05。cs.SD 连续两天零收录（复查并入此项）。结论：学术面零收录是正常回落节奏，非漏检——窗口起点前的 12-02 傍晚（UTC）有一波集中放出，窗内尚未接上新一波。

### 美术/音频管线检索覆盖
7 条全部窗内：sprite-atlas-kit 2026-12-03T06:24Z（MIT）、undithered 2026-12-03T12:48Z（GPL-3.0）、sprite32 锚定窗内 HN Show HN 2026-12-03T14:16Z id 50746026（Apache-2.0，repo 本体 2026-11-16 窗外）、spritefy 2026-12-03T14:25Z（文档 MIT / 服务商业条款）、spritesmear 2026-12-03T15:22Z（MIT）、pocket-counter 2026-12-03T23:37Z（MIT + 演示 WAV 单独商用许可）、purplemaple 2026-12-03T23:54Z（CC0×20 + CC BY×10）。许可分布：MIT×4 / Apache-2.0×1 / GPL-3.0×1 / 文档 MIT+商业条款×1。与 12-03 基线零重叠（12-03 学术 7 篇论文 + pixelkit / sigil-loom 两编辑器，本日无一重合）。

### 考虑过未收录（附原因）
- cipherfall-tcg/pixel-forge：仓库创建 2026-12-03T00:57:11Z，在窗口起点（01:00Z）前 3 分钟，弃。
- Shilo/pixiful：浏览器像素编辑器（2026-12-03T14:31Z，1 star，TS，MIT）——12-03 编辑器条目已饱和（pixelkit / sigil-loom / pixel-craft / pixel-drawer），弃录留痕。
- HN 非候选：Cardgine（桌面引擎，1 分）、DepthField Photo、DirectX SM 6.10 GA——非本 lane 范围。
- itch.io / Kenney / OpenGameArt CC0 包：itch 默认列表 36 包全为常青热门无日期（newest 排序 URL 403）；OGA 排序参数被忽略、首页日期全在 10-11 月；Kenney assets 页 JS 渲染无服务端日期、/news 404——三站均无法判窗，弃录。
- FMOD / Wwise 中间件与 Godot 音频插件检索：仅 2026.1 周期旧闻与 Bose 收购 Firelight 旧闻，无窗内新闻，负发现。
- HN 关键词补扫 11 组：窗内 12 hits 全为 ≤5 分误配（sprite32 已录除外），负发现。
- s_aseprite / s_tilemap GitHub 搜索 total_count=0：真零，非检索错误。

### 未及抓取清单
- sprite32：sprite32.com 在线试用未实测；HF 权重下载未验；HN 评论未抓（仅 id + 时间戳）。
- spritesmear：Electron GUI 未实测；CI 产物未下载。
- undithered：rust-core 编译实跑未做；`--algo` / `--palette` 完整取值表 README 未给（以仓库内注册表为准）。
- sprite-atlas-kit：示例图集 PNG（1536×1872）未下载（大资产纪律不入 Git）；README.en.md 未抓。
- spritefy：服务未连接、未生成、未查价；全部能力为 README 自述。
- purplemaple-bgm：30 首 OGG 本体与 /catalog.json 未抓；循环效果未实测。
- pocket-counter-godot：demo ZIP 未下载未听；smoke 实跑未做；Godot 4.6.2 实测、团队 4.7.2 未验证。
