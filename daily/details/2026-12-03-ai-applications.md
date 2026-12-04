> 速览索引：../2026-12-03.md；本文是侦察完整报告的归档展开；源文原文归档见 sources/ 下 2026-12-03-*.md。
> 纪律：每条附原始 URL + 抓取日期（2026-12-03）；只录侦察时实际抓到的内容，缺失处明确写「未及抓取」，禁止编造补齐。

# 2026-12-03 详尽情报｜AI 应用实践（条目 35~42）

**主线综述**：本窗口（2026-12-02~12-03）AI 应用实践侧的格局是「编辑器接管已经跑出规模，资产侧开始收敛出范式」。规模端：godot-ai 以 21,000+ 月活安装、三个月 30M+ 工具调用坐实「Godot 编辑器作为 MCP 服务」的事实标准；unity-cli-loop（611★）把 Unity 也变成 agent 可插桩的白盒（暂停点+热重载）。资产端出现三种可复用范式：spritecast 的「3D 人台约束图像生成」（成本压到 $0.12/sheet）、Pixelbolt 的「JSON recipe 即资产源码」（可 diff 可版本化）、isometric-game-skills 的「领域知识打包成 21 个 SKILL.md」。外围信号：pixtuoid 代表的多 agent 可视化品类成型（starnet 1,991★ 同类佐证）；salt 则把「游戏音频」改造成 agent 可写可查可析的文本资产——方向上与 Forma「给 agent 的无头重写」同一条河：工具全部向 agent 的输入输出格式（文本/参数/字节）对齐。

## 条目 35｜godot-ai（hi-godot/godot-ai） — 把 MCP 客户端接入活 Godot 编辑器

- **类型**：AI 应用实践（Godot 编辑器 MCP 服务，GDScript）
- **来源 URL**：https://github.com/hi-godot/godot-ai
- **抓取日期**：2026-12-03

### 事件与时间线
- 仓库创建于 2026-04-12，v4.4.2 发布于 11-16，pushed 12-02（窗口内活跃）；3,850★，MIT。本会话环境挂载的 mcp__godot-ai__* 工具面（46 工具）即同源实现。

### 数据与证据
- 规模证据（匿名遥测 2026-07-27~10-25）：21,000+ 月活安装、三个月 30M+ 工具调用；46 工具 / 120+ 操作，覆盖场景/节点/脚本/信号/UI/材质/动画/粒子/相机/环境。
- v4 架构：`godot-ai attach` 走 stdio 连本地编辑器进程；裸 `http://127.0.0.1:8000/mcp` 无法认证（必须走 attach）；dock 配置支持 26 个 MCP 客户端（Claude Code/Codex/Cursor 等）。
- 依赖：Godot 4.7+、uv；安装走 AssetLib 或 release 解包 addons/godot_ai/。
- demo 数据点：Cyberpunk HUD 约 2 小时无手写代码完成（UI/动画/粒子全由 agent 驱动）。

### 各方反应与争议点
- 遥测为匿名统计口径，来自项目自报；「事实标准」判断基于安装/调用规模而非第三方审计。
- 未及抓取 Godot 官方对 editor-MCP 路线的表态。

### 适用边界
- 需要活编辑器进程（attach 模式），不适合纯 headless 批量导出（那仍应走 CI 的 `godot --headless`）；Godot 4.7+。

### 与本团队关联
- 团队 runner 无 GPU、Godot headless 是 CI 路线；godot-ai 补的是「本地开发机交互式组装」一环，两者不冲突：MCP 小样调试（编辑器活着）→ CI 正式导出（headless），恰好对应规约 §3 的分层。
- 本会话已挂载同源 MCP 工具面，可直接做小样验证实验。

### 对规约工作流的影响
- mcp-and-headless.md 薄 MCP 清单可补一行 godot-ai（参数：场景/节点/属性操作，无动态代码注入面——script_create 传 GDScript 文本需留意与「不接受动态代码」边界的辨析：它是编辑器原生能力的参数化，非向引擎喂任意进程代码）。

## 条目 36｜unity-cli-loop（uloop） — 自托管循环驱动 Unity 从编辑器到 Play Mode

- **类型**：AI 应用实践（Unity agent 驱动 CLI，C#）
- **来源 URL**：https://github.com/hatayama/unity-cli-loop
- **抓取日期**：2026-12-03

### 事件与时间线
- 仓库创建于 2025-06-15，长线活跃项目；v3.36.12 发布于 12-02（窗口内），pushed 12-03；611★，MIT。

### 数据与证据
- 定位一句话：「Let AI Drive Unity, from Editor to Play Mode」。
- 自托管循环四件套：compile / run-tests / get-logs / clear-console——agent 在命令行完成编译-测试-读日志闭环。
- 插桩能力：pause-point（在任意源码行暂停并读取局部变量/对象状态）+ hot-reload（方法体改动免重编译即时生效）——Unity 从黑盒变白盒。
- PlayMode 自动化：simulate-mouse-ui / simulate-mouse-input / simulate-keyboard / replay-input；编辑器侧 execute-dynamic-code / screenshot。
- V3 架构：去掉 Node.js 与端口管理，CLI `uloop` 自动更新、按项目 Unity 版本自选；明确「最少工具集」设计哲学。Unity 2022.3+。

### 各方反应与争议点
- execute-dynamic-code 是显性安全面：等价于向编辑器注入任意 C#，agent 侧需限定信任边界——与规约「不接受动态代码」红线直接相关，见下节。
- 未及抓取与 Unity 官方 Muse/AI 工具链的对比讨论。

### 适用边界
- Unity 2022.3+，本地开发机交互循环；PlayMode 模拟输入适合 UI/玩法回归，不适合性能压测。

### 与本团队关联
- 规约支持 Unity 双栈（exp/* 分支两种引擎同权）。本工具是 Unity 侧 agent 工作流的最完整开源样本，团队 Unity 实验立项时可直接采用其「compile/run-tests/logs 闭环 + pause-point」模式做验证变量。
- execute-dynamic-code 不开启即可用其余能力，风险可控。

### 对规约工作流的影响
- 若引入：薄 MCP 清单按「只传参数」口径收录其 CLI 子命令；execute-dynamic-code 类工具列入黑名单条款的适用示例（动态代码注入面）。

## 条目 37｜aseprite-ai-artist — agent 接管已打开的 Aseprite 窗口逐像素作画

- **类型**：AI 应用实践（Aseprite 扩展 + agent 集成，TypeScript）
- **来源 URL**：https://github.com/with-pebbly/aseprite-ai-artist
- **抓取日期**：2026-12-03

### 事件与时间线
- 仓库创建于 2026-09-08；v0.8.5 发布于 12-01（窗口内），pushed 12-01；773★，MIT。

### 数据与证据
- 形态差异点：不是「生成 PNG 文件」，而是 agent 在已打开的 Aseprite 文档上逐像素绘制，每步一次 Ctrl+Z 可回滚——所见即所得的 agent 作画回路。
- demo 数据点：500×400 画布、384 帧 24fps 共 16 秒动画、24 层，README 称由 Claude Opus 5.5 画出。
- 客户端支持 7 个：Claude Code/omp/OpenCode/Codex CLI/Gemini CLI/Cursor/VS Code/Windsurf。
- 依赖与安装：Aseprite 1.3+、Node 22.6+；install-extension + `/plugin marketplace add`；doctor 自检命令。
- 提供 headless 模式供 CI/批量场景。

### 各方反应与争议点
- 「逐像素由 LLM 画」的成本与效率在社区可能有争议（相比扩散模型出图），本次未及抓取讨论数据。
- demo 由何模型完成是 README 自述，无第三方核验。

### 适用边界
- 像素画/逐帧动画；依赖活 Aseprite 实例（headless 模式除外）；对分辨率极小的 icon 类工作可能过重。

### 与本团队关联
- 团队 Aseprite 为源码自编译（内部使用不得分发，runbook §2）——本工具是扩展安装而非分发 Aseprite 本体，兼容。团队「正式批量走 CI」的图集/导出流程不受影响，本工具定位是本地小样调试与逐帧精修。
- headless 模式与 CI 兼容，但需注意自编译 Aseprite 的许可边界不得外传产物声明。

### 对规约工作流的影响
- 若实验：归 exp 分支本地调试；产物 PNG 进 exp-export；「每步 Ctrl+Z」的回滚粒度可对照 Blender MCP 的操作粒度评估。

## 条目 38｜spritecast — 「一张插画进，一个游戏角色出」（Claude Code 插件）

- **类型**：AI 应用实践（角色动画生成管线，Claude Code skill/插件）
- **来源 URL**：https://github.com/Sunghwan0112/spritecast
- **抓取日期**：2026-12-03

### 事件与时间线
- 窗口内活跃（pushed 12-03）；619★，Python，MIT，无 release（以 skill 形态分发）。0.32 版本引入自有 3D 人台。

### 数据与证据
- 0.32 关键变化：自有 3D 人台（mannequin）上作画——图像模型跟随人台姿态与比例，摆脱对 Tripo 等 3D 生成服务与外部角色 3D 模型的依赖。
- 86 个免费动作随 skill 附带（Quaternius Universal Animation Library 1&2，CC0）。
- 成本可核算：转身 + 点赞各 4 帧的 sprite sheet 示例 $0.12。
- 输出对齐主流栈：Godot / Phaser / Unity / Aseprite；支持等距/横版视角、8 方向行走、按游戏相机角度作像素画、每帧带 3D 阴影；compose.py 拼接、bodyedit.py 选帧。

### 各方反应与争议点
- 生成质量依赖图像模型；$0.12 为项目自报成本示例（单例），非基准测试。
- 86 动作 CC0 授权明确；未及抓取社区实测反馈。

### 适用边界
- 2D 游戏角色动画（等距/横版）；不覆盖非人形角色与 3D 输出；成本随图像模型 API 价格浮动。

### 与本团队关联
- 直接可入实验：团队角色动画管线（Aseprite 手绘）成本高、周期长；spritecast 的「CC0 动作库 + 3D 人台约束 + 像素画输出 + Godot/Aseprite 出口」可作为 exp 工单的对照组变量。$0.12/sheet 的量级足以支撑批量试错。
- 出口含 Godot，与团队主栈无缝。

### 对规约工作流的影响
- 实验变量写入工单：手绘 vs spritecast 生成 vs 混合（关键帧手绘+过渡生成）；生成产物按大资产纪律走 MinIO exp-export。

## 条目 39｜Pixelbolt — JSON recipe → 像素资产的 agent-first 工具

- **类型**：AI 应用实践（程序化像素资产生成：MCP/CLI/skill）
- **来源 URL**：https://github.com/skulitom/Pixelbolt
- **抓取日期**：2026-12-03

### 事件与时间线
- 仓库创建于 2026-09-27；v0.23.0 发布于 12-01（窗口内），pushed 12-03；156★，JavaScript，MIT。

### 数据与证据
- 资产源码化：JSON recipe（可 diff、可版本化）→ PNG sprite sheets / texture atlases / APNG / GIF / 视频帧；覆盖 sprites/tiles/icons/特效/短动画五类。
- 双通道消费：agent 走本地 MCP server 或 CLI；本地浏览器 studio（人手）用同一 recipe——人与 agent 改同一份资产源码。
- 安装：`npx -y pixelbolt@latest skill install`（Node 20+）；66 个特效 gallery。
- 兼容性实测自述：autotile tileset 指南实测 Godot 4.7.2 与 Tiled 1.12.2；Unreal Paper2D 导入（5.8.4 实测）。
- 遥测：skills.sh CLI 上报 leaderboard（DISABLE_TELEMETRY=1 可关）。

### 各方反应与争议点
- 遥测默认开启（虽可关）是隐私争议点；生成质量依赖其内置算法+种子，风格上限与手绘/扩散模型有差距。
- 156★ 规模中等；未及抓取社区实测对比。

### 适用边界
- 程序化像素风格（tiles/icons/特效/简单动画）；角色类复杂美术不在其配方能力内。

### 与本团队关联
- 与团队 free-tex-packer-cli 0.3.0 位置重叠（图集/瓦片）但方向不同：pixelbolt 是「生成」、packer 是「打包」——可在实验中组合（pixelbolt 产 tileset → packer 打图集）。
- JSON recipe 进 Git、PNG 进 MinIO 的分层与团队资产纪律天然一致；autotile 指南实测版本（Godot 4.7.2 + Tiled 1.12.2）与团队工具链（Godot 4.7.2 + Tiled 1.11）基本对齐，仅 Tiled 小版本差异需复测。

### 对规约工作流的影响
- 若采用：CI 校验 recipe 与产物一致性（regen 对比）可作 settle_gate 新检查项灵感；遥测默认开需在团队环境显式关闭。

## 条目 40｜isometric-game-skills — 等距游戏领域知识打包成 21 个 SKILL.md

- **类型**：AI 应用实践（Claude Code skill 合集，等距游戏领域）
- **来源 URL**：https://github.com/0xheycat/isometric-game-skills
- **抓取日期**：2026-12-03

### 事件与时间线
- v1.1.0 发布于 12-03（抓取当天），新增 Reference Engine Modules 与 Asset Pipeline Scripts；57★，MIT。

### 数据与证据
- 出发点表述：「AI agents 擅长 React 不擅长等距游戏」——把缺失的领域知识显式打包成可装进 .claude/skills/ 的 21 个 SKILL.md + meta-skill 路由。
- 覆盖面：等距渲染/网格/深度排序/瓷砖家族等核心难点，v1.1.0 补上参考引擎模块与资产管线脚本。
- 分发即安装：skills 目录直接进 .claude/skills/，无独立运行时。

### 各方反应与争议点
- 无争议事件；57★ 中等规模。「21 个 skill 的质量参差与否」本次未逐一核验，meta-skill 路由的实际效果未及抓取实测数据。

### 适用边界
- 等距（isometric）2D 游戏；知识为文档+脚本形态，不含运行时库；对非等距项目无效。

### 与本团队关联
- 团队若做等距/斜 45 度玩法实验，可直接装用其 skill 集（MIT 允许）；更重要的借鉴是其「领域知识 → SKILL.md 打包」的形态——团队自己的 Godot 工程规范、Aseprite 导出约定都可以走同一路径沉淀成 skill。
- 与 godot-prompter 插件的 skill 形态同构，可对比其组织粒度。

### 对规约工作流的影响
- 提示团队级 skill 库的可能性：把规约中「工具实操」类知识（如 free-tex-packer-cli 调用坑）做成 SKILL.md，比纯文档更贴近 agent 消费形态。

## 条目 41｜pixtuoid — 多 agent 的像素办公室 TUI（品类成型信号）

- **类型**：AI 应用实践（多 agent 可视化终端应用，Rust）
- **来源 URL**：https://github.com/pixtuoid/pixtuoid
- **抓取日期**：2026-12-03

### 事件与时间线
- v0.23.0 发布于 11-13（窗口前但持续活跃）；596★，Rust，MIT。同类信号：starnet（1,991★）与 HN 上的 Cubicle 条目同属「把多 agent 工作可视化成场景」品类。

### 数据与证据
- 形态：像素办公室 TUI，每个 agent 会话表现为办公室里的一个角色——工作时打字、等待时举「?」牌、空闲时打盹；agent 状态变化即场景演出。
- 接入 15 个 agent CLI（Claude Code/Codex 等）；brew/npm 分发；按 s 连接会话，doctor 自检。
- 工程化完备：CodeQL + codecov + OpenSSF Scorecard 徽章齐全。

### 各方反应与争议点
- 品类正在成型（starnet 1,991★ 更大体量佐证），但「可视化是否提升 agent 编排效率」无公开评测，本次未及抓取相关讨论。

### 适用边界
- 终端环境 + 多 agent 并行工作流；纯可视化/氛围层，不改变 agent 实际能力。

### 与本团队关联
- 团队雷达流程本身是多代理并行（本次 A/B/C 三代理），pixtuoid 类工具对「多会话状态一目了然」有直接观感价值；非生产力刚需，属锦上添花。
- 其工程化配置（CodeQL/OpenSSF）可作团队开源项目的门禁参照。

### 对规约工作流的影响
- 无直接流程变更；如团队仓库开源，可参考其 CI 门禁组合。

## 条目 42｜salt — 游戏音频的文本化：.slt 谱例 + live 动态音乐引擎

- **类型**：AI 应用实践（游戏音频 tracker 谱例语言 + MCP server，Rust）
- **来源 URL**：https://github.com/SaltyScientistStudios/salt
- **抓取日期**：2026-12-03

### 事件与时间线
- 12-02 创建（窗口内新仓库），v1.0.1 已发布；1★，Rust，Apache-2.0。极早期但方向信号明确。

### 数据与证据
- 资产文本化三件套：.slt 纯文本 tracker 谱例（可 diff 可版本化）+ 编译器式报错（行号定位）+ 渲染成 WAV。
- agent 四能力齐备：MCP server 提供写谱 / 查询 / 分析（analyze_song，自称「ears」）/ 渲染——与规约「薄 MCP 只传参数」完全同型。
- live player：127.0.0.1:7878 本地播放，每小节热替换；面向游戏内动态音乐引擎（分层乐句随游戏状态切换）。
- 自带合成音色（无需采样包）；Rust 1.88+；Linux 音频需 libasound2-dev + pkg-config。

### 各方反应与争议点
- 1★ 极早期，无社区数据；「tracker 谱例表达力 vs DAW 工程」的能力边界未及抓取实测。

### 适用边界
- chiptune/tracker 风格与程序化游戏音乐；写实配乐、人声、复杂混音不在其范围。

### 与本团队关联
- 与 Forma「给 agent 的无头重写」同一条河，落点在音频：团队 ffmpeg/音频走薄 MCP，salt 的「谱例文本进 Git + WAV 产物进 MinIO」正好套进团队资产分层；live player 的「每小节热替换」可直接服务 Godot 动态音乐实验。
- MCP 四工具纯参数型，是薄 MCP 清单的正面案例样本。

### 对规约工作流的影响
- 若实验：.slt 谱例进 Git（cfg/配置表同层）、渲染 WAV 进 exp-export；薄 MCP 白名单可新增 salt 一行（参数：谱例路径/输出目录/分析命令）。

## 检索覆盖

### 实际 query 清单
- 与 Lane①④ 共用同一批检索（一次抓取、分 lane 收录）：GitHub Search API 37 条（13 topics × {stars,updated}，26 条带 `created:>2026-12-01T00:00:00`；11 topics 带 `pushed:>2026-12-01T00:00:00 stars:>20`）+ 命名查询 10 条（godot-ai/godot-mcp/unity-ai/gamedev-agent/claude-skill-game/llm-game/pixel-art-ai/game-asset-ai/ai-npc/procedural-ai）。
- HN Algolia 4 条（since 2026-11-27）："game AI"、"AI game dev"、"Claude Code game"、"godot AI"——unity-cli-loop 的社区语境、pixtuoid 相关 Cubicle 条目由此定位。
- GitHub Trending daily Top 16 抓取（curl + UA）。
- 抓取明细：22 仓库元数据（out/meta/*.json）+ raw README 全文（out/readme/*.md）。

### 负发现
- HN 窗口内 AI 应用类条目稀少：与 pixtuoid 同类的 Cubicle 条目是小样本；无 godot-ai/unity-cli-loop 相关独立讨论帖——编辑器接管赛道的社区热度集中在仓库本身（star 数）而非 HN。
- 「ai-npc」命名查询未发现比既有条目更强的新 NPC runtime（l4rp7/eidolyn 仅 1★）。
- GitHub Trending daily Top 16 无游戏 AI 项目。
- GameMaker adopts Godot's AI policy（201pts）属行业政策，归代理 B lane（见交叠发现）。

### 抓到未收录（及理由）
- GAlbanese09/spritebrew（88★ AGPL-3.0）、Suturobery/pixelforge-ai（27★ AGPL-3.0）：与 spritecast/pixelbolt 同类，条目已有更强代表。
- l4rp7/eidolyn（1★）：单星无数据。
- israriqbal/agent-ecologies（122★ 无 LICENSE）：无 license 不宜推广。
- esengine/estella（1340★）：老仓库常规活跃，非本窗口新增。
- arthurffht/umbilical（0★，Roblox Studio MCP）：0★ 无数据。

### 未及抓取清单
- godot-ai 的 Godot 官方（或引擎社区）对 editor-MCP 路线的表态。
- unity-cli-loop 与 Unity 官方 Muse/AI 工具链的对比讨论。
- aseprite-ai-artist 的社区实测反馈与 demo 模型口径核验。
- spritecast 的 GitHub release（以 skill 形态分发，无 release 页，版本以 README 0.32 为准）。
- pixtuoid、salt 的社区讨论（star/发布数据之外无评测）。
