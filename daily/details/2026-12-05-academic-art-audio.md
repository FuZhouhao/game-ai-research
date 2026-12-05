# 2026-12-05 详尽情报｜学术与美术音频管线（条目 20~27）

> 速览索引：../2026-12-05.md 第三节（条目 20~27）；本文是侦察完整报告的归档展开；源文原文归档见 sources/ 下 2026-12-05-*.md（本 lane 共 8 份：像素/特效工具 4 + 音频 2 + arXiv 基准论文 2）。
> 纪律：抓取窗口 >2026-12-04T01:00Z（UTC）；每条附原始 URL + 抓取日期（2026-12-05）；引文一律从 sources 归档「原文全文存档（逐字）」区照录（保留原样含 markdown 标记；条目 26/27 为 arXiv abs 页摘要逐字，正文未抓取，引文注明摘要级）；只录侦察时实际抓到的内容，缺失处明确写「未及抓取」，禁止编造补齐。

本日 lane ③ 学术 2 + 美术音频 6，与 12-04（学术 0 + 美术音频 7）合看互为镜像：两天的学术「真空」由 arXiv submittedDate 索引滞后公告数小时解释——本日严格窗 14 组查询全 0 系假零，改补窗口径收录随 12-04T01:00Z 公告批次提交的 2 篇基准论文（条目 26/27，submitted 12-03；12-03 期有同口径先例），均无代码仅存档。美术音频主线一：像素管线重心从「生成」转向「生成后」——pixelcore 补光照（算出来而非画出来）、PixelRefiner 补清洁、sprite-sheet-inspector 补 QA、Jeff-FX-forge 补特效供给，「生成后」四环节同窗凑齐；四条工具的共同特征是全 CPU/浏览器可跑、多数直出 Godot/Aseprite 格式，与 runner 无 GPU 约束精确咬合，这是本 lane 的趋势主线。主线二：音频零基础的团队出现两条代码路线——blink-sound-pack（纯 numpy 合成 SFX）与 chipwave（种子确定性运行时 chiptune），都以代码为媒介、都 MIT、都零素材依赖，「合成」与「运行时生成」成为买/下素材之外的音频冷启动新选项。建议等级分布：4 条 ★ 可直接试装 + 2 条值得深挖 + 2 条仅存档。

---

## 条目 20｜pixelcore：光照「算出来而非画出来」的像素游戏 Agent Skill（★ 可直接试装）

- **类型**：Claude Agent Skill + 零依赖 WebGL2 像素引擎（SKILL.md + references + 约 145 个 ES 模块 + Node 无头脚本集）
- **来源 URL**：https://github.com/xikhar/pixelcore
- **抓取日期**：2026-12-05

### 背景定位
repo 创建 2026-12-04T00:52:37Z（窗起点前约 8 分钟），首批 push 01:06:22Z 落窗内、首日 252 star，窗内活跃锚点收录。定位：像素 AI 化最完整的 Agent Skill——帧不抠自 sprite sheet 而是「算」出来（原语构成详见引文），2D 光是算的不是画的。MIT。

### 机制与数据
约 145 个零依赖 ES 模块（WebGL2 + Web Audio）；光算子九项 deferred 2D light 实时计算后 palette snap 进既定调色板，`paintSurface(shape, form, material)` 一口 API；深度平面管视差/雾。14 个 Node 无头脚本。预算时钟：静帧约 45 分钟、循环/影片/小游戏约 90 分钟——发布方自述未实测，到约 80% 预算即交付并交代查/未查。`record.mjs` 出 MP4/GIF 带 seam and boil verdict。依赖 Node 22+ + Chrome/Chromium，`selftest.mjs` 验机。

### 原文引文
> Nothing is drawn from sprite sheets. Every frame is composed from a small set of general primitives: depth planes; surfaces with a shape, a form and a material; light operators (key, fill, lamps, cast and contact shadow, haze, reflection, gloss, light through, bloom); and motion operators for any painted shape. A bundled zero-dependency WebGL2 engine computes the light, so it is never painted in, and snaps the lit frame to a deliberate palette.

（译：任何帧都不从 sprite sheet 抠。每一帧都由一小组通用原语组合而成：深度平面；带形状、形体与材质的表面；光算子（主光、补光、灯具、投射与接触阴影、霾、反射、光泽、透光、泛光）；以及作用于任何绘制形状的运动算子。内置的零依赖 WebGL2 引擎计算光照——所以光从来不是画上去的——并把打光后的帧收进一个刻意设定的调色板。）

> Without a stated budget it plans about 45 minutes for a still or a UI screen and 90 for a loop, a film or a small game, and tells you so.

（译：没有声明预算时，它为静帧或 UI 屏规划约 45 分钟、为循环/影片/小游戏规划 90 分钟，并且会告诉你这一点。）

### 团队关联
手工打光是像素美术最贵工时之一，光照计算 + palette snap 正中此环节；Skill 三件套 `npx skills add` 即装，也是自建内部 skill 的现成模板。与 runner 无 GPU 约束的咬合：全链路浏览器/CPU 域，Node v22.22.2 本机在位、runner 可跑；唯一待验证是 headless Chrome 的 WebGL2 软渲染（SwiftShader）路径，试装第一步先验。预算时钟纪律可抄规约。

### 建议动作
exp 小样：`npx skills add xikhar/pixelcore` → `selftest.mjs` 验机（重点：headless 下 WebGL2 软渲染可用性）→ 取团队角色静帧与手工打光版对比。通过标准：selftest 全绿、palette snap 后无调色板外颜色。注意：45/90 分钟与 gallery 效果均为发布方自述未实测（gallery 资产未抓取），以本机实测为准。

---

## 条目 21｜PixelRefiner：AI 生成像素图的浏览器内清洁流水线 v1.1.3（★ 可直接试装）

- **类型**：Web 工具（Vite + TypeScript，浏览器内 Web Worker 处理；可自托管）
- **来源 URL**：https://github.com/HappyOnigiri/PixelRefiner ；在线服务 https://pixel-refiner.app/
- **抓取日期**：2026-12-05

### 背景定位
**v1.1.3 发布于 2026-12-05T01:06:37Z（GitHub Releases published_at，窗内硬锚点）**，对应合并提交 347c671b（01:06:23Z）；上一版 v1.1.2（2026-10-28）；项目创建于 2026-02（窗外），以窗内版本发布为锚点收录。300★，TypeScript，MIT。定位：AI 生成像素图的清洁流水线——三大通病（糊边/网格错位/不透明底）一站式自动处理。v1.1.3 release notes 正文未抓取，工具效果未实测。

### 机制与数据
流水线七段：去抗锯齿 → 智能网格检测（Auto/Hint/Force/Off + turbo 预览；低置信时列候选而非强猜）→ 背景去除（角点取色/吸管/孔洞填充）→ Oklab + K-means 量化 → 抖动（Floyd-Steinberg/Bayer/Ordered）→ 描边（圆角/直角）→ x2–x32 放大导出/批量 ZIP。复古调色板内置 NES、Game Boy、SNES、PC-9801、MSX1、PICO-8 等。重度处理在 Web Worker；自托管需 Node 24 + pnpm。工程纪律：每次合并 main 自动重发质量报告（固定目标图 + 上一 minor tag 双基准）。边界：只做自动转换优化，不做逐像素手绘编辑。

### 原文引文
> **Pixel Refiner** is a web-based tool that cleans up pixel art — especially AI-generated pixel art — and turns it into high-quality assets and icons.
> It removes anti-aliasing, auto-detects pixel grids, makes backgrounds transparent, and supports batch processing of multiple images — all running fast in the browser.

（译：Pixel Refiner 是一个网页工具，清理像素画——尤其是 AI 生成的像素画——并把它变成高质量资产与图标。它去除抗锯齿、自动检测像素网格、把背景变透明，并支持多图批量处理——全部在浏览器里快速完成。）

> Every merge into `main` regenerates the report and publishes it here:
> <https://happyonigiri.github.io/PixelRefiner/quality/latest/>

（译：每次合并进 main 都重新生成该报告并发布在这里：happyonigiri.github.io/PixelRefiner/quality/latest/。）

### 团队关联
团队像素管线「AI 出图 → 可用精灵」的清洁环节缺位——生图后要手工去锯齿/去底，本工具补位；与 Aseprite 互补（自动清洁在前、手工修最后 5%）。与 runner 无 GPU 约束的咬合：纯浏览器运行、零安装，本机与 runner 均无障碍。复古调色板可与团队调色板对照；「合并即重发质量报告」值得 exp_pipeline 借鉴。300★ + MIT，本日四条美术工具里口碑最厚。

### 建议动作
exp 小样：取 AI 出图样本 2~3 张（糊边/网格错位/不透明底）在 pixel-refiner.app 跑 Auto 流水线，核对去锯齿、网格置信度、去底边缘；导出 x4 PNG 进 Godot 4.7.2 验证导入。通过标准：清洁后无需手工修即可进 Aseprite/Godot 管线、色板未溢出。注意：release notes 正文未抓取、效果未实测，验收以小样实测为准。

---

## 条目 22｜sprite-sheet-inspector：100% 离线 sprite 表 QA + Godot 4 .tres 直出（★ 可直接试装｜置信中）

- **类型**：Chrome Side Panel 扩展（100% 本地运行的 sprite 表检查/切片/导出工具）
- **来源 URL**：https://github.com/spriteai-org/sprite-sheet-inspector
- **抓取日期**：2026-12-05

### 背景定位
repo 2026-12-04T05:28:07Z 创建、05:28:22Z push（同分钟首日发布），新建即锚点。**stars 0 首日仓库，成熟度未知——置信中**。JavaScript，MIT（依赖/字体 MIT/OFL 随仓库分发）。定位：免费离线 sprite 表 QA，能力详见引文。Chrome Web Store 上架（扩展 ID hhcfpjadcakdminnbaaddcnbbaeildjp）未核验；导出清单以 README 自述为准未实测；姊妹项目 spriteai-unity-importer（C#，无 license）不收录。

### 机制与数据
核心差异化是 Baseline guide：逐帧检查脚底相对基线的垂直漂移、标记坏帧，导出前一键剔除。导出：Godot 4 `SpriteFrames`（.tres）等六种格式（全清单见引文），全部尊重实时循环编辑（剔除帧、Reverse、Ping-Pong）。隐私架构：零上传/登录/分析/host 权限（仅 sidePanel/contextMenus/storage；CORS 受限时给粘贴/拖放引导）。快速预设（4 向/8 向、32×32/48×48）一键套用；洋红背景查白边。

### 原文引文
> A free, **100% offline Chrome Side Panel extension** for slicing sprite sheets, checking **foot-baseline animation jitter**, unpacking animated GIFs locally, and exporting **transparent GIF**, **numbered PNG frames (`.zip`)**, **Friday Night Funkin' / HaxeFlixel Sparrow XML**, **TexturePacker / Aseprite Atlas JSON**, and **Godot 4 `SpriteFrames` (`.tres`)**—with **zero server uploads, zero login, zero analytics, and zero website host permissions**.

（译：一个免费、100% 离线的 Chrome Side Panel 扩展：切片 sprite 表、检查脚步基线动画抖动、本地解包动图 GIF，并导出透明 GIF、编号 PNG 帧（.zip）、FNF/HaxeFlixel Sparrow XML、TexturePacker/Aseprite 图集 JSON 与 Godot 4 SpriteFrames（.tres）——零服务器上传、零登录、零分析、零网站 host 权限。）

> | **Attack / walk animation foot jitter** | Built-in **Baseline guide** flags every frame whose feet drift vertically up or down; click any bad frame to drop it from the loop before exporting |

（译：攻击/行走动画的脚步抖动｜内置 Baseline guide 标记每一帧脚底相对基线上下漂移的帧；导出前点击坏帧把它从循环里剔除。）

### 团队关联
补 free-tex-packer-cli 0.3.0 之后的打包后核对——基线抖动检测把肉眼盯错帧变成机器辅助；与 Pixel Refiner 成对使用。.tres 直出与 Godot 4.7.2（2D）直接兼容。零上传/零 host 权限契合「未发布素材不外传」，Steam 发行准备期保密素材可放心过手。与 runner 无 GPU 约束的咬合：纯浏览器/本地域无 GPU 依赖，属人工 QA 工位（不进 CI），与 runner 批处理互补。置信中：0★ 无口碑，核验通过前不进正式管线。

### 建议动作
exp 小样三步：(1) 核验扩展 ID 与商店页一致后 Load unpacked 装 `src/`；(2) 自检 `npm test` + `npm run check`；(3) 取团队 4~8 帧行走表验证 Baseline guide 判定与 .tres 导出（Godot 4.7.2 核对帧序/动画名）。通过标准：.tres 直接加载为 SpriteFrames、基线判定与人工结论一致。

---

## 条目 23｜Jeff-FX-forge：33 个代码绘制像素战斗特效，CLI 直出 Aseprite JSON（★ 可直接试装）

- **类型**：特效资产库 + 浏览器展示站 + Node CLI 导出工具（纯 JS 零依赖）
- **来源 URL**：https://github.com/jeffstudio-dev/Jeff-FX-forge ；在线调参展示 https://jeffstudio-dev.github.io/Jeff-FX-forge/
- **抓取日期**：2026-12-05

### 背景定位
repo 2026-10-21 创建（窗外），锚点为 2026-12-04T08:22:33Z 窗内 push。版本史：2.0（11-29）无依赖化+逐帧校验，2.1（11-30）加 demo hero。106★，JavaScript，MIT；demo hero CC0 1.0、技术参考均 MIT 未复制文件（NOTICE.md）。**效果数两说：badge「31」vs 效果库「33」（2.1 后 badge 未同步），以 `--list` 实际输出为准**。Godot 4 插件（1.x，129 效果）独立在 godot 分支，插件本体属 Godot 工具线，本条按主仓库归美术线。

### 机制与数据
特效即数据：每效果是纯数据预设（canvas/时序/调色板 + 粒子/光/冲击环模块层），层可独立开关/换色/调参。确定性：同 seed 同像素，`job.frame(f).pixels` 逐帧给 RGBA。CLI 直出：`node tools/render.mjs <id> --seed 7 --cols 10` → 透明 PNG sprite 表 + Aseprite hash JSON（`meta.jeff_fx` 附 fps/loop/帧尺寸/pivot）。黄金摘要防回归（见引文）：像素变了须显式 `--update` 否则 CI 失败。33 效果四类：武侠&忍者 11 + 重火力 4 + 烟花 16 + 魔法 2。依赖 Node 18+（CI Node 22）。

### 原文引文
> Dragons, thrown blades, lightning, grenades, a gatling gun, fireworks: every effect is drawn frame by frame by code.
> Every parameter can be changed, and **the same seed always draws the same pixels**.

（译：龙、飞掷暗器、闪电、榴弹、加特林、烟花：每个效果都由代码逐帧绘制。每个参数都可改，并且同一个 seed 永远画出同样的像素。）

> `node tools/check.mjs` renders every effect and demo and compares them with the per-frame digests in
> `tools/golden.json`. If a code change alters the pixels, CI fails; when the change is intended, update the digests with
> `node tools/check.mjs --update`.

（译：check.mjs 渲染每个效果与 demo，逐帧与 golden.json 里的摘要比对。若代码改动改变了像素，CI 失败；若改动是有意的，用 --update 更新摘要。）

### 团队关联
2D 战斗特效是像素最贵工时之一，33 个现成效果（武侠 11 个对味）MIT 直接挑货，demo hero CC0 可当测试角色。「特效=参数化预设 + seed 确定性 + 黄金摘要回归」是零手绘 VFX 供给的完整工程样板。Aseprite hash JSON 与 Aseprite 自编译版/Godot 4.7.2 咬合（pivot/fps 从 meta.jeff_fx 读）。与 runner 无 GPU 约束的咬合：纯 JS CPU 渲染，Node 22 本机在位、runner 可批量跑，属薄 MCP「只传参数」候选形态。

### 建议动作
exp 小样：clone 后 `node tools/render.mjs --list` 核对实际效果数（验 31/33 之辨），挑 3 个武侠效果渲染 PNG + Aseprite JSON，导入 Godot 4.7.2 建 AnimatedSprite2D 播放，核对 pivot 与帧时长。通过标准：导入后无需手工修即可播放、同 seed 复现像素一致。godot 分支插件（129 效果）本轮不装不测（未核查，属 Godot 工具线）。

---

## 条目 24｜blink-sound-pack：纯 numpy 合成的 15 条机械/科幻 SFX，30 秒离线生成（值得深挖）

- **类型**：生成式音频资产包（合成脚本 + WAV 产物 + Python 播放器）
- **来源 URL**：https://github.com/NeuralDEEPnet/blink-sound-pack
- **抓取日期**：2026-12-05

### 背景定位
repo 2026-12-05T00:39:32Z 创建、00:40:21Z push（相差 1 分钟首日发布），新建即锚点；stars 0，Python。**代码与音频本体同许可：「the sound pack, source code and player are MIT」——常见「代码 MIT 但音频 CC BY-NC」的坑不存在，可直接商用**。定位边界：面向 AI 助手/机器人/桌面伴侣（blink 机器人音效包），非 game-specific；收录因供给路径而非内容。值得深挖原因：音色未实听；0★ 首日仓库；WAV 未下载（音频本体不进本仓库，红线）。

### 机制与数据
纯 numpy 合成：`python3 make_sounds.py sounds/` 在 Raspberry Pi 4 口径约 30 秒产出全部 44.1kHz 16-bit 单声道 WAV——无 GPU、无网络、无大资产下载。15 条：hello 2.3s/comm 0.8s/data 2.1s/think 3.4s/scan 1.9s/warp 3.6s/transform 3.6s/transform_back 2.9s/success 2.0s/error 1.4s/power_down 2.4s，外加 servo/ratchet/hydraulic/clank 四条约 1.2s 短机械音。fx.py 播放器三件：单声道独占、每分钟播放上限、`on_play` 起播回调（详见引文，防自录）。

### 原文引文
> 15 original **space + mechanical-transform** sound effects for robots and desk companions, synthesized from scratch with
> numpy (no samples, no licences to worry about), plus a tiny player module for any ALSA speaker on a Raspberry Pi.

（译：15 条原创太空+机械变形音效，面向机器人与桌面伴侣，用 numpy 从零合成（无采样文件、无许可烦恼），外加一个可在树莓派任意 ALSA 扬声器上工作的小播放器模块。）

> `fx.py` plays them from Python: one sound at a time (a new one cuts the old one), a per-minute limit, and an `on_play`
> callback so a microphone or clap sensor can ignore the robot's own sounds.

（译：fx.py 从 Python 播放它们：一次一条音效（新音效切断旧音效）、每分钟播放上限，以及 on_play 回调——让麦克风或拍手传感器能忽略机器人自己的声音。）

### 团队关联
团队音频基建为零，本条是 CPU-only、零依赖、许可干净（MIT 含音频）的 SFX 补货路径：与本机/runner 的 CPU-only 约束精确咬合（Pi 4 口径 30 秒，本机更快），契合「大资产不进 Git」——脚本进 Git、WAV 按需重生成或进 MinIO。success/error/power_down 对位 UI 反馈音，机械四音对机器人角色可用。合成脚本即资产：改音色=改 numpy 参数重生成，无采样库许可与体积包袱。响度：README 未提响度处理，入管线前对齐团队 SFX −20 LUFS / 峰值 ≤ −1 dBFS 目标。

### 建议动作
深挖小样：`python3 make_sounds.py sounds/` 本地生成（先 `pip install numpy`），实听 15 条筛可用子集（预估 3~6 条：success/error/power_down/机械音），ffmpeg loudnorm 测响度基线再定归一。通过标准：实听可用 ≥3 条、归一后峰值 ≤ −1 dBFS。产物不进 Git。

---

## 条目 25｜chipwave：种子确定性无限 chiptune，单文件 52KB 零依赖（值得深挖）

- **类型**：Web Audio 运行时合成库（单文件 UMD，npm 包 + CDN 分发）
- **来源 URL**：https://github.com/Omodaka9375/chipwave ；demo https://omodaka9375.github.io/chipwave
- **抓取日期**：2026-12-05

### 背景定位
repo 2026-12-04T23:28:30Z 创建、最后 push 2026-12-05T00:59:14Z，新建即锚点；stars 0，JavaScript，MIT。定位：单文件 52KB 零依赖的种子确定性无限 chiptune 运行时库。值得深挖原因：0★ 首日音色未验；Web Audio 实时合成，**无离线 WAV/OGG 渲染——不能直接产出 Godot BGM 文件（需自录或移植）**；npm/CDN 未核验。

### 机制与数据
确定性链路：32-bit seed → mulberry32 → 音阶/和弦族/演奏习惯纯函数生成；`next()` 队列纯函数，`setSeed()` 可回溯。作曲结构：开场四型；8 小节编排模板五变体；和弦线每 8 小节同族重画（永不精确循环）；脉冲声部×3（12.5%/25%/50% 占空比）+ 三角波 pad + ghost drums + 每 8 小节 fill；母线压缩 + 分段 lowpass + tempo 同步 echo；tempo 80–180。API：play/stop/toggle/next/random/setVolume/setMuted/setTempo/setSeed/tune/state()/analyser()/dispose()。

### 原文引文
> Endless procedural chiptune in one JavaScript file. No audio files, no sample
> data, no dependencies, no network. The station writes its own music live from
> a seed and a small music model: drums, bass, arpeggios, lead lines, sections,
> fills and echo. The same seed always plays the same music, note for note.

（译：一个 JavaScript 文件里的无限程序化 chiptune。无音频文件、无采样数据、无依赖、无网络。电台从 seed 与一个小音乐模型现场写自己的音乐：鼓、贝斯、琶音、主旋律、段落、fill 与回声。同一个 seed 永远播放同样的音乐，逐音符一致。）

> - **Game developers** - endless background music for jam games, roguelikes,
>   prototypes and itch.io pages. One file, no assets folder, no licenses to
>   clear. Every save code can carry a seed, so a level can ship with its own
>   soundtrack.

（译：游戏开发者——jam 游戏、roguelike、原型与 itch.io 页面的无限背景音乐。单文件、无资产文件夹、无许可要清。每个存档码都可以带一个 seed，所以一个关卡可以自带专属配乐。）

### 团队关联
团队 BGM 资产为零，本条是「零音频资产 + 种子确定性无限 BGM」的最小完整参考实现。与 runner 无 GPU 约束的咬合分两面：web 端即刻可用（纯浏览器/CPU 域，52KB 比 BGM ogg 还小，itch.io 可直挂）；Godot 端有缺口——需 OfflineAudioContext 渲固定 seed 出 ogg，或移植 GDScript，故列值得深挖。作曲配方（脉冲占空比/ghost drums/分段编排）可移植任意合成器/DAW。MIT。

### 建议动作
深挖两步：(1) demo 实听确认音色达 BGM 门槛（音色未验是评级保留主因）；(2) OfflineAudioContext 渲固定 seed 60 秒出 ogg，验证音质与耗时。通过标准：无爆音、循环点可定位、全程 CPU。都不过则转「作曲配方移植」观察线。npm/CDN 未核验，以仓库源文件为准。

---

## 条目 26｜arXiv 2612.05164 GameStation：130 任务 ×9 游戏的多模态智能体长时程基准（仅存档）

- **类型**：arXiv 论文（cs.AI），交互基准论文（摘要级信息，正文 PDF 未抓取）
- **来源 URL**：https://arxiv.org/abs/2612.05164
- **抓取日期**：2026-12-05

### 背景定位
提交于 2026-12-03（abs 页 dateline），随 2026-12-04T01:00Z arXiv 公告批次发布——早于本日严格窗口起点。**补窗口径交代**：arXiv submittedDate 索引滞后公告数小时，本日严格窗 14 组查询呈假零（全 0），按「补入 12-04 未覆盖的公告批次」收录（12-03 日报有同口径先例），评级仅存档。无 license、abs 页未附代码/数据链接，基准未开源不可复用。12 位作者。

### 机制与数据
130 个任务、9 款游戏，四类能力——谜题与空间推理、战略规划与长期决策、组合动作执行、感觉运动控制；任务由模板程序化生成、可扩展。GameStationHarness（GSH）：统一可扩展框架，支持数百到数千轮的可靠长时程交互。硬数据（摘要口径）：最强模型也难以完成任务，模型间总分差超 40 分；harness 设计实质性影响所测表现（见引文）——评测工具本身成了被测变量。

### 原文引文（摘要级：以下引 abs 页摘要原文，正文未抓取）
> ...comprising 130 tasks from 9 distinct games spanning puzzle and spatial reasoning, strategic planning and long-term decision-making, combinatorial action execution, and sensorimotor control. Tasks are procedurally generated from templates and extensible.

（引自摘要。译：由 9 款不同游戏的 130 个任务构成，覆盖谜题与空间推理、战略规划与长期决策、组合动作执行与感觉运动控制。任务由模板程序化生成且可扩展。）

> Controlled comparisons show that harness design materially affects measured task performance, with GSH yielding consistent gains over existing harnesses, establishing it as a robust evaluation infrastructure for future research on multimodal agents in games.

（引自摘要。译：对照比较显示 harness 设计实质性影响所测任务表现，GSH 相对既有 harness 有一致增益，确立了它作为未来游戏中多模态智能体研究的稳健评测基础设施。）

### 团队关联
对团队「AI 玩自己的游戏」实验的三点方法论参考：(1) 四类能力分类可借用为 AI 游戏测试的维度划分；(2) 「harness 设计影响任务成绩」——评测工具是被测变量，团队做 AI 测试实验必须写明 harness 配置，否则结果不可比；(3) 模板程序化生成任务与团队 exp 心智一致。仅存档原因：无代码不可复用；学术面本日为补窗留档性质，非行动项。

### 建议动作
不行动。留档观察：(1) 跟踪 GSH 是否开源——开源则可评估其 harness 工程做团队游戏评测参考；(2) 四能力分类法记入 AI 测试实验设计备选框架。不主动追踪，由后续雷达自然覆盖。

---

## 条目 27｜arXiv 2612.05882 CounterPlay：615 任务 ×108 游戏的智能体交互适应力探针（仅存档）

- **类型**：arXiv 论文（cs.AI 主类目 + cs.CV + cs.LG），交互基准论文（摘要级信息，正文 PDF 未抓取）
- **来源 URL**：https://arxiv.org/abs/2612.05882
- **抓取日期**：2026-12-05

### 背景定位
与条目 26 同批次同口径：提交 2026-12-03，随 2026-12-04T01:00Z 公告批次发布，早于本日窗起点，系 12-04 未覆盖批次的补窗（12-03 期有先例），评级仅存档。15 位作者。无 license、未附代码，基准未开源不可复用。

### 机制与数据
615 个任务、108 款视频游戏，含交互适应诊断子集（详见引文）。硬数据（摘要口径）：六个前沿多模态模型中 GPT-6 Astra 综合领先，但最强 agent 在反事实适应、快速反应、长期记忆三类场景仍远低于人类，所有模型初始成功率均偏低。三条补救路径（slowdown/保留反馈重试/探索精炼代码）有实验支撑（见引文）。

### 原文引文（摘要级：以下引 abs 页摘要原文，正文未抓取）
> We present CounterPlay, a large-scale benchmark of 615 tasks spanning 108 video games with an interactive adaptation diagnostic subset, where paired counterfactual variants of tasks perturb mechanics, goals, or constraints. This design separates strategy reuse from within-interaction adaptation, enabling detailed analysis of agents' game-playing abilities.

（引自摘要。译：我们提出 CounterPlay，一个 615 任务、横跨 108 款视频游戏的大规模基准，带交互适应诊断子集——其中任务的成对反事实变体扰动机制、目标或约束。这一设计把策略复用与交互中适应区分开，得以细致分析 agent 的游戏能力。）

> We further show that some of these initial failures can be partially recovered through slowdown, feedback-retaining retries, and exploration-refined code, and matched comparisons connecting changes in performance to task conditions, feedback types, and response times.

（引自摘要。译：我们进一步展示，部分初始失败可通过放慢节奏、保留反馈的重试与探索精炼的代码得到部分挽回；并以匹配比较把表现变化与任务条件、反馈类型和响应时间连接起来。）

### 团队关联
比总分更锋利的评测设计：团队可抄「改一个变量出配对任务」的反事实方法——改移动速度/重力/资源约束生成成对关卡，区分「背攻略」与「真适应」；不依赖对方开源，用自家游戏可落地，比条目 26 分类法更先可用。三条干预手段是「AI 通关自家游戏」的现成干预清单。仅存档原因同条目 26。

### 建议动作
不行动。留档观察：(1) 反事实配对任务法记入团队 AI 测试实验设计模板（优先级高于条目 26 分类法——不需对方开源即可实做）；(2) 跟踪基准是否开源再升级评级。由后续雷达自然覆盖。

---
