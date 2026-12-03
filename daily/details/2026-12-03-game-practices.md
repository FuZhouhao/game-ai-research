> 速览索引：../2026-12-03.md；本文是侦察完整报告的归档展开；源文原文归档见 sources/ 下 2026-12-03-*.md。
> 纪律：每条附原始 URL + 抓取日期（2026-12-03）；只录侦察时实际抓到的内容，缺失处明确写「未及抓取」，禁止编造补齐。

# 2026-12-03 详尽情报｜非 AI 优秀游戏实践（条目 27~34）

**主线综述**：本窗口（2026-12-02~12-03）非 AI 游戏实践侧的两条暗线非常清晰。其一是「复刻对齐的可验证性」：Modern Stunts 用 6907 个社区重放逐 tick 对齐把「像原版」变成可测命题，Pomme 用对原版服务器实跑的 in-game 测试公开截图、open-ultima8 坚持「先按原规则对齐再谈改进」——三者都在把复刻质量从口碑变成证据链。其二是「数学替换资产」：seamark 用 21KB 着色器替代全部美术资源，phaser-diorama 在 2D 逻辑上只加渲染层，spectra 把光学物理直接变成玩法——都在用极少的状态支撑极大的表现。对团队的价值在方法论而非代码：复刻项目的验收方式、单状态驱动的艺术方向、2.5D 的最小侵入路径。

## 条目 27｜OpenPixel 像素万象 — 56 个浏览器实时像素实验合集

- **类型**：非 AI 游戏实践（交互实验语料库，HTML/JS/Canvas 免构建）
- **来源 URL**：https://github.com/ma1902056219-coder/openpixel
- **抓取日期**：2026-12-03

### 事件与时间线
- 仓库 11-16 创建，v0.1.0 同日发布；两周内持续活跃，第六批新增 10 个作品（杂物影子雕塑/骨牌揭画/快递员雪夜公寓/搓碟/牛奶滴落慢镜等）。134★，MIT。

### 数据与证据
- 规模口径：README banner 与在线页口径为 56 个作品；GitHub API 简介滞后显示 46——条目按 56 记录并注明 API 滞后。
- 作品类型横跨交互玩具与叙事小景：点水喂鱼/移磁场/擦霜花/砂面耙痕/搓碟/雪夜公寓，全部浏览器实时运行。

### 各方反应与争议点
- 无争议事件；规模口径差异（56 vs 46）为数据来源滞后，已在条目内说明。

### 适用边界
- 纯浏览器 2D Canvas 实验；无游戏框架依赖、无 AI 接口；作为灵感语料与组织样板，不是可直接复用的引擎。

### 与本团队关联
- 「一个实验一个目录（poster.webp/source.js/README.md）、免构建」的组织方式可直接抄进团队 exp/* 分支的实验工单结构；作品清单可作小游戏/玩具化实验的选题池。

### 对规约工作流的影响
- 实验产物形态参考：exp 分支允许这类免构建小样直接落库（代码体量小、无大资产）；若后续收录类似合集，poster+源码+说明的三件套即为验收物模板。

## 条目 28｜foliage-mass-prototype — 浏览器端程序化植被/岩石工作台（31 个 MCP 工具）

- **类型**：非 AI 游戏实践（程序化资产工作台，TypeScript+Three.js+WebGL2+Electron）
- **来源 URL**：https://github.com/koerye/foliage-mass-prototype
- **抓取日期**：2026-12-03

### 事件与时间线
- 11-20 创建；v1.2.0（CHANGELOG 记录，无 GitHub release）；79★。pushed 12-03，窗口内活跃。

### 数据与证据
- 六个工作台覆盖植被资产全流程：经典树木（SpeedTree 式枝叶法线编辑/贴图节点工坊/LOD/GLB·FBX 导出）、Scene Studio（UE 风格刷草 + RVT 地形笔刷）、Rock Studio（三层地质切面 512 PBR）、Clay Studio（水密 QEM 实时减面 + LOD0-3 zip 打包）、Sketch Studio（3D 磁吸画笔画枝成树 + Blender 一键桥）。
- 31 个内置 MCP 工具（`npm run mcp`）把整个工作台暴露为 MCP 工具面；AI 模式：丢一张参考图 → agent 自动拆解多部件植物/对照案例库。

### 各方反应与争议点
- license NOASSERTION（GitHub API 无法判定），未核实 license——借鉴思路为主，代码引用需先补 license 核查。
- 未及抓取社区讨论。

### 适用边界
- 浏览器/Electron 桌面端植被与岩石资产工作台；导出 GLB/FBX 可入引擎；「Blender 桥」需要本地 Blender。

### 与本团队关联
- 团队 Blender MCP 是薄 MCP「只传参数」路线，本项目是「把整个资产工具台 MCP 化」的完整样本（31 工具），其工具划分（按工作台分域）可对照规约薄 MCP 清单的粒度设计。
- 与 Godot 4.7.2 的植被方案（MultiMesh）衔接需导出 GLB 后验证。

### 对规约工作流的影响
- 若实验：归 exp 分支；因 license 未核实，先做 license 核查再决定 clone 进 research-media/code 还是仅记录笔记。

## 条目 29｜seamark — 21KB 单文件 HTML 风暴海景（片元着色器）

- **类型**：非 AI 游戏实践（程序化场景 demo，HTML/GLSL 单文件）
- **来源 URL**：https://github.com/RazinAleksandr/seamark
- **抓取日期**：2026-12-03

### 事件与时间线
- 12-01 创建，v0.1.0 同日发布；单文件 index.html 共 21,311 字节，无库无外部图片。0★ 新仓库（Show HN 之外的冷启动项目，本次经 GitHub 检索发现）。

### 数据与证据
- 一个片元着色器 + 一个全屏三角形画完整场景：海 = 九方向波叠加；岩石/灯塔 = SDF marching；光束不走 marching 而是每视射线闭式高斯积分；云/月/星/闪电 = 一个方向函数复用于反射。
- 性能公开可复现（M4 Pro / Chrome 158，`?bench=1`）：1080p 3.6ms / 4K 12.5ms。
- README 全部截图为无头 Chrome 直拍 index.html，未修图——展示纪律样本。
- 音频同源生成：一个 weather 数驱动全部视觉 + 声音（白噪声过三滤波器成风雨声，振荡器合成雷声与雾号）。

### 各方反应与争议点
- 无（0★ 新仓库）；性能数据为作者自测，复现路径已给全（bench 模式），可信度较高。

### 适用边界
- 单场景艺术 demo，非引擎；方法论适用面广（背景图、加载页、过场氛围），角色/交互逻辑不在其范围。

### 与本团队关联
- 「一个状态数驱动视觉+声音」的状态极简设计可直接用于团队 jam 实验的氛围场景；21KB 单文件与「大资产不进 Git」天然兼容（无资产可进）。
- 无头 Chrome 直拍 = 团队 runner 可复现的截图验证方式（与 qa-report 截图流程同构）。

### 对规约工作流的影响
- 无直接流程变更；可作 settle_gate「资源引用校验」的反向参照——零资源引用项目如何过审计的样例。

## 条目 30｜Pomme（PommeMC/Client） — Rust+Vulkan 从零 Minecraft 客户端

- **类型**：非 AI 游戏实践（兼容复刻客户端，Rust）
- **来源 URL**：https://github.com/PommeMC/Client
- **抓取日期**：2026-12-03

### 事件与时间线
- 仓库 2026-03-08 创建；client-v0.2.13+26.3 发布于 11-29，窗口内活跃。294★，Rust，GPL-3.0。

### 数据与证据
- 兼容范围：可进入 1.20 ~ 26.3 原版服务器；微软账号登录 + 自更新机制；早期 Android/iOS 源码构建可跑。
- 兼容性方法论：「原版行为逐行从反编译游戏移植并对照校验」+ 脚本化 in-game 测试对原版服务器实跑、截图、结果公开发布（pomme.rs）。

### 各方反应与争议点
- 合规边界自觉：不含任何 Mojang 代码/资产——「行为兼容复刻」类项目的标准姿态。GPL-3.0 传染性与 forma 条目同注意事项。
- 未及抓取 Mojang 方/EULA 社区争议讨论。

### 适用边界
- 只做客户端；兼容目标为原版服务器；不含第三方 mod 协议。

### 与本团队关联
- 方法论价值最大：把「与上游行为一致」做成公开证据链（脚本化测试+截图+公开结果），团队 settle_gate 的资源引用校验/快照构建可借鉴其「测试产物公开可查」的呈现方式。

### 对规约工作流的影响
- 无直接采用计划；「in-game 测试对真实服务器跑 + 截图留档 qa-report」的模式可写入实验工单的验收方式模板。

## 条目 31｜open-ultima8 — Ultima VIII 的 Rust 新引擎

- **类型**：非 AI 游戏实践（经典游戏开源重实现，Rust）
- **来源 URL**：https://github.com/fswolf/open-ultima8
- **抓取日期**：2026-12-03

### 事件与时间线
- 11-13 创建；v0.7.10 发布于 12-02，窗口内活跃。28★，Rust，GPL-3.0。

### 数据与证据
- 干净室式重实现：不含游戏数据（需自备 GOG/CD 版）；存档互通原版格式；NPC 日程/脚本按原文、战斗按原规则。
- 平台面宽：Linux/Win/mac（Apple Silicon + Intel）/Steam Deck/ROG Ally；放大器 crisp/xBRZ/xBR/CRT 扫描线 + 1-8× 平滑缩放。
- 改进克制：仅平滑移动（Avatar 滑行替代逐像素跳跃）+ 手柄支持。

### 各方反应与争议点
- 无争议事件；未及抓取社区讨论。EA 对原版 Ultima 系列的态度历史上宽松（原版已可免费下载），但本次未核实官方口径。

### 适用边界
- 需玩家自备原版数据；目标为「原版行为对齐」而非重制。

### 与本团队关联
- 「先对齐再改进」的顺序纪律与 Modern Stunts 的 vanilla mode 呼应：复刻类实验的失败标准应先写「对齐验收」，再写「改进项」——团队实验工单模板可直接吸收这一分层。

### 对规约工作流的影响
- 若团队做复刻/重实现实验：原版数据文件走 MinIO research-media（不进 Git）、代码 GPL 隔离、验收先对齐后改进。

## 条目 32｜Spectra — Minecraft 光学 mod（棱镜分波长 + 反弹光着色器）

- **类型**：非 AI 游戏实践（玩法设计样本，Java/Fabric mod）
- **来源 URL**：https://github.com/KecksKruemmel/spectra
- **抓取日期**：2026-12-03

### 事件与时间线
- 12-02 创建；0★ 新仓库，无 release；MC 1.21.11-26.3，Java 25，Fabric。

### 数据与证据
- 玩法核心：太阳能收集器 → 棱镜把光分成红外/可见/紫外三个波长，各有所用——红外接热炉融冰、可见光促作物生长、紫外充能紫水晶；共 27 个方块构成光学生态，红石信号进出。
- mod 内嵌着色器的兼容性处理：自带反弹光着色器（光束击墙反弹并拾取所触颜色），无 shader pack 可独立运行；检测到 Iris 时主动让位。
- 交互设计：校准扳手在世界内直接操作方块，无背包 GUI。

### 各方反应与争议点
- 无（0★ 新仓库）；未及抓取社区讨论。

### 适用边界
- Minecraft Fabric 1.21.11-26.3；「物理机制玩法化」的设计样本，代码为 Java mod 形态。

### 与本团队关联
- 玩法机制可平移：波长/能量分型 + 一种资源多种用途的设计，适合团队的玩法原型实验（Godot 实现无障碍）；「mod 自带着色器 + 检测冲突让位」的兼容策略对团队 Godot 插件开发有参考价值。

### 对规约工作流的影响
- 无直接流程变更；可作 exp 工单「验证目标」写法范例（一个机制 → 三种资源用途 → 闭环产出）。

## 条目 33｜phaser-diorama — Phaser 4 插件「2D 游戏逻辑，3D 视角」

- **类型**：非 AI 游戏实践（2.5D 渲染插件，TypeScript/npm）
- **来源 URL**：https://github.com/delacannon/phaser-diorama
- **抓取日期**：2026-12-03

### 事件与时间线
- 12-02 创建；0★ 新仓库，无 release；npm 包形式，约 70kB、除 Phaser 外零依赖。

### 数据与证据
- 最小侵入路线：游戏逻辑仍是 tilemap/碰撞盒/pos.x·y，渲染层额外输出纹理地板/墙/天花板/广告牌 sprite/楼梯/坡道/斜墙/雾/天空/动态灯（WebGL 渲染于普通 Phaser 场景内）。
- 血统：Dominic Szablewski 的 Impact TwoPointFive 插件的 TypeScript 移植，并扩展高度/楼梯/坡道/斜墙/动态灯/天空/运行时关卡编辑。
- demo 站本身是用插件搭出的 3D 博物馆，含 16 个示例游戏；全部美术与音效运行时生成。

### 各方反应与争议点
- 无（0★ 新仓库）；未及抓取社区讨论。

### 适用边界
- Phaser 4 + WebGL 的 Web 游戏；逻辑层保持 2D 是能力也是边界（真 3D 碰撞/相机不在范围）。

### 与本团队关联
- 团队 2D 为主的实验栈里，这是「想要 2.5D 观感但不想引入 3D 复杂度」的快速原型路径；「逻辑 2D、渲染 3D」的分层与 Godot 里 Node2D 逻辑 + Y-sort/视差的做法同构，可对照评估。

### 对规约工作流的影响
- 无直接流程变更；Web 侧原型若立项，npm 依赖（Phaser 4 + 本插件）需过资产审计脚本。

## 条目 34｜Modern Stunts — 1990 年 Stunts 用 Godot 4.7 从原机码重移植

- **类型**：非 AI 游戏实践（复刻移植成品，官网 + Show HN）
- **来源 URL**：https://modernstunts.com/
- **抓取日期**：2026-12-03

### 事件与时间线
- Show HN 2026-12-02（4pts，本次经 HN Algolia 检索发现）；官网全文已 web_reader 抓取归档（sources/2026-12-03-modern-stunts.md）。三平台分发（Linux AppImage/tar.gz、macOS zip、Windows zip，未签名）。源码仓库链接在站内 Source 导航，本次未深挖仓库名，未及抓取。

### 数据与证据
- 移植方式：Godot 4.7，从原游戏机码移植；分屏双人为 Stunts 史上首次，另含手柄震动/模拟转向/油门刹车。
- 对齐验收（黄金标准）：vanilla mode「逐 tick 对齐原版」——Chocolate Stunts 收藏的全部 6907 个社区重放在每一 tick 与原版一致；.RPL 重放与 DOS Stunts 双向兼容。
- 插件系统 = 普通 GDScript，11 个随游戏附带：4 个改玩法的默认关且开启时禁高分（Analog controls/Boost/Respawn/Split screen），7 个只改视听的默认开（Shadows/Chase cameras/Wide dashboard/Minimap/Path indicator/Jukebox/Quiet intro）；插件地块的赛道同样不计高分。
- 版权纪律：不 ship 原版任何文件（玩家自备 Stunts 1.1）；MT-32 ROM 自备（固件 1.0.7 的 4 个 ROM 文件）；AI 上采样图 credit Chocolate Stunts（CommonLoon102）、Suno 编排曲 credit PlayStunts 项目、字体 IBM VGA 8x16（CC BY-SA 4.0）+ Saira（OFL）。

### 各方反应与争议点
- HN 4pts，讨论热度低，未及抓取评论内容。AI 上采样图与 Suno 配乐的使用在当下社区语境可能引发讨论，但本次无评论数据，不作推断。

### 适用边界
- 复刻成品非工具；需玩家自备原版文件与 ROM；高分榜作为「改动可分类」的证据载体仅在其 vanilla mode 语义内成立。

### 与本团队关联
- 三点直接可用：(1) 验收写法——「N 个重放逐 tick 一致」是复刻实验「失败标准」的最佳范例；(2) mod 分级——改玩法禁高分/改视听保留，可平移为团队实验分支的「改动是否影响基线数据」标注；(3) 合规清单——不 ship 原版资产 + 逐项 credit。
- Godot 4.7 版本与团队 runner 工具链（4.7.2 + 导出模板在位）一致，技术栈可直接对标。

### 对规约工作流的影响
- 实验工单模板可吸收「对齐验收（基线）+ 改进项（分层标注）」两段式；复刻类实验的第三方素材 credit 要求可写入沉淀门禁检查项。

## 检索覆盖

### 实际 query 清单
- 与 Lane①⑤ 共用同一批检索（一次抓取、分 lane 收录）：GitHub Search API 37 条（13 topics × {stars,updated}，26 条带 `created:>2026-12-01T00:00:00`；11 topics 带 `pushed:>2026-12-01T00:00:00 stars:>20`）+ 命名查询 10 条（godot-ai/godot-mcp/unity-ai/gamedev-agent/claude-skill-game/llm-game/pixel-art-ai/game-asset-ai/ai-npc/procedural-ai）。
- HN Algolia 4 条（since 2026-11-27）："game AI"、"AI game dev"、"Claude Code game"、"godot AI"——Modern Stunts（Show HN 12-02）由此发现。
- GitHub Trending daily Top 16 抓取（curl + UA）。
- web_reader 抓取 modernstunts.com 官网全文。

### 负发现
- GitHub Trending daily Top 16 无游戏项目。
- HN 窗口内非 AI 游戏实践强信号少：Modern Stunts 仅 4pts；Klad（85pts，11-11）、Isometric SF（257pts，11-13）、Thane's Quest（11-23）、Wipeout1987（11-25）、Baxel（11-28）均在窗外，未收录。
- seamark、spectra、phaser-diorama 三个 0★ 新仓库均来自 GitHub 检索而非社区热度，社区反应数据为空。

### 抓到未收录（及理由）
- Cubyz（3778★）、NetHack、Cataclysm-BN、LambdaHack（660★）：知名老项目窗口内常规活跃，非新增事件。
- Kevin-Liu-01/Claude-of-Tanks（561★）：属 AI 应用类已有更强条目覆盖，且非本窗口新增。
- HN 窗外项（Klad/Isometric SF/Thane's Quest/Wipeout1987/Baxel）：超出 12-02~12-03 窗口。

### 未及抓取清单
- Modern Stunts 源码仓库 URL（站内 Source 导航未深挖）。
- Modern Stunts 的 HN 评论内容（4pts 条目，未抓讨论）。
- open-ultima8 与 Pomme 的社区讨论（README 已归档，issue/讨论未抓）。
- foliage-mass-prototype 的 license 判定（GitHub API NOASSERTION，LICENSE 文件内容未逐一核对）。
