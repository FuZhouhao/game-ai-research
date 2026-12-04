# 源文存档｜Devin for Gaming：云端 AI 代理跑引擎构建/试玩（Godot/Unity/Unreal/Blender/Perforce/iOS Mac VM）

> lane：⑤ AI 应用实践（AI 云端代理跑游戏工程）｜抓取：2026-12-04

## 元信息
- **原始URL**：https://devin.ai/gaming
- **正文抓取方式**：mcp web_reader 逐字全文（见下节）
- **抓取日期**：2026-12-04
- **类型**：产品发布页（Cognition 营销页，无署名、无日期）
- **发布时间**：页面未标注；**窗口口径**：以窗口内 HN 提交（item 50751393，2026-12-03 19:48 UTC = 北京 12-04 03:48，标题 "Devin for Gaming – build your own Xbox games with Unity, Unreal Engine"，URL 核验为 devin.ai/gaming）为锚，放宽收录，逐条自注。
- **关联条目**：daily/2026-12-04.md 条目 36；详尽版 daily/details/2026-12-04-ai-applications.md
- **收录边界**：营销页面，收益数据（revenue 6x、250K 模拟玩家、20 个 bot）均为厂商自述、未经独立验证；收录目的是记录「AI 代理 + 云 GPU VM 跑游戏构建/试玩」这一产品形态的完整配置清单，不构成采购建议。
- **存档目的**：与团队现状（CPU-only 无 GPU runner、Godot headless CI）直接对标的产品形态样本——明确支持 Godot 云端构建试玩；20 个 Devin Bot 的职能拆分表是「AI 代理团队分工」最完整的一份公开清单；独立工作室 $65k 额度计划与安全条款（per-session GPU 擦除、零数据留存）是选型时的核验清单原型。

## 借鉴要点
1. **明确支持 Godot 云端构建+试玩**：页面把 Godot 与 Unreal/Unity 并列为一级引擎（"Build and play your Godot game in the cloud"）——我们 CI 目前 Godot headless 导出在 CPU-only runner 上跑，若需要「构建后实机试玩级验证」（图形、帧率），这类云端 GPU 会话是现成补位方案，不必自购 GPU。
2. **20 个 Devin Bot 的职能表是「AI 代理团队编制」模板**：Engine/Release/iOS/Android/Device Test/Repro/Test/Dev/Backend/LiveOps/Analytics/Performance/Crash/Art Pipeline/Localization/Store/Payments/Support/Security/Docs——把工作室职能逐个映射为常驻 bot，每个 bot 每日站会汇报产出；2D 小团队不必 20 个，但「Art Pipeline Bot + Test Bot + Release Bot」三件套即可覆盖我们资产管线/settle_gate/构建发布的骨架。
3. **作弊机器人压力测试是全新用法**：Pitch Labs 每晚一个 bot 在可模拟 25 万并发玩家的模拟器里迭代繁殖「作弊 bot」来攻破游戏经济——比传统平衡性 QA 更接近对抗性验证，思路可平移到 2D 游戏数值/经济系统的自动攻防测试。
4. **独立工作室 $65k 额度申请**：Devin for Gaming Credits 计划开放 indie 申请——对准备 Steam/itch 发布的小团队是零成本试错入口，值得在发布窗口前评估。
5. **安全条款可作为采购核验清单**：每会话独立 VM、独占整块 NVIDIA GPU（T4）、GPU 及显存每会话擦除、私有网络；输入输出归客户 IP、对模型供应商零数据留存、RBAC/SSO/SCIM/OIDC、审计日志——与我们「凭证禁入、资产不外流」底线的核对项高度重合，可直接抄成评估表。
6. **「不占本地硬件」的定位与我们 runner 热约束呼应**：编译热约束（满核并行曾触发温度告警）本质是本地硬件瓶颈；云端按会话付费的 GPU VM 是绕开该约束的路径之一，代价是数据出境与成本，需按项目分级。

## 原文全文存档（逐字）

Devin cloud agents run game editors, build your game and playtest changes on built-in Mac and NVIDIA GPU virtual machines, without tying up your local hardware

Add a second enemy fleetNVIDIA T4

Pick up GAME-482 in Jira: add a second enemy fleet to the battle

1. I'll read GAME-482, add the second fleet, then play the battle to check it

## Run the tools your studio needs with Devin cloud agents

- ### Unreal Engine

  Build, open and play your Unreal project with real graphics
- ### Unity

  Run your Unity builds, play mode tests and playtests on a GPU
- ### Godot

  Build and play your Godot game in the cloud
- ### Blender

  Model and render your game's 3D assets on a GPU
- ### Perforce

  Devin syncs from your depot, then builds and tests your changes
- ### iOS

  Build, simulate and port your game to iOS with Devin's Mac VMs, without a Mac of your own

## Build, play and test faster with Devin's cloud GPUs

- ### Parallelize workloads

  Rapidly work through building features and QA with asynchronous cloud agents each running its own GPU VM
- ### More reliable builds

  Devin's machines stay up around the clock, so teams are not bottlenecked by build machines
- ### Less hardware headache

  Developers get a GPU in the cloud, with no hardware to ship, set up or repair across global teams

## See how one developer runs a studio with Devin Bots

Jenny from Talofa Games grew revenue 6x while becoming a solo studio, using SuperJenny and 20 Devin Bots to:

- Reproduce lag in a boss fight, test it on 4 real phones and fix it
- Ship each build to the App Store once it passes device tests
- Each bot joins a standup every day and reports what it got done

SuperJenny

I run the team and check in with you

SuperJenny's Bots 20

- Unity BotEngine and builds
- Release BotStore releases
- iOS BotiPhone and iPad app
- Android BotAndroid app
- Device Test BotReal-device testing
- Repro BotBug reproduction
- Test BotAutomated tests
- Dev BotBug fixes
- Backend BotGame servers
- LiveOps BotEvents and offers
- Analytics BotPlayer metrics
- Performance BotFrame rate
- Crash BotCrash reports
- Art Pipeline BotAsset imports
- Localization BotTranslations
- Store BotStore listings
- Payments BotIn-app purchases
- Support BotPlayer tickets
- Security BotAnti-cheat
- Docs BotInternal docs

## Devin for Gaming Credits for indie studios

Apply for up to $65k in Devin credits for indie studios.

Apply for credits

> "Devin Bots and the new T4 GPU VMs made stress-testing game economies a breeze.
>
> Every night, a Devin Bot spins up its own T4 VMs and breeds generation after generation of bots that try to cheat at the game, on a simulator that can play 250K players at once."

Derrick KoCo-Founder and CEO
Pitch Labs

- Every session in its own VM
- Every session gets a whole NVIDIA GPU
- The GPU and its memory are wiped per session
- Private networking

- Inputs and outputs are your IP
- Zero data retention with model providers
- RBAC / SSO / SCIM / OIDC
- Audit logs

## Questions

Do I pay while the machine spins up?

Which GPU does each session get?

What happens to the GPU after a session?

Which engines and tools does Devin work with?

## Builds, playtests, bug fixesRun them all on Devin

---

本文档为研究用途的原文存档，版权归原方。
