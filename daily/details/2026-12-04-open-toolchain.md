# 2026-12-04 详尽情报｜开源工具链（条目 1~7）

> 速览索引：../2026-12-04.md 第一节「开源工具链」（条目 1~7，编号与速览一致）；各条「原文引文」逐字摘自 sources/ 下 2026-12-04-*.md 的「原文全文存档（逐字）」。
> 纪律：抓取窗口 ≥2026-12-03T01:00Z，档案核查日 2026-12-04；只录档案内实际内容，各档「窗口口径/收录边界」原样尊重；基准/提速数字均为作者自测口径，未经独立复测处在正文逐条注明。

**主线综述**：本日开源工具链集中在「agent 技能化」一线：EL4CTEO 三连发（godot-skills、blender-skills、rust-blender-mcp）把「对着引擎干活」做成 skills + MCP 交付物，stackproof 补上「skill 会腐化、要用版本锚定 + 可重跑基准自证」的验收方法论，quest-system 是 Godot 插件层老牌项目的新版本，aseprite-studio-mcp 与 spritesheet-explorer-vscode 分别补像素绘制与图集目检两侧。对团队直接可用度最高的几条都卡在同一件事上：接入前对照 runbook 核对本机版本与工具口径（Godot 4.7.2、apt Blender、自编译 Aseprite）。

---

## 条目 1｜godot-quest-system — Godot 4.4+ 模块化任务系统插件（★ 可直接试装）

- **类型**：开源仓库 / Godot 插件（任务系统 addon）
- **来源 URL**：https://github.com/shomykohai/quest-system
- **抓取日期**：2026-12-04（档案含 2026-12-03T22:30:26Z 发布的 Release 2.0.3.4_4）

### 背景定位
2023 年 9 月起长期维护的 Godot 任务系统插件（480★、GDScript、MIT），窗口内刚发布 2.0.3.4_4。定位「最小而模块化」：任务即 Resource、单例完全可自定义、与其他 addon 兼容——相比一体化剧情框架侵入性低，是团队任务/剧情系统选型的插件层候选（awesome-godot 收录背书）。

### 机制与数据
功能面：API 全 typed（类型安全）、CSV + POT 双本地化管线、序列化/反序列化开箱即用、GDUnit4 测试覆盖。版本双线：面向 Godot 4.4+，4.0–4.3 用户走 v1.x 分支。学习路径完整：官方 wiki（shomykohai.github.io/quest-system/）+ 两个示例工程（quest-system-example 基础版、advanced-quest-system-example 演示与 Pandora 等插件集成）+ Trobugno 视频教程。安装零依赖：下载 zip 拷 `addons/` 目录进工程。收录边界：只管任务状态/序列化/本地化的插件层，不含任务内容设计。

### 原文引文
> QuestSystem is a minimal, powerful and modular addon for [Godot 4.4+](https://godotengine.org/) that simplifies the creation of custom quest, with an easy to use API, resource based quests and completely compatible with other addons with its modularity.

注：「minimal, powerful and modular」三词定位即它与一体化剧情框架的分界——插件层只管状态与持久化，不管任务内容。

### 团队关联
团队 Godot 4.7.2（2D、非 .NET）：README 声明 4.4+ 兼容，但团队实机未实测，接入前照例 `godot --headless` 冒烟。CSV+POT 本地化、GDUnit4 测试、序列化三项都对应规约里的现成轮子（本地化/存档/测试），不必重造。MIT、拷 `addons/` 即装，退出成本低。

### 建议动作
试装：exp 分支把 `addons/` 拷进 exp-template 复制工程，`godot --headless` 冒烟通过后，用一个小任务原型验证 Resource 定义、CSV 本地化与存档序列化三条链，再决定是否进正式选型。

---

## 条目 2｜godot-skills-agent-el4cteo — 27 个 Godot 4.7 agent skills，验证版本与团队引擎精确一致（★ 可直接试装）

- **类型**：开源仓库 / AI 编码代理 skills 包（Claude Code / Codex / Cursor / Gemini CLI 等）
- **来源 URL**：https://github.com/EL4CTEO/godot-skills
- **抓取日期**：2026-12-04（档案含窗口内 Release 1.1.2，2026-12-03T19:50:58Z）

### 背景定位
2026-11-19 创建、窗口内发 1.1.2 的新仓库（64★、Python、MIT、badge 标 Godot 4.7.2）。价值在于版本精确匹配：团队引擎 4.7.2 与该包全部代码示例的编译验证版本一致，是「让 agent 按真实引擎 API 写 Godot 代码」的直接落地件，与今日条目 6 stackproof（拦旧语法）互补——一个教按 4.7 写，一个拦按 3.x 写。

### 机制与数据
27 个 skill 覆盖 GDScript 与 C#/.NET；agent 与引擎的三个动作定义：从**已安装引擎**查 API（不靠训练记忆）、**通过 Godot 本体**改场景、用真实编译/测试/导出验证结果。前置 Godot 4.7+ 与 Python 3.9+。安装三选一：`/plugin marketplace add EL4CTEO/godot-skills` 后 `/plugin install`；`npx @el4cteo/godot-skills`（装到 `~/.claude/skills` 与 `~/.agents/skills`）；或 install.sh，支持 `--project` 项目级与 `--skills` 按需选择。团队直接用得上的 skill：godot-2d（TileMapLayer、Parallax2D、pixel art）、godot-game-feel（screen shake、hit-stop）、godot-narrative（任务/剧情）、godot-migration、godot-addons（4.7 插件精选清单）、godot-export-ci。

### 原文引文
> Agents look up exact APIs from **your installed engine**, edit scenes safely through Godot itself, and verify with real compile, test and export runs. Every code example is compiled on Godot 4.7.2 by the test suite.

注：「对着引擎写、不凭记忆写」——这句是 EL4CTEO 系 skills 的共同纲领，可平移进团队自制 skill 的写法。

### 团队关联
团队是 Godot 4.7.2 2D 非 .NET：C#/.NET 与 web export 相关内容忽略，其余 2D 相关 skill 全部对口；本机 Godot 4.7.2（runbook 在案）与 Python 前置满足。README 另建议「能用就用 C#」对团队不适用，照旧 GDScript。

### 建议动作
试装：plugin marketplace 安装后，先在 exp 分支小任务上试 godot-core + godot-2d，验证其「查已装引擎 API + 真实编译验证」在本机跑通，再扩到 game-feel / narrative；C# 相关 skill 不装。

---

## 条目 3｜blender-skills-agent-el4cteo — 28 个经真实 Blender 测试的 3D 全流程 skills（★ 可直接试装）

- **类型**：开源仓库 / AI 编码代理 skills 包（Claude Code / Codex / Cursor / Gemini CLI 等）
- **来源 URL**：https://github.com/EL4CTEO/blender-skills
- **抓取日期**：2026-12-04（档案含窗口内 Release 1.4.1，2026-12-03T19:59:12Z）

### 背景定位
2026-10-14 创建（4670★、Python、MIT），EL4CTEO 系里体量最大的一条：28 个 skill 覆盖建模/UV/烘焙/绑定/动画/优化/导出/渲染/QA 全 3D 管线。质量背书可自验：仓库带 79 个无头 Blender 测试（`python tools/run_tests.py`）与公开对比页（el4cteo.github.io/blender-skills/comparison/），「skill 带可复跑测试」与条目 6 的方法论互相印证。

### 机制与数据
与 MCP 解耦：有 MCP 时在打开的 Blender 里干活，没有则后台无头跑。团队相关 skill：blender-core（5.x API 规则）、blender-export-pipelines（Roblox/Unity/Unreal/Godot/web/USD）、blender-asset-qa（z-fighting、悬浮面、法线、权重、贴图检查）、blender-game-optimization（预算、LOD、draw call）。安装：plugin marketplace、`npx @el4cteo/blender-skills`（`--skills` 可只挑最小集合）或 install.sh。**硬门槛：要求 Blender 5.2 LTS+（README 以 5.3 实测背书）**。

### 原文引文
> **Requires** Blender 5.2 LTS or newer (verified on 5.3). A Blender MCP server is optional: with one, agents work in your open Blender; without, they run Blender in the background.

注：「无 MCP 就后台无头跑」正对上本机 CPU-only 无 GPU 的现实——skill 与 MCP 不必捆绑引入。

### 团队关联
团队 Blender 是 apt 版（runbook 在案、默认 Cycles-CPU），是否达 5.2 LTS+ 需先 `blender --version` 对照——不够就只能读 SKILL.md 学结构，不实装。blender-asset-qa 的缺陷清单与 settle_gate 资产审计互补；CPU-only 下渲染类 skill 的耗时按 §7 高内存守则先小样评估（本机热约束 `nice -n 15` + 并行 ≤2）。

### 建议动作
试装前先核查：`blender --version` 确认 apt 版 ≥5.2 LTS；达标的用 `--skills blender-core,blender-export-pipelines,blender-asset-qa` 最小接入，在 exp 分支跑一次 Godot 导出链小样；不达标只归档其 skill 组织结构作自制参考。

---

## 条目 4｜rust-blender-mcp — Rust 重写的 Blender MCP，事务化编辑 + 默认 guarded（★ 可直接试装）

- **类型**：开源仓库 / MCP server（Blender 桥；npm 分发 + Blender addon）
- **来源 URL**：https://github.com/EL4CTEO/rust-blender-mcp
- **抓取日期**：2026-12-04（仓库创建于 2026-12-03T19:33:16Z，全部活动在窗口内）

### 背景定位
EL4CTEO 同系、窗口内新建的仓库（26★、Rust、Apache-2.0），README 标语宣称 "20x faster tool calls"（作者口径）。对团队的最大价值不是提速宣传值，而是它把 mcp-and-headless.md §3「只传参数、不接受动态代码」约束做成了工程化开关样板：类型化工具让模型少写 Python，每次修改是一个可回滚的事务。

### 机制与数据
安全默认：`--exec off|guarded|full` 默认 `guarded`，`--read-only` 拒绝一切改场景/写文件；`exec` 工具（Python）以事务方式跑。要求 Blender 4.2+（README 称在 5.3 测试）。基准为作者自测（对比 ahujasid/mcp-for-blender 2.4.1，同机 Blender 5.3 Windows 11，docs/bench.mjs 可复现）：启动 15ms vs 1.0s、单行 Python 往返 2.6ms vs 53ms、场景读 0.3ms vs 53ms、视口截图 50ms vs 424ms——**未独立复测**。安装：`npm i -g @el4cteo/rust-blender-mcp` → `rust-blender-mcp install` → `claude mcp add --scope user blender -- rust-blender-mcp`；`rust-blender-mcp doctor` 查全链。另带 4 个预设 prompt（game_asset、product_render、print_ready、review_scene）。

### 原文引文
> - **26 typed tools** for modelling, materials, UVs, baking, animation, rendering and export, so the model rarely has to write Python.
> - **Every change is a transaction**: one undo step, a diff of the scene in the reply, and a rollback if it fails.
> - **Safe by default**: Python runs under a guarded policy, or not at all with `--exec off`.

注：「一个 undo 步骤 + 场景 diff + 失败回滚」= agent 改场景「可撤销、可审计」的现成范式。

### 团队关联
薄 MCP 规约（只传参数、不接受动态代码）在此有三个具体开关可对照：默认 guarded、`--exec off`、`--read-only`——团队自建薄 MCP 可直接抄这套设计。版本门槛同条目 3：apt Blender 需 ≥4.2，先 `--version` 核对。CPU-only 下视口截图类 vision 工具耗时按 §7 小样实测；20x 数字不照搬，用 docs/bench.mjs 本机复测后再采信。

### 建议动作
试装：先 `blender --version` 确认 ≥4.2，npm 全局装后 `doctor` 验链路，保持默认 guarded（不放开 `--exec full`）跑 game_asset 预设小样，并本机复测一轮基准；结论回写 runbook（走 game-team-research-pipeline 的 PR 流程）。

---

## 条目 5｜aseprite-studio-mcp — Aseprite 双模式 MCP（GUI WebSocket 实时桥 + Staged CLI 安全落盘）（值得深挖）

- **类型**：开源仓库 / MCP server（Aseprite 桥；Node.js 20+，Aseprite 1.3+）
- **来源 URL**：https://github.com/Irmiyaa/aseprite-studio-mcp
- **抓取日期**：2026-12-04（仓库创建于 2026-12-03T17:45:28Z，首日 1★）

### 背景定位
首日新仓库（TypeScript、MIT、作者 Fadhil Muzaffar），补团队核心工具 Aseprite 的 agent 化空位：双模式设计让同一个 server 既能在 GUI 里实时画（美术本地调试），也能无头安全落盘（对应 CI 批量）——与规约「MCP 只做本地小样、正式批量走 CI」的两级流程同构。价值排序上，其安全层设计比「能不能装」更值得深挖。

### 机制与数据
Live GUI Bridge：Aseprite GUI 内跑 WebSocket 扩展（约 1–20ms），原生 Ctrl+Z、`@active` 定位当前 tab；Safe Staged CLI：无头 `aseprite --batch` 跑隔离副本，`commit_changes` 前原件不动，多步快照 undo/redo。`ASEPRITE_MCP_MODE=auto` 自动切换。安全参数：`ASEPRITE_MCP_ALLOWED_DIRS` 白名单（空 = 不限制，实装必须显式设）、`AUTOCOMMIT=false` 默认不落盘、HISTORY_LIMIT=50 / BACKUP_LIMIT=20、pre-save 备份 + 回滚、磁盘冲突守卫。25 个工具：ASCII 网格绘制、图层/帧/tag 管理、调色板预设（pico-8、gameboy、sweetie-16、db16、db32、endesga-32）、export（PNG、按 tag GIF、spritesheet PNG + JSON hash/array）。前置 Node.js 20+、Aseprite 1.3+（内置 Lua WebSocket）。

### 原文引文
> A dual-mode (**Live GUI Bridge** + **Safe Staged CLI**) [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server that lets AI assistants draw, animate, inspect, and export pixel art in **Aseprite** — either **live on your canvas in real time** or **safely headless** with automatic undo history, conflict detection, and backups.

注：「automatic undo history, conflict detection, and backups」是它与「盲改 CLI」类 Aseprite MCP 的分界线。

### 团队关联
两个硬约束：其一，`run_lua` 工具可跑任意 Lua，属动态代码类，与 mcp-and-headless.md §3「不接受动态代码」冲突，实装必须收敛或关闭；其二，团队 Aseprite 是自编译 1.x-3669f47-dev（限内部使用、不得分发），是否满足 1.3+ 的内置 Lua WebSocket 需实测（`npm run test:e2e` 13 项检查），不行退回 Staged CLI 最小接入。spritesheet PNG+JSON 导出可与 free-tex-packer-cli 0.3.0 的 JSON (hash) 链路对照。

### 建议动作
深挖：exp 分支克隆构建，先用 Staged 模式 + 不开 run_lua 对隔离副本跑 13 项 e2e，验证自编译 Aseprite 兼容性；通过后再评估 ALLOWED_DIRS 白名单 + AUTOCOMMIT=false 下的实际工作流，规约收敛结论回写 game-team-research-pipeline（PR 流程）。

---

## 条目 6｜stackproof-benchmarked-skills — 带可重跑基准的防过时 skills，godot-4 skill 验证到 Godot 4.7（值得深挖）

- **类型**：开源仓库 / agent skills 包（框架版本防过时 skill；Claude Code 插件市场可装）
- **来源 URL**：https://github.com/Mordeus07/stackproof
- **抓取日期**：2026-12-04（仓库创建于 2026-12-03T18:38:00Z，首日 2★）

### 背景定位
本日最有方法论价值的条目：它回答「skill 也会腐化」——框架版本跑得比模型重训快，agent 会自信写出上个版本的代码。skill 本体是 ❌ 旧写法 → ✅ 新写法的短清单（<250 行、细节挪 references/、versions.json 记版本锚、明令「信代码不信注释」），真正可抄的是验收体系：每个 skill 带可复跑基准、原始模型回答入库可审计、每周 Action 盯上游版本自动开 PR。团队自制 Godot/Aseprite skill 一直没有验收标准，这套「版本锚定 + 可重跑基准」是候选答案。

### 机制与数据
全量基准（作者自测，162 任务）：Haiku 79%→100%、Sonnet 81%→100%、Opus 89%→99%；godot-4 skill 验证于 Godot 4.7：Opus 90%→100%、Sonnet 83%→100%、Haiku 80%→100%——拦的正是 Godot 3 习语：`yield`、`KinematicBody`、`export var`、字符串 `connect()`、旧文件 API。评分方式：剥注释后正则检查（注释里的「don't use getSession()」不算用了），每个 check 都对着正确/过时参考答案测试；原始回答逐条提交在 `benchmarks/results/<model>/<skill>.answers.json`。运维：每周 `upstream-watch` Action 对比 versions.json 与最新 npm/PyPI/GitHub release，版本动了自动开 issue/PR。安装：`/plugin marketplace add Mordeus07/stackproof` + `/plugin install godot-4@stackproof`，或 `npx skills add Mordeus07/stackproof --skill godot-4`。

### 原文引文
> **Your AI agent writes last year's code. stackproof fixes that, and proves it.**

> Every skill ships with a **benchmark**: realistic prompts that never mention the trap, scored by checks that catch the outdated pattern. We run each task without and with the skill and publish both numbers.

注：不只是「装个 skill」，是「skill 的效果要用无/有对照数字自证」——验收思想本身比清单更值钱。

### 团队关联
团队 Godot 4.7.2 与其 godot-4 验证版本（Godot 4.7）对得上；它只拦旧习语不教新 API，与条目 2 godot-skills（教按 4.7 写）互补成双保险。数字为作者自测未独立复测、首日 2★，采信前可按其说明本机复跑（每 skill 约 40 次请求）。自制 skill 缺验收标准的问题，可按 benchmarks/tasks.json + results/ 结构建团队自己的基准目录。

### 建议动作
深挖：先只装 godot-4 单 skill（不全家桶），与 godot-skills 同装后在 exp 分支小任务上对照试用；若有效，把「versions.json 版本锚 + 无/有对照基准 + 原始回答入库」三件套写进团队自制 skill 的验收规约（走 game-team-research-pipeline 的 PR 流程）。

---

## 条目 7｜spritesheet-explorer-vscode — VS Code 内的图集浏览/切片/动画预览扩展（仅存档）

- **类型**：开源仓库 / VS Code 扩展（图集浏览与切片工具）
- **来源 URL**：https://github.com/abhisekp/spritesheet-explorer-vscode
- **抓取日期**：2026-12-04（仓库创建于 2026-12-03T07:37:56Z，首日 0★）

### 背景定位
IDE 侧轻工具补位：团队图集链（Aseprite → free-tex-packer → Godot）缺「拿到别人图集快速目检帧/切帧」的零开引擎手段，此扩展在 VS Code tab 里完成浏览—勾选预览—切片—导出，全程纯本地处理，符合资产不出本机的底线。首日 0★ 单作者，定位一次性轻工具（坏了就弃，不进 CI）。

### 机制与数据
交互：右键图集 → Open Spritesheet Explorer，帧树 + 搜索；勾选帧 → 动画预览；Slice 用于无元数据 sheet 的手动网格切；Export 三条路：选中帧 PNG、sprites + manifest 打包 ZIP、仅 manifest。格式支持：PNG/WebP/JPEG/GIF/BMP 图 + XML TextureAtlas/JSON/Atlas/Plist/YAML 元数据（布局识别继承自 companion 网页版 abhisekp/spritesheet-explorer）。TypeScript、MIT、0★；发布走 VSIX tag + GitHub Actions Trusted Publishing（OIDC）。

### 原文引文
> Browse and animate texture atlases in a VS Code editor tab. Sprite images and metadata are processed locally.

> The Explorer context menu supports PNG, WebP, JPEG, GIF, and BMP sheets and XML TextureAtlas, JSON, Atlas, Plist, and YAML metadata. Compatible metadata layouts are inherited from [Spritesheet Explorer](https://github.com/abhisekp/spritesheet-explorer).

注：两句合起来即用法边界——不开引擎、不出本机就能核对图集内容。

### 团队关联
关键开放问题：团队 free-tex-packer-cli 0.3.0 输出的 JSON (hash) 是否在其元数据识别列表内——档案只确认支持 JSON 大类，未列 hash 变体，需实测。若兼容，review 外包/外部素材的图集目检可直接在 VS Code 完成；不兼容则用途收窄为无元数据 sheet 的手动切分。

### 建议动作
仅存档：暂不引入；下次真有「目检外部图集」需求时，先用免安装的网页版 spritesheet-explorer 试，再决定要不要 `code --install-extension` 装 VSIX 实测 JSON (hash) 兼容性。

---

## 检索覆盖

- 覆盖范围：速览 daily/2026-12-04.md 第一节「开源工具链」条目 1~7 全部展开；7 份源文归档（sources/2026-12-04-godot-quest-system / godot-skills-agent-el4cteo / blender-skills-agent-el4cteo / rust-blender-mcp / aseprite-studio-mcp / stackproof-benchmarked-skills / spritesheet-explorer-vscode.md）逐份完整阅读后成文。
- 引文纪律：所有「原文引文」逐字摘自对应档案「原文全文存档（逐字）」（2026-12-04 curl 直取 raw README；页面框架、图片未存档），中文均为转注，不改写原文。
- 窗口口径：抓取窗口 ≥2026-12-03T01:00Z。窗口内新建仓库即锚点 4 条（rust-blender-mcp、aseprite-studio-mcp、stackproof、spritesheet-explorer-vscode）；以窗口内 Release/push 为锚 3 条（quest-system 的 2.0.3.4_4、godot-skills 的 1.1.2、blender-skills 的 1.4.1）。
- 未决口径（对应各档「收录边界」）：条目 1 团队 Godot 4.7.2 未实测；条目 3/4 apt Blender 版本未核对（门槛 5.2 LTS+ / 4.2+）；条目 4 提速基准与条目 6 基准数字均为作者自测、未独立复测；条目 5 自编译 Aseprite 兼容性未实测、run_lua 与规约 §3 冲突待收敛；条目 7 JSON (hash) 识别未实测。
