# 源文归档｜Godot/Unreal MCP 服务器实测对比 — Claude Code 12 任务×3 轮隐藏评分器基准（含无服务器对照）

## 元信息

- **原始URL**：https://ai-game.dev/blog/mcp-servers-unity-unreal-godot-compared
- **抓取日期与方法**：2026-12-03（curl 带浏览器 UA 落盘 → python 去 HTML 抽纯文本；正文完整取得）
- **发布日期与作者**：2026-12-01，Ivan Murzak（Modalith / ai-game.dev，13 min read）
- **类型**：厂商自跑基准 / 方法论文（Godot 与 Unreal 的 MCP 服务器对比实测）
- **关联条目**：已存档未收录（有意不立条；见 daily/2026-12-03.md 检索覆盖·已存档未收录候选清单）
- **窗口口径**：发布 2026-12-01，在本日窗口（12-02 上午~12-03）起点前 1 天，按「近两周」放宽收录，明示
- **收录边界**：站点导航/页脚/相关文章卡片未存档；Unity 未入本轮基准（原文明确声明并只给自家 Unity 插件的仓库可查事实）；文中链接页未抓
- **存档目的**：防 link rot；收「MCP 服务器 vs 无服务器对照」的**带对照、带评分器校准、带成本口径**的实测方法论——这是本线迄今第一个同时给出三者 arms 数字、隐藏评分器设计与 threats-to-validity 自白的引擎 MCP 基准
- **利益关系声明**：作者即 baseline 条目「AI Game Developer」（自家 Godot-MCP/Unreal-MCP/Unity-MCP）的厂商；本条收的是这份基准研究本身，不是工具收录

## 借鉴要点

1. **Godot 天花板效应（对团队最反直觉的数字）**：无 MCP 服务器的对照臂第一轮 35/36 通过、中位 16s、$0.157/成功——全场**最快最便宜**；Opus 5.5 直接改文本场景/脚本已足够好。Godot 小文本编辑任务上 MCP 是负资产（自家臂 $0.262 = 对照的 1.7 倍，超额定因「每轮把工具技能清单写进项目、每个请求都带上」）。团队在 Godot 上接 MCP 前应先跑同类对照。
2. **Unreal 二进制资产场景 MCP 是刚需**：无服务器对照中位 143s、33/36，且 **36 轮里 16 轮 agent 把正在运行的编辑器停掉了**（Epic 臂 3 轮、自家臂 1 轮）——关卡/蓝图是编辑器持有的二进制资产，「直改文件」路线失效且危险。结论：引擎资产形态决定 MCP 价值，不是引擎本身。
3. **成本口径方法论**：按**每个成功任务**计价（$/success），原话「a cheap failure is not cheap」；所有运行走 Claude 订阅、按 token×Opus 5.5 牌价折算 API-equivalent。这个口径可直接搬进团队 AI 产出成本核算。
4. **隐藏评分器设计（可复用）**：评分器自己不用 MCP，无头引擎加载存档项目、跑游戏查客观条件、含「nothing else changed」负检查；开跑前三重校准——参考解上必须过、未动项目必须挂、near-miss 必须挂；任务与评分器先冻结再跑，绝不中途改/丢。
5. **Threats to Validity 自白（团队基准报告的模板）**：after-fix 只重跑自家臂、对手沿用首轮数字（机器漂移/模型变化不受控，且「我们是对着这 12 个任务调的」）；n=3（「单任务行是轶事，per-arm 总量才是信号」）；Godot 任务天花板效应；时间是最吵指标（跑测时机器上有别的负载）；Epic 插件是实验版且文档与 5.8.4 构建不符。关键数据：Epic UE 5.8 实验性 MCP（3 个元工具≈25 toolsets，5.8.4 需 CLI flag 才自启）62s / $0.657 / 26 次工具调用 vs 自家 23s / $0.318 / 11 次；Godlink（tomyud1/godot-mcp 0.6.1）71 工具、固定端口单编辑器；Coding-Solo/godot-mcp 0.1.1 约 4s 最轻安装但无场景读写工具。环境：Claude Code 2.1.329 headless + Opus 5.5，Godot 4.7.2 / UE 5.8.4，每臂 12 任务×3 轮（Godot 144 轮、Unreal 108 轮首轮）。

## 原文全文存档（逐字）

> 2026-12-03 curl 直取 HTML 后抽纯文本；以下为正文全文逐字（标题、作者行、小节与全部数字未删动），站点导航/页脚/相关文章卡片未存档。

### MCP Servers for Unity, Unreal and Godot Compared: Our Test Runs
We ran Godot and Unreal MCP servers through 12 graded tasks per engine with Claude Code. Results, and where competing servers win.
IMIvan Murzak·December 1, 2026·13 min read·↧ View as Markdown
On this page
How We Tested the MCP Servers
Godot MCP Servers Compared
Unreal Engine MCP Servers Compared
Unity: Not Included in This Benchmark
Threats to Validity
Which Engine MCP Server Should You Use?
Try It on Your Project
Which MCP server should you connect to your game engine? We make one for each of Unity, Unreal Engine and Godot, so instead of a feature list we ran a test. On Godot and Unreal we put our servers and popular alternatives through the same 12 tasks per engine, three times each, with one AI agent and hidden graders. The short answer: in Unreal Engine an MCP server clearly saved time and let the agent work with the open editor, and ours was the fastest and cheapest arm in our runs; in Godot the first round was a tie on success and ours was the most expensive, which we then fixed and measured again. This benchmark does not include Unity.
This post gives the method first, because a benchmark written by one of the competitors is only worth what its method is worth. If MCP is new to you, start with ai-game.dev/blog/what-is-mcp-game-engine.

### How We Tested the MCP Servers
Agent: Claude Code running headless (version 2.1.329 in the first round) with Claude Opus 5.5, the same flags, the same system prompt and the same task text for every arm. Task texts are plain language and never name a tool. Claude Code's own shell and file tools stayed on, because that is how people use these servers, so every result measures "Claude Code plus this server", not the server alone.
Arms: Godot 4.7.2 with Godot-MCP (ours, 0.41.0), Coding-Solo/godot-mcp 0.1.1, tomyud1/godot-mcp 0.6.1 (Godlink) and a control with no MCP server. Unreal Engine 5.8.4 with Unreal-MCP (ours, 0.34.0), Epic's experimental MCP plugin that ships with 5.8, and a control with no MCP server but the editor open.
Tasks: 12 per engine, the everyday kind. Count objects in a scene, build an actor or node with components, add a spinning script, fix planted compile errors, place 10 copies on a circle, make and apply a material, create a data table or resource, add a UI button wired to a handler, run the game and fix a runtime error, set up a collision layer, hide 70 (Godot) or 57 (Unreal) objects in a 600-object level without touching anything else, and map an input action.
Grading: hidden graders that never use an MCP server. They load the saved project in a headless engine, run the game where needed and check objective conditions, including "nothing else changed". Before any real run, every grader passed on a reference solution and failed on the untouched project and on a near miss. Tasks and graders were frozen before the runs and none were changed or dropped.
Size: 3 runs per task and arm. 144 graded runs on Godot and 108 on Unreal in the first round.
Cost: no API money was spent. Every run used a Claude subscription, so the cost figures below are API-equivalent: the tokens of each run priced at Claude Opus 5.5 list prices. We report them per successful task, because a cheap failure is not cheap.

### Godot MCP Servers Compared

### The Contenders
Godot-MCP (ours): a C# editor addon plus a local MCP server and the godot-cli tool. It reads and changes scenes and resources through RQL, a query language, and can run C# inside the editor. It needs the .NET build of Godot, the .NET SDK and a C# project file, even for a GDScript game; your scripts can stay GDScript.
Coding-Solo/godot-mcp: a Node server that runs headless Godot itself, with no editor plugin. The quickest install in our test, about 4 seconds, but in the version we tested it had no tools to read a scene or write scripts, materials, UI or project settings, so the agent did that work with plain file edits.
tomyud1/godot-mcp (Godlink): a GDScript editor addon plus a Node server, 71 tools. No .NET needed. It uses a fixed port, so one editor at a time.
Control: no MCP server, only Claude Code's own tools.

### First Round: A Tie on Success, and Ours Cost the Most
Coding-Solo/godot-mcp: 36 of 36 runs passed, median 21 seconds per task, $0.178 API-equivalent per success.
tomyud1/godot-mcp: 36 of 36, 22 seconds, $0.198.
No MCP server: 35 of 36, 16 seconds, $0.157.
Godot-MCP (ours, 0.41.0): 34 of 36, 21 seconds, $0.262.
Godot keeps scenes, scripts and project settings in plain text files, and Opus 5.5 edited them directly very well. The agent without any server was the fastest and the cheapest. Ours cost about 1.7 times as much per success as the control and about 1.5 times as much as Coding-Solo. With three runs per task, the success differences are not statistically meaningful: every confidence interval overlaps.
We traced the extra cost to fixed overhead per run. Our addon wrote many tool skills into the project, and their listing went into every request. In most runs the agent spent a round trip loading tool definitions before its first real call, and it took more turns (median 8 against 5 for the control). Our two failed runs were setup failures when the headless editor started, not wrong edits. Our later investigation points to the test harness's own process cleanup rather than the server, but they still count as failures here.

### After the Fixes: Ahead on Cost, Level on Time
We then fixed those causes: no per-tool skills by default, tool definitions loaded up front for Claude Code, a game-run tool that runs the game headless and returns its errors in one call, and tighter query answers. Then we ran only our arm again on the same frozen tasks and graders. The last full run, 36 runs:
Godot-MCP after the fixes: 36 of 36, median 17 seconds, $0.140 per success, 6.3 turns per task on average (the control needed 4.7 on the same measure).
Compared with the first-round numbers of the others: about 21% cheaper per success than Coding-Solo, 29% cheaper than tomyud1 and 11% cheaper than the control, and about 20 to 25% faster than both servers. The control stayed level on time: 16 against 17 seconds is within the run-to-run noise we saw between our own repeats, and on a few small tasks, such as creating a custom resource file, the agent without a server was still quicker.
Godot: our server after the fixes against the first round of every armThese changes shipped in Godot-MCP 0.42.0 on 21 November 2026; the after-fix runs used pre-release builds of them, and the release also contains two later fixes that were not measured. Read the honest version of this result in the threats section below: we tuned against the same 12 tasks, and the others were not run again.

### Where the Other Godot Servers Win
Setup: Coding-Solo needs only npm and a path to Godot, and tomyud1 needs no .NET. Ours needs the .NET editor, the .NET SDK and a one-time C# solution.
Simplicity: if your tasks are small edits to text scenes, the first round shows that Opus 5.5 does them well with no server at all.
Breadth of dedicated tools: tomyud1 has 71 named tools, for example for input maps and signals, where ours goes through one query language.

### Unreal Engine MCP Servers Compared

### The Contenders
Unreal-MCP (ours): a C++ editor plugin, a small bridge and a local MCP server, with about 30 tools: RQL, Blueprint and C++ source tools with a compile loop, and Python that runs in the editor. It needs a C++ project and a compiler, or the Fab build.
Epic's MCP plugin: ships with Unreal Engine 5.8 and is marked experimental. With its default settings (tool search on) it exposes three meta-tools that list, describe and call about 25 toolsets. In 5.8.4 the server did not start on its own; it needed a command-line flag.
Control: no MCP server, editor open, only Claude Code's own tools.

### First Round: Equal Success, Ours Faster and Cheaper
Unreal-MCP (ours, 0.34.0): 35 of 36, median 23 seconds per task, $0.318 API-equivalent per success, 11 tool calls per run.
Epic's MCP plugin: 35 of 36, 62 seconds, $0.657, 26 tool calls per run.
No MCP server: 33 of 36, 143 seconds, $0.438.
In Unreal, an MCP server matters. Levels and Blueprints are binary assets held by the open editor, so the agent without a server failed where it could not save the level, and to get its work done it stopped the running editor in 16 of 36 runs (Epic's arm 3, ours 1), something you would not want an agent to do to your session. The success difference between the three arms is within the confidence intervals; time and cost are where they differ. With our server the agent finished a typical task in well under half of Epic's time (median 23 against 62 seconds) and at about half its API-equivalent cost per success, mostly because one Python or RQL call does what took many list, describe and call round trips on Epic's server. Success was equal.
Epic won two things in that round. On the UI task, a widget with a Start button wired to an event, Epic's dedicated UMG toolset took 91 seconds against our 171, because we had no widget-tree tool. Setup is the other: Epic's plugin ships with the engine, needs no plugin compile and never failed to start, while ours took about 220 seconds the first time on our machine, most of it compiling the plugin and the first editor start, and our CLI hit three setup problems that we had to work around in the harness. On the collision-channel task the control did best, 3 of 3 against 2 of 3 for each server, because neither server had a tool for collision channels.

### After the Fixes: Every Task but One
We added what was missing: creating Widget Blueprints and binding widget events such as a button's OnClicked, collision object types, responses and new object channels, faster C++ compiles while the editor runs, and short server instructions that steer the agent to play-test inside the editor. Our arm alone, same tasks and graders, latest full run:
Unreal-MCP after the fixes: 36 of 36, median 19 seconds, $0.208 per success.
UI task: 29 seconds and $0.338 per success, against Epic's first-round 91 seconds and $0.731.
Collision task: 3 of 3, 16 seconds, $0.263, against the control's 3 of 3, 246 seconds, $0.601.
Against the best other arm on each task, ours now matched its success and was faster and cheaper on 11 of 12 tasks. On the remaining one, counting coins in a level, the control was slightly cheaper ($0.173 against $0.185), a gap at noise level.
Unreal Engine: our server after the fixes against the first round of every armThese changes shipped in Unreal-MCP 0.35.0 on 21 November 2026. As with Godot, the runs used pre-release builds, the release also contains later review fixes, and the others were not run again.

### Unity: Not Included in This Benchmark
This post's benchmark covers Godot and Unreal MCP servers only. It does not include any Unity MCP server, ours or anyone else's, so it makes no comparative claim about Unity MCP servers.
For Unity, here are facts about our own plugin, AI Game Developer for Unity (Unity-MCP), that you can check in its repository and docs:
It supports Unity 2022.3 and newer, and its CI runs editor, play-mode and standalone-build tests on Unity 2022.3, 6000.0, 6000.3 and 6000.6.
The default tools cover scenes and assets through RQL (rql-query, rql-mutate), C# compiled and run in the editor with Roslyn (csharp-exec), EditMode and PlayMode tests (tests-run), screenshots, and packages.
The same tools can run inside your built game, and any C# method becomes a tool with one attribute.
It connects through the ai-game.dev cloud relay or a fully local server, works with Claude Code, Codex, Cursor, GitHub Copilot, Gemini and other MCP clients, and unity-mcp-cli installs it and writes the client config.
More on our Unity plugin at ai-game.dev/engines/unity.

### Threats to Validity
We built the harness, the tasks and the graders, and we make one of the products. Freezing the tasks before the runs, proving every grader and never naming a tool in a prompt limits that bias but does not remove it. The task mix decides whose gaps show: one UI task and one collision task moved the Unreal totals.
The after-fix numbers are tuned to the test. We fixed our servers against these same 12 tasks per engine, so on a fresh task set the gap would likely be smaller. The competitors and the controls were not run again: the after-fix rows are compared with their first-round numbers, so machine drift and model changes are not controlled, and during the reported Unreal after-fix run another Unreal editor was running on the same machine.
Harness fixes during the study re-ran two runs: one of ours on Unreal after a setup failure, and one Godot run the harness itself had killed. One run of Epic's arm hit the 25-minute timeout and was graded from its saved project. We list all of this here so you can weigh it.
One model, one agent, one Windows machine. Only Claude Opus 5.5 in Claude Code. Other clients load and call tools differently, and cost depends heavily on how a client loads tool definitions.
Small n. Three runs per task and arm. Per-arm totals are the signal; single-task rows are anecdotes.
Ceiling effect in Godot. Opus 5.5 solved almost every Godot task with plain file edits, so these tasks cannot show where a live-editor server helps on larger projects.
Time is the noisiest metric. Other work shared the machine during parts of the runs, and setup times come from warm caches.
Epic's plugin is experimental and its docs differed from the 5.8.4 build. The result describes that build only.
Cost is API-equivalent, tokens times list price, not money anyone paid.

### Which Engine MCP Server Should You Use?
Godot, small edits to text scenes: a strong agent with no server already does well; add a server when you want the live editor, running the game with its errors, or bulk changes in big scenes. Pick ours if a .NET editor is fine for you, tomyud1 if you want no .NET, Coding-Solo for the lightest install.
Unreal Engine: use a server. Epic's plugin has the easiest setup and needs no compile. Ours was faster and cheaper per success in our runs and offers a C++ edit-and-compile loop and in-editor Python; it needs a C++ project or the Fab build.
Unity: not covered by this benchmark.
Godot and Unreal: measure on your own project. Two or three of your real tasks run a few times each will tell you more than any vendor's table, this one included.

### Try It on Your Project
The fastest way to see the difference is one real task on your own project. Download AI Game Developer at ai-game.dev/download, or install the plugin for your engine from ai-game.dev/engines/godot or ai-game.dev/engines/unreal and connect the agent you already use. The quickstart is at ai-game.dev/docs/quickstart.
Unity is a trademark of Unity Technologies. This post is not affiliated with or endorsed by Unity.

---

本文档为研究用途的原文存档，版权归原方。
