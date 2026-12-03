> 速览索引：../2026-12-03.md；本文是侦察完整报告的归档展开；源文原文归档见 sources/ 下 2026-12-03-*.md。
> 纪律：每条附原始 URL + 抓取日期（2026-12-03）；只录侦察时实际抓到的内容，缺失处明确写「未及抓取」，禁止编造补齐。

# 2026-12-03 详尽情报｜开源工具链（条目 1~7）

**主线综述**：本窗口（2026-12-02~12-03）工具链侧的主线是「给 agent 的无头/文本化重写」：Forma（纯 Rust 无头 3D 建模）与 godot-web-size-report（导出体积计量）都在把原先必须开 GUI/手动判断的环节改造成 agent 可高频调用的 CLI/CI 卡口；Godot 生态外围继续增密（godot-cef 内嵌 Chromium、sprite-anchor-relay 解决 Aseprite→Godot 动画锚点）；VFX 工具出现两个新苗子（dotflare 种子化 VFX、fxforge 时间线五轨道）。另一个值得注意的信号是许可证风向：forma 在发布次日（12-03 当天）转向 GPL-3.0-or-later「对齐 Blender」，SculptForge 同为 GPL-3.0-or-later——「对齐上游许可证」正成为开源工具链的显式选择，团队引用这类代码时需留意进程边界隔离。

## 条目 1｜Forma — 纯 Rust 无头 3D 建模引擎

- **类型**：开源工具链（无头 3D 建模：CLI / WASM / MCP server）
- **来源 URL**：https://github.com/wrong-nebula/forma
- **抓取日期**：2026-12-03

### 事件与时间线
- 仓库创建于 2026-12-02，12-02 发布 v0.4.1（引入 strict-by-default manifold verification），12-03（抓取当天）发布 v0.4.2 并将许可证改为 GPL-3.0-or-later，release 原文："Relicensed Forma to GNU General Public License v3.0 or later (GPL-3.0-or-later), matching Blender's license."两天 854★，涨势为本次窗口工具链类最快。

### 数据与证据
- 官方 README 基准表（对标 Headless Blender 5.3 `bpy`）：冷启动 16.9ms vs 1306.8ms；completion tokens 84,551 vs 294,661（3.49×，单例最高 15.5×）；任务通过率 95.5-100% vs 79.1%；二进制 1.7MB vs 953MB（约 530×）；峰值 RSS 6-14MB vs 223MB（约 16-36×）；MCP schema 789 o200k tokens（4 工具，<800）。（基准为项目自测，未独立复现。）
- 功能面：Forma-Pipe 声明式管道（box|bevel|shell|cut + 语义选择器 vertical/top_rim）、严格流形 CSG、事务快照、零 GPU 渲染（4 视图 PNG SSAO-lite 约 4ms）+ SVG 蓝图（forma draw）；导入 glb/obj/stl，导出 glb(PBR+UV)/STEP/3mf/stl/obj/svg/png/.blend（可选 Blender 桥接）。

### 各方反应与争议点
- 未及抓取 HN/Reddit 讨论，社区反应本次无数据。可确认的争议点在许可证：GPL-3.0-or-later 意味着拷代码进自家工程会传染 GPL，独立进程调用则不受影响。

### 适用边界
- 只覆盖「无头多面体网格建模」：布尔、倒角、抽壳、程序化组合与工作室预览；雕刻、UV 展开、绑定、动画不在其能力叙述内。
- 「替代无头 Blender」的基准是项目自测，采用前需用团队自己的建模任务样本复测。

### 与本团队关联
- 直接对应团队现役痛点：runner 无 GPU、Blender 走 apt 版 `--background` + Cycles-CPU，冷启动与内存开销大（runbook §1）。Forma 的 MCP 仅 4 工具、峰值 RSS 6-14MB，适合放进 agent 高频小步建模的实验。
- 与本会话环境挂载的 godot-ai MCP 工具面互补：Forma 管几何生成，godot-ai 管编辑器内组装。

### 对规约工作流的影响
- 若实验落地：薄 MCP 白名单需新增 Forma 一行（参数仅 pipe 文本/路径/输出目录，天然符合「只传参数不接受动态代码」）。
- GPL-3.0-or-later：规约「大资产不进 Git」不受影响，但「代码复用」要写入许可证检查项——引用方式限定为独立进程调用。

## 条目 2｜godot-cef — Godot 内嵌 Chromium

- **类型**：开源工具链（Godot 4.6+ 扩展：CEF 浏览器纹理 + IPC + JS bridge）
- **来源 URL**：https://github.com/dsh0416/godot-cef
- **抓取日期**：2026-12-03

### 事件与时间线
- 仓库创建于 2025-12-31，本次窗口内持续活跃（pushed 12-02），v2.2.1 发布于 11-29；已上架 Godot Asset Library（asset 4694）。260★。

### 数据与证据
- CefTexture 节点（extends TextureRect）把网页渲染成 Godot 纹理；GPU 加速离屏渲染 + CPU 软渲染兜底两条路径。
- CBOR 类型化 IPC（Godot Variant 与 JS 值直转，免手写 JSON）+ listener 式 JS bridge；CEF 多进程架构；Chrome DevTools 远程调试。
- 工程纪律：no-panic 运行时政策，由 lint/CI 强制。

### 各方反应与争议点
- 未及抓取社区讨论。客观代价：CEF 二进制体积大、多进程内存开销，README 本次抓取部分未见具体包体数字。

### 适用边界
- Godot 4.6+；适合游戏内嵌网页 UI/工具页/公告页；不适合作为通用浏览器。

### 与本团队关联
- 团队 Godot 4.7.2 栈满足版本线；若做「游戏内嵌帮助/运营页」实验可评估。CPU 软渲染兜底对团队无 GPU runner 是关键兼容点。

### 对规约工作流的影响
- 若引入：二进制资产（CEF 框架）走 MinIO 不进 Git；CI 构建 job 需新增 CEF 依赖下载步骤。

## 条目 3｜sprite-anchor-relay — Aseprite→Godot 动画锚点工作台

- **类型**：开源工具链（Aseprite/Godot 动画辅助：Python 工作站 + CLI）
- **来源 URL**：https://github.com/Master-626/sprite-anchor-relay
- **抓取日期**：2026-12-03

### 事件与时间线
- 12-02 创建，同日发 v0.1.0；0★ 新仓库，无社区数据。

### 数据与证据
- 解决的问题：Godot 动画状态切换时角色支撑脚漂移。做法：逐帧检视 Aseprite trim/pivot → 选固定锚点 → 产出无脚本 Godot 工程，源 PNG 对不被改动。
- 工作站：ZIP + Python 3.12+ `serve.py` → 127.0.0.1:8767/studio/（Lantern Courier demo）；坐标台账 + 手动校正 + 审批后导出。
- 无浏览器 CLI：`relay.py review/build/restore`（--json --png --slice --out），`--overrides decisions.json`（如 `{"3":[31,51]}`）；build 对原始输入字节校验。Godot 4.5.1 实测；有中文 README。

### 各方反应与争议点
- 无（0★ 新仓库）。成熟度风险：单人早期项目，v0.1.0。

### 适用边界
- 适合逐帧像素动画（Aseprite 源）的 Godot 集成场景；对程序化骨骼动画无关。

### 与本团队关联
- 团队 Aseprite（源码自编译）+ Godot 管线中，「帧间锚点/支撑脚稳定」正是常见手工校对点；其「坐标台账+审批导出」流程与团队「人是第一责任人」审批文化同构。

### 对规约工作流的影响
- 思路可内化为团队导表/图集流程的校验点（切图时校验 pivot 一致性）；代码本身暂不建议直接采用（0★/v0.1.0）。

> 补充源文：本条另有第二份更完整归档 sources/2026-12-03-sprite-anchor-relay-aseprite-godot-pivot.md（README 全文逐字 + GitHub API 元数据核查）：foot 锚定输出 41×49 帧、统一锚点 (17,48)、oracle.json 独立正确答案台账、depart 序列时长 210/145/95 ms、痛点对应 godotengine/godot-proposals#665。

## 条目 4｜godot-web-size-report — Godot Web 导出体积计量与 CI 卡口

- **类型**：开源工具链（Python CLI：导出体积审计）
- **来源 URL**：https://github.com/natsagentgh/godot-web-size-report
- **抓取日期**：2026-12-03

### 事件与时间线
- 12-02 创建并推送；0★，无 release。单文件 Python 3.8+、零第三方依赖。

### 数据与证据
- 功能：分离引擎 wasm 与内容 pck 计量；逐文件 gzip-9；报告 .br/.gz 实际盘上大小；JSON 输出含 SHA-256。
- CI 卡口：`--budget-mb 12 --json` 超过 gzip 总预算即 exit 1。
- 实测（Godot 4.7-stable）：官方模板 wasm 39,509,339 raw / 7,995,811 brotli-9；LeanWeb 2D Offline 模板 26,893,115 / 5,004,506——精简模板省约 3MB brotli。

### 各方反应与争议点
- README 作者同时售卖 LeanWeb 模板（9 USDC，Base 链加密货币收款）——支付方式与利益关联是显性争议点，工具本身逻辑简单可独立验证。
- 精简模板的取舍：3D/导航/线程/GDExtension/网络、阿拉伯/希伯来/印地文本 shaping 需官方模板。

### 适用边界
- 只面向 Godot Web 导出体积；不计运行时内存。

### 与本团队关联
- 与 settle_gate 的 `resource_check.gd` 资源引用校验同型：一个现成的「体积预算」卡口脚本样板，团队 Web 导出实验（若有）可直接引入同等机制。

### 对规约工作流的影响
- 可提炼为规约素材：settle_gate 增加体积预算步骤的可参考实现（无需引入其 LeanWeb 商业模板）。

## 条目 5｜dotflare — 种子化像素 VFX 编辑器（浏览器）

- **类型**：开源工具链（Web 像素粒子特效编辑器）
- **来源 URL**：https://github.com/sar1241/dotflare
- **抓取日期**：2026-12-03

### 事件与时间线
- 12-01 创建并推送；7★，无 release。README 极简（仅约 470B），在线版 sar1241.github.io/dotflare。

### 数据与证据
- 种子化（seeded）像素 VFX：同一 seed 复现同一效果——特效从「美术调参产物」变成「可版本化的确定性资产」。
- 自带示例：starfall / impact / slash / embers / portal。纯前端（JavaScript，MIT）。

### 各方反应与争议点
- 无（7★ 新仓库）。README 信息量过小是最大风险：能力边界、性能数据本次均未见。

### 适用边界
- 2D 像素级粒子特效；浏览器在线用或 fork 自托管。

### 与本团队关联
- 团队「cfg/配置表进 Git、大资产进 MinIO」的分层里，种子化特效相当于把特效也变成配置——与 free-tex-packer-cli 的 JSON 工程文件思路同向。

### 对规约工作流的影响
- 若实验：归入 exp-source 配置类；种子+参数表可进 Git，渲染产物进 exp-export。

## 条目 6｜fxforge — 时间线五轨道 VFX 引擎（C++/Vulkan）

- **类型**：开源工具链（实时 VFX 时间线库/编辑器）
- **来源 URL**：https://github.com/bagobor/fxforge
- **抓取日期**：2026-12-03

### 事件与时间线
- 12-01 创建；1★，无 release。C++20 + Vulkan 1.1，双 license badge（MIT OR Apache-2.0）。

### 数据与证据
- 时间线五轨道：粒子（CPU 实时）/ 烘焙粒子（.fxbake 预采样）/ 网格（glTF 2.0 + 蒙皮双 clip 混合）/ 声音（WAV/MP3/FLAC 音量曲线）/ 事件（命名键 + payload）。
- 编排原语：命名 stages（cast/fly/hit）、循环间 crossfade、粒子跨循环延续；力场（吸引/排斥/漩涡/风）+ 碰撞体（面/球/盒）；UI 用其自研 gamegui。

### 各方反应与争议点
- 无（1★ 新仓库）。无渲染对比图数据本次未见，成熟度未知。

### 适用边界
- 需要「技能施放分段编排」（cast→fly→hit）的 3D 游戏 VFX；与 Unity Particle System / Godot Particles 的单发射器思路不同，是时间线优先。

### 与本团队关联
- Blender 侧烘焙粒子（.fxbake）思路可与团队 Blender MCP 小样调试流程对接；C++/Vulkan 本体超出团队当前 Godot 栈直接复用范围。

### 对规约工作流的影响
- 暂无直接流程影响；「五轨道+事件轨道」可作为团队特效工单模板的字段参考（粒子/烘焙/网格/声音/事件分轨记录）。

## 条目 7｜SculptForge — 开源 3D 雕刻应用（含内置 AI 笔刷）

- **类型**：开源工具链（跨平台 3D 雕刻软件）
- **来源 URL**：https://github.com/islandmed/SculptForge
- **抓取日期**：2026-12-03

### 事件与时间线
- 仓库 10-21 创建，窗口内活跃（pushed 12-02），v0.15.3 发布于 12-02。826★，C++，GPL-3.0-or-later。Win/mac/Linux + Android（早期）。

### 数据与证据
- v0.15.3（12-02）：逐笔刷 auto-masking、Freeze Levels、Noise 窗口、USD 同步、Blender Multires 兼容。
- 内置免费 AI 功能：Brush Lab 用文字描述生成笔刷；草图/描述直接生成可雕模型。
- 互操作：LOD 链、blend shapes、Send to Unreal/Blender、OpenUSD、FBX、glTF。

### 各方反应与争议点
- 未及抓取社区讨论。「内置 AI」的服务端/模型来源与隐私边界本次未见说明——采用前需核实。

### 适用边界
- 雕刻/高模/概念迭代；Android 版为早期状态。GPL-3.0-or-later 同样意味着代码不可直接并入闭源工程。

### 与本团队关联
- 对应规约 Blender 工作流的「雕刻」环节：团队现用 apt 版 Blender --background，雕刻本身是交互式工作，SculptForge 提供一个轻量免费选项；「描述→可雕模型」可做小样实验。
- Send to Blender/Unreal 的桥接模式与团队「独立进程调用」引用方式一致。

### 对规约工作流的影响
- 若试用：源工程归 source-blend 类 bucket（新增 source-sculptforge 亦可），导出 glTF/FBX 进 export-release；GPL 边界同 forma 条目。

## 检索覆盖

### 实际 query 清单
- GitHub Search API（/tmp/radar-a/search.sh，37 条）：13 topics（godot、aseprite、pixel-art、game-development、mcp、claude-skills、llm-agent、gamedev、shader、tilemap、procedural-generation、roguelike、unity3d）× {stars 降序、updated 降序}，其中 26 条带 `created:>2026-12-01T00:00:00`；另 11 topics（godot、aseprite、pixel-art、game-development、gamedev、shader、tilemap、procedural-generation、roguelike、unity3d、mcp）带 `pushed:>2026-12-01T00:00:00 stars:>20`。
- 命名查询（ghsearch.py，10 条）：godot-ai、godot-mcp、unity-ai、gamedev-agent、claude-skill-game、llm-game、pixel-art-ai、game-asset-ai、ai-npc、procedural-ai。
- HN Algolia（4 条，since 2026-11-27）："game AI"、"AI game dev"、"Claude Code game"、"godot AI"。
- GitHub Trending 页面抓取（curl + UA，603KB HTML，daily Top 16）。
- 抓取明细：22 仓库元数据（out/meta/*.json）+ raw README 全文（out/readme/*.md），经 gh.sh 现场提取凭证、用后 unset。

### 负发现
- GitHub Trending daily Top 16 无游戏相关项目——Trending 不适合作为本雷达游戏工具链源，后续可降频。
- HN 窗口内游戏工具链强信号稀少：仅 Modern Stunts（4pts，Lane④）、GameMaker adopts Godot's AI policy（201pts，疑属代理 B 行业 lane，见交叠发现）、pixtuoid 相关的 Cubicle 条目。
- 「godot-mcp」命名查询未发现比 hi-godot/godot-ai 更主流的新竞争者。

### 抓到未收录（及理由）
- soundza/free-sound-effects-api（3★ MIT）：过小且非本窗口事件。
- l4rp7/eidolyn（1★，Rust 本地 AI NPC runtime）：单星无数据。
- rouges78/GameStringer（147★，license NOASSERTION）：窗口内非新增，license 未核实。
- arthurffht/umbilical（0★ MPL-2.0，Roblox Studio MCP）：0★ 无数据。
- GAlbanese09/spritebrew（88★ AGPL-3.0）、Suturobery/pixelforge-ai（27★ AGPL-3.0）：同类已有更强条目（spritecast/pixelbolt）。
- israriqbal/agent-ecologies（122★ 无 LICENSE）：无 license 不宜推广。
- esengine/estella（1340★）、outfox/2dog（248★）、Rykode/GodotHub（1006★）、Kevin-Liu-01/Claude-of-Tanks（561★）：老仓库或与本窗口事件无关。
- phantom-camera（3693★）、Graphite（28100★）、Cubyz（3778★）、stride（7980★）、NetHack、Cataclysm-BN、LambdaHack（660★）：知名项目窗口内常规活跃，非新增事件。
- rhinoc/xprite：12-02 已收录 xprite-phase，避免重复。
- wjrosa/construct2-mcp：作者与 12-02 已收条目重复。
- HN 窗外项（Klad 85pts 11-11、Isometric SF 257pts 11-13、Thane's Quest 11-23、Wipeout1987 11-25、Baxel 11-28）：超出 12-02~12-03 窗口，仅作背景。

### 未及抓取清单
- forma 的 HN/Reddit 社区反应（条目内已如实标注）。
- Modern Stunts 的源码仓库名（官网 Source 导航未深挖）。
- godot-cef 包体/内存具体数字（README 本次抓取部分未含）。
- SculptForge「内置 AI」的服务端与数据边界说明。
- Godot 官方动态、行业政策类：不属本代理 lane（见交叠发现）。
