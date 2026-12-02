# 2026-12-02 详尽情报｜非 AI 优秀游戏实践（条目 32~37）

> 速览索引：../2026-12-02.md；本文是侦察完整报告的归档展开；源文原文归档见 sources/ 下 2026-12-02-*.md。
> 纪律：每条附原始 URL + 抓取日期（2026-12-02）；只录侦察时实际抓到的内容，缺失处明确写「未及抓取」，禁止编造补齐。

---

## 条目 32｜Raymond Chen：版本控制 ≠ 版本编号，发布管理问题不是源码管理问题

- **类型**：开发复盘 / 工程流程（微软官方博客 Old New Thing 文章 + 评论区）
- **来源 URL**：https://devblogs.microsoft.com/oldnewthing/20261130-05/?p=112904/
- **抓取日期**：2026-12-02
- **原文归档**：sources/2026-12-02-raymond-chen-version-control-vs-numbering.md（非逐字全文：curl 抓 HTML 后脚本提取纯文本，口径见归档）

### 内容与结构

Raymond Chen 2026-11-30 在 Old New Thing 发表短文，从 Comic Chat 开源仓库 README 的怪现象切入：v1.0-pre 与 v1.0 两个标签共享同一内部版本号 rup 206（即 "Beta 2"）。正文先做概念区分：版本控制回答「仓库里是什么」——准确的历史记录，加上把一组相关改动协调地放在一起；版本编号回答「这个构建叫什么号」——一枚必须写进构建产物里读得到的位置（版本资源、manifest）的图章。两者被混为一谈，才会产生「源码管理工具应该能算出版本号」的期望。作者的推理是：如果版本号真的能从版本控制系统推导出来，那就不需要发布流程了；但实际上版本号是发布管理问题——需要人决定这次构建是否发布、叫什么号；出错的根因是「跳过了发布检查清单」，而不是工具选错。他给出研究部门的极端例子：版本号 = 「我最近发给你的那批代码」。脚注逐一列举为什么自动推导不够用：用分支名当版本号，同一分支上所有提交号码都一样；git describe 拿不到未提交的改动；v1.2-15-g314159 与 v1.2-15.g271828 这类后缀无法排序。全文结构是「现象 → 术语切分 → 反自动推导论证 → 脚注技术细节」，无代码无图，纯论证文。

### 数据与证据

本条为 curl 抓取 HTML 后脚本提取的纯文本（非逐字全文口径），正文与可见评论全部收录于归档。硬事实锚点只有一个：Comic Chat README 中 v1.0-pre 与 v1.0 共享内部版本号 rup 206 / "Beta 2"——全文论证由这一个现象展开。脚注的三个技术论据（分支名每提交同号、git describe 不含未提交修改、g-hash 后缀不可排序）是可自行验证的 git 行为描述。评论区补充一条可复现实验（见下节 GL 的三重编译法）。页面声称 9 条评论，实际渲染 6 条并有未展开的 "Load more comments"——评论样本不全，已如实标注。无 star/流量等外部统计；这是观点文，数据密度低，价值在论点结构本身。

### 各方反应与争议点

可见评论 6 条（归档全录）：GL 补充「三重编译」可复现性验证——`git clean -dxf` 后编译、在产物之上再编译、clean 后再编译，三者产物一致即源码状态可复现；他还自述曾用 `git rev-list –all –count` 做计数、后来放弃，因为 DAG 不能线性排序——与正文「编号是人的决定」互相印证。Bill Raiford 提到滚动 CRC 式版本标识，类比 EA 内部 "LORE VCS" 的做法。Frédéric B. 提议解析接口定义、按接口变化自动决定 semver 升级位——这是与正文立场相左的自动化派样本（把编号再次交给工具），正文未回应。Evelyn Wersmann 给出 Mercurial 等价命令 `hg log -r 'ancestors(.)'`。pete.d 纠正彩蛋考据：Comic Sans 字体实际出自 1995 年的 3D Movie Maker，Comic Chat 是 1996 年产品。其余 3 条评论未展开。争议核心只有一条：版本号生成能否自动化——作者立场是不能完全自动化，评论区存在自动化派。

### 适用边界

结论适用于「发布制品需要人类可读、可比较、可排序版本号」的一切项目，尤其是多制品（exe/dll/包/文档）需要互相匹配的团队。对纯内部实验、无对外发布的仓库，强推正式版本号流程是过度工程。git describe / commit hash 足够的场景（如按 sha 命名的快照归档）不需要额外编号体系。文章是观点文：无代码可复用，无基准数据，论证基于微软内部发布实践，跨团队迁移时「发布检查清单」的具体条目需自拟。对单人仓库，文中多数发布管理动作可以省略，但「编号是人的决定」这一原则仍成立。

### 与本团队关联

本团队已有实践与该文直接相关：CI 快照按 `<sha>` 存 `build-artifact/snapshot/<sha>/`，即「用版本控制标识当制品标识」——对内部快照够用，与正文不冲突（sha 回答的是版本控制问题）。但规约 §6 明确禁止 Claude 发布版本：未来 dev 分支阶段出正式版本时，版本号必须人工指定，此文提供了准确的术语框架——sha 是版本控制问题，tag 号是发布管理问题，两者不该用同一机制推导。团队是多制品同发场景（Godot 导出包、Aseprite 图集、GLB、音频包），正文「版本号写进构建能读到的位置（版本资源/manifest）」的建议直接适用：构建时注入版本号，而不是事后从 git 反推。

### 对规约/工作流的影响

三点建议（待人工确认）：1) 未来建立正式版本发布流程时，在发布检查清单中加一条「版本号人工指定并注入构建产物」，禁止从 git 自动推导正式号——可写入未来 dev 门禁 workflow 或 runbook；2) settle_gate 快照构建现有 `<sha>` 命名保持不变，与正式版本号双轨并存，避免歧义；3) 研究笔记层面：此文可作为「发布管理 vs 源码管理」术语出处记入 docs/research 备查；纯方法论、无资产，不必单开 research-brief 工单。

---

## 条目 33｜godot-pixel-beach-water：像素风 3D 真物理水体 + 输沙演示（Godot 4，MIT）

- **类型**：开源仓库 / 渲染与物理技法（Godot 4 demo，README 逐字全文）
- **来源 URL**：https://github.com/madmanbros/godot-pixel-beach-water
- **抓取日期**：2026-12-02
- **原文归档**：sources/2026-12-02-godot-pixel-beach-water.md（GitHub API raw Markdown 逐字全文）

### 内容与结构

madmanbros/godot-pixel-beach-water 是 MIT 协议的 Godot 4 像素风「真物理水体 + 输沙」演示仓库（2026-11-28 创建，17★）。作者 MadManBroz 开宗明义「不是滚动贴图」：海面是 192×192 个 0.2 m 水柱组成的网格，采用 Mei、Decaudin & Hu 2007 的 virtual pipes 浅水模型——每格四根管道向邻居泄水，水流沿表面坡度下行，管道深度等于水深，因此波速为 √(g·depth)：深水快、近岸减速变陡、破碎成泡沫并被推上沙滩，全部由物理推出而非手工动画。模拟固定 240 步/秒，与帧率解耦。渲染用 Compatibility 渲染器（opengl3，低配显卡友好）；像素化三档（Pixel art 640×360 / Crisp 两倍 / Ultra crisp 原生），相机按整图片像素对齐防闪烁；反射用镜像第二相机渲染站立物体，水面 shader 逐点查表并按像素行加阶梯偏移制造镜面抖动。输沙部分：每步水流后第二 pass 搬沙，泥沙含量随流出水量精确份额转移；侵蚀/沉积阈值逐格由晶种决定——每次重置海滩都不一样；沙下 0.8~2.6 m 是基岩，裸岩磨损比沙慢 2000 倍；地面单步最多变化 1.5 mm（≈36 cm/s），保证 ×256 极速下河床突变也不会扰动水体。文件五个：sim.gd（物理）/ shaders.gd（表现）/ beach.gd（地形生成）/ main.gd（渲染与输入）/ simtest.gd（自检），README 含键位表与关键 GLSL 片段（flow pass、精度拆分、反射查表、侵蚀沉积）。

### 数据与证据

一手 README（GitHub API raw 逐字归档）。硬数字：网格 192×192、水柱 0.2 m、240 steps/s；morphological factor ×1~×256、默认 ×12（海岸工程术语，让沙滩改造从「数天」缩到「几分钟」；演示视频用 ×64 与 ×256）；基岩深度 0.8~2.6 m；岩石磨损慢 2000×；地面变化上限 1.5 mm/step = 36 cm/s；半浮点 hi/lo 拆分约 20 bit 有效精度（`unpackHalf2x16`/`packHalf2x16`，两次 pass 分别写高位与余量）；渲染三档 640×360 / 2× / 原生。自检 simtest.gd 共 28 项——水体侧：静水保持水平、溃坝守恒且按正确速度放平、岸滩波浪保持有限、河流到达海洋；泥沙侧：静水不搬沙、沙不凭空丢失、急流切槽缓流淤积、岩石磨损远小于沙、陡沙坡坍塌到休止角、×256 极速+大浪+注水下水面仍平静；运行命令 `godot --rendering-driver opengl3 res://simtest.tscn`。Star 17、创建 2026-11-28（GitHub Search API 一手数据）。以上数字均为 README 自述，本侦察未逐项复测。

### 各方反应与争议点

未及抓取——README 未含讨论区，issues 与社区讨论未抓取，无第三方评测数据。README 末段与 SpriteCook 的 2D 像素雪景博文互相推广（「their winter scene and this water look good side by side」），属互链而非独立评价。

### 适用边界

Godot 4.4+（作者以 4.5 实测），团队 Godot 4.7.2 满足；Compatibility 渲染器对低配友好，但 GPU 模拟在无 GPU 环境需软件 GL（llvmpipe）——CI runner 上跑 simtest 属 smoke test 可行、满速体验需真机。规模边界：192×192 是演示规模，更大地图需重估带宽与精度拆分成本；输沙参数（×12 默认、侵蚀系数等）是艺术参数而非物理标定，搬进自己项目要重调。反射只在等距视角有效——正俯视没有立面可镜像，README 明说。MIT 允许商用，作者仅「请求」一行 credit（非义务，MIT 本身只要求保留版权声明）。

### 与本团队关联

直接命中团队方向：1) 「像素风 + 真物理」的观感路线与团队 2D 像素定位互补——若做俯视/等距像素场景的水面，此仓库提供了从模拟到像素渲染整条链的可抄实现（MIT）；2) 半浮点 hi/lo 精度拆分是 Compatibility 渲染器下做任何 GPU 模拟的通用技巧，值得进团队 shader 备忘；3) simtest.gd「物理模拟配 28 项自动检查」的文化与团队 gdUnit4 v6.2.3 单测文化同构——物理/模拟类代码除逻辑单测外附场景级自检场景；4) 镜像相机反射 + 按像素行抖动是低成本像素风反射方案。执行注意：clone 后跑 simtest 属小内存操作，按 §7 先 `free -h` 评估；无头跑 `--rendering-driver opengl3` 需先确认 runner 软 GL 可用，不满足就在本地开发机跑。

### 对规约/工作流的影响

1) 若立项 `exp/<name>` 水面实验，工单直接引用本条目与归档，以本仓库为参考实现；参数对照表（morphological factor、侵蚀阈值、地面变化上限）进实验工单的「测试变量」栏。2) simtest 范式建议回写进团队 Godot 测试约定：模拟类场景附带自动物理自检。3) 授规约口径：合入前按沉淀门禁「清理 Demo 硬编码」流程走，保留 MIT 版权声明 + 顺手加 credit 行（作者请求，非义务）。

---

## 条目 34｜Scallop-OpenSource「扇贝」：Unity 2D/URP 2D 泛用底层模块合集（11 模块，算法思想引擎无关）

- **类型**：开源仓库 / 渲染与性能技法（Unity URP 2D，README 逐字全文，中文原创）
- **来源 URL**：https://github.com/ASMALLSHELL/Scallop-OpenSource
- **抓取日期**：2026-12-02
- **原文归档**：sources/2026-12-02-scallop-unity2d-modules.md（GitHub API raw Markdown 逐字全文）

### 内容与结构

ASMALLSHELL/Scallop-OpenSource（「扇贝」）是中文原创的 Unity 2D / URP 2D 底层技术模块合集（README 自述 2026-11-30 创建、19★，MIT），定位「零业务耦合、可直接接入」，面向像素风、俯视角模拟经营、RPG、沙盒建造。11 个模块各占一目录、独立命名空间 `Unity2DGems.*`：00 `IGrid2D`/`ArrayGrid2D` 只读网格抽象；01 Dual-Grid 铺图——`(-0.5,-0.5)` 半格世界偏移双网格 + SW/SE/NW/NE 4 位掩码，15 张图替代传统 Autotile 的 47 张转角图；02 地板过渡与次级法线——4×4 相位锁定与质数哈希、半格 1/4 象限掏空、RGBA32 水沙崖连通图、斜阳受光；03 零额外网格同源像素水面——焦散/推进白沫/平静内湖自动分流 + 整数纹素正弦折光倒影；04 日/月双轨阴影——平滑投影求解器、零 `Light2D` 地面阴影、2.5D 立面宏法线与高度图软遮挡；05 零 GC 雨幕——动态网格批处理实现全视口斜雨丝 + 双环透视椭圆涟漪，严格固定 2 DrawCall；06 URP2D 移轴景深——约 70 行 `ScriptableRendererFeature`、按艺术像素密度自适应的 16-Tap 双环散景；07 亚像素相机平滑平移——亚像素连续位移累加器 + 渲染目标像素步长对齐 + 切镜自动重锚定；08 16×16 分块多游标版本号脏矩形追踪——`ChunkVersionTracker` + 写入自动标脏的 `TrackedGridArray<T>`；09 世界大气——上下午 10 节点钟表环境光梯度、`<35°` 晚霞暖阳与阴影染色、零资产运行时 URP Global Volume、0.95 低阈值路灯 Bloom；10 纯 C# 五步确定性世界生成——整数雪崩哈希 + 最大堆边界生长、东海岸渐宽大河双木桥与极坐标镜湖、干道寻优 + 高台落子 BFS 回滚、零存档分海河湖、五项出厂强校验。接入方式两种：直接拷目录（01/02 需连带 00）或 UPM `?path=/子目录` 安装。

### 数据与证据

一手 README（GitHub API raw 逐字归档，中文原文全录）。可核查的量化声明：Dual-Grid 15 图 vs 传统 47 图（直降 68% 美术量）；雨幕严格 2 DrawCall 且零 GC；分块脏矩形把「大地图每帧全图扫描刷新耗时数十毫秒」降为只刷脏块（「数十毫秒」为 README 自述，无基准图表）；大气模块具体参数（10 节点、35° 阈值、0.95 Bloom 阈值、`_WorldShadowTint`）；移轴约 70 行、16-Tap；世界生成「五步确定性管线 + 五项出厂强校验」。环境要求 Unity 2022.3 LTS+ / URP 2D。Star 19、创建 2026-11-30（GitHub Search API 一手数据）。所有性能数字为作者自述，本侦察未复测、未运行 Unity。

### 各方反应与争议点

未及抓取——README 无讨论与评价内容，issues 与社区反馈未抓取；「痛点 → 解法」对照表为作者单方声明，性能收益无第三方复测佐证。

### 适用边界

引擎绑定 Unity + URP 2D（2022.3 LTS+），团队 Godot 4.7.2 无法直接复用代码；但 01/05/07/08/09/10 的算法思想引擎无关。HLSL shader 需翻译成 Godot shading language 才能落地。模块粒度是「单文件夹即插」——移植时同样按单模块选题，不建议整库照搬。世界生成模块的确定性依赖整数运算（整数雪崩哈希、无浮点随机），移植时必须保持整数路径才保真。MIT 允许个人与商用。

### 与本团队关联

四个可直接平移的算法点：1) Dual-Grid 15 图铺图与团队 Tiled 1.11.0 工作流契合——Tiled 侧用规则/automapping 或直接双网格布局、Godot 侧渲染，美术产出量直降约 68%（47→15），且可与 12-01 条目 27（Tiled Automapping 蓝图工作流）组合成完整管线；2) 亚像素相机累加器 + 像素步长对齐对像素游戏慢速/斜向平移闪烁是通用解，Godot 实现成本极低；3) 16×16 分块版本号脏矩形对「大地图批量刷新」场景（模拟经营原型）是现成设计；4) 雨幕固定 2 DrawCall 思路替代粒子系统大量 DrawCall，契合 runner 无 GPU、目标机低配的现实。诚实标注：以上性能收益均未在本团队环境验证，移植前先小样对照。

### 对规约/工作流的影响

1) 作为算法参考库记入 docs/research 备查（待人工筛选）；2) Dual-Grid 方案建议开一个 exp 工单「双网格 15 图铺图管线（Tiled + Godot）」，对比基准写明 47 图 Autotile vs 15 图，按 §5 流程方案先行、数据回填；3) 沉淀门禁提醒：任何抄入的 shader 必须按团队命名/注释规范用 Godot shading language 重写，不直接拷 HLSL；4) 其「每模块独立命名空间 + 单文件夹即插」的组织方式与团队 exp→main 组件沉淀模型同构，可作为组件仓库结构参考。

---

## 条目 35｜chomp：游戏音效一键去静音/切分/等响度（浏览器工具 + Studio，MIT，Godot 4 导出）

- **类型**：工具链 / 音频管线规约（开源仓库 + 在线工具，README 逐字全文）
- **来源 URL**：https://github.com/wrongfloor-dev/chomp（在线工具：https://chomp.wrongfloor.studio/；itch.io：https://wrongfloor.itch.io/chomp）
- **抓取日期**：2026-12-02
- **原文归档**：sources/2026-12-02-chomp-audio-trim-split.md（GitHub API raw Markdown 逐字全文）

### 内容与结构

wrongfloor-dev/chomp 是免费浏览器音频工具（MIT）+ 同页 Studio 多轨编辑器，解决「一次录十条脚步声 → 需要十条去静音、等响度文件」。Trim 端：拖入音频 → 去首尾静音（保留安静起头与衰减尾巴）→ 按大于 0.3 s 的停顿切分 → 按音效类型归一响度 → 峰值压在 ≤−1 dBFS；自动标注削波、尾巴被截断、明显偏轻/偏长的条目与「最干净的一条」；立体声左右相同时自动存单声道；支持多文件批量；剪辑结果记忆在浏览器本地。Studio 端：时间线拖拽修剪、播放头拆分（S）、合并（J）、淡入淡出把手；「按游戏方式试听」（G）——随机播放整套、不连续重复同一条、每条加小幅音高变化，编辑期就能听出「五条脚步听起来像五条还是一条」；Make it loop 交叉淡化结尾接开头并把循环点写进 WAV；去除 80 Hz 以下低频轰鸣（手摩声/交通噪声）；按台词脚本批量命名（zip 附 lines.csv 全文）；Layers 多轨合成为一个 WAV；浏览器内录音。引擎导出：Godot 4 勾选「Add a Godot random set」后 zip 内每条录音一个 `AudioStreamRandomizer`（.tres）；循环点写在 WAV `smpl` chunk，Godot 导入默认 Loop Mode = Detect From WAV 即识别；web 端导出 Howler.js/Phaser 用的 audio sprite（单 WAV + JSON 映射）；可直写游戏项目文件夹（Chrome/Edge）。仓库结构：`site/src/core.js` 无 DOM 依赖可在 Node 运行（音频核心与 UI 分离）；下载计数走 Cloudflare Worker `/count`，只存「保存方式/音效类型/条数」一行，无文件名、cookie、IP。

### 数据与证据

一手 README（GitHub API raw 逐字归档）。响度规约表（工具的数值核心）：Effects −20 LUFS（取最响 400 ms，EBU Tech 3341 momentary 口径，短于 400 ms 视为补静音）、Voice −16 LUFS、Music −20 LUFS、Ambience −24 LUFS（三者均为全曲 integrated，ITU-R BS.1770）、Custom −40~−6 LUFS；峰值 ≤−1 dBFS。作者明示：「单个游戏素材的响度没有公开标准，这些目标是我们自己的选择」，依据 IESD 整游戏混音建议（主机 −24 LUFS、移动端 −16 LUFS、对白高出其余几 dB）——目标值的来源与「非标准」地位一句话说清。切分阈值 0.3 s；rumble 阈值 80 Hz。测试工程：`npm test`（Node 22+：构建检查、音频测试、Worker 测试）+ `npm run test:browser`（真实 Chrome DevTools 协议：双屏、下载、键盘、360 px、零网络请求断言）。字体 OFL 1.1；MP3 编码经 lamejs（LGPL 3.0，未改动的 vendor 副本）；音频封套/响度/WAV/zip 代码源自同作者 Babble Engine（MIT）。Star 1、创建 2026-11-30（GitHub Search API 一手数据）——低 star 与工具完成度不匹配（发布仅 2 天的新项目），如实标注。

### 各方反应与争议点

未及抓取——发布仅 2 天，未见社区讨论与评测，README 自述为主。唯一潜在争议点是响度目标「非行业标准、作者自选」，作者本人已在 README 主动声明并给出依据（IESD），不构成隐瞒；采用方需自行认下这一「约定而非标准」的定位。

### 适用边界

浏览器工具，直写项目文件夹仅 Chrome/Edge；比 DAW 重度的需求（长音频精细剪辑、多轨混音母带）仍需 Audacity 等专业工具。响度数值可直接引用，但属「团队自选约定」而非标准，引用时保留出处声明。切分逻辑适合停顿明显的拟音录音（脚步/受击/UI）；连续氛围声、音乐不适用切分。Godot 导出物（.tres + smpl chunk）面向 Godot 4，与 Godot 3 不兼容。隐私友好：无上传、无账号、全本地处理——未发布的敏感音频可直接用。

### 与本团队关联

高直接可用性：1) 响度表可整体借用为团队 SFX 入库规约（Effects −20 / Voice −16 / Music −20 / Ambience −24 LUFS、峰值 ≤−1 dBFS），把「听耳朵调」变成数值约定；团队现有 ffmpeg 可用 `loudnorm`/`ebur128` 做入库校验（integrated 口径直接可用，momentary 400 ms 口径需读 ebur128 的 momentary 输出）。2) `AudioStreamRandomizer` .tres 导出直接匹配 Godot 4.7.2 项目——脚步/受击类多变体音效可标准化为「每套一个 .tres」随 WAV 一起入 MinIO。3) WAV `smpl` chunk 循环点方案让循环标记跟着文件走而非散落在工程配置——「元数据写进资产文件」的思路与 Aseprite→Godot 资产链同理。4) 录音小样（多 take 拟音）先用它批量切分归一再入 exp-source。风险：Star 仅 1、单人项目、长期维护不确定——按「代码类情报」惯例 fork/clone 打 zip 存 research-media/code 备份。

### 对规约/工作流的影响

1) 建议把响度规约写进资产入库约定，并考虑扩展 `scripts/audit/asset_audit.py` 对 exp-export 中 SFX 抽查 LUFS（等人工确认后落规约）；2) SFX 命名可对齐其产物风格（name_01.wav）与 lines.csv 脚本命名法，减少二次整理；3) 其「core.js 无 DOM 可 Node 测试 + 真实浏览器 E2E（含零网络请求断言）」的分层测试结构，是团队未来浏览器工具类项目的参考模板；4) 该工具是软件非资产，不适用 30 天清理桶，按代码类情报走 research-media/code 归档（clone → zip）。

---

## 条目 36｜@xprite/phase：像素画 2.5D 相场天气/风化程序化系统（npm 包 + Godot 4 shader，MIT）

- **类型**：开源仓库 / 程序化美术技法（npm 库 + Godot shader 交付物，README 逐字全文）
- **来源 URL**：https://github.com/rhinoc/xprite-phase（在线演示与长文：https://outtascope.com/writing/pixel-art-phase/）
- **抓取日期**：2026-12-02
- **原文归档**：sources/2026-12-02-xprite-phase-pixel-weather.md（GitHub API raw Markdown 逐字全文）

### 内容与结构

rhinoc/xprite-phase（npm `@xprite/phase`，MIT）是 Xprite 像素编辑器生态的天气/风化引擎（2026-11-29 创建、41★）：对 2D 像素画分层图先做 2.5D 内蕴几何重建，再跑离散相场风化，输出保调色板的重光照帧。8 个预设——WinterSnow / AutumnLeaves / DesertSand / NightRain / VolcanicAsh / ForestMoss / StonePetrify / EmberDissolve——共用同一 2.5D 几何底座与统一 RGBA8 `phaseMapTexture`；按行为分两类：Weather（重力毯+迎风贴附+岸冰裂缝、落叶飘移、风蚀沙移、湿面暗化+菲涅尔湿光+雨纹）与 Transformation（火山灰沉积+岩浆壳纹、洞穴驱动苔藓、测地波前石化、热解消融波前）。管线四段：1) Intrinsic 2.5D G-Buffer（感知 4 连通聚类、Oklab 缓冲、细暗轮廓掩码、O(N) Meijster Exact EDT 轮廓 SDF、双 2.5D 法线 + 高度场、曲率/凹腔遮挡/画稿光照信号）；2) 跨层耦合（地面投影的风/树冠遮蔽 raymarch、接触 AO、方向性入射遮挡、水+水 props+高架路径的内外岸线联合 EDT）——全部免手绘遮罩；3) 统一相场求解与形态学（外轮廓抬升、挤出帽、悬垂细丝、表面簇）；4) 帧求值 + WebGL2 渲染器 + Godot 4 shader + 与 2.5D 碰撞的解析粒子。关键选项：windAngle 默认 135°、windStrength [0,1]（取 0 时保证严格角度不变性）、projection Auto/TopDown/SideView、layeredCoupling/morphology/adaptiveRamp 开关、surface 细调（roofSlopeDepth / gableArchSlope / celBandContrast / sideCling / cliffDrape / microReliefWeight / roadClearance）。长文与在线演示在 outtascope.com；演示场景画用 Pixel Frog「Tiny Swords」（CC0）。

### 数据与证据

一手 README（GitHub API raw 逐字归档）。基准（README 自述：Apple Silicon、Node 24、6 层 352×256 场景共 540,672 px）：init25D ≈270 ms、interactiveBake ≈85–100 ms、evaluateFrame ≈14 ms——单帧 14 ms 意味着 CPU 侧可支撑准实时逐帧求值，实际体验未复测。质量自证：67 项单元 + 反事实测试（尺度不变性、调色板守恒、跨层遮挡、静风不变性、有界表面沉积）。Godot 交付物：`shaders/godot/phase_surface.gdshader`（表面积累、季节调色、轮廓抬升、挤出帽、悬垂细丝）与 `phase_water.gdshader`（岸线 SDF 冻结/后退波前、边缘高光、分形裂缝细丝），均消费烘焙的 RGBA8 `phaseMapTexture`。Star 41、创建 2026-11-29（GitHub Search API 一手数据）。基准与测试数字均为作者自述口径，本侦察未独立复测；x86 Linux 上未验证。

### 各方反应与争议点

未及抓取——发布仅 3 天，issues 与社区讨论未抓取；算法有效性仅有作者基准与测试自证。术语密度高（相场、内蕴几何、RAG 聚类），README 对「Exact EDT (Meijster)」给出学术出处、对其余算法未给论文引用——深度验证需读源码或长文（outtascope.com 长文本次未抓取）。

### 适用边界

输入必须是分层图（layer role：Backdrop / Ground / Water / Path / WaterProp / Prop / Canopy，Auto 可猜）；单张拼合图只能当单层处理，跨层效果（遮蔽、AO、岸线）退化。像素画风格假设（细暗轮廓、色板化）已内置，照片级、矢量风不适用。输出是逐像素离散演化帧，刻意不做模糊 alpha 过渡——雾、光晕等需要柔边的天气效果要另行处理。运行模式是「离线/预计算 bake + 运行时查表」（Godot shader 消费烘焙纹理），不是纯运行时解算——动态改变地形后需要重烘焙（交互式重烘焙 ≈85–100 ms 量级）。

### 与本团队关联

与团队定位高度对口：1) 团队 Aseprite 源工程（.aseprite 存 source-aseprite 桶）天然是分层像素画——导出分层 PNG 后可直接喂 phase 管线，为已有场景生成四季/天气变体而无需重画；2) 「Oklab 调色板守恒」约束与团队像素画调色板工作流一致，天气帧不会破坏既有色板基数；3) Godot 4.7.2 可直接消费其 gdshader 交付物（Compatibility 渲染器兼容性待小样验证）；4) 本机 Node 22.22.2（nvm 在位）可跑 bake，`pnpm run demo` 可先做视觉验收。实验路径清晰：小样 = 用团队任一分层场景跑 WinterSnow preset，检查色板基数不变与边缘干净度；内存按 §7 评估——6 层 352×256 量级输入很小，风险低。诚实标注：基准数字为 Apple Silicon 自述，x86 Linux 上仅供量级参考。

### 对规约/工作流的影响

1) 若验证成功，季节/天气变体可走「源分层图 + 配方（preset + wind 参数）→ bake → phaseMapTexture + Godot shader」管线：变体贴图资产不进 Git、配方 JSON 进 Git，符合「大资产不进 Git」规约；2) 其 bake CLI 若纳入本机工具链，实测后回写 runner-toolchain.md（走 PR）；3) 与条目 33（水体物理）同属「像素风程序化环境效果」主题，可合并为一个 exp 方向统一评估；4) MIT 无授权障碍；演示场景 Tiny Swords 为 CC0 可商用，可放心用作对照素材。

---

## 条目 37｜world-kit：俯视像素风模块化 3D 建筑套件——Blender 脚本 → GLB + 结构化元数据（1,143 件，代码 MIT / 模型 CC0）

- **类型**：开源仓库 / 资产管线与美术规范（Blender 构建脚本套件，README 逐字全文）
- **来源 URL**：https://github.com/iamnbutler/world-kit（画廊：https://world-kit.nate.rip）
- **抓取日期**：2026-12-02
- **原文归档**：sources/2026-12-02-world-kit-blender-pixel-3d.md（GitHub API raw Markdown 逐字全文）

### 内容与结构

iamnbutler/world-kit 是俯视像素风模块化 3D 建筑套件（README 自述 2026-11-28 创建、2★）：1,143 件覆盖半木结构房屋、围栏墙体、街道地面、道具、建筑附着物、地标、植被；每件是一个在 Blender 里运行的 Python 构建脚本，产出带元数据的 GLB，生成器或关卡编辑器按协议直接对拼，免手写对照表；所有件为同一台相机、同一套像素管线绘制，整座城镇读起来是一个游戏。视觉规范全部写死为数值：正交相机、地平线上 32°、34 屏幕像素/世界单位、45° 整数步旋转（每件四向全完工）；低分辨率渲染 + 每材质独立五步色阶 ramp 量化；贴图按像素画绘制（32 texels/单位、nearest、无 mipmap），画稿只存明暗阶值（ramp 0–4）不存最终色；比例：墙开间 2.5 宽、底层 storey 3.30 高、屋顶 40°、主角约 2.4 高；大面（屋顶/墙/路/草地）保持低调，对比与彩色留给边缘、开口与道具。工程化机制：必须 Blender 5.3.0 精确版本（其他版本改变所有 GLB 的字节）；`make build FAMILY=…`（单家族重建+索引+校验）、`make check`（全套件对照 CONVENTIONS 校验）、`make preview`（游戏相机 rig 上预览件表/单件/组合配方，SCENE=recipe:timber-house）；recipes/ 给出常用组合（木架屋、店面、联排、集市角、围栏院、水井广场、教堂、跨溪桥、城门等）；gen/ 按种子生成围郭集市镇。GLB 约定：Y up、墙件外脸朝 −Z、各家族原点规则明确（墙/线件在外脸底部中心、地面件在底心、屋顶在屋脊墙面顶平面、附件在安装点、地面砖在顶面中心）。元数据协议逐字段列出：slot / size / footprint / hole / fits / open / decor / attach / layer（ground/upper/roof/crown/whole）/ occludes / fade_box / slice·slice_set·module·run / colourways / sway / loop / lights。授权：代码 MIT，模型/画稿/文档图片 CC0 1.0，商用免署名。

### 数据与证据

一手 README（GitHub API raw 逐字归档）。件数分布：houses 222 / lines 143 / ground 287 / props 221 / attachments 120 / landmarks 72 / vegetation 78，合计 1,143（「更多树正在重建并将加入 vegetation」为 README 原话）。视觉与工程参数全部为 README 明文：32° / 34 px·unit⁻¹ / 45°、五步 ramp、32 texels/单位、2.5 / 3.30 / 40° / 2.4、Blender 5.3.0 exactly。元数据字段清单逐字在档。Star 2、创建 2026-11-28（GitHub Search API 一手数据）。件数与视觉参数未独立核验（本次未下载仓库清点 GLB）；CONVENTIONS.md、docs/、gen/ 细节未逐文件抓取，仅 README 层面。

### 各方反应与争议点

未及抓取——仓库发布仅 4 天，无社区反馈可抓。作者在像素游戏工具圈有其他知名前作属背景知识，非本次抓取内容，不计入证据。

### 适用边界

视觉绑定一套写死的相机/像素管线参数——直接使用其 GLB 必须接受 32° / 34 px·unit⁻¹ / 五步 ramp 全套数值，否则件与件之间光影不一致；要改风格需回到 Blender 脚本层重出全部件。字节级可复现依赖 Blender 5.3.0 exactly，其他版本重跑构建会全量 diff（对自建件同样成立）。视角专用：俯视（top-down）正交，侧卷轴视角不适用（45° 步进与四向完工设计针对俯视旋转）。授权无忧：代码 MIT、模型/贴图 CC0、免署名可商用。件数为单人产出，长期维护与件表扩展无承诺；只用 GLB 而不读 kit.json 元数据，会退化成手工摆件，协议才是核心价值。

### 与本团队关联

方法论价值高于直接取用价值：1) 「Blender Python 构建脚本 → GLB + 结构化元数据 → 引擎免变换拼装」与团队「Blender 无头导出 → MinIO → Godot」管线同构——团队可借其元数据协议设计自己的件表 schema，slot / hole·fits / attach / layer 五组字段最通用；2) 「材质名 = 色阶名、贴图只存 ramp 阶值」与团队 Aseprite 调色板工作流天然兼容，可作为「3D 件进 2D 像素游戏」的配色交接格式；3) 「强制精确工具版本保字节稳定」与团队 runner 工具链锁版本（runbook 已固定版本/路径）是同一思路的极端化实例，可作 runbook「为什么锁版本」的论据；4) 直接取件：CC0 且免署名，做俯视像素原型可整包用。边界提醒：团队 apt Blender 非 5.3.0，自建件与原件字节必不同，需自跑视觉验收；整包属大资产，走 MinIO 不进 Git，克隆前先 `du -sh`。

### 对规约/工作流的影响

1) 件表元数据协议（slot/hole/fits/attach/layer）建议作为团队未来「组件化资产库」的 schema 参考，沉淀时写入团队的 CONVENTIONS 类文档；2) 「锁精确工具版本保字节稳定」论据可回写 runner-toolchain.md 版本锁段落（走 PR）；3) 该仓库把 CONVENTIONS.md（所有数值与规则单文件）作为一等公民、README 只留索引的做法值得模仿——与团队规约「应该有」vs runbook「真有」的对照结构同理；4) 若取用其模型，按大资产规约入 MinIO（research-media/code 或 exp-source），不进 Git；另注：其 docs/ 内含给 AI 编码助手的工作流 prompt，属作者开放的工作流实践，可作为团队 AI 协作参考。

---

（本文件为 2026-12-02 车道四「非 AI 优秀游戏实践」详尽情报，条目 32~37 共 6 条；速览见 ../2026-12-02.md，原文归档见 sources/。）
