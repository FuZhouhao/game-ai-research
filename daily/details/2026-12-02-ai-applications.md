# 2026-12-02 详尽情报｜AI 应用实践与开源工具链（条目 38~49）

> 速览索引：../2026-12-02.md；本文是侦察完整报告的归档展开；源文原文归档见 sources/ 下 2026-12-02-*.md。
> 纪律：每条附原始 URL + 抓取日期（2026-12-02）；只录侦察时实际抓到的内容，缺失处明确写「未及抓取」，禁止编造补齐。

## 条目 38｜nexu-io/opengame：开源全栈 AI 游戏工作室（Super Game Agent）

- **类型**：开源仓库 / AI agent 游戏开发框架（本地 Studio + MCP + Skills）
- **来源 URL**：https://github.com/nexu-io/opengame
- **抓取日期**：2026-12-02（web_reader 逐字抓取 README；仓库元数据 GitHub REST API 同日查询；源文归档 `sources/2026-12-02-nexu-opengame.md`）

### 内容与结构

OpenGame 自称「The First Super Game Agent — Open-Source Full-Stack AI Game Studio」，是一个把游戏开发全流程交给本地 AI agent 群的开源框架：从 25 个内置可玩模板出发，Remix（改主题/美术/内容但不破坏物理与胜负规则）、测试、发布 playable 3D / anime / pixel / 9:16 mini-games。结构上分四层：①本地 Studio 与 22 个本地 AI agent 组成的执行层；②Game-as-Code 表示层——每局游戏 = index.html + 确定性 logic.js + vendored Three.js + 结构化设计文档（design/plan.md、style.md、assets.csv、verification.md），把「验证过的工程」与「主题/美术/内容」分离；③入口 Skill（opengame）+ 工作流 Skill（openmotion-game）+ 18 本工程手册（3C、游戏手感、playable ad 规范、质量门禁等）+ 12 个 openmotion_game_* MCP 工具（本地 stdio）；④资产与发行层——BYOK 模型网关按资产层列推荐模型（图：Seedream；乐：Suno；声：ElevenLabs；视频：Wan 等），同时每层给「零 API 成本兜底」：程序化 Canvas/SVG 精灵、Web Audio 合成 BGM、字幕代替配音。发行侧前置了 9:16 playable ad 模式（首帧即玩、新手手引、结尾 CTA）、一键 web 分享与本地目录发布；微信小游戏/抖音/TikTok 打包脚本列在 Roadmap（未兑现）。

### 数据与证据

仓库硬事实（GitHub REST API 2026-12-02 口径）：创建于 2026-11-25，最后 push 2026-12-02，语言 TypeScript，约 4546 stars，**无任何 release、无任何 tag**——README 驱动型仓库，版本状态不明，成熟度需人工复核。QA 验证环数据：validate 步为 50-tick 无头冒烟（<5ms/tick）；3 层确定性平衡模拟（reference 应赢 / weak 应挣扎 / idle 应输，<2500 ticks 内出结果）；headless Chromium 真实输入 playtest（1–4 客户端、390×844 视口、console 零报错）；随后封面截取 + FFmpeg 自动合成 ~19s 预告片 MP4。模板口径不一致点必须记录：README 宣传语「100+ viral games to remix」与正文「25 built-in playable templates」不一致，100+ 出自 Roadmap「Top 100 Profitable Mini-Game Templates」条目——引用时以 25 为准。

### 各方反应与争议点

本次侦察只抓取了仓库 README 与 API 元数据，未抓取社区讨论（issues/discussions/HN/Reddit 反馈）——**各方反应：未及抓取：超出本次抓取范围，README 与 API 元数据内无第三方反应内容**。争议点可从已抓事实内部提取两条：一是 4546 stars 与「零 release/零 tag」并存，热度与工程成熟度信号背离，README 承诺（100+ 模板、微信/抖音打包）与已兑现能力（25 模板、web 分享）之间有明显差距；二是「22 个本地 agent + 12 个 MCP 工具 + 18 本手册」的重装配对小团队是高复杂度依赖，README 未给出这 22 个 agent 的分工明细（未及抓取：agent 列表细节在仓库子目录文档中，本次未抓取）。

### 适用边界

适用：网页小游戏（Three.js 3D / 2D / 9:16 竖屏 playable ad）方向的快速原型、Remix 式内容生产、把「验证门禁」前置进生成管线的团队。不适用/未验证：①任何非 Web 平台（Godot/Unity 原生管线完全不沾边，微信/抖音打包只是 Roadmap）；②确定性逻辑依赖 vendored Three.js 的固定版本，深度定制渲染时不友好；③无 release 意味着 API/目录结构可能随时变动，不宜直接当稳定依赖引入；④BYOK 各资产层模型（Seedream/Suno/ElevenLabs/Wan）均为外部服务，接入需自备 key 与合规评估。

### 与本团队关联

三层同构关系：①其 QA 验证环（50-tick 冒烟 → 确定性平衡模拟 → headless 浏览器实测 → 自动预告片）与我们 settle_gate 的「lint → 资源引用校验 → headless 快照构建」思路同构，且它把平衡性验证也自动化了——这层我们目前没有；②「Skill + 18 手册 + 12 MCP 工具」与我们的 godot-ai MCP + 9 个 godot 专项代理 + ~60 skills 架构完全同构，可作为对照样本检视我们的手册覆盖面（我们缺 playable ad 规范、3C 手感手册这类发行侧文档）；③BYOK + 零 key 兜底的双轨资产策略对我们直接可用：CI runner CPU-only 无 GPU、不能跑本地扩散模型，「有 key 用云模型、没 key 用程序化 Canvas/SVG/Web Audio 兜底」正是我们在 MinIO 资产管线上可以落的两条腿。Remix 分层（逻辑与皮分离）对我们 2D 像素项目即「玩法逻辑与美术皮分离」的模板化思路，与 exp/* → main 的沉淀流兼容。

### 对规约/工作流的影响

可在下次规约迭代时评估三点：①把「agent 不得只输出代码就宣称完成」写成硬门禁——对应我们 §5 工作流第 4 步（自测清单、回归点），nexu 用 50-tick 冒烟把它机器化了，我们可用 gdUnit4 + godot --headless 复刻一层等效冒烟；②资产层「模型/兜底」双轨写进资产规约，明确每个资产类型的主路线与无 key 兜底；③提醒条款：外部 agent 框架（22 agent + 12 工具）不直接引入 CI，先在 exp/* 分支小样验证（符合规约 §0「实验先行」）。无需立即修改规约；本条以观察沉淀为主。

## 条目 39｜Godot 4.8 RC 1：官方 Release Candidate 公告（12-01 条目 29 的原文增量）

- **类型**：官方发布文章（引擎 Release Candidate 公告）
- **来源 URL**：https://godotengine.org/article/release-candidate-godot-4-8-rc-1
- **抓取日期**：2026-12-02（web_reader 逐字抓取；发布日期经 curl 原始 HTML 复核为 2026-11-27 12:00 UTC；源文归档 `sources/2026-12-02-godot-4-8-rc1.md`）

### 内容与结构

官方博客的 RC 阶段公告，结构为：RC 定位声明 → 升级注意事项 → beta5→RC1 修复清单 → 对社区测试的呼吁。RC 阶段的官方定义：「known critical regressions have been addressed, and all planned features have been fully locked-in」，因此「production-ready environments can begin their integration」。同时保留 RC 惯例警示：官方只能「truly ratify this claim through extensive testing by the community」，并强烈建议升级前做副本/备份，「ideally with version control」。RC 阶段的修复纪律：只修 showstopping regression（上一版能用、现在坏了且无 workaround 的问题），其余已知 bug 继续留在 issue tracker。对 C#/mono 项目有一条硬变化：.NET 最低版本从 8 升到 10（Godot 4.8 的 .NET 构建要求 .NET 10.0+）。

### 数据与证据

发布时间：2026-11-27 12:00 UTC（curl 原始 HTML 复核；在首选窗口 11-30~12-02 之外，本条以「对 12-01 条目 29 的实质增量」身份收录，原始日期如实注记）。beta5→RC1 增量：14 位贡献者、22 个修复，RC1 构建自 commit `7c97c2977`。与 2D 团队直接相关的回归修复三条：CanvasItemManipulator 警告修复（GH-125440）、`animation_frames_count` 信号参数修复（GH-125821）、Vfx trail 崩溃修复（GH-125768）。与 12-01 条目 29（搜索摘要口径）相比的本日增量：官方原文逐字存档完成、RC 阶段定位确认、.NET 8→10 最低版本变化确认、RC1 构建提交号确认。

### 各方反应与争议点

官方立场明确且自带张力：官方认为「Godot 4.8 is suitable for existing projects」，但同一句警告「只有通过社区大量测试才能真正批准这个说法」——即官方口径是「可以开始集成，但 RC ≠ 稳定」。本次未抓取社区对该 RC 的实际测试反馈（forum/GitHub issues/HN 讨论）——**各方反应：未及抓取：超出本次抓取范围**。争议点无需外求，官方文本内部即有：对生产项目「可开始集成」与「建议备份+版本控制」并存，说明官方自己也不认为 RC 可无风险升级。

### 适用边界

适用场景：想知道 4.8 正式版前最后一次预览窗口内容的人；需要评估「现在跟 RC 还是等 stable」的团队。不适用/注意：①本机（coder-host）godot 4.7.2 stable 是已验证工具链，runbook 明确 4.2.2/4.3/4.7.2 三套导出模板在位——4.8 RC 不在已验证集合里，引入需重跑导出模板验证；②C# 栈团队升级前必须先确认运行机 .NET 版本 ≥10；③RC 阶段只修 showstopping，其余已知 bug 不修，别指望 RC 比 beta5 干净太多。

### 与本团队关联

直接关系三条：①我们在 Godot 4.7.2 stable + 三套导出模板上有一整套已验证管线（exp_pipeline/settle_gate），升级到 4.8（无论 RC 还是 stable）意味着导出模板、gdlint 版本兼容、gdUnit4 v6.2.3 兼容全部要重验——这是一次有真实成本的平台迁移决策，不是免费升级；②官方「备份 + 版本控制」的升级纪律与我们 settle_gate 的版本控制红线同构，验证了我们现有规约方向；③beta5→RC1 的 2D 修复清单（CanvasItemManipulator / animation_frames_count / Vfx trail）说明 4.8 开发期 2D 侧还在动，我们这类 2D 像素团队等 4.8 stable 后再评估迁移收益更稳。

### 对规约/工作流的影响

无需改规约，产生一个待办：等 Godot 4.8 stable 发布后，把「4.7.2 → 4.8 迁移评估」立为一个 exp 工单（重验导出模板、gdUnit4、gdlint、runner 上的 CI 步骤），并检查运行机 .NET 版本是否满足 10.0+（若走 C# 栈）。在此之前维持 4.7.2 不动。本条对 12-01 条目 29 的意义：把搜索摘要口径升级为官方原文口径，rc1 事实全部可引用。

## 条目 40｜maneki-vfx：Godot 4 的 JSON→GLSL VFX 系统（agent skill + addon）

- **类型**：开源仓库 / Godot 4 VFX addon + agent skill（Claude Code 插件市场分发）
- **来源 URL**：https://github.com/francosae/maneki-vfx
- **抓取日期**：2026-12-02（curl 直取 raw README 逐字；源文归档 `sources/2026-12-02-maneki-vfx.md`）

### 内容与结构

maneki-vfx 把游戏特效做成「JSON 描述 → 导入期编译进 Godot shader（GLSL）」的管线：VFX 的一切参数写在 JSON 里，addon 在导入期把它编译成 shader；粒子不在 CPU 模拟，而是在 shader 内按时间公式计算——没有任何模拟态，同种子同帧，天然可复现、可回归测试。仓库同时是 Godot addon 和 agent skill：skill 通过 Claude Code 插件市场一行接入（`/plugin marketplace add francosae/maneki-vfx` + `/plugin install maneki-vfx@maneki-vfx`），另有 Codex / Gemini CLI / `npx skills add` / INSTALL_PROMPT.md 多入口；skill 脚本只 clone tagged release，addon 本体零网络调用。内置 63 个示例效果、12 种风格（anime / toon / realistic / dark_fantasy / cyberpunk / pixel_art / ink / painterly / flipbook_drawn / hologram / retro_3d / storybook），支持按截图匹配目标风格。运行时面：效果缓存后 ~1ms；`warm_up` 在 loading 屏预编译避免首次卡顿；`spawn` 一次性播放自释放，并派发 hit_stop / shake / cue 信号。版本契约：patch 版（0.2.x）保证全部既有效果不变；minor（0.3.0）可改字段名但旧字段名保活到下个 minor。

### 数据与证据

GitHub API 2026-12-02 核查：创建于 2026-11-29T08:26:22Z，最后 push 2026-11-29T08:26:30Z（创建与 push 同一分钟，说明是一口气发布的仓库），45 stars，MIT。star 数据口径：本条 45★ 为 API 逐字核实，非搜索摘要。关键性能与参数全部来自 README：缓存后 ~1ms/效果、63 示例效果、12 风格枚举（全列表见上）、patch/minor 版本契约（0.2.x 效果不变；0.3.0 字段名迁移缓冲到下个 minor）。发行渠道数据：Claude Code 插件市场命令、Codex/Gemini CLI 入口、`npx skills add`、INSTALL_PROMPT.md 四类入口并存——一份资产覆盖四类 agent 宿主。

### 各方反应与争议点

本次只抓取 README 与 API 元数据，未抓取 issues/社区讨论——**各方反应：未及抓取：超出本次抓取范围**。45★ 对一个创建仅 3 天的仓库是显著的社区关注度信号（对比同窗口其他 Aseprite/Godot 工具多为 0★）。README 内部未见争议性声明；需要留意的口径点：README 宣传的确定性（同种子同帧）是「shader 内时间公式」架构的直接推论，但官方未给出与 Godot 内置 GPUParticles 的对比基准数据——「~1ms」是缓存后数值，首次编译成本未量化（README 未给，未及抓取：benchmarks 页面如存在未在本次范围）。

### 适用边界

适用：Godot 4 项目的打击感/技能特效/环境动效，尤其需要「特效可回归测试」「策划改 JSON 不动代码」的工作流；pixel_art 是其 12 风格之一，2D 像素项目有现成风格位。不适用/未验证：①我们的 runner 是 CPU-only 无 GPU，maneki 的 GLSL 特效在 CI 无头环境不可渲染——CI 侧只能验证编译通过，不能出帧；②「shader 时间公式」意味着特效形态受限于可解析公式，复杂物理交互（碰撞反馈的粒子）不是它的目标；③导入期编译 GLSL 的调试链路比手写 shader 抽象一层，出问题时排障要穿透 JSON→GLSL 两层；④45★/3 天的仓库尚未经过长期生产检验，引入走 exp 分支。

### 与本团队关联

三条直接关联：①我们的 Godot 4.7.2 + gdUnit4 管线正好接得住「特效可回归测试」——把「同种子同帧」写成 gdUnit4 断言，特效改动就能进 settle_gate 的资源引用校验同级门禁；②hit_stop / shake / cue 信号与打击感（hit feel）管线直接对齐，我们做动作游戏实验（exp/*）时打击感一直是手工调参，这套信号化方案是现成接口；③agent skill 发行形态（插件市场 + 多宿主入口）与我们的 ~60 skills 体系兼容，若 exp 验证通过，可以按我们现有 skill 结构收编一份「VFX 编排」skill。风险项：CPU-only runner 不能出渲染帧，特效的视觉回归只能在本机带 GPU 会话做（或降级为编译期校验）。

### 对规约/工作流的影响

若 exp 验证成功，建议回写两点：①「特效资产进 settle_gate」细则：特效以 JSON 描述入库 Git（小文件）、编译产物不进 Git（符合大资产规约）；②打击感信号（hit_stop/shake/cue）作为组件接口规范写进可复用组件文档。当前不动规约，先立 exp 工单候选。

## 条目 41｜Invictus2076/game-skills：来自真实 Godot 4 + Rust 项目的 8 个 Claude Code skills

- **类型**：开源仓库 / Claude Code skills 集合（每 skill 一个独立 plugin）
- **来源 URL**：https://github.com/Invictus2076/game-skills
- **抓取日期**：2026-12-02（curl 直取 raw README 逐字；源文归档 `sources/2026-12-02-invictus-game-skills.md`）

### 内容与结构

README 自述「8 Claude Code skills taken from real projects, not written from scratch」，出自一个港湾小镇 builder：Godot 4 前端 + Rust 确定性模拟核。每个 skill 都是对实战参数的封装——「the parameters that worked, the bugs that cost a day, and the checklists that came out of them」。8 个 skill 各自成独立 plugin，独立安装：`claude plugin marketplace add Invictus2076/game-skills` + `claude plugin install <name>@game-skills`。八件套按功能分四组：①架构与测试三件套——godot-rust-architecture（GDExtension + 确定性模拟 + 数据驱动包）、golden-port-tests（逐字段 golden 测试 + simulation-fact tests）、deterministic-screenshot-tests（冻结时钟 + CLI flag 播种场景 + per-machine 基线 + headless 自测）；②性能——game-performance-budgets（GPU time per pass、主线程、输入延迟、启动、内存做成带里程碑 profiling 的预算表）；③手感与体验——placement-feedback（放置反馈链：contact squash → 世界一分钟后再回应）、building-sounds（五层声 contact/body/settle/tone/space，随手势速度适配）、cozy-loop-design（wishes 代货币、温和结局、无教学关 onboarding）；④无障碍——game-accessibility（视觉/听觉/敏感度/运动/晕动/光敏/认知表）。

### 数据与证据

GitHub API 2026-12-02 核查：创建于 2026-11-30T07:19:14Z，最后 push 2026-11-30T07:19:22Z（同样创建与 push 同分钟），0 stars，MIT。skill 数量 8，来源项目类型「calm harbour-town builder」。关键参数逐条来自 README：截图测试四要素（冻结时钟、CLI flag 播种、per-machine 基线、headless 自测）；性能预算五维度（GPU time per pass / 主线程 / 输入延迟 / 启动 / 内存）；放置反馈链两段（contact squash 即时、世界回应延迟约一分钟）；音效五层（contact/body/settle/tone/space）；无障碍七类（视觉/听觉/敏感度/运动/晕动/光敏/认知）。去重注记：与本日另一归档 `sources/2026-12-02-claude-gamedev-skills.md`（ThiinkMG/claude-gamedev-skills，参考文档站）非同一仓库，两者互为参照。

### 各方反应与争议点

本次只抓取 README 与 API 元数据，未抓取社区反馈——**各方反应：未及抓取：超出本次抓取范围**。0★ + 创建即 push 的状态说明尚无社区检验，价值判断只能基于 README 自述的「出自真实项目」。README 内部无明显争议；一个诚实的保留：README 说每条 skill 都是实战提炼，但本次未抓取各 skill 的 SKILL.md 正文（只抓了 README）——skill 内容质量与 README 描述是否一致未验证，**未及抓取：8 个 skill 的 SKILL.md 正文在仓库子目录，本次未逐个抓取**。

### 适用边界

适用：①确定性模拟 + golden 测试三件套对我们任何「数值/规则要可回归」的实验直接可用；②performance-budgets 的预算表思路适合 exp 工单的「失败标准」量化；③cozy/accessibility/placement/sounds 四件适合玩法原型期。不适用/注意：①godot-rust-architecture 以 GDExtension + Rust 核为前提，我们现有栈是纯 GDScript（无 Rust 核），架构 skill 只能部分借鉴；②截图测试的 per-machine 基线意味着每台机器要维护基线集，在 CI runner 上要固定同一套渲染环境（CPU-only 无 GPU 的软渲染一致性需要先验证）；③0★ 仓库无外部检验，引用时按「实战清单」读而非按「行业标准」读。

### 与本团队关联

直接可试的三件：①deterministic-screenshot-tests 的「冻结时钟 + CLI flag 播种」可以接到我们的 godot --headless 冒烟层，让 exp 阶段的视觉回归有基线可存（基线图进 MinIO exp-export，不进 Git——符合大资产规约）；②game-performance-budgets 的预算五维可以直接抄成 exp 工单模板的验收字段（我们的实验工单已有「验证标准/失败标准」位）；③building-sounds 五层声与 placement-feedback 反馈链是打击感/交互感的现成 checklist，配合条目 40 maneki-vfx 的 hit_stop/shake/cue 信号一起构成一套完整的「手感组件清单」。对照点：我们 ~60 skills 已是重装配，这个仓库证明「少量从真实项目长出来的 skill」比大量泛用清单更有含金量——对我们 skill 沉淀流程（exp 验证后才进 main）是个正面印证。

### 对规约/工作流的影响

建议下次规约迭代加一条 skill 沉淀标准：skill 必须带「实战出处 + 参数 + 踩坑记录」（即本仓库 README 的 "parameters that worked, bugs that cost a day, checklists" 三要素），不接受纯理论清单进 main 的 skills 集。当前不强制；先在 exp 工单里试运行。

## 条目 42｜asedot：Godot 4 直接导入 .aseprite/.ase 为 SpriteFrames（按 Tag 拆动画）编辑器插件

- **类型**：开源仓库 / Godot 4.6+ 编辑器导入插件
- **来源 URL**：https://github.com/Varollo/asedot
- **抓取日期**：2026-12-02（curl 直取 raw README 逐字；源文归档 `sources/2026-12-02-asedot.md`）

### 内容与结构

Asedot 是 Godot 4.6+ 的编辑器插件：把 Aseprite 文档（`.aseprite` / `.ase`）直接导入为 `SpriteFrames` 资源，并自动把每个 Aseprite Tag 拆成独立动画（无 tag 的帧归入 default 动画），帧时长同步为 FPS。工作流上省掉「Aseprite 手工导出 spritesheet → Godot 手工切图」一整步，且保存即热重载——Aseprite 保存触发 Godot reimport，美术迭代零手工同步。Aseprite 可执行文件路径探测链（值得整段抄走）：per-file override → EditorSetting `aseprite_importer/general/aseprite_path` → 环境变量 `ASEPRITE_PATH` → 常见安装路径（Steam / Program Files / /Applications / /usr/bin）→ PATH。Import 选项刻意克制，只有两项：Aseprite Binary Override（默认空，手动指定 ase 二进制）与 Loop Animations（默认 true），其余全部自动化。

### 数据与证据

GitHub API 2026-12-02 核查：创建于 2026-11-29T12:18:20Z，最后 push 2026-11-29T17:51:28Z，0 stars。License：未在本次抓取内容中逐字核实（README 本次抓取正文未含 License 声明段，归档里如实不标注，禁止编造）。引擎版本要求：Godot 4.6+。核心事实全部来自 README 逐字内容：Tag → 独立动画、无 tag 归 default、帧时长→FPS、五级路径探测链、两项 Import 选项及默认值。

### 各方反应与争议点

本次只抓取 README 与 API 元数据，未抓取社区反馈——**各方反应：未及抓取：超出本次抓取范围**。0★、创建后约 5.5 小时完成最后 push，属刚发布状态。README 内部争议点未见；诚实保留两项：①License 未核实（本次抓取内容里没有，不猜）；②与现有主流方案 Aseprite-Wizard 的对比 README 未提供——对比分析是我们自己做的（见「与本团队关联」），不代表官方立场。

### 适用边界

适用：任何「Aseprite 源文件 → Godot SpriteFrames」的 2D 管线，尤其是逐 Tag 动画组织规范的项目；热重载对美术迭代期价值最大。不适用/注意：①要求 Godot 4.6+，我们是 4.7.2 stable，满足；②需要本机装 Aseprite CLI 并可被探测到（我们的自编译 aseprite 在 `~/.local/bin/aseprite`，需通过 EditorSetting 或 `ASEPRITE_PATH` 显式指路——五级链里 `/usr/bin` 之类默认路径对我们不命中）；③仅 0★ 新仓库 + License 未核实，不能直接进正式管线；④单插件无 Python 桥，意味着没有 manifest 校验层（对比条目 48 mob-ase-pipeline 的校验不变量清单，asedot 管单步转换不管校验）。

### 与本团队关联

我们现用 AsepriteWizard + 自编译 Aseprite `--batch` 的管线，本插件是第三条路线（另两条：条目 48 mob-ase-pipeline 的校验流水线、open-toolchain 详尽条目 2 收录的 justanimate）。对照结论：asedot 的卖点是把导入做成编辑器原生体验（保存即热重载、按 Tag 拆分），省掉所有脚本环节；代价是没有 manifest 层的校验不变量（每帧时长、tag 命名、循环语义都不校验）。对我们这种「美术源文件在 MinIO、导出要过 settle_gate」的流程，校验层不能省——所以 asedot 更适合本机小样调试（规约允许的 MCP 小样场景），mob-ase-pipeline 式校验流水线适合 CI 正式批量。EditorSetting 存路径这个点对我们直接有用：团队 Git 配置冲突问题我们真实存在，aseprite 路径写 EditorSetting（不进 Git）是正确做法，runbook 可补一句。

### 对规约/工作流的影响

runbook（runner-toolchain.md）可回写一条：Aseprite 路径探测推荐顺序（EditorSetting 优先、env 兜底），并注明本机自编译 aseprite 路径需显式配置。是否把 asedot 引入 exp 试验待定——先立候选工单，验证点：4.7.2 兼容性、与 AsepriteWizard 并存或替代关系、热重载在 headless CI 的表现（大概率不可用，导入插件依赖编辑器）。

## 条目 43｜AIprite：Aseprite 内置 LLM 画师（NVIDIA NIM 免费 GLM-5.3-flash，视觉自评迭代）

- **类型**：开源仓库 / Aseprite 扩展（Lua）+ Rust driver + 免费视觉 LLM
- **来源 URL**：https://github.com/minecraft-DYL/AIprite
- **抓取日期**：2026-12-02（curl 直取 raw README 逐字；源文归档 `sources/2026-12-02-aiprite.md`）

### 内容与结构

AIprite 让 LLM 直接「在 Aseprite 里面画画」：用户敲 prompt，AI 拿到画布截图 → 绘制 → 对照 prompt 自评 → 逐版本重画直到满意。模型用 NVIDIA NIM 免费档 `z-ai/glm-5.3-flash`（带视觉 + 函数调用，免显卡零成本）。每轮迭代拿「新鲜画布平铺截图」作为视觉输入，形成真实的看-画-验闭环而非盲画。工具面全覆盖：50 种绘制工具（像素/线/矩形/椭圆/油漆桶/换色/移位翻转旋转/选区/undo）+ layers/frames/palettes 管理 + 色彩模式切换（RGB-灰度-索引）+ 缩放裁剪 + 多格式导出（png-jpg-gif-ico-bmp-tga-pcx-webp）+ `run_command` 逃生舱（执行任意 Aseprite 命令）。架构三层，且拆分理由明确：Aseprite 扩展（Lua，50 工具 + WebSocket client + 文件队列兜底）↔ Rust 单文件 ~1.8MB 零依赖 exe（因为 Lua 沙箱既不能起进程也不能发 HTTP，所以由 driver 持有 LLM 对话）↔ NIM API；Windows 下用 VBS 包装免弹窗。生成结果版本化：v01.aseprite + v01.png + metadata，Ctrl+Shift+V Version Manager 管理；扩展装在 user extensions 目录以「抗 Aseprite 更新」。

### 数据与证据

GitHub API 2026-12-02 核查：创建于 2026-11-29T06:05:51Z，最后 push 2026-11-30T13:07:46Z，0 stars，MIT。模型与成本事实：NVIDIA NIM 免费档 `z-ai/glm-5.3-flash`（视觉+函数调用、无卡、免费）。架构硬数字：Rust driver 单文件 ~1.8MB、零依赖；50 种绘制工具；7 种导出格式（png/jpg/gif/ico/bmp/tga/pcx/webp 中 README 列举 8 种）。已知限制如实清单：①无文字渲染（API 缺 `Image:drawText`）；②NIM 免费档限流 + 偶发误判内容屏（自动退避重试缓解）；③>2048px 画布降采样处理。

### 各方反应与争议点

本次只抓取 README 与 API 元数据，未抓取社区反馈——**各方反应：未及抓取：超出本次抓取范围**。README 内部要点：作者对限制的记录态度诚实（三条限制明写），未见夸大宣传。需标注的两个口径点：①「免费」依赖 NVIDIA NIM 免费档政策，属第三方服务的当前状态，随时可变——引用时注明时效；②Aseprite 本身许可证要求自编译二进制限内部使用（我们 runbook §2 已有此条），AIprite 是 Aseprite 扩展不改变这一约束，但商用团队对 Aseprite 的授权义务不变。

### 适用边界

适用：像素美术的草稿生成、变体探索（prompt → 多版本 → 人挑）、索引色模式下的调色板约束绘制实验；对个人创作者和小团队是零成本起步的 AI 美术入口。不适用/注意：①免费档限流决定它只能当小样工具，不能当量产管线（规约 §0 第 4 条：正式批量走 CI 不走这类交互工具）；②>2048px 降采样限制与我们像素画场景（通常 ≤64×64）无关，反而是舒适区；③无文字渲染——UI 文案类像素图不适用；④模型是通用 VLM 非像素专精，出图质量需先小样验证（与已归档的 papify 像素扩散模型、AI 像素画 skill 条目对比后再定路线）。

### 与本团队关联

三条关联：①我们自编译 Aseprite 1.x-3669f47-dev 在位，Lua 扩展安装路径（user extensions 目录）与 `--batch` 无冲突，本机可低成本试装；②「Rust driver 持有对话、Lua 沙箱只做工具面」的架构拆分对我们有架构参考价值——给任何桌面软件加 AI 画师时，宿主插件管工具、外部 driver 管模型对话是通用模式；③与团队已有像素 AI 路线的竞合：本日另有 `sources/2026-12-02-ai-pixel-art-skill.md`（Claude 侧像素画 skill）与 papify（像素扩散模型 arXiv）归档——AIprite 的差异化在「宿主内视觉自评闭环」（画完自己看、自己改），这是另两条路线没有的。CPU-only runner 跑不了本地扩散模型，而 AIprite 用云端免费 API，恰好绕开了我们无 GPU 的硬约束——这是它对我们最大的现实意义。

### 对规约/工作流的影响

暂不改规约。产生两个候选：①exp 工单「AIprite 小样验证」：像素小人三视图生成质量、索引色约束遵守情况、限流频率实测；②若验证通过，在 `.claude/rules/workflow.md` 美术阶段补一条「AI 草稿工具路线」：宿主内视觉自评（AIprite）/ Claude skill 直绘 / 扩散模型（不可行，无 GPU）三选一的决策注记。

## 条目 44｜SpireStage：在真实《Slay the Spire 2》里 playtest 模组 / 看 agent 爬塔

- **类型**：开源仓库 / 游戏 agent 测试装置（Python client + C# 游戏 mod + MCP stdio server）
- **来源 URL**：https://github.com/SlayTheCircle/SpireStage
- **抓取日期**：2026-12-02（curl 直取 raw README 逐字；源文归档 `sources/2026-12-02-spirestage.md`）

### 内容与结构

SpireStage 的定位一句话（README 原文）：「游戏负责规则结算，SpireStage 把玩家可见的状态和合法操作交给测试脚本或 Agent」。它不截屏、不模拟鼠标键盘，走游戏自身状态通道——把真实在售游戏（Slay the Spire 2）变成 agent 可驱动的测试环境。结构：Python client + C# 游戏 mod 经 loopback 9871 端口收发 JSON lines；MCP 侧走 stdio server（`spirestage mcp`），可挂进任何 MCP client。架构源自私有项目 sts2cli（commit f4e2d22）。命令面：`spirestage doctor`（环境自检）/ `launch --mode test|watch`（test 跑测试、watch 观赛）/ `verify`（校验）；`--mod PATH` 可重复挂多个模组。测试卫生学：每轮全新安装 + 独立存档，退出即清理——保证测试可重复、不污染玩家存档。watch 观赛模式支持 `--pause/--resume --delay-ms 1000`。仓库自带参考 agent 策略与一个卡牌回归复现示例 example_frostwind.py（Frostwind Return 预览掉血 vs 实际掉血不一致，0/1 Frostveil Gate 两状态）。

### 数据与证据

GitHub API 2026-12-02 核查：创建于 2026-12-01T15:48:19Z，最后 push 2026-12-01T18:08:28Z，0 stars，版本 v0.1.1，自有代码 MIT；游戏本体与模组用户自备。支持面（README 明确标注）：Steam stable 0.111.1 / beta 0.114.0；Windows + native Linux 双模式实测通过；WSL2 有限制；Linux 无显卡环境加 `--renderer opengl` 走软渲染。参考命令逐字：`python driver/full_run.py --character ironclad --seed first-look`；watch 模式 `--delay-ms 1000`。示例 bug 细节：Frostwind Return 卡牌预览伤害与实际结算不一致，涉及 0/1 张 Frostveil Gate 两种状态——这是「agent 找到真实游戏 bug」的完整复现案例。

### 各方反应与争议点

本次只抓取 README 与 API 元数据，未抓取社区反馈——**各方反应：未及抓取：超出本次抓取范围**。0★（创建 3 小时内完成 push）说明刚发布。README 内部值得记录的谨慎点：版本支持面写得非常具体（0.111.1/0.114.0 两个版本号 + WSL2 限制 + 软渲染 flag），是「实测过才写」的风格；对游戏的依赖声明清晰（自带代码 MIT ≠ 游戏内容开放，用户须自备正版）。潜在争议（我们自己标注，非 README 内容）：给在售商业游戏挂 mod 驱动 agent，需遵守游戏 EULA；README 未讨论 EULA 合规边界——**未及抓取：项目未提供 EULA 立场文档**。

### 适用边界

适用：卡牌/回合制游戏的模组回归测试、agent 观赛验证、把「真实游戏当测试床」的研究场景；`--renderer opengl` 软渲染对无 GPU 环境友好。不适用/注意：①只支持 STS2 两个特定版本，游戏每次更新都可能破坏兼容（C# mod 注入天然脆弱）；②Windows + native Linux 实测，我们的 runner 是 Debian 13 CPU-only——native Linux 路线理论可行但需自备正版游戏与 Steam 环境，runner 上装 Steam 不现实，只适合本机会话；③mod 注入路线与我们 game-qa-agent（自研 Godot 游戏内嵌 MCP）路线不冲突：前者测别人的游戏，后者测自己的游戏。

### 与本团队关联

四个同流派样本已在库：本条 SpireStage（loopback JSON lines + MCP stdio）、条目 49 dsh-turing-complete（文件桥）、open-toolchain 车道已收录的 game-qa-agent/game-loop-mcp 与 probably-stolen-mcp-bridge（文件协议桥）。共同设计准则可提炼为团队规约素材：「agent 测游戏优先走状态通道（游戏 API/内存/协议），截屏+鼠标模拟是最后手段」。SpireStage 增量价值：①「每轮全新安装 + 独立存档 + 退出清理」的测试卫生学，可直接抄进我们 QA 流程文档（qa-report 桶的上游流程）；②example_frostwind.py 展示了 agent 回归测试的写法范式——预览值 vs 结算值断言、多状态覆盖；③`spirestage doctor` 环境自检命令模式，我们的 godot-ai MCP 工具面可以补一个等效的 `doctor`。

### 对规约/工作流的影响

建议规约回写候选：在 `.claude/rules/mcp-and-headless.md` 薄 MCP 清单附近加一条「游戏测试 MCP 设计准则」：状态通道优先、测试卫生（全新安装/独立存档/退出清理）、doctor 自检先行。STS2 本体与团队业务无直接交集（我们不做什么卡牌游戏），本条价值在模式而非对象；不引入依赖，只沉淀模式。

## 条目 45｜halxp-voice-gamemaster：家用 TTRPG 配音 AI 游戏主持人（Claude 跑团并开口说话）

- **类型**：开源项目 / LLM 游戏主持人应用（Claude Code CLI 或 Anthropic API + TTS/STT/智能灯控）
- **来源 URL**：https://github.com/HAL-XP/halxp-voice-gamemaster
- **抓取日期**：2026-12-02（curl 直取 raw README 逐字；源文归档 `sources/2026-12-02-halxp-voice-gamemaster.md`）

### 内容与结构

一个把 Claude 变成「开口说话的桌面游戏主持人」的完整家用系统：旁白 + 每 NPC 独立配音 + 音乐/环境音/音效全由 LLM 驱动；共享屏战术地图 + 3D 棋子；玩家用自己的手机/笔记本经 home wifi 各自看角色表、掷骰、按住说话（语音进、语音出）；英法双语。规则合规路线清晰：只基于 5e 2024 SRD 5.2.1 免费部分，明确声明非 WotC 官方产品；分工原则是「网格战斗由屏幕管（先攻/回合/反应），GM 叙事代码管规则」；8 种 SRD 陷阱由牌桌管理（Perception/Investigation 探得，按队伍等级 1-20 缩放）。内容量大：6 个 one-shot（等级 1-3 到 15-17）+ The Ember Beneath 10 章战役（1-10 级，可到 20）+ The Three Waves 5 章；约 20 张手绘战图；WiZ 智能灯 13 种情绪随剧情联动（含 lightning flash）。工程面：Python 3.11+；默认引擎走 Claude Code CLI 自带账号，或 `.credentials` 配 `DND_ANTHROPIC_API_KEY` + `engine anthropic-api`；`python -m server.app` 起 https://localhost:8443（自制证书供麦克风 API）；AGENTS.md 供 coding agent 安装、扩展规则、写冒险。

### 数据与证据

GitHub API 2026-12-02 核查：创建于 2026-11-29T20:48:27Z，最后 push 2026-12-01T12:43:35Z，**17 stars**（本日候选中除 nexu 外唯一的非零星标，API 核实非搜索口径）。License 三层拆分（README 标明）：代码 AGPL v3；冒险内容 CC BY-NC-SA 4.0；SRD 5.2.1 部分 CC BY 4.0；部分音效 NC。**真实成本表（3 次家庭局实测，本项目最有引用价值的数据）**：Claude Opus API $3.5-6/小时（CLI 走订阅额度则无此项）；ElevenLabs Flash v2.5 约 27000 字符/小时 ≈ $1；Edge TTS 免费；faster-whisper 本地转写（建议 GPU）；FLUX dev + TRELLIS 经 fal.ai 生成新图 $0.03-0.05/张；合计约 **$5-7/小时**。

### 各方反应与争议点

本次只抓取 README 与 API 元数据，未抓取社区反馈——**各方反应：未及抓取：超出本次抓取范围**。17★ + 三次家庭局实测记录，README 的可信度姿态是「晒成本不吹体验」。仓库内部值得记录的点：作者对许可的拆分非常自觉（代码/内容/SRD/音效四层各自声明），这在同类 AI 应用仓库里少见。我们标注的争议（非 README 内容）：①成本表依赖 Claude Opus API 定价，属随时可变的第三方价格，引用须注明时效；②AGPL v3 对想抄代码进闭源工具的团队有传染性约束——我们只借鉴架构不搬代码则不受影响，但要写明；③语音方案的麦克风权限走自制证书 localhost，家用场景可接受，公网部署不适用。

### 适用边界

适用：家庭跑团、AI 主持人形态验证、多模态（语音+灯控+共享屏）交互原型参考；成本表可直接用于任何「LLM 主持人类应用每小时成本」估算。不适用/注意：①强依赖物理桌面场景（共享屏+棋子+WiZ 灯），不是纯软件方案；②ElevenLabs 限字符预算，长团需控制台词量；③SRD 合规路线仅覆盖 5e 规则面，非 5e 系统需另写规则代码；④faster-whisper 本地转写建议 GPU——我们 CPU-only 环境下转写延迟需实测，可能要换云端 STT 或降模型档。

### 与本团队关联

关联点有三：①它是「Claude Code CLI 作为应用运行时」的罕见完整案例——默认引擎就是 CLI 自带账号而非 API key，与我们「Claude Code 是生产力工具」的用法同源，说明 CLI 订阅额度可以支撑轻量应用形态（对我们做内部小工具是零额外 API 成本路线）；②「屏幕管规则结算、LLM 管叙事」的分工原则与我们 game-ai 研究里「确定性系统与 LLM 分层」的思路一致，可作为 AI×玩法实验的架构参照；③成本表方法论（按小时、按组件拆分、多次实测取区间）正是我们做任何 AI 应用预算评估的模板。对比本日另一条 halxp 无竞品重叠，但与本日已归档的 dsh-turing/SpireStage 同属「agent 进入真实游戏会话」谱系，视角互补：那两条是 agent 测试游戏，这条是 LLM 主持游戏。

### 对规约/工作流的影响

暂不改规约。沉淀两个候选：①research 库留成本表（引用时标「3 次家庭局实测，2026-11 末价格」）；②若团队做任何语音/主持类实验，先复用其分层架构（规则确定性结算 + LLM 叙事 + TTS/STT 独立组件），并把 AGPL 传染性写入引用注意事项。WiZ 灯控等硬件面与我们业务无关，不采纳。

## 条目 46｜gamedev-ai-tips：给 Claude Code 等 agent 的 11 条游戏开发工作规则（saturadev 仓库，Claude Code skill）

- **类型**：文章 / 规则清单（Claude Code skill 形态；`SKILL.md` 面向读它的 coding agent，另有 3 条规则明确「给人不进 skill」）
- **来源 URL**：https://github.com/saturadev/gamedev-ai-tips
- **抓取日期**：2026-12-02（curl 直取 raw README 逐字；源文归档 `sources/2026-12-02-gamedev-ai-tips.md`）

### 内容与结构

一个 skill 仓库：给 Claude Code 及其他会读 `SKILL.md` 的 agent 的「用 AI coding 工具做游戏」的 11 条工作规则。README 正文逐字核实的 11 条 agent 规则全清单（英文原题照录，禁止意译丢失）：1. Start from the problem, not the frame；2. No code comments；3. Deep research for every complex feature；4. No decisions before research；5. Rough first, then better；6. Several variants, you pick；7. No time estimates；8. Every task gets its own approach；9. When corrections pile up, restart；10. Polish at the limit；11. Find anomalies with code, not by reading。注意第 3/4 条是两条独立规则（先深度研究、研究前不决策），不是一条。另有 3 条明确标注「给人、不进 skill」的规则：①提示词每个字都重要——给问题 + 症状 + 查因要求 + 质量线，**不喂现成解法**（原文示例逐字："players say the character sometimes falls through the floor after a jump. find out why and make it f**king great"）；②开 code mode：code mode + exec 型 MCP 把多个动作合并成单脚本（示例：6 个动作 1 次请求）；③保持 auto-compact 开（`/config`，上下文满自动摘要续跑不中断）。

### 数据与证据

GitHub API 2026-12-02 核查：创建于 2026-12-01T13:07:41Z，最后 push 2026-12-01T18:07:39Z，2 stars，MIT。（口径更正：GitHub API 复核 ThiinkMG/gamedev-ai-tips 404、saturadev/gamedev-ai-tips 200，元数据一致：创建 2026-12-01T13:07:41Z、最后 push 2026-12-01T18:07:39Z、2 stars、MIT；初稿 owner 与 push 时间有误，本句已更正）**口径注记（本条最重要的数据点）**：仓库 GitHub description 写 "ten working rules"，但 README 正文实含 **11 条** agent 规则 + 3 条给人（非进 skill）的规则——以 README 为准（我们的归档已按 README 逐字核实 11 条全清单）。SKILL.md 正文本次未抓取（README 明确规则面已完整，SKILL.md 是同一规则的 skill 封装）——**未及抓取：SKILL.md 正文，超出本次抓取范围，不影响规则清单完整性**。

### 各方反应与争议点

本次只抓取 README 与 API 元数据，未抓取社区反馈——**各方反应：未及抓取：超出本次抓取范围**。2 stars、创建约 5 小时后完成最后 push（13:07:41Z→18:07:39Z），传播度尚低。仓库内部争议点：description 与正文条数不一致（10 vs 11），属作者口径漂移，我们引用时一律写 11 条并注明来源是 README 正文。规则本身的争议（我们标注，非 README 内容）：「No code comments」这类绝对化规则对团队协作场景有争议——单人 vibe coding 成立，多人评审场景与我们「人是第一责任人」的评审制有张力，采纳时需按场景裁剪。

### 适用边界

适用：个人或小团队用 Claude Code 等 agent 做游戏时的流程纪律底稿；3 条「给人」规则尤其适用于提示词工程与上下文管理。不适用/注意：①「No code comments」「No time estimates」是个人工作流规则，不能直接搬进团队规约（我们要求注释与评审）；②code mode + exec 型 MCP 建议需对照我们 `.claude/rules/mcp-and-headless.md` 的白名单制——我们禁无限制 shell，采纳时要圈定 exec 允许参数；③auto-compact 建议与 Claude Code 当前版本行为一致，属客户端配置而非流程规约。

### 与本团队关联

三点对照：①我们 ~60 skills + 9 个 godot 专项代理已是重装配，此仓库反过来证明「轻规则清单 + 好 prompt 纪律」同样成立——可作规约回写时的反面校准，避免只堆 skill 不堆纪律；②第 1 条「Start from the problem, not the frame」与我们实验工单「先写验证目标/失败标准」完全同构，互相印证；③「When corrections pile up, restart」（修正堆积时重启上下文）与我们 context-discipline 规则（带焦点压缩、子代理隔离）是同一问题的两个解法，值得并排写进规约注记。3 条给人规则里的提示词示例（坠落 bug 那句）可直接当团队 prompt 培训素材。

### 对规约/工作流的影响

回写候选（走 PR，不自行改）：`.claude/rules/context-discipline.md` 可补一条「修正堆积时重启上下文而非无限修补」；`.claude/rules/workflow.md` 实验立项段可补「Start from the problem」的英文原题作参照。不采纳项也记录在案：「No code comments」与团队评审制冲突，明确不采纳并写明理由。

## 条目 47｜atlas-palette-swapper-mcp-lite：给 agent 用的像素画调色板查看/重上色 MCP（单文件 Node .mjs）

- **类型**：开源仓库 / 单文件 MCP 服务器（Node 18+，.mjs，无 npm install / 无 key / 无网络）
- **来源 URL**：https://github.com/Atelier10e/atlas-palette-swapper-mcp-lite
- **抓取日期**：2026-12-02（curl 直取 raw README 逐字；源文归档 `sources/2026-12-02-atlas-palette-mcp.md`）

### 内容与结构

定位（README 原文）：免费的 MCP server，让 AI coding agent（Claude Code、Cursor、Codex、Claude Desktop、Windsurf、任何 MCP client）**「看」并重上色像素 sprite（palette swap）**——直接操作磁盘上的真实 PNG 文件，无需图像编辑器。核心设计：每个读图工具都返回放大预览图，让 agent 真能「看见」sprite 并自检工作，形成查看→改→验的小闭环。4 个工具：`inspect_sprite`（尺寸、精确调色板 hex+每色像素计数、透明占比、预览）/ `swap_colors`（单 PNG 或整文件夹动画帧的精确色映射，suffix 输出不覆盖原件）/ `scale_sprite`（最近邻整数放大 ×2…×16 或整数缩小）/ `export_palette`（存为 .gpl/.hex/.png 色条）。非 `overwrite:true` 绝不覆盖文件。读面宽：RGBA/RGB/灰度/索引/1–16bit/隔行 PNG 全支持。

### 数据与证据

GitHub API 2026-12-02 核查：创建于 2026-11-29T04:27:33Z，最后 push 2026-11-30T00:17:52Z，0 stars，MIT + 付费版。README 自带可逐字复现的示例：`inspect_sprite example/slime.png` → `16x16, 5 colours, 46.9% transparent`，调色板 `#3aa048` (63 px) / `#141820` (40 px) / `#246e34` (23 px) / `#78d278` (6 px) / `#f0f0f0` (4 px)；`swap_colors` 映射三色后输出 `Wrote: example/slime_red.png (92 px changed)` 且原件不动。部署三路：MCPB 一键包（release 下载 .mcpb）；`claude mcp add palette-swapper-lite -- npx -y github:Atelier10e/atlas-palette-swapper-mcp-lite`；单文件 pin v1.0.0 tag + sha256（`f24ef0db2724203528c6dc6f46aba42397cadd8c688075ab9588c34468213d96`）。已注册 MCP Registry `io.github.Atelier10e/palette-swapper-mcp-lite`。可靠性证据：自研 PNG 解码器与 Pillow 在 10 种 PNG 变体上逐像素比对 **0 差异像素**。边界如实三条：精确色匹配无容差（先 inspect 拿 hex）、必须绝对路径（相对路径按服务器启动目录解析）、只支持 PNG（无 GIF/Aseprite/PSD）。付费版（itch.io，4€）：色变体批量生成、Lospec 调色板吸附、描边、spritesheet 切分/打包。

### 各方反应与争议点

本次只抓取 README 与 API 元数据，未抓取社区反馈——**各方反应：未及抓取：超出本次抓取范围**。README 自带竞品定位段（这部分是 README 原文，非我们杜撰）：对比 simplepixelart-mcp / palette-remap（把图吸附到预设调色板）胜在**整文件夹动画帧一次精确色映射 + 每次编辑后出预览**；对比各 Aseprite MCP 服务器胜在**无需安装 Aseprite**、直接工作在 PNG 上。README 未见 issue/讨论引用。免费/付费拆分是常见开源商业模式，付费版功能（Lospec 吸附、图集切包）恰是团队场景里最有价值的部分——引用时注明免费版不含。

### 适用边界

适用：像素美术的 palette swap 变体生成（敌人换色、阵营区分）、agent 自主检查 sprite 构成、导出调色板给 Aseprite/GIMP/Krita（.gpl 通用格式）。不适用/注意：①精确色匹配无容差——抗锯齿或抖动丰富的图会映射不全，须先 inspect 拿准 hex；②只吃 PNG，我们 Aseprite 源文件需先导出 PNG（与现有 `--batch` 导出步兼容）；③绝对路径约束与我们 MinIO 预签名下载流程兼容（下载到本地再处理）；④免费版无 Lospec 吸附——做「新角色落入既有 32 色板」这类任务要自己先给映射表。

### 与本团队关联

直接命中我们的像素管线：①敌人/阵营换色是像素小团队高频任务，当前靠 Aseprite 手工或脚本，这个 MCP 让 Claude Code 会话内直接完成「看 slime → 换三色 → ×8 放大」一条龙，且 suffix 输出不覆盖原件的语义与「正式资产覆盖禁止」红线天然一致；②安装方式与 runbook 对齐：`claude mcp add` + npx github: 直装，或按我们安全习惯用 pin v1.0.0 + sha256 单文件方式（sha256 已存档，可校验后再挂）；③对照 `.claude/rules/mcp-and-headless.md`：它属于「薄 MCP」正确形态的正面样板——只传参数、无动态代码、无网络、无 key，且单文件可审计。付费版 4€ 是否购买待评估（Lospec 吸附对我们调色板工作流有真实价值）。

### 对规约/工作流的影响

两个动作候选：①按 runbook 纪律，实际试装后回写一条调用速查（与 free-tex-packer-cli 条目同格式，含 sha256 校验步骤与绝对路径坑）；②`.claude/rules/mcp-and-headless.md` 薄 MCP 清单可补此例作为「白名单参数型 MCP」的参考实现。暂不引入 CI（CI 场景用 magick 脚本即可，无需 MCP）。

## 条目 48｜mob-ase-pipeline：逐动画 spritesheet → 带标签 .ase → Godot SpriteFrames 的可校验流水线

- **类型**：开源仓库 / Python CLI 资产流水线（stdlib-only，依赖 Aseprite CLI + ImageMagick）
- **来源 URL**：https://github.com/akintekk/mob-ase-pipeline
- **抓取日期**：2026-12-02（curl 直取 raw README 逐字；源文归档 `sources/2026-12-02-mob-ase-pipeline.md`）

### 内容与结构

把 Rafa Epic RPG 每个 mob 的逐动画 spritesheet 转成每视觉变体一个带 Godot 动画名 tag 的 `.ase` 源文件，再构建出 SpriteFrames。管线四步、工具三个 CLI + 一个 Lua：①`build_ase.py`（manifest 校验/装配/verify；`--force` 时先把已有 `.ase` 改名 `.ase.bak`）→ `ase_builder.lua`（Aseprite batch：sheet cells → .ase）→ ②`build_frames.py`（.ase manifest → 每 mob 一个 SpriteFrames `.tres`；不需要 Aseprite，只需 `magick` 做检查；每帧 AtlasTexture region `Rect2(i * frame.w, 0, frame.w, frame.h)`；动画名用 tag、帧率 `1000.0 / frame_duration_ms`）→ ③`create_mobs.py`（specs → MobCreator 场景；Godot headless 每 mob 240s 超时，`--dry-run` 支持，`GODOT_BIN` 或 PATH 找 godot）。`.ase` 与 `.tres` 都是生成物：绝不手改，改 manifest 后重建。加 pack 只加 `packs/<pack>.json`，工具零改动；`*all animations*` 命名的 sheet 直接拒绝（只收逐动画 sheet）。

### 数据与证据

GitHub API 2026-12-02 核查：创建于 2026-11-30T12:56:07Z，最后 push 2026-11-30T13:12:57Z，0 stars。License 未在本次抓取内容中逐字核实（归档如实不标注）。环境：Python 3 stdlib only；Aseprite 1.3.18.6（`ASEPRITE_BIN` 或 PATH 上 `aseprite` shim，找不到或 `aseprite -b --version` 失败则 exit 2 并打印解析路径）；ImageMagick `magick`。退出码语义：0 过、1 校验/构建/像素不符、2 环境缺失或参数错；失败打印 `RAFA_ASE_<MODE>: FAIL <mob> <sheet-or-tag>: <reason>`，失败绝不打 PASS 标记。校验不变量全清单：每帧 100ms；恰好单层、名 `Sprite Sheet`；RGB 色彩模式（带 alpha）；画布=mob 原生帧尺寸；帧逐像素按源序复制、每帧一个 cel、动画连续、无未打 tag 帧、tag 全 forward 无 repeat。verify 重查全部不变量并做**逐 tag raw RGBA 与源 sheet 裁切区逐像素相等**比对。尾部全透明格=padding 裁掉；前部/内部全透明格=报错（帧尺寸错或 sheet 有洞）；裁后格数必须精确等于 `expect_frames`——真实案例：Big Worm `appear-atk` sheet 文件名写 29 帧实含 30 非空格，判定「manifest 和像素赢」。tag 规约关键坑（README 原文 Warning）：tag **不带** AsepriteWizard `_` loop 前缀——项目设 `aseprite/animation/loop/enabled = false`，`_` 前缀会**反转** loop 行为；loopability 是导入期决定，不编码进 tag 名。

### 各方反应与争议点

本次只抓取 README 与 API 元数据，未抓取社区反馈——**各方反应：未及抓取：超出本次抓取范围**。0★、创建后 17 分钟完成 push，属个人工具刚开源状态。README 内部争议点未见；「manifest 和像素赢」的判例（29 vs 30 帧）体现了作者对数据源的强硬立场——文件名/外部标注一律不可信，manifest 与像素才是真源，这个立场本身值得记录。License 未逐字核实是本条最大缺口（影响能否直接抄代码），后续补抓 LICENSE 文件可解决——**未及抓取：LICENSE 文件正文与 issues，超出本次抓取范围**。

### 适用边界

适用：任何「外部/历史 spritesheet 资产 → Aseprite 源 → Godot SpriteFrames」的资产救治与规范化管线；manifest 校验 + 逐像素 verify 的双层结构可直接搬进任何团队的 settle_gate。不适用/注意：①隐含「逐动画一张 sheet」的输入约定（拒绝 `*all animations*`），整图多动画合一的 sheet 需先切；②帧率模型是「每帧统一 100ms」（fps=1000/frame_duration_ms），不支持逐帧变时长动画；③硬绑定 AsepriteWizard 的 loop 语义（`_` 前缀反转）——不用 AsepriteWizard 的项目搬 tag 规约时须换成自己的 loop 决定机制；④Godot 侧 MobCreator 是该项目的私有关addon，我们抄的是校验模式而非整套工具。

### 与本团队关联

这是本日对我们像素管线含金量最高的一条：①校验不变量清单（单层名/逐帧时长/forward 无 repeat/裁后帧数=expect_frames/raw RGBA 逐像素比对）与我们 settle_gate 的 `resource_check.gd` 思路同源但更细，可直接补进 `scripts/audit/` 资产审计的 Aseprite 侧检查项；②「失败绝不打 PASS」的标记协议（`RAFA_ASE_<MODE>: FAIL …`）值得写进我们的 CI 输出规约——我们 exp_pipeline 目前没有这个纪律；③`_` 前缀反转 loop 的坑对我们是实时风险：我们用 AsepriteWizard + 自编译 Aseprite，若项目设置恰好是 `loop/enabled=false`，tag 命名规范必须避开 `_` 前缀，这条要立刻在团队内对齐（属于「发现新坑回写 runbook」的典型）；④退出码 0/1/2 三分法（过/数据错/环境错）比常见的 0/1 二分更利于 CI 诊断。

### 对规约/工作流的影响

三个回写候选（走 PR）：①runbook 补「AsepriteWizard `_` loop 前缀反转坑」及规避法；②settle_gate 资产审计补 spritesheet→SpriteFrames 校验清单（可参考本条不变量集）；③CI 输出规约补「失败绝不打 PASS 标记 + 退出码三分」纪律。落地顺序建议：先 ①（零成本、防现坑），②③ 随下次 settle_gate 迭代。

## 条目 49｜dsh-turing-complete：DeepSeek Harness 接管《Turing Complete》（读状态/改电路/自动跑测试通关）

- **类型**：开源仓库 / 游戏 agent 接入装置（DSH 插件 + 游戏内桥 + pck 补丁工具）
- **来源 URL**：https://github.com/shy-picesalux/dsh-turing-complete
- **抓取日期**：2026-12-02（curl 直取 raw README 逐字；源文归档 `sources/2026-12-02-dsh-turing-complete.md`）

### 内容与结构

让 DeepSeek Harness（DSH，Node.js ≥ 20）**直接接管《Turing Complete》**：读关卡状态、看/改电路、自动跑游戏自己的测试直到通关。接入原则（README 原文）：不需要截屏、不需要模拟鼠标键盘，所有操作走游戏自己的电路 API，「效果和手动搭的电路完全一致」——与条目 44 SpireStage、open-toolchain 车道已收录的 game-qa-agent 同属「状态通道优先」流派。架构三层：DSH 插件（9 个 tc_* 工具）↔ cmd.json/res.json **文件桥** ↔ 游戏内 TCBridge（GDScript 轮询）→ backend.dll（Nim GDNative，调游戏自己的电路/关卡接口）。不碰内存、不注入 DLL：只给 `.pck` 加两个脚本文件。补丁卫生学：`install.py` 首次运行把原始包备份 `Turing Complete.pck.orig`（约 267MB），重算目录与校验，原包其余 **3969 个文件字节不变**；`uninstall.py` 还原；`--dry-run` 先行。9 工具面：`tc_status`（关卡/tick/输入输出/通关/预算）/ `tc_levels`（关卡目录，84 关含中文标题）/ `tc_open` / `tc_board`（元件与引脚绝对坐标、导线）/ `tc_build`（clear/place/wire/route/delete 批量）/ `tc_run`（连续 tick 直到通关或失败）/ `tc_eval`（游戏内执行任意 GDScript 表达式，调试用）/ `tc_process`（start/stop/restart/status/install）/ `tc_save`（可带截图）。另有 `examples/tccmd_client.py`：不装插件、纯 Python 3 直读桥文件，`TC_BRIDGE` 环境变量可覆盖桥目录做多开隔离——CI/脚本友好的后门。开发侧：`TC_DEV_SRC` 指向 `.gd` 文件即可让游戏启动直接编译该文件，改桥脚本免重打包（仅开发用）。

### 数据与证据

GitHub API 2026-12-02 核查：创建于 2026-12-01T11:13:53Z，最后 push 2026-12-01T12:06:09Z，1 star，MIT。README 明确：不含任何游戏文件，要求使用自己拥有的游戏副本；仅用于个人学习与自动化实验；请支持正版。验证面：Steam 0.1059 Beta（**Godot 3.4.2 导出包**）、Windows 10/11（安装脚本按 Windows 路径写，桥本身 GDScript 理论跨平台）。已知限制如实全清单：①已通关关卡默认只读（游戏 campaign 规则），实验可传 `dev=true` 当 playground，用完重开恢复；②导线最多 120 点，超出尾部**静默截断**；③同一存档同时只开一个实例（文件桥多开抢命令文件），做实验复制游戏目录 + 隔离 APPDATA；④游戏崩溃后别直接重开（半写入 `circuit.data` 卡读档），删该关 `schematics/<关>` 恢复；⑤极少数操作令 Nim 后端抛异常退出（如对已删元件调 `get_component`），插件已规避；⑥仅验证 Godot 3.4.2 / 0.1059 Beta，其他版本要改 `install.py` 锚点字符串。`docs/DETAIL.md` 含完整工具参数、接线规则（引脚方向/交叉/扇出）与踩坑记录。

### 各方反应与争议点

本次只抓取 README 与 API 元数据，未抓取社区反馈与 docs/DETAIL.md 正文——**各方反应：未及抓取：超出本次抓取范围**。1 star、创建后 1 小时完成 push。README 内部的谨慎信号值得记录：补丁只改本地 pck、不改 exe、不改存档格式、卸载后与正版完全一致，且「docs/ISSUES.md 已知问题全清单 + 修复状态（实测记录）」的存在说明作者有实测-记录-修复的习惯。我们标注的争议（非 README 内容）：①给商业游戏 pck 打补丁属灰色地带，作者以「不含游戏文件 + 要求正版 + 可完全还原」自护，但各平台 EULA 口径不同；②`tc_eval` 能在游戏内执行任意 GDScript，能力强大也意味着插件侧权限面大，接入前要审 plugin 代码；③wire 静默截断这类「静默失败」与我们的「失败绝不打 PASS」纪律相反，引用其模式时要配显式校验。

### 适用边界

适用：研究「文件桥 + GDNative 后端」接入 Godot 导出包游戏的完整工程样本；对我们更大的价值是**模式库**而非工具本身。不适用/注意：①仅验证 Godot 3.4.2 pck 结构——我们是 Godot 4.7.2，pck 格式不同，install.py 锚点全部要重写；②Windows 路径假设，runner 是 Debian 13；③单存档单实例 + 崩溃半写恢复流程说明文件桥在异常路径上仍脆弱，生产化前要加固；④目标游戏（数字逻辑教学游戏）与团队业务无交集。

### 与本团队关联

模式提炼三条（与条目 44、已收录的 probably-stolen-mcp-bridge / factorio-agent-bridge 交叉印证）：①**文件桥（cmd.json/res.json 轮询）是零新依赖的 agent↔游戏通道**——我们的 Godot 游戏加两个 GDScript 轮询脚本就能获得同款接入，不必引入 WebSocket/HTTP 栈；`TC_BRIDGE` env 隔离多开的做法可直接抄；②**补丁卫生学三件套**（先备份原包、字节级校验其余文件不变、uninstall 可还原 + dry-run）适用于我们未来对导出包做任何注入实验的规约底稿；③「游戏自己的 API 优先，截屏鼠标模拟是最后手段」与 SpireStage 互证，可作为团队游戏测试 MCP 的设计准则。风险对照：我们 gdUnit4 v6.2.3 测试已覆盖逻辑层，文件桥路线补的是「真实导出包内驱动游戏」这一层，与现有测试金字塔互补而非替代。

### 对规约/工作流的影响

回写候选（走 PR）：`.claude/rules/mcp-and-headless.md` 可加「游戏内桥设计三原则」：状态通道优先（游戏 API > 文件桥 > 截屏模拟）、注入必配备份/校验/还原三件套、静默失败必须配显式校验（引本条 wire ≤120 点静默截断为反面教材）。不引入该仓库本身（游戏版本/平台不匹配，业务无交集）；其 `pck.py`（Godot v1 pck 读写、无第三方依赖）若未来需要解析旧 pck 可作参考实现记录在 research 库。
