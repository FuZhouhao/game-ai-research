# 2026-11-28 详尽情报｜引擎与开发工具（条目 7~11）
> 速览索引：../2026-11-28.md；本文是侦察完整报告的归档展开；源文原文归档见 sources/ 下 2026-11-28-*.md。
> 纪律：每条附原始 URL + 抓取日期（2026-11-28）；只录侦察时实际抓到的内容，缺失处明确写「未及抓取」，禁止编造补齐。

## 条目 7｜godot-code-mode：把 Godot MCP 工具面压缩到「search + execute」两个，JS 跑在内嵌 QuickJS

- **类型**：开源工具（Godot GDExtension 插件）
- **来源 URL**：https://github.com/chemscobra/godot-code-mode
- **抓取日期**：2026-11-28（README 全文已抓取，源文归档 sources/2026-11-28-godot-code-mode-quickjs.md）

**事件与时间线**：godot-code-mode v0.4.0 对「AI 编辑器集成」的反思：几十个细粒度 MCP 工具让模型在工具选择上空转。它的答案是只暴露 **search** 与 **execute** 两个工具，AI 写 JavaScript 跑在 GDExtension 内嵌的受限 QuickJS-NG 运行时里操作编辑器。AI 的每次编辑写入合并为可撤销的 EditorTransaction，并提供显式 untracked 模式绕过事务（谨慎使用）。

**数据与证据**：v0.4.0；要求 Godot ≥4.7（本机 4.7.2 满足）；MCP spec 版本 2025-11-25；MIT 许可；JS 运行时为 QuickJS-NG（受限沙箱，非完整 Node）。

**各方反应与争议点**：工具面从「几十个」压到「两个」是对 MCP 生态主流做法的反动——省 token、省模型决策成本，代价是模型要一次写对 JS；QuickJS 沙箱能挡住多少误操作（如删项目文件）README 有说明但边界未及抓取详读。

**与本团队关联**：本机已有 godot-ai MCP（细粒度工具面代表），godot-code-mode 是同一问题的另一种架构答案。本机 Godot 4.7.2 在位，验证零门槛；「编辑写入合并为可撤销事务」直接对齐我们「人审 diff」规约。

**对规约/工作流的影响**：列入工具验证清单（小样：godot-code-mode 装进 exp-template，AI 完成一次带事务撤销的脚本改动，对照 godot-ai MCP 的 token 消耗与出错率）。验证结论回写 design/workflow-recommendations.md §3.4；若胜出，开发规约新增「编辑器 AI 集成首选事务化两工具面」。

## 条目 8｜unity-acp：Unity 编辑器内对话任意 Agent Client Protocol 代理

- **类型**：开源工具（Unity Editor 包）
- **来源 URL**：https://github.com/DotHarness/unity-acp
- **抓取日期**：2026-11-28（README 全文已抓取，源文归档 sources/2026-11-28-unity-acp-editor-agents.md）

**事件与时间线**：unity-acp 让 Unity 编辑器内直接对话任意 Agent Client Protocol（ACP）代理（如 Claude Code 等），Package Manager 填 git URL 即装。11-27 刚创建，README 尚短——信号意义大于成熟度。

**数据与证据**：Unity 2021.3+ / Mono；Apache-2.0；安装方式 Package Manager git URL；ACP 协议客户端实现（具体支持的代理列表 README 未列全，未及抓取）。

**各方反应与争议点**：刚发布、无用户反馈、无成熟度证明；与条目 9（商业 npm CLI 走 Claude Agent SDK）形成 Unity 侧「开放协议 vs 商业发行」两条入口路线的早期分化。

**与本团队关联**：规约已定 Godot 为主、Unity 用现成工程环境；unity-acp 若成熟，Unity 实验分支的 AI 工作流可与 Godot 侧对齐（都是编辑器内代理对话）。

**对规约/工作流的影响**：暂不安装验证（太早期）；记录观察：Unity AI 集成入口出现协议化苗头。等版本号与用户量起来再评。

## 条目 9｜@baizor/gamedev v0.32.9：商业 npm CLI，「引擎感知的 AI 编码代理，由 Claude Agent SDK 驱动」

- **类型**：npm 商业包
- **来源 URL**：https://www.npmjs.com/package/@baizor/gamedev（主页 ai-game.dev）
- **抓取日期**：2026-11-28（npm registry API 元数据 + README 已抓取，源文归档 sources/2026-11-28-baizor-gamedev-npm-cli.md）

**事件与时间线**：11-27 发布 v0.32.9（伴生 gamedev-cli-core v0.13.0），自述 "engine-aware AI coding agent for Unity, Godot, and Unreal, powered by the Claude Agent SDK"——把 Claude Agent SDK 包成三引擎通吃的游戏开发 CLI。

**数据与证据**：依赖 claude-agent-sdk、sharp、keyring（凭据入系统钥匙环，不落明文）；v0.32.9 / core v0.13.0；npm HEAD 请求返回 403（反爬），元数据经 registry API 佐证；无公开仓库、源码不可审计。

**各方反应与争议点**：闭源 + 商业化是最大争议：能力无从审计，数据流向不明；但「凭据入系统钥匙环」与多引擎抽象说明工程上不是玩具。它与开源 unity-acp / godot-code-mode 同日出现，说明「AI-游戏编辑器集成」赛道正在被多方同时下注。

**与本团队关联**：规约红线「来源不明、未评审的第三方 MCP 不用」——此类闭源 CLI 未经评审不得接入工作机；但作为业界信号必须记录：Claude Agent SDK 正在被打包成垂类商业产品。

**对规约/工作流的影响**：不安装、不接入；在开发规约 §8 工具选型补一行「闭源 AI 工具须过安全评审，默认禁用」，引用本条目为例。

## 条目 10｜llm-router：游戏内 LLM 调用的商用网关——玩家密钥不上服务器、逐调用记账、按路由熔断

- **类型**：开源工具（GitHub 仓库）
- **来源 URL**：https://github.com/wighawag/llm-router
- **抓取日期**：2026-11-28（README 全文已抓取，源文归档 sources/2026-11-28-llm-router-game-llm-gateway.md）

**事件与时间线**：llm-router 填的是「游戏内接 LLM」的基础设施空位：玩家自带的 API key 不落在游戏服务器（"provider keys stay on the server, players authenticate with their own tokens" 的原意是服务商密钥留在服务端、玩家以自有 token 鉴权），每玩家限额、全局预算、按路由熔断、逐调用记账全套齐备。

**数据与证据**：同一 Hono 核心跑两种部署——Node 22.18+（SQLite 存储）与 Cloudflare Workers（D1 + Durable Object）；附 issue-token / report / game 三个 CLI；AGPL-3.0-only 许可（商用注意传染性）。

**各方反应与争议点**：AGPL 对商业游戏集成是个现实摩擦；「玩家带自己的 key」模式把成本转嫁给玩家，社区接受度存疑（Steam 游戏 AI 功能计费先例少）。

**与本团队关联**：若我们的游戏原型要内置 AI 对话/NPC 功能，这类网关是上架前的合规与成本收口件——密钥治理（规约红线「Token 不进客户端代码」）在这里被产品化了。

**对规约/工作流的影响**：开发规约新增候选条目「游戏内置 LLM 功能必须走网关收口：密钥不上客户端、逐调用记账、预算熔断」，参考实现记 llm-router；落地时机等有真实内置 AI 的实验项目。

## 条目 11｜fnv-mcp：给运行中的《辐射：新维加斯》接上 138 个工具的 agent 操控层

- **类型**：开源工具（GitHub 仓库，Windows-only）
- **来源 URL**：https://github.com/HUNK2/fnv-mcp
- **抓取日期**：2026-11-28（README 全文已抓取，源文归档 sources/2026-11-28-fnv-mcp-fallout-nv-agent.md）

**事件与时间线**：fnv-mcp（beta 0.5.0b1）把 agent 接进运行中的《辐射：新维加斯》：138 个工具（经测试核验）覆盖游戏进程 / 引擎 / 脚本插件三层，agent 拥有「眼睛」（截图）与「手」（操控输入），可打断点、单帧步进；引擎层改造导出为 xNVSE 插件；带 journal（可 undo）与反编译符号库。

**数据与证据**：依赖链明确：Steam 版 1.4.0.525 + xNVSE 6.4.9 + Zig 0.14.1 构建；Windows-only；续作项目 geck-mcp-nv 在列；138 工具数与三层覆盖为 README 自述。

**各方反应与争议点**：本质是「老游戏改造社区（xNVSE/NVSE 生态）与 agent 操控的结合」，属于研究性工具；Windows-only + 特定版本锁定使复现成本高。

**与本团队关联**：思路比工具本身重要——「给运行中游戏挂 agent 观测/操控层」是我们 AI playtest 管线（§3.3）的极端形态；138 工具的分层（进程/引擎/插件）与「journal 可 undo」都值得抄结构。

**对规约/工作流的影响**：不安装（Windows 限定）；在 design/workflow-recommendations.md §3.3 追加观察行：playtest agent 的观测面可分「进程/引擎/插件」三层，journal 化以便回放。
