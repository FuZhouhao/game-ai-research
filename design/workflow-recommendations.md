# 工作流推荐｜当前工具盘点 → 可串联管线 → 改进建议

> 版本 v0.1（2026-11-27 首版，随每日雷达动态迭代修订）。
> 定位：把 `research.md` 基线调研映射到**本机真实工具链**上，输出能落地的最佳实践工作流与改进清单。所有条目为草稿，人工评审后才算定论。

## 1. 现状盘点：真有什么

### 1.1 无头工具链（runner-toolchain.md 实况，2026-11-07 实测）

| 能力 | 工具 | 版本 | 备注 |
|---|---|---|---|
| 引擎 | Godot | 4.7.2 | `~/.local/bin/godot`，`--headless` 实跑过，三套导出模板在位 |
| 像素美术 | Aseprite | 1.x 自编译 | `--batch` 可用；许可证限内部使用 |
| 图集打包 | free-tex-packer-cli | 0.3.0 | 四个调用坑已入 runbook（对象数组/folders 键/预建目录/导出器字符串） |
| 地图 | Tiled | 1.11.0 | 无头需 `QT_QPA_PLATFORM=offscreen` |
| 3D/渲染 | Blender | apt 版 | `--background`，CPU-only 默认 Cycles-CPU |
| 音视频 | ffmpeg / magick | apt 版 | 转码/序列帧/图集后处理 |
| CI | Gitea Actions + act_runner | v5.4.1 | CPU-only，编译需 `nice -n 15 + --parallel ≤2`（热约束） |
| 存储 | MinIO (`mc` alias game-minio) | — | 桶分工见团队规约 §2 |
| 采集 | yt-dlp、curl+REST | — | `tea` 未装（明确不用），GitHub/Gitea 走 REST |

### 1.2 Claude Code 侧能力（本会话实证）

| 能力 | 内容 | 与 research.md 推荐的对应 |
|---|---|---|
| **godot-ai MCP**（~48 个工具） | 编辑器控制全套：scene/node/script/theme/tilemap/animation/particle/navigation 管理、`editor_screenshot`、`test_run`、`batch_execute`、`project_run`、`logs_read` | 正是「MCP engine bridge」推荐项，**已就位但需确认编辑器插件连接方式**（`session_activate` 暗示要开 Godot 编辑器实例） |
| **godot-prompter 专项代理**（9 个） | game-architect / game-dev / csharp-engineer / animator / ui-designer / shader-author / tools-engineer / performance-profiler / code-reviewer | 多角色工作室的**轻量落地版**——不必上 49-agent 框架，按需召唤专项代理即可 |
| **godot-prompter 技能库**（~60 个） | 2d-essentials、state-machine、save-load、dialogue-system、export-pipeline、godot-testing、localization、procedural-generation… | 相当于「godot-skills 1.1.0」同类物，已内建 |
| fetch MCP / WebSearch / WebFetch | REST 调用 + 网页抓取 | Gitea/MinIO/GitHub REST 通道 |
| 上下文纪律 | 分块读、子代理隔离、带焦点压缩 | 团队规约已有 |

### 1.3 已跑通的管线（本次建立）

- **每日雷达管线**：cron 触发 → 3 路并行侦察代理 → `daily/YYYY-MM-DD.md` 增量捕获 → commit + push 到 github.com/FuZhouhao/game-ai-research。
- 与团队 Gitea `research_collect.yml`（每周一/周四 RSS/GitHub Trending）互补：本管线是**日更 + 更广域**，团队管线是**周更 + 结构化 PR**。

## 2. 差距分析：research.md 推荐栈 vs 本机实况

| research.md 推荐 | 本机现状 | 判定 | 行动 |
|---|---|---|---|
| MCP 引擎桥（godot-mcp 等） | godot-ai MCP + 9 专项代理 + 60 技能 | ✅ 超出 | 验证编辑器连接，写进规约 §代码阶段 |
| 契约式任务下发 | Gitea 工单模板已有（experiment/settled_feature/research-brief） | ✅ 对齐 | 补「契约字段」：验收命令、触点文件白名单、禁止清单 |
| 多 agent 工作室（49-agent 框架） | 9 个专项代理按需召唤 | 🟡 轻量版够用 | 不引入重型框架；先用专项代理跑一个真实 exp 验证 |
| AI 2D 资产生成（SDXL/Flux 本地） | **无 GPU，无法本地跑扩散模型** | ❌ 硬缺口 | 见 §3.2 资产管线的 CPU-only 现实路径 |
| AI playtest（headless 自动试玩） | godot `--headless` + gdUnit4 式测试可串 | 🟡 可组装 | 用 godot-ai `test_run` + `editor_screenshot` + LLM 截图判读组一个 exp |
| 音频生成管线 | 只有 ffmpeg（处理），无生成 | ❌ 缺口 | 短期走云 API 小样；关注 sfx 生成工具动态（雷达持续追踪） |
| 政策合规（Steam/Itch AI 披露） | 无流程 | ❌ 缺口 | 规约 §发行阶段落一条「AI 披露检查」 |
| 模型选型 | research.md 有总表 | ✅ | 规约引用，不复制 |

> 2026-11-27 更新（开源工具链侦察回报）：
> - 「音频生成管线 ❌ 缺口」判定松动——owoevan-dev/music-skill（MIT，293★）走「逐音符写乐谱→渲染→混音」非生成模型路线，全程离线 CPU，直接输出 Godot 认的 loop 元数据 WAV/Ogg；音频缺口可部分闭环（daily/2026-11-27.md 条目 18）。
> - 「AI playtest 🟡 可组装」新增参考实现：msveshnikov/claude-game-pipeline 的 `--autotest` 自玩+截图巡游（技术栈同构，条目 16）；RainBowLuoCS/Gamer VLA（真实键鼠动作，无 GPU 仅跟踪，条目 20）。
> - 测试框架版本动作：gdUnit4 v6.2.3 修复 Godot 4.7 字号问题，CI 应升级（条目 22）。

> 2026-11-27 更新（业界实践与政策侦察回报）：
> - 「政策合规 ❌ 缺口」有数据支撑且已有草案落点：Steam 新作 AI 披露率 10 月达 49.9%~54.3%、小游戏披露率反而更高（条目 30）——披露已成常态操作，规约 §6「从第一版如实勾选」方向被验证。
> - 新增落地动作：资产审计加「AI 来源字段」+ AI 产物登记提示词版本（条目 29/27）；AI playtest 截图断言须覆盖表现层（条目 27「测试全绿但主角贴地爬行」）。

> 2026-12-01 更新（12-01 雷达四路回报，daily/2026-12-01.md）：
> - 「AI 2D 资产生成 ❌ 硬缺口」的下游环节可用 CPU 闭环：AI 像素清洗链成型——生成 → 确定性调色板粗洗（aseprite-reduce-colors）→ CNN 机检（pixel-artist-skill）→ 人修，粗洗与机检全 CPU 可进 CI 门（条目 9/4，配套图集校验条目 12）。
> - 「多 agent 工作室」轻量版判定不变，但出现可直接对照的组织模板：49-agent 工作室 CLAUDE.md↔AGENTS.md 移植层（条目 2）。
> - 政策面新增观察点：Steam 社区「Games Without AI」无 AI 认证游戏节（11-25~12-06），AI 披露 vs 社区认证呈双轨，对转化率的影响值得跟踪（条目 18）。

> 2026-12-02 更新（12-02 雷达五路回报，daily/2026-12-02.md）：
> - 「音频生成管线 ❌ 缺口」再松动，出现三条 CPU 路线：SDFX 在 DAW 内嵌 MCP 让 agent 操作真实音频工程（条目 8）；chomp 补 SFX 清洗 + 响度归一后处理段（条目 35）；NES chiptune 文本到音乐再证符号路线（条目 22）。
> - 「AI playtest 🟡 可组装」获四个参考实现与一个共识：game-qa-agent（oracle + 埋 bug 验证）、SpireStage（测试卫生学）、dsh-turing-complete（文件桥接管真游戏）、LiveCraft（工具接口胜纯视觉 1.7-2.7×）——「状态通道优先」四流派会师（条目 3/44/49/24）。
> - 「多 agent 工作室」出现两种冲突解对照模板：GameSwarm 文件所有权切片（2.3-2.8×）vs godot-kanban-console 写权限单角色 + 冲突锁 30 分钟自动释放（条目 6/9）。

> 2026-12-03 更新（12-03 雷达五路回报，daily/2026-12-03.md）：
> - MCP/agent 选型口径新增 **$/success**：mcp-bench（已存档未收录）反直觉结论——无 MCP 对照臂最快最省（$0.157/success），自建 MCP 臂 ≈1.7×（$0.262）；先问「要不要服务器」再问「用哪个 MCP」；其基准三重校准（隐藏评分器 + 任务重放 + 专有平台基准）可作自建评测的方法论模板。
> - 「音频生成管线 ❌ 缺口」出现第四条 CPU 路线 salt（条目 42）：.slt 符号谱进 Git、渲染 WAV 进 MinIO，薄 MCP 正面样本；缺口判定维持不变（音频基建为零），候选已四件（music-skill/SDFX/chomp/salt）。
> - gdharness 工具契约红线（已存档未收录）：写入类工具返回引擎**事后真实状态**，绝不回显请求参数——「已发送」≠「已生效」。
> - godot-ai-skill 文档防腐 CI（已存档未收录）：文档引用失效即 CI 红，防 agent 面文档腐化。
> - godot-starter-gda 检索基准线（已存档未收录）：hit@5=0.88 / MRR=0.74，文档检索类小样的对照参考线。
> - 侦察口径三项经验：gameschart 域名过期（ERRP 页）死链弃录不臆测；GitHub Trending 连续无游戏项目→降频周查；arXiv cs.SD 34 条无游戏直接相关论文→音频类雷达降周频专题化。
> - Web 导出体积预算卡口候选：godot-web-size-report（条目 4）单文件 Python 零依赖，`--budget-mb` 超限 exit 1（实测官方模板 wasm 39.5MB raw / 8.0MB brotli-9）——settle_gate 构建步骤的现成体积预算门。

> 2026-12-04 更新（daily/2026-12-04.md）：
> - skills 生态同日成谱系（条目 2/3/4/5/6）：godot-skills 1.1.2（MIT，64★，Godot 4.7.2 版本精确匹配本机引擎）、blender-skills 1.4.1（MIT，4670★）、rust-blender-mcp（Apache-2.0）、aseprite-studio-mcp（MIT，GUI WebSocket + Staged CLI 双模式）、stackproof（MIT，162 任务基准实测）——引擎/3D/像素三域同日齐更新。
> - stackproof「版本锚定 + 可重跑基准」进自建 skill 验收标准候选：SKILL.md 标注适用版本、验证任务可重跑、产出可 diff。
> - aseprite-studio-mcp 的 run_lua 与薄 MCP「不接受动态代码」红线冲突：Staged CLI 模式合规可选，GUI 桥 run_lua 在规约收紧前不装。
> - 「音频基建为零」补位候选新增两件：purplemaple（条目 21，CC 循环 BGM）+ pocket-counter（条目 22，Godot SFX addon），与 salt 符号路线并列。

> 2026-12-05 更新（daily/2026-12-05.md）：
> - MCP 供应链风险首次量化（条目 2 mcp-surface-lock）：94% MCP 服务端可直接访问文件系统、128,847 个声明工具面仅 5,604 有锁文档（发布方声称、本次未跑）——「薄 MCP 白名单」规约方向被业界数据背书。
> - 「MCP 引擎桥 ✅ 超出」判定补供应链维度：能力超出 ≠ 可直接装，接入评审新增五查（license/安装面/动态执行面/维护活跃度/出域面，见 §3.4 与规约 §2），条目 1 safety-hooks 作运行时兜底、条目 3 blender-ai-mcp-addon 作反面教材（execute_code + 刷星三件证据）。

## 3. 推荐工作流（按优先级）

### 3.1 情报→实验闭环（最高优先，已具备全部件）

```
每日雷达（本仓库 daily/）
  → 值得验证的情报 → 建 Gitea research-brief 工单（引用 daily 条目 URL）
  → 从 main 切 exp/* 分支（引用 research-brief 编号）
  → 实验沉淀时回填 research-brief 评论「哪些资料真正帮上忙」
```
改动成本≈0，只差执行纪律。**建议把「每日筛 1~3 条建 research-brief」写进每日雷达流程。**

> 2026-11-28 更新（C 路学术回报，daily/2026-11-28.md）：内容生成类实验须自带「agent 试玩→可玩性评分→再生成」回路——Play2Evolve 首次跑通完整闭环（GameCraft-Bench 60.05 vs 基线 50.81/52.46；人工评分 3.67 vs 2.38/2.43），评分 agent 与生成 agent 分离以防自我偏好；三阶段划分（初始化→精修→进化）可直接当 exp 分支阶段模板（条目 19）。

> 2026-12-03 更新（daily/2026-12-03.md）：实验工单模板吸收「对齐验收（基线）先行 + 改进项分层标注」两段式——Modern Stunts 用 6907 个社区重放逐 tick 对齐把「像原版」变成可测命题（条目 34）、Pomme 用对原版服务器实跑的 in-game 测试截图公开证据链（条目 30）、open-ultima8「先按原规则对齐再谈改进」（条目 31）；复刻类第三方素材逐项 credit + 不 ship 原版文件列入沉淀门禁；OpenPixel 一实验一目录（poster.webp/source.js/README.md 免构建）可作 exp 组织样板（条目 27）。

### 3.2 美术资产管线（CPU-only 约束下的现实路径）

本地扩散模型不可行（无 GPU），推荐**「锁定风格 → 云端小批生成 → 本地标准化 → CI 批处理 → 入库」**五段：

1. **风格锁定**：Aseprite 调色板文件（`.gpl`）+ 参考帧模板，作为生成的「契约」输入。
2. **生成**：云 API/在线工具小批出图（每次 ≤20 张，控制成本）；调色板约束优先选支持 palette-conditioning 的工具。
3. **本地标准化**：magick 量化到锁定调色板 + 尺寸归一 → Aseprite `--batch` 精修/切分。
4. **CI 批处理**：Gitea Actions 跑图集打包（free-tex-packer-cli）+ 资产审计，产物进 MinIO。
5. **溯源入库**：每批记录 prompt/工具/模型/日期，存 MinIO `exp-source`（实验期）→ 沉淀时迁 `source-blend`/`source-aseprite`；**生成素材版权状态必须记录**（训练数据来源不明的不进正式资产）。

> 2026-11-28 更新：像素生成双路线合流信号——「约束索引网格」（Celgrid：LLM 输出索引直接画像素，零混色零糊边，条目 1）与「本地扩散+逐像素量化」（Dotsmith：Rust+CUDA 本地引擎，无账号无上传，条目 2）同向收敛到「锁定调色板」，与第 1 段风格契约互证；blender-modeler 把 3D 建模变成 Measure→Build→Score→Review→Rig→Verify 量化评分闭环（条目 3）；PreferenceScene 用多轮反馈逐属性建模隐藏偏好（条目 6）。
> 2026-12-01 更新：第 3 段「本地标准化」出现专用工具链候选——aseprite-reduce-colors（OKLab k-means++ 确定性调色板缩减，201→24 色实测不糊轮廓）→ spritedash-mcp（图集缺陷校验 exit 0/1/2 直进 CI 门 + 导 Godot 4 frames.tres）→ pixel-artist-skill 的 29 万参 CNN 批评家（6 类像素缺陷机检）。三件全 CPU，与第 4 段 CI 批处理直接衔接（条目 9/12/4）。另：godotwright-gameoptimizer 的 audit→fix(dry_run)→bench→compare→keep/undo 闭环 + SARIF 性能预算门与 settle_gate 思路同构，预算 JSON 结构可直接抄（条目 11，llvmpipe CPU-only 实测可用）。
> 2026-12-02 更新：工具面继续增密——atlas-palette-swapper-mcp-lite（单文件 MCP：inspect→swap→scale→export 调色板闭环，每步回传放大预览供模型自检，sha256 pin 部署样板，条目 47）；mob-ase-pipeline（逐动画 spritesheet → 带标签 .ase → SpriteFrames .tres，逐 tag 像素级 verify 可进 CI 门，条目 48）；PAPify 推理期约束直接产合规像素纹理（exp 小样 vs 事后像素化，条目 29）；xprite-phase 相场 bake 85-100ms/帧（条目 36）；ai-pixel-art-skill「检查门不过线不落盘 + --publish 人工批准」写盘纪律（条目 12）。

> 2026-12-03 更新（12-03 雷达五路回报，daily/2026-12-03.md）：
> - 美术试装候选新增三件（全 CPU）：pixelkit（条目 23，零依赖 TS 图像转像素画，OKLab 调色板优先投票）；sigil-loom（条目 24，6 种 seedable 2D 法术特效，导 Godot 4/Aseprite/PNG 序列——GitHub 0★，先小样再评）；spritecast（条目 38，★，可作 exp 对照实验）。
> - 像素渲染纪律两条：①Nearest 过滤 + 禁抖动清单（imersa 抖动指南，已存档未收录）；②COLOR 双乘坑 + Godot 4.4 着色器预编译 320ms→30ms（ziva 实战指南，已存档未收录）——预编译可入 settle_gate 构建步骤。
> - cg-wfc mission graph×WFC 混合 PCG（已存档未收录）：关卡生成版「风格契约」参照。
> - blender-3d-assets-skill 的 K.report() 结构化自检报告（已存档未收录）：可挂 CI 资产审计。
> - tilemaplayer Blob47Bitmask 数据契约（已存档未收录）：47-tile autotile 位掩码可作 Tiled/Godot 地形数据契约参照。
> - 归档纪律内化样本：条目 3 pivot 台账仓库的「正典归档唯一 + 重复档移 deprecated/」处理（sources/2026-12-03-sprite-anchor-relay-aseprite-godot-pivot.md）。
> - forma（条目 1，GPL）纯 Rust 无头 3D 建模引擎：借「无头建模基准方法论」不引依赖，GPL 进程边界先小样验证；obscura（已存档未收录）headless Godot 渲染需 GPU + Godot 4.8，仅架构参考。
> - Pixelbolt（条目 39）资产源码化路线：recipe JSON 进 Git、渲染 PNG 进 MinIO，`DISABLE_TELEMETRY=1`——与「大资产不进 Git」同构。
> - isometric-game-skills（条目 40）领域知识打包范式：21 份 SKILL.md 把像素等距游戏知识按域拆分沉淀——free-tex-packer-cli 调用坑（runbook §3）可仿此沉淀为 SKILL.md。

> 2026-12-04 更新（daily/2026-12-04.md）：CPU 像素五件小样排序（条目 16/17/18/19/38，五件全 CPU、咬合 runner 无 GPU 约束）——①sprite32（16，★）→ ②spritesmear（17，★，smear 帧）→ ③sprite-atlas-kit（19，★，提示词图集）→ ④undithered（18，值得深挖，53 种抖动算法，非 AI 线）→ ⑤spritebrew（38，仅存档，AGPL-3.0）；undithered 与 12-03「禁抖动清单」边界=工具级显式风格选项 vs 引擎级默认禁抖动，不冲突。spritefy（条目 20，remote MCP 上传即出域）与资产不出域红线冲突，仅存档不装。

> 2026-12-05 更新（daily/2026-12-05.md）：像素清洁管线插入点四件全 CPU（条目 20/21/22/23）——pixelcore（20，★）光照 agent skill、PixelRefiner v1.1.3（21，★）浏览器内清洁、sprite-sheet-inspector（22，★）离线 sprite 表 QA+Godot 4 .tres 直出（先核验扩展 ID，暂不进正式管线）、Jeff-FX-forge（23，★）33 个代码绘制特效 CLI 直出 Aseprite JSON；与 12-04 CPU 像素五件衔接——五件管「生成」、本四件管「生成后清洁/QA/特效」，exp 小样同批跑，排序见 §4 建议 #25。

### 3.3 AI playtest 管线（建议下一个 exp）

```
godot --headless 跑自动试玩脚本（随机输入/脚本输入）
  → 定期 editor_screenshot / 截帧
  → 截图喂 LLM 判读（UI 破损？黑屏？明显卡死？）
  → 输出 qa-report 桶 + Markdown 报告
```
全部件已就位（headless Godot、godot-ai 截图、ffmpeg 截帧），只差一个 exp 分支组装。

> 2026-11-28 更新：接入路线优先级确立——**玩家 API > 状态注入 > 截屏 GUI**（GPT 经 Unciv 玩家 API 打赢内置 AI，弃 GUI/截屏省 token；Godot 等价实现=GDScript/RPC 状态接口，条目 20）；AI-Game-Playtester（人格化玩家+逐决策证据+预算原子预留）列 dry-run 小样候选（条目 12）；完成度分级 E0~E4 与 GridProbe「感知/规划/执行」分层选型进规约候选（条目 13/16）；AI 生成文本批量质检走行为指纹统计，人工抽读只做兜底（条目 22）；fnv-mcp 给运行中游戏接 138 工具的 agent 操控层值得观测（条目 11）。
> 2026-12-01 更新：学术侧四条路线补齐参考实现——①EPGA 去先验化像素自学（条目 19）；②ADEPT「程序化专家读内部状态当裁判」：自研 Godot 内部状态完全可读，可零数据成本合成验证轨迹+逐步判分，绕开无人工示范死结，GDScript 暴露内部状态符合薄封装边界（条目 23）；③PlaySmith 编译摊销：游戏知识编译成代码、评估零 token、单步 4.526s→0.293s，同一游戏反复回归测试时成本结构占优（条目 20）；④PlayCompass「anchor + evolving rubric」双层评分表管下一轮改什么，与 GameAtlas 可执行判据互补（条目 24/21）。
> 2026-12-02 更新：本管线参考实现群成型且方法论收敛——①「状态通道优先」获四路独立证据（game-qa-agent / SpireStage / dsh / LiveCraft，工具接口比纯截屏快 1.7-2.7×，条目 3/44/49/24）；②测试卫生学三件套：每轮全新安装 + 独立存档 + 退出清理（条目 44）；③判读器可信度用「埋 bug 验证法」自证（17 bug 报 FAIL: 14 verified，条目 3）；④「不过线不落盘」门禁模式进规约候选（justanimate 0.6 / ai-pixel-art rc 2 / mob-ase fail-never-PASS，条目 2/12/48）。

> 2026-12-03 更新（12-03 雷达五路回报，daily/2026-12-03.md）：
> - 判分器可信度第二证：xda 三 agent 同写一款 Metroidvania 横评用**自写 validate.js 当裁判**，agent 不自评（已存档未收录）——与埋 bug 验证法（12-02 条目 3）构成判分器可信度双证。
> - 防呆熔断参数候选（game-agent-lab，已存档未收录）：MAX_CONSECUTIVE_ERRORS=3 / STUCK_THRESHOLD=3，可写入 AI playtest CI 脚本规范。
> - makefun 三件验收门禁（已存档未收录）：transcript 全程溯源 / 双执行复验 / sha256 commitment。
> - easel rollback + Hearing queue 反模式（已存档未收录）：增量回滚队列堆积的教训记录，备查不立项。

> 2026-12-04 更新（daily/2026-12-04.md）：云代理试玩评估表候选（条目 36 Devin for Gaming，宣称 Godot 一级支持）——接入前四栏评估：①代码/资产外发边界；②用量与成本上限；③会话可回放性（审计）；④退出成本（锁定与迁移）。人工评审前不接入。

### 3.4 代码阶段工作流（专项代理 + 契约下发）

- 任务下发用**契约模板**：目标文件白名单、验收命令（`gdlint` + `godot --headless --script tests/xxx.gd`）、禁止触碰清单。
- 实现按角色召唤专项代理（architect 出方案 → game-dev 实现 → code-reviewer 过一遍 → performance-profiler 只在有性能症状时介入）。
- 编辑器内操作（场景搭建、tilemap、动画）走 godot-ai MCP；**注意需先确认其与 Godot 编辑器的连接机制**，headless CI 内不可用（MCP 是本地调试通道，正式产出走 CI——团队规约 §0.4）。

> 2026-11-28 更新：编辑器代理入口分化——Godot 走 MCP（godot-code-mode 两工具面 search+execute，条目 7），Unity 走 ACP 协议（unity-acp，条目 8）与商业闭源 CLI（@baizor/gamedev，默认禁用待安全评审，条目 9）两条路线；游戏内置 LLM 调用应走网关收口（llm-router：密钥不上客户端、逐调用记账、预算熔断，条目 10）；「开发期 AI、运行期确定性」范式获学术佐证 Coding4Games（成品冻结后测试零 LLM，与 exp_pipeline/settle_gate 同构，条目 18）。
> 2026-12-01 更新：MCP 工具面出现三种标准解并存的格局，选型前需对照实测：①外挂按需分组激活——godot-mcp-extended 213 工具、常驻小面 + `tools/list_changed` 动态披露（条目 6）；②编辑器内嵌 + 权限分级——Orca Plan(只读)/Work(Apply-Reject)/Auto(显式授权) + `res://` 沙箱，与「人审 diff」红线同构（条目 14）；③压缩到两工具面 + 内嵌脚本运行时——godot-code-mode（11-28 雷达条目）。三者与 §1.2 已有 godot-ai MCP 的取舍需小样验证后再定。
> 2026-12-02 更新：多 agent 冲突第二种标准解进场——godot-kanban-console 写权限单角色 + 冲突锁 30 分钟自动释放，与 GameSwarm 文件所有权切片构成对照选型（条目 9/6）；GameSwarm Fail-Closed 双门禁（PR 合入 + 每轮人工放行）与「人审 diff」红线同向（条目 6）。

> 2026-12-03 更新（12-03 雷达五路回报，daily/2026-12-03.md）：
> - **同名辨析**：条目 35 hi-godot/godot-ai（文档/技能面）与 §1.2 已装 godot-ai MCP（~48 工具面）同名不同物；其 script_create 边界 = 参数化模板生成 .gd，不等于放行动态代码执行，与「只传参数」红线兼容。
> - unity-cli-loop 的 execute-dynamic-code（条目 36）是黑名单条款活样本：选型见名即拒。
> - GameMaker 采纳 Godot AI 贡献准则（条目 13）：上游 PR 前先查项目 AI 政策；对外发布物「人类制作 / AI 明确标注」二分。
> - godot-ai-skill 文档防腐 CI（已存档未收录）：引用失效即 CI 红，agent 工具文档纳入防腐范围。

> 2026-12-04 更新（daily/2026-12-04.md）：
> - AI 用量台账纪律候选（条目 34 反面教材：Foxhound 烧穿 Rockstar 组织级 Claude 配额被吊权限）：代理/云服务用量记周台账、配额告警前降级、禁单点依赖组织级 key。
> - AI 治理进合同与许可文本阶段（条目 10 Activision QA 工会首份合同 AI 单方部署护栏 + 条目 12 BitCraft license 禁 AI 训练）：引用上游资产前先读许可文本 AI 条款。

> 2026-12-05 更新（daily/2026-12-05.md）：
> - MCP 接入前五查清单候选 + 运行时兜底（条目 1/2/3）：五查=license 兼容 / 安装面（npm/pip 供应链）/ 动态执行面（execute_code 一票否决）/ 维护活跃度（刷星三件证据核查）/ 出域面（remote MCP 上传）；兜底=claude-code-safety-hooks 式 PreToolUse 拦截高危命令与出域请求（条目 1，★）。
> - agent 长任务「构建+哈希缓存+自检」规约候选（条目 34 lest C64）：冷构建 25s/热增量 5s（发布方声称、本次未跑）+ 写盘前五类机检；反面条目 35 doom-mcp-app：agent 逐帧操作效率墙 + GPL-2.0 传染性——长任务必须走状态通道/批量接口，禁逐帧往返。

## 4. 改进建议清单（可执行，按优先级）

| # | 建议 | 成本 | 优先级 |
|---|---|---|---|
| 1 | 每日雷达产出后筛 1~3 条建 Gitea research-brief，闭合情报→实验环 | 低 | ★★★ |
| 2 | 验证 godot-ai MCP 的编辑器连接方式，跑通一次「建场景→截图→读日志」小样 | 低 | ★★★ |
| 3 | 开 exp：AI playtest 管线（§3.3） | 中 | ★★★ |
| 4 | 开 exp：调色板锁定 + 云生成的像素资产五段管线（§3.2）小样 | 中 | ★★ |
| 5 | 把契约式任务下发模板做成 Gitea Issue 模板（experiment.md 加契约字段） | 低 | ★★ |
| 6 | 音频生成工具雷达专题（sfx/music 生成，CPU-only 可用性评估） | 低 | ★★ |
| 7 | AI 披露合规检查清单进规约发行阶段（Steam/Itch 政策持续追踪） | 低 | ★★ |
| 8 | 侦察代理产出中若发现值得安装的新 CLI 工具，先评估内存/热约束再装（预授权已给） | 视工具 | ★ |
| 9 | 像素清洗 CI 门小样：aseprite-reduce-colors + spritedash + pixel-artist-skill 三件装（§3.2 更新） | 低 | ★★★ |
| 10 | Tiled Automapping 小样：Blueprint+rules.tmx 双层制，本机 1.11.0 在位（条目 27） | 低 | ★★★ |
| 11 | exp 工单：平台手感七件套做成 CharacterBody2D 可复用组件，参数全走 config（条目 26） | 中 | ★★ |
| 12 | Godot 4.8 stable 落地后 2 周内在 exp 分支跑 CI 冒烟，结果回写 runbook 再评基线（条目 29） | 低 | ★★ |
| 13 | 多 agent 对照小样：GameSwarm 文件所有权切片 vs godot-kanban-console 冲突锁（Godot 4 路径，条目 6/9） | 中 | ★★ |
| 14 | MCP/agent 选型新增 $/success 口径：任何 MCP 立项先跑「无服务器对照臂」再对比（mcp-bench 方法论，12-03） | 低 | ★★ |
| 15 | 美术三件试装：pixelkit + sigil-loom + spritecast（条目 23/24/38，全 CPU） | 中 | ★★ |
| 16 | salt 音乐语言小样：.slt 符号谱进 Git、渲染 WAV 进 MinIO，验证 Godot loop 元数据（条目 42） | 低 | ★★ |
| 17 | AI playtest 小样补两件：自写 validator 当裁判 + 防呆熔断参数（MAX_CONSECUTIVE_ERRORS/STUCK_THRESHOLD，12-03） | 低 | ★★★ |
| 18 | Web 导出体积预算卡口小样：godot-web-size-report 接 settle_gate 构建步骤（条目 4，单文件零依赖，成本低） | 低 | ★★ |
| 19 | skills 试装小样：godot-skills + blender-skills（条目 2/3，MIT，godot 侧版本与本机 4.7.2 精确匹配），按 stackproof 式验收（版本锚定+可重跑+可 diff，条目 6）评审 | 低 | ★★★ |
| 20 | CPU 像素五件小样排序：sprite32 → spritesmear → sprite-atlas-kit → undithered → spritebrew（条目 16/17/19/18/38） | 中 | ★★ |
| 21 | 音频零位补位评估：purplemaple 循环 BGM + pocket-counter Godot SFX addon（条目 21/22，与 salt 并列） | 低 | ★★ |
| 22 | AI 用量台账模板 + 云代理试玩评估表起草（条目 34/36） | 低 | ★★ |
| 23 | rust-blender-mcp 对照小样（条目 4，事务化编辑 vs 现行 blender --background；先核本机 apt 版本对 4.2+ 门槛） | 低 | ★ |
| 24 | MCP 接入前五查清单成文 + claude-code-safety-hooks 运行时兜底试装（条目 1/2/3，反面样本 blender-ai-mcp-addon 入册） | 低 | ★★★ |
| 25 | 像素清洁管线四件小样：pixelcore 光照 → PixelRefiner 清洁 → sprite-sheet-inspector QA → Jeff-FX-forge 特效（条目 20/21/22/23，全 CPU，与 #20 五件同批） | 中 | ★★ |
| 26 | 音频代码路线小样：blink-sound-pack numpy 合成 SFX 实听 + chipwave 种子 chiptune Godot 移植评估（条目 24/25，产物过 chomp LUFS 规约） | 低 | ★★ |
| 27 | agent 长任务三件套小样：哈希缓存增量构建 + 写盘前机检（条目 34，反面条目 35 效率墙 + GPL-2.0 不引用） | 中 | ★★ |
| 28 | arXiv 基准跟踪降频：GameStation/CounterPlay 仅存档，等代码放出再升级（条目 26/27） | 低 | ★ |

## 5. 本文档的迭代机制

- 每日雷达若发现**改变现状判断**的动态（新工具、政策变化、关键仓库大版本），在对应小节追加一行「> 2026-MM-DD 更新：…」，不重写全文。
- 每周 `review/` 沉淀时把已验证的建议从「建议」移入规约正文。
- 规约正文见 [dev-standards-draft.md](dev-standards-draft.md)。
- 2026-12-02 补充：工具实操类发现（mob-ase 的 AsepriteWizard `_` 前缀坑、asedot 路径探测、atlas 调用速查）属 game-team-research-pipeline 的 runbook 回写项，走该仓库 PR 流程；本仓库只记候选，不直接改 runbook。
- 2026-12-03 补充：未收录候选项一律以「已存档未收录」标注引用（对应 sources/ 归档 + 速览检索覆盖清单，无条目号）；升级为条目级建议时回填 daily 条目号。
- 2026-12-05 补充：MCP 选型新增「接入前五查 + 运行时兜底」两层防线（§2/§3.4，条目 1/2/3）；像素管线新增「生成后清洁/QA/特效」环节（§3.2，条目 20~23）；agent 长任务新增「构建+哈希缓存+自检」规约候选（§3.4，条目 34/35）。
