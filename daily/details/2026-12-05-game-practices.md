> 速览索引：../2026-12-05.md 第四节「非 AI 优秀游戏实践」（条目 30~31）；本文是该节的详尽展开；源文原文归档见 sources/ 下 2026-12-05-*.md。
> 纪律：抓取窗口 >2026-12-04T01:00Z（北京 12-04 09:00），原文发布在窗外的条目按其档案内的窗内锚点时间自注口径；每条「原文引文」逐字摘自对应 sources/2026-12-05-*.md 的「原文全文存档（逐字）」区，英文原样保留、不得改写；只录侦察时实际抓到的内容，缺失处明确写「未及抓取」，禁止编造补齐。

# 2026-12-05 详尽情报｜非 AI 优秀游戏实践（条目 30~31）

**主线综述**：本窗口（2026-12-04~12-05）非 AI 游戏实践仅 2 条，但都落在引擎层，恰好构成「一进一出」的对照。条目 30 是「开源引擎的商业出口补齐」：W4 Games 把投了数百万美元、5 年工程的主机移植中间件整体捐给 Godot Foundation——导出模板 MIT 开源免费，移植中间件本身仅向持主机厂商授权的开发者开放，2027 年内 rollout；对团队近期（Steam/itch）无影响，中长期主机路径从「需 W4 商业合同」变为「Foundation 官方通道 + 零软件许可费」。条目 31 是「商业引擎的用户出走自研」：Facepunch 让 Rust（游戏）弃 Unity 迁自研引擎，全 GPU-driven 渲染 + .NET 11/NativeAOT，服务器端先行公测 + 生产环境灰度切换——团队不换引擎，归档的是渐进迁移方法论与「厂商自述性能数字须实测」的引用纪律。

## 条目 30｜Godot Foundation 获捐 W4 Games 主机移植技术 — 导出模板 MIT 开源（2027 起 rollout）

- **类型**：非 AI 游戏实践（引擎官方公告 / 主机发行路径，Godot 商业基础设施）
- **来源 URL**：https://godotengine.org/article/godot-foundation-receives-donation-of-console-porting-technology-from-w4-games/
- **抓取日期**：2026-12-05
- **建议分级**：值得深挖

### 背景定位
Godot Foundation × W4 Games 联合署名官方公告：W4 Games 把商业主机移植中间件整体捐给 Godot Foundation——该技术投入数百万美元、5 年工程，已帮数十款 Godot 游戏上主机；捐赠转移完整所有权（源码、工具链、基础设施），补齐 Godot 商业化最大短板「主机出口」。窗口口径自注：文章落款 4 December 2026 窗内，HN 2026-12-04T06:11Z（6 pts）辅证。关键限定：开源/免费的是外围（导出模板），移植中间件本身仅向持 PlayStation/Xbox/Nintendo 厂商授权的开发者开放——「开源」不等于「人人可上主机」，授权前提不变；2027 年内 rollout 前一切以实际发布为准。收录边界：公告未给工具实际能力边界与技术细节；团队未验证任何环节。

### 机制与数据
- 授权双层结构：导出模板（export templates）由 Foundation 接手维护、公开源码、MIT、免费（受其他许可约束的元素除外）；移植中间件仅对持相关主机厂商授权的开发者开放——开源的是外围，机密平台层按厂商规则走。
- 时间线与平台：项目处过渡期，2027 年内 rollout；PS5 与 Xbox Series X|S 近期支持，Switch 正积极推进。
- 服务体系：W4 Games 留任 Foundation 推荐的企业服务伙伴（工程支持/咨询/定制）；工作室、发行商与移植公司可按公告联系方式联系 Foundation（邮箱在源档）。
- 生态信号：与 12-03 forma、godot-cef 对照，Godot 商业基础设施加速收敛到 Foundation 手里；落地进度锚点 = Foundation 仓库 export template 源码公开的 commit/PR。

### 原文引文
> W4 Games has invested millions of dollars and five years of engineering work into developing this porting middleware, which have already helped bring dozens of Godot games to consoles. The donation transfers ownership of the complete technology, including its source code, associated tooling, and infrastructure, to the Godot Foundation.

中文转注：W4 Games 为这套中间件投入数百万美元与 5 年工程、已把数十款 Godot 游戏带上主机；捐赠把源码、配套工具链、基础设施的完整所有权转移给 Godot Foundation。

> The Godot Foundation will take over maintenance and improvement of the export templates and provide access to their source code, free of charge and under the MIT license (except for elements that are subject to other licenses). Access to the porting middleware will be restricted to developers who are licensed by the relevant console manufacturer.

中文转注：Foundation 接手导出模板的维护与改进，源码公开、免费、MIT（受其他许可约束的元素除外）；移植中间件仅对持相关主机厂商授权的开发者开放——授权前提不变。

> The project is currently in a transition phase and will be rolled out sometime in 2027.

中文转注：项目现处过渡期，将于 2027 年内某个时间 rollout。

### 团队关联
- 团队处于 Steam + itch.io 发行准备期：本条对近期发行无影响；价值在中长期——主机是 Steam/itch 之后的可选路径，Godot 4.x「上主机」从「需 W4 商业合同」变为「Foundation 官方通道、零软件许可费」，引擎选型风险评估应更新这一条。
- 2027 rollout 是「等官方件」还是「暂不评估」的决策锚：rollout 前不投入主机评估工时，rollout 后按实际官方件再评估。授权前提不变——仍需持厂商授权，对 2D 像素小团队而言移植总成本（厂商签约门槛、porting house 报价）仍是主要门槛，软件许可费归零只是其中一环。
- 「导出模板源码公开 + MIT」意味着将来主机目标基础设施可审可构建，与本机 CPU-only runner 的 CI 化方向不冲突，可作 Foundation 仓库长期跟踪项。

### 建议动作
值得深挖：(1) 引擎选型风险评估更新「主机发行」条目（2027 rollout、MIT 导出模板、授权前提不变），挂「2027 复评」节点，rollout 前不投入评估工时；(2) 盯 Foundation 仓库 export template 源码公开的 commit/PR 作落地进度锚点；(3) 若 2027 真启动主机评估，先向 Foundation 核对授权流程与 porting house 成本——软件许可费为零不等于移植总成本为零。

## 条目 31｜Facepunch Rust 自研引擎弃 Unity — 全 GPU-driven + .NET 11/NativeAOT（服务器端先行公测）

- **类型**：非 AI 游戏实践（引擎技术公告 / 换引擎方法论，厂商 devblog）
- **来源 URL**：https://rust.facepunch.com/news/skin-deep#RustEngine
- **抓取日期**：2026-12-05
- **建议分级**：值得深挖

### 背景定位
Facepunch 月度 devblog「Skin Deep」之 Rust Engine 章节（署名 andre）：Rust（游戏）弃 Unity 迁自研引擎——新引擎在 Facepunch 内部构建、只用于 Rust 一款游戏。12-03 服务器构建上 Steam「new-engine」公开分支，客户端目标年内跟进。窗口口径自注：devblog 落款 03 December 2026，早窗口（>2026-12-04T01:00Z）约 2 小时，以 2026-12-04T18:57Z HN 提交「Rust (game) is being rewritten in C#」（74 pts）为窗口锚点收录。收录边界如实注明：源档只逐字存档 Rust Engine 一节（整期其余章节在原页），网络侧细节出自源档借鉴要点、未逐字存档；「比最快优化原生 SIMD 还快」等性能声明均为厂商自述、无第三方基准；new-engine 分支仅服务器端公测，客户端未开；团队未复测任何声明。

### 机制与数据
- 渐进迁移节奏（方法论核心）：非推倒重写——服务器端先行（12-03 new-engine 公开分支），客户端年内跟进；数周前已悄悄把部分高人口官服切新引擎、玩家无感知——「服务器先行 + 生产环境灰度」的换引擎手法本身可学。
- 渲染层声明（厂商自述）：全 GPU-driven——meshlets、bindless 纹理、两遍遮挡 GPU culling、带 crossfade 的 GPU LOD、受支持硬件上的 mesh shader；仅支持 Vulkan，着色器全部从零重写；Rust 首次 GPU-bound 而非 CPU-bound。
- 脚本层声明（厂商自述）：几乎全部用 .NET 11、合理处 NativeAOT；自称比旧代码库最快、最优化的原生 SIMD 还快；输入延迟与 frame pacing 从底层优先设计（自称史上最低 input-to-display 延迟之一）。
- 引擎哲学：非通用引擎、只服务 Rust 一款；从第一性原理质疑既有假设；决策由测量、实验与公开研究驱动。
- 网络侧（源档借鉴要点，对应 devblog 其余小节、未逐字存档）：自研 RakNet 替代——原版 1000+ 人时延迟爆炸，新版承载约翻倍、多核占用更高待优化；去掉 1024 人硬上限，理论峰值 32,767（ushort 上限，含 2x 队列缓冲）。

### 原文引文
> We’re moving Rust to its own in-house engine. The server build is available today on the “new-engine” branch on Steam. We’re aiming to make the client build available on a similar public branch before the end of the year .

中文转注：Rust 迁自研引擎——服务器构建当天（12-03）上 Steam「new-engine」公开分支，客户端目标年内上同类公开分支（现仅服务器端公测）。

> Over the last couple of weeks, we’ve switched some of our high pop official servers to the new engine without telling anyone. These tests have shown that the new server is quite literally an order of magnitude faster than the old one. We hope to show similarly impressive results on the client when the time comes.

中文转注：数周前悄悄把部分高人口官服切新引擎、未对外告知（生产环境灰度）；称新服务器「确实快了一个数量级」——厂商自述，无第三方基准。

> The result: The new rendering is fully GPU driven with meshlets, bindless textures, GPU culling with two-pass occlusion, GPU LOD selection with crossfades, and mesh shaders on supported hardware. For the first time in its existence, Rust is GPU bound, not CPU bound. The only graphics API we support is Vulkan, and all shaders have been completely rewritten from scratch. Practically everything uses .NET 11 and, where it makes sense, NativeAOT. Code runs faster than even the fastest, most optimised native SIMD code in the old code base.

中文转注：全 GPU-driven 渲染（meshlets、bindless 纹理、两遍遮挡 GPU culling、带 crossfade 的 GPU LOD、受支持硬件上的 mesh shader），仅 Vulkan、着色器从零重写，Rust 首次 GPU-bound；几乎全用 .NET 11、合理处 NativeAOT，「比旧代码库最快最优化的原生 SIMD 还快」——厂商自述。

### 团队关联
- 团队不换引擎（Godot 4.7.2 2D 即是结论）：Facepunch 的规模（常青多人游戏 + 专职引擎组）才够格自研；归档的是方法论而非技术栈——「只换渲染/脚本层、业务沿用」的渐进迁移 + 「服务器端先行公测 + 生产灰度」的验证节奏。平移到团队：重大架构改动（渲染管线、存档格式迁移）同样按「后台先行 → 小流量灰度 → 客户端全量」走，不押单次大切换。
- 「厂商自述性能数字须实测」纪律：本档全部数字（order of magnitude、比 SIMD 快、32,767 人）均为厂商自述、无第三方基准——引用任何厂商性能声明时标注「自述未复测」，以自己基准实测后才进决策；C# + NativeAOT 在 AAA 规模的量产实证极稀缺，值得等第三方评测再下结论。
- 「专用化换性能」在工具链内部通用：构建脚本、导出管线、审计脚本可按「只服务本团队、第一性原理质疑假设、以测量驱动」迭代；日后做服务端 headless 压测/网络层选型，源档 RakNet 分析可回查。

### 建议动作
值得深挖：(1) 把「后台先行 → 生产灰度 → 客户端跟进」写进实验工单验证方式示例（重大架构改动的验收节奏模板）；(2) 「厂商自述性能数字须实测（引用标注『自述未复测』）」作为 research 笔记引用纪律候选，随下次规约 PR 走流程；(3) 跟踪客户端分支年内发布与后续第三方评测，实测数据出现后回填本档结论。

---
