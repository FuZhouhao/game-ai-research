# 2026-12-01 详尽情报｜非 AI 优秀游戏实践（条目 25~29）

> 速览索引：../2026-12-01.md；本文是侦察完整报告的归档展开；源文原文归档见 sources/ 下 2026-12-01-*.md。
> 纪律：每条附原始 URL + 抓取日期（2026-12-01）；只录侦察时实际抓到的内容，缺失处明确写「未及抓取」，禁止编造补齐。

## 条目 25｜16 世纪地图集式幻想地图制作复盘（美术方向）

- **类型**：开发者博客长文（美术方向制作复盘 / The Game Dev Atlas 制作过程）
- **来源 URL**：https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas
- **抓取日期**：2026-12-01（web_reader 逐字全文，源文归档 sources/2026-12-01-spritefusion-atlas-map-art-direction.md）

**内容与结构**：Hugo Duprez 复盘《The Game Dev Atlas》——一张把游戏开发技法画成城镇的 1570 风格古地图。流程：①美术方向第一步是泡参考资料（Carta Marina、Miller Atlas、portolan 海图、博物馆画廊、Google Images moodboard），先回答「我要什么」，质量标准由作者本人定；②排版承载大部分设计权重，为「刚好对」的付费字体 Luminari（Canada Type）直接买单不将就免费替代（"Never concede terrain on your instinct!"），印刷质感靠刻意不完美（字母偏离基线、墨色不均、边缘啃噬）；③地形不用伪程序化，直接取真实岛屿 Kerguelen 的 NASA 卫星照 + Mapzen Terrain Tiles on AWS 高程数据；④上色风格可枚举对比（pale washes / limned / full wash / heightened / limned+heightened 五种同景对比图）；⑤城镇形态呼应所表达的技法（Procedural Legs 镇画成六条木腿爬行的房子），用小型程序化建筑系统增加多样性；⑥Web 端 60fps：C 写 Kaigen 引擎做 headless lib + Svelte/SvelteKit 做 UI，地形 mesh 做 LOD 三级（全格/半格/四分之一格）。
**数据与证据**：Kerguelen 照片来源 NASA Earth Observatory 2016-10-28；高程数据 Mapzen Terrain Tiles on AWS；五种上色风格同景对照图（页面上可直接切换比较）；LOD 三档示意（wireframe 对比）；illuminated initials 用 EB Garamond Initials（SIL OFL）。
**各方反应与争议点**：作者明确反「Claude 生成程序化地形」的捷径（Batman 拍罗宾梗图），但肯定「艺术家用 AI 时别人会被卷死」——立场是 AI 只能当工具、审美判断必须自己长。
**适用边界**：这套「泡参考 → 定标准 → 真实数据替代伪生成」的重美术方向流程适合有明确风格目标的项目；赶工 jam 或纯功能性 UI 地图用不上，真实地形数据法也只适用于「要真实感岛屿」的场景。
**与本团队关联**：本队 2D 像素管线（Aseprite + Tiled）正缺一份「美术方向怎么定」的方法论样本；Tiled 大地图 + LOD 分层渲染思路可迁移到 Godot 4.7.2 大场景。
**对规约/工作流的影响**：可提炼两条候选规约：①美术立项先建 moodboard（参考来源必须可追溯）再动手；②地形/地图类素材优先找真实数据源（NASA/Mapzen）而非程序化凑数。

## 条目 26｜2D 平台游戏手感方法论：Coyote Time / Input Buffering / Hit-Stop

- **类型**：技术方法论长文（2D 平台跳跃手感参数，教程+checklist）
- **来源 URL**：https://paxl.co/blog/2d-platformer-game-feel
- **抓取日期**：2026-12-01（web_reader 逐字全文，源文归档 sources/2026-12-01-paxl-2d-platformer-game-feel.md）

**内容与结构**：paxl.co（像素游戏外包工作室）系统讲 2D 平台器「forgiveness 系统」七件套：coyote time、jump buffering、变高跳、下落重力加成、apex hang（顶点悬停减重力）、corner correction（撞角横推几像素）、hit-stop。每项给「60fps 下几帧」的起始调参值表格。核心方法论：「从关卡反推跳跃弧线」——先定满跳能过几格高/远，再由数字反解重力和初速度，关卡就能对着已知跳跃距离搭。
**数据与证据**：实现要点三件：①固定时间步跑移动与计时器（帧率无关手感）；②每帧读输入喂给 fixed update（不吃按键）；③所有数值暴露进 debug 菜单/config 免重编译调参。hit-stop 纪律：白闪+击退+镜头短抖+接触帧音效一起上层叠；hit-stop 期间缓冲输入；"Fractional camera shake blurs pixel art. Shake in whole game pixels."——像素游戏镜头抖动必须取整到整游戏像素。文末附 7 条 game feel checklist。
**各方反应与争议点**：作者强调起始值「故意给得松」，正确值取决于移动速度/跳高/美术，要靠玩来调而非抄别家数字——反对「抄参数」式学习。
**适用边界**：只适用于平台跳跃/动作类有位移角色的玩法；解谜、点击类没有这套问题。「在目标输入设备上测」提醒键盘调的手感到手柄/触屏会变。
**与本团队关联**：直接可做 exp 实验工单——Godot 4.7.2 里把七件套做成可复用 CharacterBody2D 组件（velocity 参数全走 config），CI 用 `godot --headless` 跑数值回归。
**对规约/工作流的影响**：候选规约：①平台类玩法立项即内置 forgiveness 七件套 checklist（验收逐项打勾）；②手感参数禁止硬编码，一律进 config/debug 菜单；③像素游戏镜头抖动取整到整游戏像素写入渲染规约。

## 条目 27｜Tiled Automapping 蓝图→成品关卡工作流（关卡设计方向，官方教程）

- **类型**：官方工具教程（Tiled Automapping 完整实战，作者即 Tiled 作者 Thorbjørn Lindeijer）
- **来源 URL**：https://www.mapeditor.org/2026/07/14/focus-on-level-design-with-automapping.html
- **抓取日期**：2026-12-01（web_reader 逐字全文，源文归档 sources/2026-12-01-tiled-automapping-blueprint.md）

**内容与结构**：Tiled 官方博客手把手教程：在地图里只画「Blueprint」层（用单一 floor 贴块勾房间轮廓，Tint Color 染绿便于区分），另建规则地图 rules.tmx，用特殊命名层 `input_Blueprint` / `output_Automap` 定义「输入图案→输出贴块」规则；AutoMap 一键把简陋蓝图变成带直墙/内外角/T 型接头/十字/孤墙的成品地牢。逐段覆盖：擦除规则（Empty 贴块=输出即擦除、Ignore 贴块=扩展匹配框）、8 条内外角规则、T 型与十字的「先宽后窄、后规则覆盖前规则」排序策略、边画边实时 AutoMap（需把擦除规则扩到 3x3 否则删不干净）、多输出变体随机化（output2_Automap…outputN_Automap + Layer Probability 权重，如 plain floor 设 3.0）、地面随机圆环装饰（NoOverlappingOutput / ModX/ModY / Probability 0.1 控密度，规则上盖 Rectangle 对象设 per-rule 选项）。
**数据与证据**：全程基于 CraftPix 免费 16x16 地牢 tileset 实操截图验证；明确 Tiled 1.11 改进了 output index 处理（无 index 输出总是应用、某 index 整条规则为空则不选）；MatchInOrder 属性实现规则间依赖（椅子找桌子）；锁定 Automap 层防手改需规则图开 IgnoreLock；tileset 必须独立 .tsx 不 embed。
**各方反应与争议点**：作者自己承认「AutoMap While Drawing 边画边刷」在擦除时经常不干净（1x1 擦除规则只覆盖修改区），给出官方修法（Ignore 扩框到 3x3）而非回避——教程诚实度高。装饰到底是手摆还是规则随机，作者明确留给读者选择，不鼓吹全自动。
**适用边界**：规则集与 tileset 强绑定——换 tileset 要重写规则；「宽→窄」排序写错一条整图错位，调试靠保存-验证循环；适合墙/地板拓扑固定的地牢类，自由拼接的有机地形不适用。
**与本团队关联**：本队 Tiled 1.11.0 已在 runbook 落地（QT_QPA_PLATFORM=offscreen 冒烟导出通过），但 Automapping 规则地图体系从未用过——这正是「关卡师只画蓝图、重复劳动归规则」的直接落地路径；rules.tmx 是纯数据文件可进 Git 走 PR 评审，天然符合「大资产不进 Git、配置进 Git」分工。
**对规约/工作流的影响**：候选规约：①Tiled 关卡工作流采用 Blueprint+Automapping 双层制，rules.tmx 入 Git 与代码同权评审；②规则地图改动必须在测试地图上验证能触发全部规则（对应原文「建一张能触发所有规则的测试地图」）；③装饰类规则单独 rule map + MatchInOrder，与结构规则解耦。

## 条目 28｜Saint11 像素美术教程库全目录（79 部单主题 GIF，美术技法方向，经典新发现）

- **类型**：经典常青教程库（像素美术技法目录，作者 Pedro Medeiros）
- **来源 URL**：https://saint11.art/blog/pixel-art-tutorials
- **抓取日期**：2026-12-01（web_reader 目录页原样归档，源文归档 sources/2026-12-01-saint11-pixel-art-tutorials.md；页面 publishedTime 2020-07-12，不适用本周窗口，走「经典教程新发现」通道，首次入库）

**内容与结构**：79 部 512x512 单主题 GIF 教程，一部一个具体技法，原名即关键词可检索。五大簇：①基础理论——Fundamentals 1/2、Shading、Outlines、Silhouette、Subpixel、Alignment（banding 对齐）、Resizing；②动画理论——Easings、loop、Squash & Stretch、Walk/Run/TopDown 三套循环、Jump/Slide-Roll/WallSlide、characterIdle（subpixel idle）；③特效——Fire/SmokeSheet/Explosion/Blood/Bullets/Electric/Glitch/Goo/DarkMagic/LightMagic/MotionBlur/Wind/Impact-export（juice）/Shine/RocketTrail/Holograms-Ghosts；④环境与物件——Water、Tiles（无缝 tileset）、Modular（大件拼接）、Parallax、Isometric、Vegetation×3、Rock/Wood/Sand/Ice/Clouds/Stars、City/Ruins/indoors/Top-Down-Houses、gems/Wings/Fabric/Swords/FirearmDesign/Tech/Spaceships；⑤流程与设计——Pipeline（工序）、Planning（前期规划）、GD_LevelProgression（关卡进度）、UI 9-Slice×2、Cuteness/Portrait/Silhouette（角色设计）。
**数据与证据**：79 部清单与关键词标签已逐项入档源文归档；GIF 直链路径规律 `https://saint11.art/img/pixel-tutorials/<文件名>.gif`；作者自述「最初发 Twitter、后成独立项目，全部免费在线阅读，支持渠道 Patreon 或 Itch.io .zip」。
**各方反应与争议点**：作者 Pedro Medeiros 是 Celeste / TowerFall 的美术——教程出自实机 shipped 作品而非纯教学者；无争议点，唯一纪律是授权：免费阅读 ≠ 可转载，GIF 本体不进 Git/MinIO 分发。
**适用边界**：GIF 是片段式示范不是系统课程——只给「怎么做」不给「为什么」的完整推导，需配合实操；1-bit / isometric 等个别主题与团队当前 2D 平台+俯视方向关系不大。
**与本团队关联**：Aseprite 技法对照可直接按主题取用：Pipeline/Planning 补美术工序规约缺口；Tiles + Modular 对接 Tiled tileset 工作流；UI-9-Slice 对接 Godot NinePatchRect；Impact-export/Wind/MotionBlur 是手感条目 26 的美术侧配套（hit-stop 白闪后的 juice 帧怎么画）；Subpixel/Easings/loop 是动画评审的通用术语表。
**对规约/工作流的影响**：候选规约：①像素美术遇到具体技法问题先查 Saint11 对应主题教程再动手（目录已入档可 grep）；②引用只链原站 saint11.art，不转载 GIF 进 Git/MinIO（授权纪律）；③Pipeline/Planning 两篇在下次美术工序规约修订时精读并对照现有流程。

## 条目 29｜Godot 4.8 beta 5：4.8 周期收尾信号与升级评估节点（引擎工具链方向）

- **类型**：官方开发快照公告（Godot 4.8 beta 5，发布工程信号，非 AI 特性）
- **来源 URL**：https://godotengine.org/article/dev-snapshot-godot-4-8-beta-5
- **抓取日期**：2026-12-01（web_reader 逐字全文，源文归档 sources/2026-12-01-godot-4-8-beta-5.md；发布 2026-11-24，来自搜索结果标注——页面 HTML 未嵌日期元数据，curl 验证无 article:published_time，如实记录；略早于本雷达偏好窗口，按真实日期收录）

**内容与结构**：beta 4 发布不到一周官方清完全部 release blockers，出于稳妥再放一个 beta 才进 RC，明确称这是「4.8 周期最后一个（大概）开发快照」。本篇只覆盖 beta4→beta5：32 位贡献者提交 54 项修复，构建自 commit `a661dfdbc`，官方定性为「largely regression fixes」。10 条 highlights 逐条有 GH 编号：2D CanvasLayer 编辑器工作区不切换修复（GH-115981）、Trail3D process 停用时更新修复（GH-125732）、PulseAudio 麦克风输入延迟降到与输出一致（GH-125333）、C# 翻译插件改标准注册防覆盖用户插件（GH-123781）、Find in Files 过滤器复制修复（GH-125602）、脚本编辑器内部类 override 指示相对父类（GH-123041）、继续执行时显示 Game dock（GH-125134）、i18n 镜像名称提取修复（GH-125637）、撤回 Linux Feral GameMode 集成（GH-125588）、Metal MetalFX 时序升频 jitter 修复（GH-125680）。
**数据与证据**：54 修复/32 贡献者数字与逐条 GH 编号、commit hash、.NET 构建最低版本从 .NET 8 提到 .NET 10（C# 用户硬门槛）、官方「pre-release 必须勤备份或用 Git 保护工程」提醒、动态更新的已知回归清单、封面插画来自多人排球游戏 just volleyball（1v1/2v2/6v6）。4.8 整体新特性明确指向 beta 1 highlights（本次未抓，如实标注）。
**各方反应与争议点**：官方公告本体无争议点；社区/Reddit 讨论聚焦 4.8 整体特性（texture streaming、multi-bounce AO 等——来自搜索摘要口径，未逐字核验）。诚实点：本篇是发布工程信号不是特性介绍，别把 54 条修复当 4.8 的卖点清单。
**适用边界**：适用场景只有「引擎升级时机评估」——pre-release 官方明说不建议生产使用；对不升版的团队唯一增量是 .NET 10 门槛与 Linux 平台层变动（Feral GameMode 撤回）这类前瞻信息。
**与本团队关联**：runbook 当前基线 Godot 4.7.2 stable + 三套导出模板（4.2.2/4.3/4.7.2）；RC 1 已于 2026-11-27 发布（搜索摘要口径，未逐字抓取 https://godotengine.org/article/release-candidate-godot-4-8-rc-1），stable 大概率近期落地。建议：stable 发布后 2 周内在 exp/* 分支跑一轮 CI 兼容冒烟（`godot --headless` 单元测试 + 现有导出管线小样），通过才评估 runbook 升级；不抢跑 pre-release。C# 线实验立项时注意 .NET 10 门槛；Linux runner 关注平台层变动。
**对规约/工作流的影响**：候选规约：①引擎 stable 新版本落地后 2 周内在 exp 分支跑 CI 冒烟（headless 测试+导出小样），结果回写 runbook 再决定是否升基线；②pre-release（beta/RC）一律不进 CI 生产路径；③runner-toolchain runbook 增加一条「4.8 stable 升级评估待办」。
