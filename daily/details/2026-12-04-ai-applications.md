> 速览索引：../2026-12-04.md 第五节「AI 应用实践」（条目 34~38）；本文是该节的归档展开；每条原文引文逐字摘自 sources/ 下 2026-12-04-<slug>.md 的「原文全文存档（逐字）」区。
> 抓取窗口：≥2026-12-03T01:00Z（北京 12-03 09:00），抓取日期 2026-12-04；窗外发布的条目（34 GTA6、36 Devin）按源档元信息以窗内 HN 锚点自注口径收录，不脑补档案外事实。
> 纪律：只录侦察时实际抓到的内容，缺失处明确写「未及抓取」，禁止编造补齐；每条附原始 URL + 抓取日期。

# 2026-12-04 详尽情报｜AI 应用实践（条目 34~38）

**主线综述**：本窗口（≥2026-12-03T01:00Z）AI 应用实践侧的五条横跨「个人—组织—行业」三层。个人层一反一正：条目 34 是 AI 用量治理的反面教材（挪用组织订阅烧穿周限额遭禁用、公开自曝即审计线索），条目 38 是正面样本（一名白天做自动化工程的独立开发者以 Claude 为 working partner 交付完整产品闭环，并把 token 计价 + 失败返还做成了平台经济）。组织层是大厂两条线：Google Labs Pillowfort（35）把「人在驾驶座」写进产品话术、用画布直改重新定义 prompt-to-game 之后的交互；Devin for Gaming（36）把工作室职能整体搬进云 GPU/Mac VM，20 个 bot 的编制表是「AI 代理团队分工」目前最完整的公开清单。行业层 Future plc（37）给出财报级样本：「human-originated expert content」当卖点与 AI 降本裁员在同一份战略里并存。共同信号：AI 应用的竞争维度已从「工具能不能用」转向「四本账」——用量台账（34/38）、数据边界（35 上传不训练）、算力边界（36 云 GPU vs 本团队 CPU-only）、署名边界（37 human-originated）。

## 条目 34｜GTA6 非官方移植 Foxhound — 开发者烧穿公司 Claude 周限额遭组织禁用（GamesRadar）

- **类型**：AI 应用实践（AI 工具使用边界警示，cautionary tale）
- **来源 URL**：https://www.gamesradar.com/games/grand-theft-auto/gta-6-pc-port-hits-a-snag-after-dev-admits-theyve-burned-their-companys-weekly-ai-limit-your-organization-has-disabled-claude-subscription-access/
- **抓取日期**：2026-12-04

### 背景定位
GamesRadar+ 报道（作者 Catherine Lewis），文章本体发布于 2026-12-01T15:44Z、在窗口外；按源档窗口口径，以窗内 HN 提交（2026-12-03 23:02 UTC）与项目持续更新（组织禁用 → 社区赠送 Claude Ultra → 复工）为锚放宽收录。项目本体 Foxhound 是「一个开源兼容层的 fork」，运行用户自供的 Xbox Series 文件，非官方移植进度榜 Portwatch 排第二（60.5% playable），Reddit 逐帖追踪修复。收录边界必须重申：项目涉及黑客泄露文件与 DMCA 风险，团队绝不模仿；本条收录目的是 AI 工具使用边界的警示样本，不是移植技术。在 AI×游戏谱系里，它是「AI 用量台账」纪律正在规约讨论中的第一手反面教材。

### 机制与数据
事件链三段：开发者 fatalgeck0 公开自述「烧穿公司 Claude 周限额」并请人接手 → 收到组织级禁用提示「Your organization has disabled Claude subscription access for Claude Code」→ Reddit 用户赠送 Claude Ultra 续命复工。源档提炼的三条机制教训：①组织级订阅是共享资源，管理员可一键禁用，个人挪用连坐整个组织；②AI 用量本身就是审计线索，异常用量直接触发管理员介入——「烧穿周限额」这种公开自曝等于自我暴露；③社区赠送续命 ≠ 合规，工具合规了、资产来源（泄露文件）不合规照样归零，Take-Two 打击只是时间问题。同系列报道（GamesRadar 同页推荐链接，源档已存标题清单）给出 vibe coding 的可靠性上限：前 Destiny 2 开发者称整场非官方移植竞赛是「the most ridiculous dumpster fire ever」。

### 原文引文
> At the same time as sharing some improvements to things like shoreline textures and black tiles appearing on water, developer fatalgeck0 shares a screenshot which reads, "Your organization has disabled Claude subscription access for Claude Code. Use an Anthropic API key instead, or ask your admin to enable access."

> Last week, they wrote: "This is my last update. i will be pausing as i have burned my company's Claude weekly limit and i just wanted to push someone to take this and built a great project if it helps. I want to play the game at 4k60 someday." Not really the best way of staying under the radar, it's got to be said.

（转注：开发者公开承认烧穿公司周限额后，组织管理员直接切断其 Claude Code 访问——异常用量本身就是暴露的审计线索。）

### 与本团队关联
「AI 用量台账」纪律正在规约讨论中，本条即其反面教材，对应两条台账要求：其一「账号归属一对一」——组织订阅不挪私用，私人项目不占公司额度（现有条款「凭证禁入提示词/.env/Git」管的是凭证位置，本条补的是订阅使用权边界）；其二「用量可审计」——本案例证明异常用量会直接暴露并触发组织处置，台账应让正常用量可解释、异常用量可预警。另按源档存档目的：任何「社区赠送工具续命」都洗白不了资产来源不合规，这条与泄露文件红线同读。

### 建议动作
仅存档。作为规约「AI 用量台账」条款讨论的反面案例引用（账号归属一对一 + 用量可审计两条）；不动其他流程。

## 条目 35｜Google Labs Pillowfort — Gemini 4 驱动的 2D/3D 游戏创作画布

- **类型**：AI 应用实践（大厂 AI 游戏创作工具发布）
- **来源 URL**：https://blog.google/innovation-and-ai/models-and-research/google-labs/try-pillowfort/
- **抓取日期**：2026-12-04

### 背景定位
Google Labs 官方博客发布（Elliott Breece, Product Manager），2026-12-03T18:00Z（北京 12-04 02:00），窗口内标准收录。Pillowfort 是 Google Labs 的实验性 Web 画布，覆盖 2D/3D 游戏的搭建、迭代与导出。谱系位置：prompt-to-game 之后的第二阶段交互路线——同门 Playground 走纯文本生成、Unity Spark closed beta（12-02 已归档）走专业引擎运行时，Pillowfort 走「画布直改」，源档明确把三者并置。收录边界：仅官方发布正文，产品体验/上限未经实测，不脑补。

### 机制与数据
四个机制：①起步三选一——guided questions（概念/机制/玩家/视觉风格几问）、上传手绘草图与自有素材、remix 他人游戏；②画布直改——暂停运行中的游戏，在画面上圈选/涂鸦/钉注释指定改动，配对话式编辑；③上传素材承诺不用于训练（"Your uploads are not used to train our models"）；④分发闭环——托管链接浏览器试玩 + remix 分叉 + ZIP 全量导出，「Coming soon」直接发布到 Playground。商业模式未披露（免费实验；美国、印度、日本、墨西哥、尼日利亚、巴基斯坦、菲律宾 7 国 18+ 首发，其余 waitlist）。发布策略是找真实工作室站台：ustwo studios（Monument Valley 系）与 plai 共创 showcase（Prism Garden / Bloom / Hoard，另有 Google Labs 自制 Bedtime Bounce / The Great Mochi Escape），plai 执行创意总监 James Dick 背书引言。

### 原文引文
> Built with the Gemini 4 model family, Pillowfort is designed for hands-on co-creation with AI. It's a web-based game creation canvas where you can start from an idea, an uploaded sketch or by remixing another game. Pillowfort keeps you in the driver's seat while handling the repetitive setup, code, and asset generation so you can focus on mechanics, pacing, art, and feel.

（转注：官方把「人在驾驶座」写进产品话术——卖点不是全自动生成，而是人类可控性。）

> - **Start with a plan, your own art, or both:** Kick off with a few guided questions about your concept, mechanics, player, and visual style, or upload your own hand-drawn sketches and custom assets right from the start. Your uploads are not used to train our models.

（转注：上传自有素材承诺不用于模型训练——资产保密条款已成商业 AI 工具的选型必查项。）

### 与本团队关联
其一，圈选批注式协作是「人是第一责任人」的具象化交互样本：暂停、圈选、涂鸦、钉注释的反馈回路比纯聊天改代码更贴近美术直觉，可借鉴到团队 Godot 工作流（截图 + 圈选 → AI 指令）做小样实验。其二，「上传不训练」条款与团队 MinIO 资产不外流底线同构——与条目 20 spritefy 数据边界未核形成对照，核对口径可直接复用本条原文。其三，ZIP 导出「不锁定」的护城河逻辑，对团队 Steam/itch 发布准备的启示是保留引擎工程全量导出能力，不把工程锁死在任何托管平台内。

### 建议动作
值得深挖：试玩记录画布直改交互（作团队「截图+圈选→AI 指令」实验的交互参照）；「上传不训练」条款原文留档核对；跟踪 Playground 发布通道开放节奏与 7 国之外的 waitlist 放量。

## 条目 36｜Devin for Gaming — 云端 AI 代理跑引擎构建与试玩（Cognition）

- **类型**：AI 应用实践（AI 云端代理跑游戏工程，产品营销页）
- **来源 URL**：https://devin.ai/gaming
- **抓取日期**：2026-12-04

### 背景定位
Cognition 的 Devin for Gaming 产品页（营销页，无署名、无日期）；按源档窗口口径，以窗内 HN 提交（item 50751393，2026-12-03 19:48 UTC）为锚放宽收录。谱系位置：「AI 代理 + 云 GPU/Mac VM 跑游戏构建/试玩」的产品化形态——把 12-03 详尽版中 godot-ai、unity-cli-loop 代表的「本机编辑器接管」整体搬到云端虚拟机。收录边界：revenue 6x、250K 模拟玩家、20 个 bot 等收益数据均为厂商自述、未经独立验证；收录目的是记录该产品形态的完整配置清单，不构成采购建议。

### 机制与数据
工具面六项：Unreal（真实图形构建试玩）、Unity（build / play mode tests / GPU playtest）、Godot（"Build and play your Godot game in the cloud"，与 Unreal/Unity 并列一级支持）、Blender（GPU 建模渲染）、Perforce（depot 同步后构建测试）、iOS（Mac VM 免自购 Mac）。算力规格：每会话独立 VM、独占整块 NVIDIA T4、GPU 及显存每会话擦除、私有网络。编制样本：Talofa Games 的 Jenny 以 SuperJenny + 20 个 Devin Bot 运转一人工作室（自称 revenue 6x），bot 职能表覆盖 Engine / Release / iOS / Android / Device Test / Repro / Test / Dev / Backend / LiveOps / Analytics / Performance / Crash / Art Pipeline / Localization / Store / Payments / Support / Security / Docs，每 bot 每日站会汇报——目前「AI 代理团队编制」最完整的公开清单。验证用法：Pitch Labs 每晚一个 bot 在可模拟 25 万并发玩家的模拟器里繁殖「作弊 bot」攻破游戏经济。安全口径：输入输出归客户 IP、模型供应商零数据留存、RBAC/SSO/SCIM/OIDC、审计日志。商业：Devin for Gaming Credits 计划开放 indie 申请，至多 $65k 额度。

### 原文引文
> Devin cloud agents run game editors, build your game and playtest changes on built-in Mac and NVIDIA GPU virtual machines, without tying up your local hardware

> "Devin Bots and the new T4 GPU VMs made stress-testing game economies a breeze.
>
> Every night, a Devin Bot spins up its own T4 VMs and breeds generation after generation of bots that try to cheat at the game, on a simulator that can play 250K players at once."

（转注：核心卖点是「不占本地硬件」的云 GPU 会话；每晚繁殖作弊 bot 是对抗性数值验证的新用法。）

### 与本团队关联
与 runner 现状（CPU-only 无 GPU、编译热约束 nice + 低并行）直接对标：云 GPU 会话恰好补「构建后实机试玩级验证」（图形、帧率）这一 CPU-only CI 做不了的缺口，不必自购 GPU；但数据外发与按会话成本需按项目分级，其安全条款清单（per-session 擦除、零数据留存、RBAC、审计日志）与团队「凭证禁入、资产不外流」底线的核对项高度重合，可直接抄成评估表。编制上 2D 小团队不必 20 个 bot，「Art Pipeline Bot + Test Bot + Release Bot」三件套即可覆盖资产管线 / settle_gate / 构建发布骨架。作弊 bot 思路可平移到 2D 数值/经济系统的自动攻防测试。与条目 34 对照读：Devin 是「组织配给 AI 算力」的正面形态，Foxhound 是挪用组织资源的反面形态——同一天出现，恰成一体两面。

### 建议动作
值得深挖：列「云代理 GPU 试玩」互补场景清单——哪些任务留本地 CI（headless 导出、静态校验）、哪些值得上云（试玩级验证、iOS 构建、数值攻防压测），逐项标注数据外发边界与预估会话成本；$65k indie 额度的申请时机放在发布窗口前评估；revenue 6x 等收益数据待第三方验证后再议采购。

## 条目 37｜Future plc FY2026 年亏 2.02 亿英镑 — 游戏媒体品牌「in transition」（GI.biz）

- **类型**：AI 应用实践（行业财报 / 内容媒体业务）
- **来源 URL**：https://www.gamesindustry.biz/media-publisher-future-says-its-gaming-brands-are-in-transition-as-it-posts-202m-loss
- **抓取日期**：2026-12-04

### 背景定位
GamesIndustry.biz 报道（作者 Jon Hicks），发布于 2026-12-03T16:11:20Z（北京 12-04 00:11），窗口内首发；财报本身为 Future plc FY2026 全年（12-03 盘后公布），同为窗内事件。Future 是 PC Gamer、GamesRadar+、Edge、Retro Gamer 母公司，本季把游戏品牌归类为「in transition」。谱系位置：内容行业 AI 冲击最完整的单篇财报叙事——「Google 流量腰斩 → 年亏 2 亿英镑 → human-originated expert content + AI 降本」三段俱全；对「人是第一责任人」的团队是反方向参照：大媒体用 AI 替内容岗，我们用人在管线卡点。收录边界：仅 GI.biz 报道一篇，官方投资者演示材料未另抓。

### 机制与数据
核心数字：亏 £202.2m（2025 年经营利润 £121.9m）；营收 £710.4m（-4%）；EBITDA £180.1m（-19%）；电商导购收入 -18%、程序化广告 -26%（高毛利直售广告 +13%，70% 数字广告已直售）；网站流量自 2022 年 3 月约腰斩，直接归因「Google 减少向媒体站的导流」；股价五年 -92%、公布当日 -11%。降本线：裁员是 £7m 节省主因，FY2027 目标 £20m、FY2028 £25m（约三倍），CEO Kevin Li Ying 明说用 AI 改善运营流程；B2B 十五品牌以 $75m（£58m）卖给 Stagwell。转型样板 PC Gamer：PC Gaming Show、品牌内容收入 +4%、两周发 30 条 GTA6 TikTok 短视频（该游戏尚未上 PC）、52,000 会员 + 100,000 邮件订阅。矛盾位：「human-originated expert content」当增长卖点与 AI 降本裁编辑（GamesRadar+ 编辑部在裁员名单内）在同一份财报并存。

### 原文引文
> Future PLC, the publisher of PC Gamer, GamesRadar+, Edge and Retro Gamer, has classified those brands as "in transition" as it announced a £202.2m loss in its full-year results and the divestment of its B2B business. It highlighted PC Gamer as an exemplar of its updated strategy of focusing on "human-originated expert content," in the face of declining traffic referrals from Google.

> The firm said that job cuts were the primary driver of £7m in cost efficiency savings in 2026 alongside contract reviews and a reduction in properties. It plans to increase cost efficiencies by almost three times in FY 2027, to a total of £20m, rising to £25m in FY2028. Li Ying said the firm was using AI to improve its operational processes.

（转注：同一份财报里，「人类专家内容」是增长叙事、AI 是降本工具——两者并存正是张力所在。）

### 与本团队关联
两层启示。内容策略层：AI 可接管运营环节（排版、分发、流量适配），不替代署名内容资产——「human-originated」正在变成可写进商店页与 pitch 的正面标签，与条目 13 克隆危机四连、Steam AI 披露逻辑同向；团队宣发应做「AI 化环节 vs 人类署名环节」对照清单。渠道风险层：发行准备期的媒体名单应对 GI.biz / Eurogamer / PC Gamer 系的稳定性留预期——其上游依赖单点（Google 流量）与 12-03 档 gameschart 域名过期（52.8% Steam AI 数据无源）同属一类风险样本，「上游依赖」要进团队风险评估的常规项。

### 建议动作
值得深挖：起草团队宣发内容策略对照表（哪些环节 AI 化、哪些环节坚持人类署名）；媒体合作名单加稳定性标注；跟踪 FY2027 £20m 降本目标的落地方式（AI 实际用在哪些岗位），作为「AI 替代内容岗」一线观测样本。

## 条目 38｜GAlbanese09/spritebrew — AI 像素 sprite sheet 生成闭环（AGPL-3.0）

- **类型**：AI 应用实践（像素 AI 生成 Web 平台，TypeScript）
- **来源 URL**：https://github.com/GAlbanese09/spritebrew
- **抓取日期**：2026-12-04

### 背景定位
独立开发者 George Albanese 的 spritebrew.com 同源仓库：2026-04-03 创建，最后 push 2026-12-03T17:47:58Z（窗内收录锚点），88★，TypeScript，AGPL-3.0。谱系位置：与今日已归档的 sprite32（提示词方法）、spritefy（MCP 远程资产）、spritesmear（smear 动画帧）同主题不同工具链位——spritebrew 是「Web 生成平台」形态、闭环最完整的一个；12-03 详尽版「抓到未收录」曾列其名（与 spritecast/pixelbolt 同类、当日条目已有更强代表），今日以独立档案入库、定为仅存档。收录边界：生成后端（Retro Diffusion 调用）为私有服务不在仓库——自部署只得切片/预览/编辑/导出的工具壳，无生成能力。

### 机制与数据
闭环五步：Upload & Slice（按网格或自动检测切帧、一键清背景带预览与 Undo）→ Preview（方向键走查、多背景核对）→ Export（7 格式）→ Pixel Editor → pixel-perfect Resizer——确定性工具免费无账号；AI 生成（Create Sprite / Animate from Text / Animate My Character）需账号走 token。生成底座为 Retro Diffusion 像素专用模型。token 账本：新号 15、每日登录访问 +3、连续第 7 天 +6；Fast 5/sprite、Plus 16、Pro 40、动画 25/自定义 50；失败自动返还 token；免费账号 Plus/Pro/动画累计上限 10、Fast 上限 30；token 包 $4.99 起、无订阅。导出 7 格式：TexturePacker JSON、Aseprite（.aseprite+JSON）、GameMaker Strip、RPG Maker MV/MZ、Godot SpriteFrames、PNG 帧序列、GIF。工程栈：Next.js 16 / React 19 / Cloudflare Queues+KV+D1+R2 / Stripe / Clerk / PixiJS 8，队列化生成、token 与返还由服务端记账。许可两层：AGPL-3.0 服务化条款（修改版部署为服务须同许可开源）+ §7(e) 名称/logo 不随授予，fork 必须改名。

### 原文引文
> **Pixel art sprite sheets for game developers.** Make a character from a description, animate it, slice the sheet, fix it in the pixel editor, preview it and export it for your engine.

> It is built by [George Albanese](https://github.com/GAlbanese09), an endpoint automation engineer by day and solo indie developer by night, with Claude as a working partner.

（转注：README 把 Claude 列为致谢里的「working partner」——单人开发者以 AI 为搭档交付完整产品闭环的实证样本。）

### 与本团队关联
像素 AI 生成线谱系对比：sprite32（提示词工程）、sprite-atlas-kit（图集提示词）、spritefy（MCP 接入）、spritesmear（动画帧）、spritebrew（Web 平台闭环）——本条价值在闭环结构与导出格式清单：Godot SpriteFrames 直出意味着生成结果可零转换进团队 Godot 4.7.2 工程。但直接接入不可行：AGPL 服务化条款严于常规开源 + 生成底座私有付费，自部署无生成能力、fork 还须改名。可借的是设计而非代码：「确定性工具免费、生成收费」的分层定价与「按质量档计价 + 失败返还」的 token 账本，正可借进团队内部 AI 产线的用量核算设计——与条目 34 的用量台账纪律是同一条河的两端：对外平台用 token 账本管收入与配额，团队内部用台账管配给与审计。

### 建议动作
仅存档：不接入（AGPL + 私有付费底座）；留两份参考——导出 7 格式清单（对照团队图集管线评估缺哪种出口格式）、token 账本计价与失败返还设计（借进内部 AI 用量台账草案）。
