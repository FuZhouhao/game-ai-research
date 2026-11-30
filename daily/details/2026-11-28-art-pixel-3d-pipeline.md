# 2026-11-28 详尽情报｜美术与 3D 资产管线（条目 1~6）
> 速览索引：../2026-11-28.md；本文是侦察完整报告的归档展开；源文原文归档见 sources/ 下 2026-11-28-*.md。
> 纪律：每条附原始 URL + 抓取日期（2026-11-28）；只录侦察时实际抓到的内容，缺失处明确写「未及抓取」，禁止编造补齐。

## 条目 1｜Celgrid MCP：让 LLM 用「索引像素网格」直接画像素画，零混色零糊边

- **类型**：开源工具（GitHub 仓库 + 托管 MCP 服务）
- **来源 URL**：https://github.com/kallehiitola/celgrid-mcp
- **抓取日期**：2026-11-28（README 全文已抓取，源文归档 sources/2026-11-28-celgrid-mcp-pixel-native.md）

**事件与时间线**：11-25 创建的仓库 celgrid-mcp，把「像素画」翻译成 LLM 真正擅长的形式：AI 不输出图片，而是输出 4x4~64x64 的索引网格（每个格子一个调色板序号），配锁定调色板（内置 sweetie16、endesga16、pico8、slso8、gameboy 等）。README 的核心承诺是 "zero mixels, zero blurry anti-aliasing"——生成即像素精确，不存在 diffusion 模型的半像素混色问题。

**数据与证据**：10 个 MCP 工具覆盖画布操作；AI Ripple Edit 功能改单帧会扩散到最多 6 条关联动画帧；导出无损对接 Godot 4 / Unity / Phaser 3 / Aseprite 包格式；接入方式支持托管 HTTP 或本地 stdio（npx）；托管版 BYOK（自带模型 key）但抽成 15%；MIT 许可。

**各方反应与争议点**：定位是「LLM 原生像素管线」而非「AI 生图再缩像素」，两条路线的取舍在于：索引网格牺牲了复杂表现力，换来完全确定性、可 diff、可版本控制的产物。托管服务抽成 15% 是社区对「开源仓库+商业托管」模式的常见争议点。

**与本团队关联**：输出直接是引擎资产格式（Godot 4 一等支持），可与 exp-template 的像素风实验无缝接；「锁定调色板+索引网格」本质上是把美术规约编码进工具，符合我们「规约先行」的思路。

**对规约/工作流的影响**：建议列入像素资产工具箱小样验证清单：用 Celgrid 生成一套 16 色角色 sprite → Aseprite 校验 → Godot 4 导入实测，对照 PixelLab REST 路线（昨日条目）。若验证通过，可在美术规约中新增「AI 像素资产首选确定性索引管线，diffusion 生成须人工清边」条目。

## 条目 2｜Dotsmith：Rust+CUDA 本地像素扩散引擎，无账号无上传无按张计费

- **类型**：开源工具（GitHub 仓库）
- **来源 URL**：https://github.com/michyaraque/dotsmith
- **抓取日期**：2026-11-28（README 全文已抓取，源文归档 sources/2026-11-28-dotsmith-local-gpu-pixel.md）

**事件与时间线**：Dotsmith 是本地运行的像素艺术生成引擎：自研 Rust + CUDA 后端，卖点原话 "no account, no upload, no per-image cost"。10 种生成模式覆盖 Sprite、Sprite Pack、Walls、Character 8 帧动画、Angle（多角度）、Regions（区域变体）等典型游戏资产形态。

**数据与证据**：4 个底模，其中 RD Flow 64 提供逐像素精确调色板输出；性能实测（RTX 4090）：GPU 模式 16.8GB 显存 / 2.1 秒，RAM-Saver 模式 4.4GB / 12.3 秒；硬件门槛 RTX 30 系以上、6GB VRAM 起；MIT 许可。

**各方反应与争议点**：与 Celgrid（条目 1）构成像素管线两条路线：Dotsmith 是「本地扩散模型+逐像素输出」，表现力强但仍需清边与调色板收口；Celgrid 是「纯索引网格」，完全确定但表现力受限于网格分辨率。两者不互斥——粗稿 Dotsmith、精修 Celgrid/Aseprite 可能是更实用的组合。

**与本团队关联**：本机 runner CPU-only / 无 GPU，Dotsmith 的 CUDA 路线在本机跑不动（16.8GB 显存需求远超本机条件），只能作为「团队内有 GPU 机器时」的候选；这正好验证了规约里「CI 不假设显卡存在」的判断。

**对规约/工作流的影响**：不建议本机安装验证；在美术规约中记为「GPU 站点候选」，若未来接入带 GPU 的机器再评。像素双路线（确定性索引 vs 本地扩散）的对比结论已回写 design/workflow-recommendations.md §3.2。

## 条目 3｜blender-modeler：把「建模」变成可量化的 Measure→Build→Score→Review→Rig 闭环

- **类型**：开源工具（GitHub 仓库）
- **来源 URL**：https://github.com/luanbragas/blender-modeler
- **抓取日期**：2026-11-28（README 全文已抓取，源文归档 sources/2026-11-28-blender-modeler-reference-sheet.md）

**事件与时间线**：blender-modeler 的口号 "Measure twice, model once"（量两次，建一次模）：先 Measure 读参考图出尺寸表，再 Build 以「脚本即模型」方式驱动 headless Blender 生成网格，然后 Score 量化评分、盲评 Review、Rig、最后 Verify（真实导入 Unity 实测）。整个流程不需要打开 Blender GUI。

**数据与证据**：评分维度实测示例：轮廓 IoU（front 0.933 / side 0.971）、逐行 px/cm 偏差、颜色一致率；示例产物（机器人、叉车）宣称「零手工改网格」；分发走 /plugin marketplace。

**各方反应与争议点**：最大创新是「把建模质量变成可机评指标」——IoU/偏差/一致率让 AI 建模从「看着还行」变成「有分数」。局限也明显：轮廓 IoU 只对剪影简单的硬表面物体有效，有机形体（角色面部等）目前没有证据。

**与本团队关联**：本机 blender 为 apt 版、`--background` 可用，blender-modeler 的 headless 路线与本机工具链完全兼容；「Score 量化评分」思路可以借给我们的资产验收门禁——导入 Godot 前先跑几何/拓扑断言。

**对规约/工作流的影响**：列入 Blender MCP 小样验证候选（预装工具，零成本）；若验证通过，资产规约新增「AI 生成 mesh 必须过量化评分（轮廓 IoU + 逐行偏差），低于阈值退回」。已回写 design/workflow-recommendations.md §3.2。

## 条目 4｜ReMeDi：单图 PBR 材质估计，「材质精度与重光照保真」双超 SOTA

- **类型**：学术论文（arXiv）
- **来源 URL**：https://arxiv.org/abs/2611.34284（项目页 costrice.github.io/remedi/）
- **抓取日期**：2026-11-28（arXiv 摘要页全文已抓取，源文归档 sources/2026-11-28-remedi-pbr-arxiv.md）

**事件与时间线**：ReMeDi 解决单张照片反推 PBR 材质参数时的一个隐蔽错位：作者提出 "intended metalness"（意图金属度）概念——albedo 图里已经隐含了美术对金属度的决策，现有方法把它当纯观测来拟合，导致「看着对、物理错」的材质，一换光照就穿帮。

**数据与证据**：方法：把 base color 重参数化为「全金属变体 + 全介质变体」按金属度加权混合，双网络各锁定一种材质假设；结果：材质参数精度与重光照保真两项均超此前 SOTA。

**各方反应与争议点**：学术 SOTA 对比基准与训练数据细节未及抓取（正文 PDF 未下载）；「意图金属度」的界定是否在所有美术风格下成立，有待实图验证。

**与本团队关联**：对「照片/概念图转 3D 资产」管线直接有用：AI 重打光场景（条目 5 的 MEMO、未来的光场重渲染）依赖正确的材质分解，否则重光照必假。真实游戏资产流程里，这决定了「一张原图吃遍所有光照」是否可行。

**对规约/工作流的影响**：暂无可落地工具（项目页是否放出代码与预训练权重未及抓取确认）；记入研究雷达的「材质分解」方向。若后续放出代码与权重，纳入资产管线小样验证。

## 条目 5｜MEMO：动态场景逐帧网格重建，绕开 TSDF/Poisson 固定网格

- **类型**：学术论文（arXiv）
- **来源 URL**：https://arxiv.org/abs/2611.34939（项目页 memo-4d.github.io）
- **抓取日期**：2026-11-28（arXiv 摘要页全文已抓取，源文归档 sources/2026-11-28-memo-dynamic-mesh-arxiv.md）

**事件与时间线**：MEMO 做动态场景的逐帧网格重建：传统 TSDF 融合 + Poisson 重建会把运动物体糊成一团固定拓扑；MEMO 为每个 Gaussian 学一个过程式运动模型（时间核组合的 Gaussian Process），track-based 闭式初始化，从而在任意时刻抽出干净的逐帧 mesh。（论文缩写全称展开未及抓取，不引。）

**数据与证据**：发布新基准 Blender-Moments（9 个合成场景、逐帧 ground-truth 网格——意味着可精确量化）；几何精度 SOTA；代码页声称将开源（抓取时点未确认权重是否已放出）。

**各方反应与争议点**：基准是合成场景为主，真实拍摄场景的泛化未及抓取；逐帧 GP 运动模型的推理开销（能否实时）论文页摘要未给出，未及抓取。

**与本团队关联**：视频→3D 资产管线的底层能力：逐帧干净 mesh 意味着可以从实拍/渲染视频提取可编辑资产（角色、道具），比单帧重建多一维时序一致性。对本团队近期价值主要是跟踪——等代码与权重落地再评。

**对规约/工作流的影响**：无即时落地动作；列入「视频转 3D 资产」研究方向的观察清单，与 ReMeDi（材质）、PreferenceScene（场景组合）共同构成 3D 重建三件套。

## 条目 6｜PreferenceScene：多轮反馈逐属性建模隐藏偏好，场景生成胜 5 基线

- **类型**：学术论文（arXiv）
- **来源 URL**：https://arxiv.org/abs/2611.32099（项目页 seongraenoh.github.io/preferencescene/）
- **抓取日期**：2026-11-28（arXiv 摘要页全文已抓取，源文归档 sources/2026-11-28-preferencescene-arxiv.md）

**事件与时间线**：PreferenceScene 处理「用户说不清但看得出」的场景生成问题：用户在多轮迭代中只看渲染图、给简短自由文本反馈 + 满意度评分；系统对每个设计属性（布局、材质、光照等）维护显式偏好估计，每轮整体修订场景——包括用户没提到的部分（隐藏偏好迁移）。

**数据与证据**：发布 320 实例、十种房型的偏好基准；对比 5 个 text-to-scene 基线全部胜出（具体分数未及抓取）。

**各方反应与争议点**：「未提及属性也修订」是双刃剑——猜对了是惊喜、猜错了是自作主张；满意度分作为偏好信号的噪声问题论文有处理但实机体验未知；基准局限于室内场景。

**与本团队关联**：方法层可迁移性很高：关卡美术迭代、角色定稿、UI 主题调整都是「用户只看结果给模糊反馈」的循环。把「LLM 对每个属性维护显式偏好估计」抄进我们的美术迭代规约，比每轮全量重生成节省得多。

**对规约/工作流的影响**：建议在美术迭代工作流（design/workflow-recommendations.md §3.2）追加一条：多轮定稿过程须维护「已确认属性清单」，AI 只重做未锁定属性——这正是 PreferenceScene 的核心机制，零成本借用其思想。
