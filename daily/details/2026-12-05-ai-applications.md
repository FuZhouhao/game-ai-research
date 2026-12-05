> 速览索引：../2026-12-05.md 第五节「AI 应用实践」（条目 34~35）；本文是该节的归档展开；每条原文引文逐字摘自 sources/ 下 2026-12-05-<slug>.md 的「原文全文存档（逐字）」区。
> 抓取窗口：>2026-12-04T01:00:00Z（北京 12-04 09:00），抓取日期 2026-12-05；窗外条目（34 lest-c64 最后 push 早窗口约 2 小时）按源档元信息以窗内 HN 锚点自注口径收录，不脑补档案外事实。
> 纪律：只录侦察时实际抓到的内容，缺失处明确写「未及抓取」，禁止编造补齐；每条附原始 URL + 抓取日期。

# 2026-12-05 详尽情报｜AI 应用实践（条目 34~35）

**主线综述**：本窗口（>2026-12-04T01:00Z）AI 应用实践仅两条，却恰好构成「agent 长程工程方法论」的效率两极。条目 34 lest-c64 是正面标杆：AI 在 Claude Code 里不逐条写 6502 汇编，而是写「生成汇编的构建脚本 + 全输入内容哈希缓存（冷 25s/热 5s）+ 写盘前机检自检循环」，最终交付可浏览器直接玩的完整 C64 第一人称 3D 游戏，history-main 分支 645 commits 全程留痕，人署名担责 + 工具如实披露（MIT）。条目 35 doom-mcp-app 是反面参照：把实时 DOOM 改造成「每步一次 tool call」的回合制 MCP server，模型每约 4 秒思考只换来一瞬游戏时间，连作者自己都不得不在服务端加 doom_goto/autoplay 批处理补救（GPL-2.0，0★）。两条同窗指向同一结论：长程 agent 工作流的分水岭不在模型能力，在「批处理构建 + 机器可校验的自检信号」——这正是团队 exp 分支留痕纪律与 CI 门禁的方法论补全方向。

## 条目 34｜needlestack/lest-c64 — Claude Code 写成的 C64 第一人称 3D 完整游戏（MIT）

- **类型**：AI 应用实践（agent 长程工程方法论 / 开源完整游戏，JavaScript）
- **来源 URL**：https://github.com/needlestack/lest-c64
- **抓取日期**：2026-12-05

### 背景定位
独立开发者 Jonathan Field 的 Commodore 64 第一人称 3D 游戏 Lest，完整成品：10 关，.d64 磁盘镜像、.crt EasyFlash 卡带、GitHub Pages 浏览器版三形态可直接玩。GitHub API 元数据：创建 2026-10-08T18:48:38Z，最后 push 2026-12-03T23:09:34Z——早于窗口起点约 2 小时，按源档口径以 2026-12-04T19:33Z HN 提交（98 pts / 32 comments）为锚放宽收录，窗外口径逐档自注。22★，JavaScript。LICENSE 文件为 MIT、已逐字核验（Copyright (c) 2026 Jonathan Field）；GitHub 徽章显示 NOASSERTION 系检测器未识别该 LICENSE 文件格式的误报，以文件逐字核验为准。收录边界：本团队未跑构建、未复测帧率声明（README 自述无基准数字）；「Claude 参与」以作者 README 署名为准，无逐步协作记录公开；docs/、src/ 源码与 art/ 未抓取。

### 机制与数据
方法论骨架三层，核心是「AI 写工具链、工具链生成游戏」：①AI 不逐条写汇编——Node 构建脚本 src/build-iray.mjs 生成 6502 汇编，AI 在 Claude Code 里写的是构建器与工具链；②并行子构建 + 内容哈希缓存——每关与每个可拆墙各自子构建、并行跑，引擎围绕全部子构建布局内存，子构建按全部输入（src/、data/、art/、music/、krill/、环境、node、ImageMagick）的内容哈希缓存于 build/.cache/，冷约 25s、热约 5s；③写盘前机检自检——页对齐、内存重叠、zero-page 归属、不可达代码、每条未文档化操作码的前置条件。工程细节：只提交 build/iray.asm，diff 直接反映机器码变化；docs/TESTING.md 明确「哪个测试回答哪个问题」。留痕：history-main 分支保存 main 之前两个月（2026-08-07~10-08）的 645 commits。第三方许可：Krill loader BSD-3、fastboot1541 思路致谢、Exomizer 按其文件内声明。另有十条极限性能技巧（字符模式 framebuffer、字符集从采样数百万渲染帧生成等）在源档备查。

### 原文引文
> Everything in this repository -- the code, the art in `art/`, the end-scene picture and the level designs -- by Jonathan Field, written with Claude (Anthropic) in Claude Code, is released under the [MIT licence](LICENSE).

（转注：人署名担责 + 工具如实披露，AI 参与写进许可声明——「人是第一责任人」的社区署名范式样本。）

> Each level and each removable wall is built as its own sub-build first, so the engine can be laid out around all of them; the sub-builds run in parallel and are cached in `build/.cache/` under a hash of every input they read (src/, data/, art/, music/, krill/, the environment, node and ImageMagick), so a build is about 25 s cold and 5 s when nothing they depend on has changed.

（转注：分水岭机制一——批处理子构建 + 全输入内容哈希缓存，25s/5s 的热迭代速度是 agent 长程任务的基建。）

> The build also checks itself as it goes. Page alignment, memory overlaps, zero-page ownership, unreachable code, and the precondition of every undocumented opcode it uses are verified before a disk is written.

（转注：分水岭机制二——写盘前机器自检五类前置条件，每步可验证，而非逐调用人审。）

### 与本团队关联
「哈希缓存 + 自检循环 + history 留痕」是 agent 长任务规约候选的最强外部参照，与团队纪律同构对照：exp 分支留痕纪律 ↔ history-main 式全量过程 commit（注释可引用）；settle_gate CI 门禁 ↔ 构建自检（gdlint、资源引用校验都是机器可校验信号）——团队已具后两件雏形，缺「哈希缓存」层（Godot 导入 / Aseprite 导出等管线产物按输入哈希缓存，热迭代提速）。署名范式可直接抄进团队 README 与发布页：人署名担责 + 工具如实披露。十条性能技巧可作 2D 像素掉帧优化干货库；「发布即多形态」（磁盘/卡带/浏览器）对应团队 Demo 多渠道分发。

### 建议动作
值得深挖：起草「agent 长任务规约」候选三件——批处理构建、输入哈希缓存、写盘前机器自检——对照 exp 分支纪律与 exp_pipeline/settle_gate 落点，走规约 PR 流程；性能技巧清单与 TESTING.md「哪个测试回答哪个问题」的回归点组织方式留档备查；未实测，不进 runbook。

## 条目 35｜ionut85/doom-mcp-app — DOOM 作为 MCP server 供模型逐工具调用游玩（GPL-2.0）

- **类型**：AI 应用实践（AI 玩游戏形态样本 / 效率墙反面参照，MCP server，TypeScript）
- **来源 URL**：https://github.com/ionut85/doom-mcp-app
- **抓取日期**：2026-12-05

### 背景定位
ionut85 的实验仓库：DOOM（doomgeneric → WebAssembly headless）跑在 Vercel 上，暴露为远程 MCP server（Streamable HTTP 传输），同时以 MCP App 内联查看器把画面嵌进 ChatGPT/Claude 客户端——模型通过 tool calls 玩游戏，两次调用之间游戏冻结。GitHub API 元数据（2026-12-05 核查）：创建 2026-11-12T20:03:46Z，最后 push 2026-12-04T17:16:54Z（窗口内），HN 2026-12-04T17:47 提交佐证；0★、TypeScript、GPL-2.0、无 topics。作者自述受 gunnargrosch/doom-mcp（Claude Code 经 MCP 玩 DOOM）启发。收录边界：未部署实测、未复现 Claude 通关 E1M1 的 replay（README 附链接）；0★ 无第三方使用记录；每步一次 tool call 的游玩方式效率极低，演示性质大于实用——定位为效率墙反面样本，仅存档。

### 机制与数据
README 自列五个机制想法：①Virtual time——引擎时钟只在模型行动时推进，每次调用推进精确 tics 数（35 tics = 1 秒）后冻结；②Deterministic replay——session 即输入日志存 Redis，任何实例重放即精确重建游戏（5 分钟游玩约 14ms 重放）；③Exact controls——3 行 patch 把输入直写 DOOM 每 tic 的 ticcmd，「右转 37.5°」是精确值；④Assisted moves——模型每次调用思考约 4 秒、游戏会基本静止，故 doom_goto / doom_attack / doom_autoplay 在服务端逐 tic 规划路线与瞄准，每次调用播放数秒（autoplay 至多 20s、6~8s 游戏时长），且记录的是普通输入、重放仍精确；⑤Perception modes——vision（640×400 截图）/ state（敌人距离与精确转角、门与开关、21×21 ASCII 小地图）/ both（默认）三通道。工具面 10 个，其中 doom_frame/doom_log 仅 viewer 可见、doom_stats 仅评测可见；会话限 30,000 tics（约 14 分钟）、300 请求/分/IP；工程纪律：上游 doomgeneric 子模块不改、改动走 patches、确定性硬要求。

### 原文引文
> An experiment in how far **MCP Apps** can go. DOOM runs headless on a server as WebAssembly, exposed as a remote [MCP](https://modelcontextprotocol.io) server with an inline [MCP App](https://modelcontextprotocol.io/extensions/apps/overview) viewer. The model sees the game (a screenshot, structured state, or both) and plays it through tool calls. The game is frozen between calls, so the model can take as long as it likes to think.

（转注：「AI 玩游戏」的全新交互骨架，也是效率墙的根源——两次调用之间游戏完全冻结。）

> | **Virtual time** | The engine's clock only moves when Claude acts. Each call advances an exact number of tics (35 tics = 1 s), then the game freezes. |

（转注：session 即输入日志、重放即精确重建（5 分钟游玩约 14ms）——确定性设计是本仓库的工程亮点。）

> | **Assisted moves** | Claude thinks for about 4 s per call, so the game would mostly stand still. `doom_goto`, `doom_attack` and `doom_autoplay` plan routes and aim on the server, tic by tic, and play several seconds per call (up to 20 s for autoplay). They log ordinary inputs, so replay stays exact. With autoplay each call plays 6–8 s of game, more than the time Claude spends between calls, so the viewer keeps moving. |

（转注：效率墙的自我承认——模型 4 秒思考换不来的画面时间，最终靠服务端批处理补救，印证「批处理才是分水岭」。）

### 与本团队关联
与条目 34 合读出效率两极结论：长程 agent 工作流的分水岭不在模型能力，在交互粒度与反馈信号设计——条目 35 每步一次 tool call（约 4 秒思考换一瞬游戏时间）撞墙，作者被迫上服务端批处理补救；条目 34 让 agent 写批处理构建器、吃机器可校验自检信号。给团队的结论：agent 长任务设计先问两件事——「一次调用换多少有效工作量」「返回什么机器可校验信号」，逐工具调用粒度的方案不可取。「游戏即 MCP server」封装思路本身可借用于自动化测试接线：把 Godot headless 测试 / 导出产物暴露为 MCP 工具面（结构化状态 + 确定性重放 + 结果摘要），供 agent 批量驱动回归——但粒度必须是批处理，不是逐帧操作。GPL-2.0 传染性警示：只借鉴思路不搬代码；0★ 无第三方使用记录，工程细节仅作形态参考。

### 建议动作
仅存档：不试装不接入（GPL-2.0 + 演示性质）；「批处理粒度 + 机器可校验信号」写进 agent 工作流评估清单；「游戏即 MCP server」封装思路留作自动化测试接线形态参考，与条目 34 规约候选并读。

---
