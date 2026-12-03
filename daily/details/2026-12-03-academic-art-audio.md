# 2026-12-03 详尽情报｜学术与美术音频管线（条目 16~24）

> 速览索引：../2026-12-03.md；本文是侦察完整报告的归档展开；源文原文归档见 sources/ 下 2026-12-03-*.md（本 lane 共 9 份：7 篇论文以 -arxiv.md 结尾 + 2 份美术管线工具）。
> 纪律：每条附原始 URL + 抓取日期（2026-12-03）；只录侦察时实际抓到的内容，缺失处明确写「未及抓取」，禁止编造补齐。

本日收录 7 篇 arXiv 论文 + 2 件美术管线工具（均为 GitHub 窗口内新仓库，README 已全文归档）；另有 1 件美术管线工具 sprite-anchor-relay 归 Lane① 开源工具链收录（条目 3，同一仓库两份归档均在 sources/），此处不重复立条。窗口内 v1 五篇（Lumine 2、ArkBench、3AGameFactory-GameBench、PRISM、CounterStrike-25K，v1 均为 2026-12-01 提交）；放宽收录两篇（ContextRenderer v2、SpireBench v2，修订时间 2026-12-01 在窗口内并被 RSS 以 replace announce，收录时已注明）。主线两条：①游戏 agent 的基准/数据/记忆训练（Lumine 2、ArkBench、PRISM、CounterStrike-25K、SpireBench）——其中「双时间尺度/双速记忆」在同日三篇中重复出现（Lumine 2 的近期+情景、PRISM 的双速门控、SpireBench 证明跨局记忆反而不可靠），可视为 12 月游戏 agent 的共识议题与争议点并存；②游戏生产/内容生成基准与生成式渲染（3AGameFactory-GameBench、ContextRenderer）。本日音频管线零收录：cs.SD 窗口内 34 条无游戏直接相关论文（详见文末检索覆盖）。

## 条目 16｜Lumine 2：通关完整 3A 游戏的开放通用 agent

- **类型**：学术论文（arXiv preprint，cs.AI / cs.CL；摘要明文开放权重/对局数据/训练配方/推理引擎，仓库地址未及抓取）
- **来源 URL**：https://arxiv.org/abs/2612.02332
- **抓取日期**：2026-12-03

### 事件与时间线

v1 提交于 2026-12-01 18:01:24 UTC（17,080 KB），17 位作者（Weihao Tan 等）。开放通用 agent：原始像素 → 键鼠动作；24 秒近期历史 + 多分钟情景历史的双时间尺度记忆；自研 SASH（Sliding-And-Sawtooth Hybrid）推理引擎在单张消费级 RTX 5090（与游戏共享）上实时维持任意长会话。

### 数据与证据

摘要级口径：训练 10,000+ 小时 / 134 款游戏；作者自称首个通关现代 3A 完整主线的 agent——Cyberpunk 2077 主线 23.7 小时、Marvel's Spider-Man 2 约 23 小时；新账号下 Genshin Impact 蒙德主线 14.3 小时；训练未见过的 Phantom Liberty 资料片主线亦通关；另有 30+ 游戏（WoW、黑神话：悟空、巫师 3、Diablo IV、Death Stranding 2，及未见过的 Honkai: Star Rail、Phantom Blade Zero）取得数小时级有效进展。分析结论：低层控制不再是主要瓶颈，多模态记忆与上下文学习是下一前沿。指标表未及抓取（正文 PDF 未下载）。

### 各方反应与争议点

暂无（新 preprint）；「首个通关 3A 主线」为作者自报口径（原文措辞 to our knowledge），无第三方复核；单卡 5090 实时推理的硬件门槛使社区复现成本高。

### 适用边界

单机 3A 游戏、像素→键鼠全栈设定；训练与推理均需高端 GPU；2D/独立游戏域、多人对抗、手游触屏域未验证。

### 与本团队关联

整条管线我们跑不动（GPU 门槛），但三点可低配平移：①双时间尺度记忆的接口设计可在 Godot 测试 agent 用「帧窗口 + 关键事件日志」近似复刻；②「录屏 + 键鼠动作」记录格式与我们「实机录像入 MinIO」的验证思路同构，字段设计可参考；③其开放的对局数据若立项可下载至 MinIO research-media 作参考轨迹（不进 Git）。

### 对规约工作流的影响

暂无。

## 条目 17｜3AGameFactory-GameBench：LLM 真实游戏开发能力的全流程基准

- **类型**：学术论文（arXiv preprint，cs.AI；abs 页无代码链接，是否开源未及抓取）
- **来源 URL**：https://arxiv.org/abs/2612.01413
- **抓取日期**：2026-12-03

### 事件与时间线

v1 提交于 2026-12-01 09:44:50 UTC（3,683 KB），32 位作者（Yifan Yang, Bohan Zeng 等，含 Wentao Zhang）。作者称首个覆盖完整生产管线的游戏开发基准：把游戏生产分解为白盒构建 → 独立资产生成 → 试玩与打磨三阶段，既支持阶段级诊断，又保留「最终整合成可玩游戏」为终极评测目标；构建了多个覆盖广泛资产类型与打磨测试的复杂游戏生产案例，逐阶段评测 LLM agent 与 SOTA 生成模型。

### 数据与证据

摘要级口径（各阶段得分表未及抓取，正文未下载）：当前系统远不能可靠产出完整游戏——①对参考的引用一致性（reference consistency）普遍弱；②白盒质量在模型间波动大；③高质量独立资产不保证成功整合进可玩游戏。

### 各方反应与争议点

暂无（新 preprint）；三条结论对「AI 一键生成游戏」叙事是直接降温，但其案例构造的复杂度上限与是否有偏未及抓取，待后续引用与复核。

### 适用边界

LLM agent + 生成模型的全流程评测；「全周期」案例的类型覆盖面未及抓取；评测依赖其自建案例，非公开商业项目实测。

### 与本团队关联

三阶段结构与本团队「exp 构建/小样 → 资产管线（MinIO 导出）→ 实机试玩验证」流程互为镜像，可互相对照查漏；「资产好 ≠ 整合好」支持我们「以可玩整合体为验收目标、逐资产质检只是中间环节」的流程设计；「引用一致性弱」提醒 AI 生成资产与参考风格的比对应作为门禁项而非事后补救。

### 对规约工作流的影响

暂无直接改动；settle_gate 的资产审计（引用一致性校验）与该基准结论同向，后续 research-brief 可引用作学术佐证。

## 条目 18｜PRISM：游戏 VLA 的持久递归隐式流记忆

- **类型**：学术论文（arXiv preprint，cs.AI；项目页 https://teacher-tom.github.io/prism/（摘要中给出，内容未及抓取）；abs 页无代码链接，代码是否公开未验证）
- **来源 URL**：https://arxiv.org/abs/2612.01586
- **抓取日期**：2026-12-03

### 事件与时间线

v1 提交于 2026-12-01 11:34:16 UTC（11,720 KB），10 位作者（Kailing Li 等）。面向实时 3D 游戏 VLA 的记忆增强框架：ReMe-Former 用任务指令与已存记忆把观测与已执行动作编码为隐式记忆 token；GRU 式门控双速更新——短期记忆高频吸收新证据，长期记忆低频巩固短期状态以保留早先事件与任务进度；训练信号为对局视频生成的多粒度历史 QA，无需人工标注。

### 数据与证据

摘要级口径：MCU All 59.0%、MineDojo 44.5%，均超最强基线；其他域内任务与 OOD 评测领先。消融与 OOD 任务明细未及抓取（正文 PDF 未下载）。

### 各方反应与争议点

暂无（新 preprint）；「隐式记忆」无法读出为显式事件日志，出问题时归因成本高，是该方法的结构性质疑点（本团队视角，非论文所述）。

### 适用边界

实时 3D 游戏 VLA 的记忆模块；训练需 GPU；隐式压缩表示不可解释、不可人工修订；评测域为 MCU / MineDojo 类 3D 沙盒任务。

### 与本团队关联

与同日 Lumine 2 互证「双速记忆」是共识设计，但两条实现路线对立：隐式（PRISM，不可读）vs 显式（事件日志，可读）。我们的 Godot 测试 agent 应走显式路线（CPU 可调试、gdUnit4 可断言），隐式路线留给云端模型；「从对局视频自动生成历史 QA 当训练信号」的构造法适用于我们录在 MinIO 的实机录像，做带记忆 NPC 原型时可复用。

### 对规约工作流的影响

暂无。

## 条目 19｜CounterStrike-25K：多智能体模仿学习与共享世界建模的多视角对局数据集

- **类型**：学术论文（arXiv preprint，cs.AI / cs.CV / cs.LG / cs.MA；开源数据集与渲染管线——GitHub + Hugging Face 链接在 abs 页可见，仓库内容未展开核实）
- **来源 URL**：https://arxiv.org/abs/2612.01376
- **抓取日期**：2026-12-03

### 事件与时间线

v1 提交于 2026-12-01 09:31:31 UTC（32,580 KB），独立作者 Anirudhh Ramesh。发布 CounterStrike-25K：约 25,000 玩家视角小时的职业 Counter-Strike 2 对局，约 7,000 场比赛、约 130,000 回合；动机是动作/世界模型多训练于单视角数据，而多 agent 交互需要「同一动作在所有视角一致反映」的同步观测——网络视频难同步、录制真人难扩展、脚本 bot 不像真人。

### 数据与证据

摘要级口径：约 1,250 小时十路第一人称视角全同步（至少双视角约 3,250 小时）；配套音频、replay 导出的操控、游戏状态与事件、玩家/武器分割掩码、相机参数与包围框，选定子集另有真值深度与 3D 姿态；数据集与渲染管线一并发布（https://github.com/AnirudhhRamesh/CounterStrike-Dataset 、https://huggingface.co/datasets/ArnieRamesh/CounterStrike-Dataset）。

### 各方反应与争议点

暂无（新 preprint）；职业对局素材的版权与许可条款未及抓取——数据再分发/商用前必须核实，本团队引用前也要过许可关。

### 适用边界

CS2 单域、职业玩家行为分布、FPS 视角；管线依赖 Source 引擎 replay 系统的可靠回放；对非对称信息游戏、回合制域不直接适用。

### 与本团队关联

规模我们做不了，但「replay → 同步多视角 + 状态标注」的管线思路直接适配 Godot：Godot demo 回放可从同一次实机录像生成任意机位视角，同样的数据结构可在自家 demo 以极小规模复刻（录像与标注入 MinIO，manifest 进 Git）；多 agent 模仿学习 + 共享世界建模是以后做多人对抗 NPC 的数据基础，先按此格式攒自有数据。

### 对规约工作流的影响

暂无。

## 条目 20｜ContextRenderer：交互式游戏世界的动态上下文生成式渲染（经 v2 放宽收录）

- **类型**：学术论文（arXiv preprint，cs.CV / cs.GR；abs 页无代码链接，是否开源未及抓取）
- **来源 URL**：https://arxiv.org/abs/2611.25838
- **抓取日期**：2026-12-03

### 事件与时间线

v1 提交于 2026-11-19 09:53:53 UTC（31,856 KB，早于常规窗口），v2 于 2026-12-01 15:17:19 UTC 修订（35,473 KB）并在窗口内被 RSS 以 replace announce，按放宽规则收录。10 位作者（Runze Wang 等）。自回归视频扩散框架，把视频模型当「生成式渲染器」，将引擎代理表示（engine proxy）渲染成精细观测；三个组件：DCL（Dynamic-Context Learning，chunk 级交互监督）、RHC（Recurrent History Compression，有界 token 预算内跟随条件更新并保持视觉连续性）、CRFA（Cross-Representation Flow Alignment，经共享高保真重建连接代理重建与外观/交互变化）；配套 WorldPrism 数据集（agent 建造世界 + AAA 对局 + 开源视频，含对应渲染与 chunk 级标注）。

### 数据与证据

摘要级口径：GWM-Bench 与 Solar-Bench 上重建与视觉质量提升；定性结果展示变化 prompt 与主体参考下的分钟级交互渲染。具体指标数值、v2 相对 v1 的改动均未及抓取（正文未下载，未逐版 diff）。

### 各方反应与争议点

暂无；「生成式渲染」的实时性与成本口径摘要未披露，分钟级时长意味着尚不能支撑长会话，是路线现状的主要保留意见。

### 适用边界

只负责世界模型视觉生成侧，不负责游戏逻辑演化；训练与推理均为扩散级算力；跨代理表示泛化仅在其评测的两个 benchmark 上验证。

### 与本团队关联

架构分工正好适配本团队：引擎侧（代理表示、逻辑演化）CPU 可跑——用 Godot 产出并导出代理表示是我们的强项，视觉渲染留在云端扩散。若立项 exp 小样，验证点是管线连通性而非画质：2~4 个 chunk 的「Godot 导出代理表示 → 云端渲染」往返，确认 chunk 级条件的导出协议与回读断言（gdUnit4 校验结构一致性）。

### 对规约工作流的影响

暂无。

## 条目 21｜ArkBench：LLM agent 能否在组合决策空间中发现协同

- **类型**：学术论文（arXiv preprint，cs.AI；abs 页无代码链接，是否开源未及抓取）
- **来源 URL**：https://arxiv.org/abs/2612.00888
- **抓取日期**：2026-12-03

### 事件与时间线

v1 提交于 2026-12-01 04:05:16 UTC（5,320 KB），7 位作者（Tianai Sheng 等）。基于 Arknights 的可并行模拟器 + 视觉解耦 agent 接口，量化「协同感知」：agent 能否利用卡片组合产生的增益，评测优势组合与空间组合（选人与站位）两个维度。

### 数据与证据

摘要级口径：难度 12 下评测 8 个模型、112 个有效对局；446 份专家实战末期对局记录（折合 325 小时专家对局），固定其中 403 份估计联盟对（alliance-pair）权重供优势组合分使用。摘要称分析识别出了观察到的失败模式，具体内容未及抓取（正文未下载）。

### 各方反应与争议点

暂无（新 preprint）；模拟器与权重数据是否随论文公开未及抓取。

### 适用边界

Arknights 单域、塔防部署类组合决策；摘要语境是 LLM agent 协作（ overlooking dependencies / 不兼容选择 / 无法维持共同计划）；结论外推到其他组合机制未验证。

### 与本团队关联

「用专家对局数据校准组合权重，再拿组合分评 agent」的构造法 CPU 侧可复现；我们 Godot demo 若做带羁绊/组合机制的玩法，验收断言可直接按「组合分」设计（gdUnit4 断言数值口径与专家基线）；可并行模拟器契合 CI 批量评测的形态。

### 对规约工作流的影响

暂无。

## 条目 22｜SpireBench：用 Slay the Spire 评测 agentic 模型长程策略（经 v2 放宽收录）

- **类型**：学术论文（arXiv preprint，cs.AI / cs.CL / cs.LG；abs 页无代码链接，是否开源未及抓取）
- **来源 URL**：https://arxiv.org/abs/2610.12596
- **抓取日期**：2026-12-03

### 事件与时间线

v1 提交于 2026-10-08 18:18:19 UTC（2,011 KB，早于常规窗口），v2 于 2026-12-01 17:53:26 UTC 修订（8,576 KB）并在窗口内被 RSS 以 replace announce，按放宽规则收录。2 位作者（Scott C. Lowe, Sander W. Keemink）。作者称首个让模型完整游玩原版商业 roguelike 卡牌构筑游戏 Slay the Spire 的 harness：完整一局而非单场战斗，牌组构筑天然把「长程策略」变成「构建未来行动空间」；20 个 LLM 在游戏最高难度下评测，并附谜题套件与术语改名对照实验。

### 数据与证据

摘要级口径：前沿模型胜过启发式基线、追平平均人类玩家、远落后专家；差距随局长拉大——最强模型第一幕胜率与专家相当，之后被拉开；区分强弱模型的是短期决策质量；所有模型都误判中期风险（保血量而非追求能变强的更大收益）；谜题套件独立印证：收益越远判断越差，即使结果确定；术语改名实验证明部分性能依赖对游戏的先验记忆；跨局记忆常错且过度谨慎，模型不能可靠地从自己写的记忆改进。20 个模型的具体型号、胜率表与 v2 相对 v1 改动均未及抓取（正文未下载）。

### 各方反应与争议点

暂无；「完整一局商业游戏」的评测设定对基准饱和问题是直接回应，但单域结论外推到实时游戏未验证。

### 适用边界

回合制卡牌构筑单域、LLM agent；未测非 LLM 架构；实时性与多模态感知不在评测范围；harness 依赖原版游戏可编程接口，迁移需适配目标游戏。

### 与本团队关联

①术语改名去先验污染评测法直接可用：我们自建评测集时应改名/改数值再测一遍，防「背题」虚高；②「跨局记忆不可靠」约束带记忆 NPC 设计——记忆写入必须配「记忆 vs 实况」校验断言（gdUnit4），不能盲信 agent 自己写的记忆；③回合制完整一局 harness 与 Godot headless 回合制 demo 形态兼容，可低成本仿制自有长程评测。与 12-02 收录的 AlphaDefect（STS2 上 RL 达专家级）形成 LLM vs RL 对照证据链：同一游戏域，RL 能到专家、LLM 追平平均人类，选技术路线时的关键参照。

### 对规约工作流的影响

暂无。

## 条目 23｜pixelkit：零依赖 TypeScript 图像转像素画库（OKLab 调色板优先投票）

- **类型**：开源库 / 美术管线工具（TypeScript，MIT，npm `@techbypixel/pixelkit` 0.1.0，零运行时依赖）
- **来源 URL**：https://github.com/TechByPixel/pixelkit
- **抓取日期**：2026-12-03（子包 README 全文归档：sources/2026-12-03-pixelkit-image-to-pixelart.md）

### 事件与时间线

仓库创建 2026-12-02T03:44:49Z（北京 11:44），当日 push 至 06:42Z，窗口内。路径：`frameSubject`（alpha 抠主体，linear light + premultiplied alpha 重采样 analysisFactor×，默认 8）→ `quantizeOklab`（OKLab 直方图加权 k-means）→ `downsamplePaletteVote`（逐 cell 投票，格心权重高）→ `cleanup`（≤8 轮）→ 可选 1px 描边；确定性无随机数。

### 数据与证据

README 基准（9 管线同图对比，脚本在 apps/benchmark）：单色 cell 类管线保明暗对比 92–102%，box 平均仅 73–83%（64–96px）；cleanup 单步增益最大——1–2 像素碎簇占比从 41–64% 降到 5–24%。参数结论：24–32 色足够 128px 角色（48/64 无增益）；analysisFactor 4 比 8 快 1.2–1.8× 观感几乎一致；dither bayer-4/8 帧间稳定；内存约 16B/源像素（4096² ≈ +270MB）。

### 各方反应与争议点

暂无（stars 1 新包）；仅实测 AI 生成角色/武器图，扁平矢量/照片/3D 渲染未测；细于半输出像素的线会投票失败消失；定位"干净初稿"不替代画师。

### 适用边界

alpha 只出 0/255；ESM-only、TS 5.7+、Node 18+；无动画支持（逐帧 + 共享 palette）；输出帧边长上限 1024。

### 与本团队关联

给「参考图/AI 产出 → 像素 sprite」的入管线前环节提供可复现的确定性转换（CPU-only、CI 可跑）；「先建一次共享调色板再逐帧映射」直接可用于团队 Aseprite 逐帧工作流的调色板一致性；`{ height: 128, colours: 32, cleanup: { contrast: 0.15 } }` 是现成小样起点。

### 对规约工作流的影响

暂无。

## 条目 24｜sigil-loom：6 种 seedable 2D 法术特效程序化生成（导出 Godot 4 / Aseprite / PNG 序列）

- **类型**：开源仓库 / 美术管线工具（JavaScript，MIT；离线浏览器工作台 + GitHub Pages 在线版）
- **来源 URL**：https://github.com/sar1241/sigil-loom
- **抓取日期**：2026-12-03（README 全文归档：sources/2026-12-03-sigil-loom-procedural-vfx-spritesheet.md）

### 事件与时间线

仓库创建 2026-12-02T23:52:38Z（北京 12-03 07:52），push 至 12-03T00:14:39Z，窗口内。纯前端 Canvas 2D 离线工作台：6 种 seedable 法术（orrery/cinder/glacier/tempest/bloom/rift），Remix 换 seed、自选 ink；Loop 与 One-shot（起止透明帧）两模式；帧数/帧率/瓦片尺寸自选。

### 数据与证据

README 级口径：导出五路——Godot 4（PNG + .tscn 内含 AnimatedSprite2D）、Unity（.aseprite）、Phaser 3（atlas + 动画 JSON）、PNG 序列、通用 sprite sheet（atlas JSON 含每帧左上坐标/尺寸/毫秒时长，先行后列）；每次导出 ZIP 带 recipe.json 可复开（Open recipe）；运行时 API `SigilLoom.recipe({spell, seed, ink})` + `SigilLoom.draw(ctx, recipe, phase, size)`，phase 每 +1 完成一圈；MIT 且明文覆盖**生成物商用**。

### 各方反应与争议点

暂无（stars 0 新仓库）；仅 6 种预设法术类型，自定义需改 spells.js；程序化几何风格与手绘像素特效有风格差；无头批量导出路径 README 未写明（在线工作台是交互式单次导出）。

### 适用边界

CPU-only（Canvas 2D）；风格收窄；批量/无头导出需自行包装。

### 与本团队关联

无 VFX 画师的小队零成本拿法术特效帧：Godot 4 导出（.tscn + PNG 同目录）与团队引擎直连；「seed + recipe.json 可复现」契合「实验先行、沉淀收敛」的资产形态；要进 Aseprite 二改走其 .aseprite 导出格式。

### 对规约工作流的影响

暂无。

## 检索覆盖

### 渠道与查询

- 渠道：arXiv RSS 四路——rss.arxiv.org/rss/cs.AI（约 1,277,525 B）、cs.CV（约 1,049,950 B）、cs.LG（约 1,111,278 B）、cs.SD（约 73,550 B），均含本窗口 announce；export.arxiv.org 已知 403，未使用。每篇候选另抓 https://arxiv.org/abs/<id> 逐篇核实（本 lane 7 篇 abs 页全部抓到）。
- 关键词：约 50 条正则（game / gaming / gameplay / pixel art / sprite / level generation / playtest / roguelike / chiptune / music generation / sound effect / LLM agent / multi-agent / VLA / world model / render 等），四路 RSS 合计命中约 264 条，逐条过标题+摘要排查。

### 收录判定

- 严格窗口（v1 提交 2026-11-30~12-03）5 篇：Lumine 2（2612.02332）、ArkBench（2612.00888）、3AGameFactory-GameBench（2612.01413）、PRISM（2612.01586）、CounterStrike-25K（2612.01376），v1 均为 2026-12-01。
- 放宽规则（v2 修订在窗口内且被 RSS 以 replace announce）2 篇：ContextRenderer（2611.25838，v2 2026-12-01）、SpireBench（2610.12596，v2 2026-12-01），条目内均已注明 v1 日期。

### 去重

- 12-01 已收录且本窗口重现：Apprentice（2611.37849）、ZETA（2611.36517）——已跳过。
- 12-02 已收录九篇（LLMEGQT 2611.41413、NES chiptune T2M 2611.38394、AAAWorld 2611.38800、LiveCraft 2611.40397、Alpha-Kitten 2611.40291、AlphaDefect 2611.31076、TextCraft 2611.41328、MOBA drafting 2611.38325、PAPify 2611.40102）未在本窗口重现，无重合。

### 音频管线负发现

cs.SD 窗口内 34 条逐条检查，无游戏直接相关论文，本日音频 lane 零收录。近似项三条不收录（通用音乐域、非游戏导向）：Mureka-Synth（2612.01613，1B DiT 零样本歌声+乐器合成）、MiguMusic（2612.01638，双 codebook 整曲生成）、STRAdi（2612.01513，实时小提琴转写）。

### 考虑过未收录（16 条，附原因）

- Semi-Strongly solved（2411.01029）：v3，v1 2024-11 过旧且修订不在窗口。
- FM-Bench（2608.18423）、ACT-Eval（2608.04240）、G-Skin（2608.01726）：v1 2026-08，修订不在窗口，重要性不足。
- PoolBot（2612.01696）：机器人优先，游戏仅应用场景。
- QUADify（2612.00535）：3D 四边形网格重拓扑的艺术家工作流，非游戏管线直接。
- Video Models as Generative Renderers（2612.02428）：图形学立场论文，与 ContextRenderer 同主题但无游戏实证。
- HouseBench（2612.01873）：住宅平面图生成基准。
- WeaveMX（2611.35783，v2）：MAS 资产编排，游戏间接。
- EvoSkill3D（2611.38648，v2）：3D 编码 agent，非游戏。
- MotionGraphicsBench（2611.10592，v3）：Lottie 动画生成。
- Tiresias（2611.10392，v2）：世界模型规划，游戏间接。
- Semantic Forcing（2611.41909，v2）：流式交互视频。
- Who Drew That Pixel（2612.00307）：图像到代码归因。
- PrevisWorld（2612.02018）：影视预演（previs）。
- TerminalWorld Multimodal（2612.00173）：TUI 环境，游戏仅作示例。

### 美术/音频管线检索覆盖

- 渠道：GitHub Search API `/search/repositories?q=<关键词>+created:>=2026-12-01`，多批关键词（pixel art / sprite / palette / aseprite / image-to-pixel / chiptune / sound effect / LUFS / audio 等，查询串 URL 编码，批间 sleep 6–7 s 规避限流）；候选逐个经 `/repos/<owner>/<repo>` 核创建时间/语言/license/topics，再 curl 直取 raw README 全文核读。
- 收录判定：3 仓库均创建于 2026-12-02、在 12-02 晨扫后的窗口内——sprite-anchor-relay（11:49:24Z）、pixelkit（03:44:49Z）、sigil-loom（23:52:38Z），三份 README 均已全文逐字归档到 sources/。
- 音频线补充：GitHub 侧 chiptune / LUFS / 音效管线的窗口内新仓库候选全部未达收录线（原因见下节）；cs.SD 负发现见上节——本日音频 lane 零收录为双渠道一致结论。

### 管线考虑过未收录（7 条，附原因）

- CHIPTRACK（Serëja）：M-VAVE FM-1 硬件专用五轨 chiptune tracker（固件 .fwsc + 浏览器版），团队无该硬件；license NOASSERTION（含两个授权鼓组音源），不可直接落地。
- DotPikouf（tt8iga）：MCP-native 像素编辑器，概念契合但仅 Windows x64 二进制、无 release 包，本机 Debian 无法验证执行。
- chiptune.lab：12-01 已是基线仓库（非窗口内新），★0，仅零星 push。
- pixelsmith：12-01 基线仓库，且主题与 12-02 已收录的 ai-pixel-art 条目重叠。
- pixloom / tile-atlas / dynamic-faces：窗口内新仓库但 README 无可操作参数/基准数据，成熟度低于收录线。

### 未及抓取清单

- 论文：7 篇 abs 页全部抓到，无缺失条目。
- 全部条目的正文 PDF/HTML 均未下载（各条与各源文归档已注明）；由此未及抓取的具体内容：各论文指标表与消融明细、Lumine 2 的仓库地址、PRISM 项目页内容与代码公开状态、SpireBench 20 模型型号与胜率表、ContextRenderer 的 v2 逐版 diff 与指标数值、CounterStrike-25K 的许可证条款与 GitHub/HF 仓库内容。
- 管线侧：3 个仓库的 raw README 全部抓到、无缺失；未及抓取的内容——sprite-anchor-relay 的 workstation ZIP（releases 产物未下载实测）、pixelkit 的 apps/benchmark 脚本与基准页、sigil-loom 在线工作台的实际导出产物（无头导出路径未验证）。
