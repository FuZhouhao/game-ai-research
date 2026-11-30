# 2026-11-28 详尽情报｜音频与发布（条目 24~26）
> 速览索引：../2026-11-28.md；本文是侦察完整报告的归档展开；源文原文归档见 sources/ 下 2026-11-28-*.md。
> 纪律：每条附原始 URL + 抓取日期（2026-11-28）；只录侦察时实际抓到的内容，缺失处明确写「未及抓取」，禁止编造补齐。

## 条目 24｜Tonequill：无音频模型无 GPU 无云——Claude 经 MCP 用「JSON+确定性合成器」做音效与 Tracker 音乐

- **类型**：开源工具（GitHub 仓库 + MCP server）
- **来源 URL**：https://github.com/XblissDen/Tonequill
- **抓取日期**：2026-11-28（README 全文已抓取，源文归档 sources/2026-11-28-tonequill-mcp-audio-studio.md）

**事件与时间线**：Tonequill（仓库创建于 2026-11-26）的定位是「本地开源音频工作室」：不接任何音频生成模型、不要 GPU、不上云——"every sound is a small JSON file + deterministic synthesizer"。Claude 经 MCP 工具读写这些 JSON，rand/pick 等随机原语全部掷骰可复现（同 seed 同结果），所以同一份音效定义在任何机器上渲染出逐比特相同的音频。

**数据与证据**：四条替代「Claude 听不见」的回路：符号推理（直接操作记谱参数）、audit 文本报告、render_preview 频谱/波形报告、真人试听后翻译回机器可读反馈。支持 tracker 记谱、调性锁定、响度分类目标。MIT 许可。README 提到姊妹项目 Dotquill（像素向）——与条目 1 Celgrid 的「索引网格」思路同源：把生成问题翻译成 LLM 擅长的符号操作。

**各方反应与争议点**：上限明显——确定性合成器的音色丰富度不及生成式模型，拟真环境音/人声/复杂配乐做不了；但换来的是完全可 diff、可版本控制、可进 Git 的音频「源码」，与团队「大资产不进 Git、源进 Git」的分工天然契合。

**与本团队关联**：直接补我们音频管线的空白（当前工作流音频环节只有 ffmpeg 转码）：JSON 定义进 Git、渲染产物（wav/ogg）进 MinIO——与规约的资产分层完全对齐；四条「听不见」替代回路正是我们与音频 AI 协作的通用方法论。

**对规约/工作流的影响**：音频规约候选条目：确定性符号管线（JSON 进 Git、渲染产物进 MinIO）作为音效/BGM 小样首选；与条目 25 music-skill 合并做小样评估。

## 条目 25｜music-skill v0.10.0：两天三版（v0.7.0→v0.10.0），Surge 补丁重测 + held-note 词族扩张

- **类型**：开源工具（GitHub 仓库 release）
- **来源 URL**：https://github.com/owoevan-dev/music-skill/releases/tag/v0.10.0
- **抓取日期**：2026-11-28（release notes 全文已抓取，源文归档 sources/2026-11-28-music-skill-v0100-surge-held-notes.md）

**事件与时间线**：昨日（条目 18，2026-11-27）刚记过 v0.7.0（293★、MIT、2026-11-02 创建），今天 v0.10.0（11-26 发布）已落地——两天连跳三个 minor。本版两件事：Surge 音色补丁重测与 held-note「持续音」字符词族新增（decays / darkens / pitch steps / swings / inharmonic 等，让文案里的持续音描写有直接映射）；`sounds` 命令新增 `--character` / `--without` 按角色筛音色。

**数据与证据**：1,323 个 Surge 补丁按实际八度重新测试四参数（覆盖性与修正量都可观）；FluidSynth 2.6.3 在列。「两天三版」的节奏既是活力信号也是不稳定信号——依赖它的流水线应锁 tag 而非追 head。

**各方反应与争议点**：快速迭代下 API 稳定性存疑（minor 连跳意味着接口在动）；1,323 补丁重测是覆盖率的诚意，但「按实际八度重测」本身说明此前参数有系统性偏差——已有用户在用的话需复验旧产物。

**与本团队关联**：与条目 24 同属「符号化音乐管线」：music-skill 走 SoundFont 合成、Tonequill 走自研合成器，都是 JSON/文本驱动、可进 Git。我们做音频小样时两者可对照评估（音色丰富度 vs 确定性/可控性）。

**对规约/工作流的影响**：与条目 24 合并列入音频小样评估；规约条目：快速迭代的开源工具依赖须锁 tag（本例为实证）。

## 条目 26｜claude-game-publishing-playbook：单人开发者用 Claude 打通 Steam/Epic 发布全流程的实战笔记

- **类型**：开源仓库（实战手册/技能包）
- **来源 URL**：https://github.com/plgArtC/claude-game-publishing-playbook
- **抓取日期**：2026-11-28（README 全文已抓取，源文归档 sources/2026-11-28-claude-game-publishing-playbook.md）

**事件与时间线**：仓库创建于 2026-11-27，作者 plgArtC 自述以 Claude Code 走过 "dozens of releases" 与 Epic 审核周期，把发布运维经验沉淀成 11 个 skills：SteamPipe 上传、ISteamUGC 创意工坊、BuildPatchTool 补丁、AAB 封测、发布打包、营销素材、AI 披露声明等；模板含 .vdf 配置、key-tracking.csv（密钥台账）、隐私政策模板。

**数据与证据**：11 个 skills 与模板清单为 README 自述；立场声明「商店文档与本仓库冲突时商店赢」——对手册时效性的诚实标注；MIT 许可。无第三方成功案例背书（刚发布）。

**各方反应与争议点**：单人自述经验、无社区验证；但「发布运维」正是所有 AI 游戏开发工作流（含我们的）的共同空白——工具链讨论很多，上架运维讨论很少。

**与本团队关联**：我们的工作流停在「Demo 包上传 MinIO build-exp」，之后的人工发布环节没有沉淀。这个仓库给出了发布环节技能化的具体形态（SteamPipe/工坊/补丁/AI 披露），是我们构建自己发布规约的现成参考底稿。

**对规约/工作流的影响**：已记入 dev-standards 发布运维章节候选（模板参考、技能形态参考，人工评审后才落地）；不直接照搬——商店条款以官方文档为准。