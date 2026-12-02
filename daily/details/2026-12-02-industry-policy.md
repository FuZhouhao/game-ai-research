# 2026-12-02 详尽情报｜业界与政策（条目 16~20）

> 速览索引：daily/2026-12-02.md（条目 16~20）
> 纪律：本文件所有事实以 sources/2026-12-02-*.md 原文存档为准；未能抓取的内容标注「未及抓取」，禁止编造。

## 条目 16｜Valve 取消 2027 年 2 月 Steam Next Fest：AI 量产提交冲垮审核管线

- **类型**：新闻／平台政策（Steam 官方活动取消 + 提审流程整改）
- **来源 URL**：https://www.gamedeveloper.com/pc/valve-cancels-february-2027-steam-next-fest-to-make-improvements （Steamworks 一手公告：https://store.steampowered.com/news/group/4145017/view/696530069632320391 ）
- **抓取日期**：2026-12-02（web_reader 原文全文抓 Game Developer 报道；Steamworks 一手公告本机 curl 超时未落地、其引文为搜索摘要口径需复核；源文归档 sources/2026-12-02-valve-cancels-next-fest-ai-submission-surge.md）

**事件与时间线**：Valve 于 11-30 在 Steamworks Development 博客官宣取消原定 2027-02-22~03-01 的 Next Fest 档期（2027 年 6 月档期仍列在文档中），归因「提交量激增」，其中大量为生成式 AI 快速量产的提交，但官方通篇不直接点名 AI；Game Developer 于 12-01 报道并直接把 AI surge 写进标题。Valve 的应对：增聘审核人员、上线提审新工具、探索改动以「提高首次提交过审率」；更多细节要到 2027 年初更新。次日（12-01），itch.io 反向官宣 "New games, demos and more festival" 承接 2 月档期真空：定档 2027 年 2 月下旬、投稿开放至 2027-02-15、征集首次发售作品（含 Draft/Restricted 状态）与已发售项目的 major updates、计划 homepage takeover，且投稿页必须含 AI disclosure、"Low effort, spammy pages, bulk submissions are not allowed" 两条硬门槛（源文归档 sources/2026-12-02-itch-io-new-games-demos-festival.md）。

**数据与证据**：GameDiscoverCo 口径：2026-11 Steam 新增游戏数为 2025-11 的 2.7 倍（搜索摘要口径，经 gam3s.gg 转述、原 newsletter 未能直接抓取，需复核）；2025-11 基准约 1,984 款（wnhub 口径）——按此推算 2026-11 约 5,300+ 款（推算值，非一手数字）。注意与条目 17 的 Alinea「11 月 11,127 款（games+demos+DLC）」口径不可直接对表。此前 Valve 已预警审核变慢、大量游戏因此错过预定发售日；有报道称审批从 3-5 工作日拉到约 12 个工作日（搜索摘要口径需复核）。itch.io 侧同现象互为镜像：游戏页日增量在约两个月内翻倍、官方称已删除约 2TB AI slop（源文归档 sources/2026-12-02-itch-io-new-games-demos-festival.md）。

**各方反应与争议点**：r/Games 开发者抱怨「2 月 demo + 春季发售」计划全被打乱：要么无节赴市要么推迟；Valve FAQ 明确对此不开例外。媒体标题直书 AI 归因而官方只说「提交量大增」——平台表态与媒体归因的温差本身是信号。Epic 在线总监认为 Valve 应对不足、前 Square Enix 高管称 "Steam is derelict of its duty"；Chet Faliszek（前 Valve 写手）反对以大幅提高上架费设槛，"You can't just charge everybody $3,000"，并提醒成功独立开发者「忘了自己起步时什么样，对西方国家以外的人尤其如此」（源文归档 sources/2026-12-02-gamesradar-faliszek-steam-fee-opinion.md、sources/2026-12-02-itch-io-new-games-demos-festival.md，均并档入本条目；归档头部关联条目号已同步更正）。第三方自救：PC 游戏通讯作者 Lucy James 组织 "celebration" 以 "plug the discoverability gap"。

**与本团队关联**：团队 Steam/Itch 发行规划中「demo 进 Next Fest 拉愿望单」不能再当默认路径；2027 年若上线需按「无节可用」设计愿望单与曝光策略，排期给审核拉长留余量。itch 新节是 2 月真空的直接备选场地，AI 披露是投稿门票（与我们「如实披露」边界天然对齐），Draft/Restricted 可投意味着早期 demo 即可参与；若决定参赛，Godot 4.7.2 headless CI 导出 demo 包需倒排至 2027-02-15 前出可用版本。

**对规约工作流的影响**：发行工作流新增「档期风险」检查项——任何依赖平台活动的时间表都要有活动被取消的备选路径；投稿页 AI 披露项对接 dev-standards-draft.md §6；持续盯 2027 年初 Valve 整改细节与是否动收费/审批结构。

## 条目 17｜Steam AI 披露统计：2026 年 41% 新作带 AI 披露，两年增 455%；83% 新作 CCU 不过 10

- **类型**：新闻（GamesRadar+ 报道，引 SteamDB / Alinea Analytics 数据）
- **来源 URL**：https://www.gamesradar.com/games/valve-doesnt-want-to-talk-about-it-but-steams-slop-problem-is-obvious-ai-disclosures-are-up-nearly-500-percent-in-2-years-and-most-games-never-crack-10-concurrent-players
- **抓取日期**：2026-12-02（web_reader 原文全文；源文归档 sources/2026-12-02-steam-ai-disclosure-stats-gamesradar.md）

**事件与时间线**：Steam 2024 年引入 AI 披露机制；SteamDB 年度累计口径：2024 年 18,409 款新作中 2,215 款带 AI 披露（约 12%）→ 2025 年 21,170 款中 4,677 款 → 2026 年 29,554 款中 12,311 款（超 41%），两年增 455%；报道强调 "And that's just the games that actually disclosed"（这只是实际披露的）。Crimson Desert、Arc Raiders、NBA 2K27 等大作均带 AI 披露。同口径下披露流程本身出现审核积压，有开发者因披露审核推迟发售。

**数据与证据**：Alinea Analytics：11 月在 Steam 发售的 11,127 款（games+demos+DLC）中仅 1,925 款（约 17%）同时在线（CCU）超过 10 人，"The other 83% couldn't get over 10 CCUs"。口径提示：本条为 SteamDB 年度累计，与 daily/2026-11-27.md 条目 30 的「10 月单月 49.9%~54.3%（约 63,600 款统计）」是不同统计口径，可并读趋势、不可直接对表。

**各方反应与争议点**：报道批评 Valve 方案「merely proposals to throw more people and algorithms」（治标）；直接封禁不现实（谎报者照样上架）、折中方案让所有人都不满；Steam 一贯不做内容策展——"(Except when receiving pressure from payment processors, of course.)"（除支付处理商施压时例外，暗指此前 Ill 收支付风控事件一类动作）。

**与本团队关联**：披露已是常态（小游戏 CCU<10 者披露率高达 47%，见 2026-11-27 条目 30）——如实披露不构成竞争劣势，反而规避下架风险；小而精 + 如实披露 + 人工把关是我们对 slop 生态的差异化定位；从第一版起按预生成内容如实勾选（预生成/运行时分列，§6）。

**对规约工作流的影响**：AI 披露从「合规义务」升级为「曝光策略」——玩家侧已有 itch.io 一键屏蔽 AI 内容的主动过滤，披露口径影响商店页可见性；83% 新作 CCU<10 说明立项期就要做愿望单与曝光预期管理，不指望自然流量；政策动态持续回写 dev-standards-draft.md §6。

## 条目 18｜decomp.dev 宣布 sunset：AI 冲垮反编译社区协作生态

- **类型**：官方声明（decomp.dev 站点公告）
- **来源 URL**：https://decomp.dev
- **抓取日期**：2026-12-02（web_reader 原文全文；源文归档 sources/2026-12-02-decompdev-sunset-statement.md）

**事件与时间线**：公告日期存档未载（正文与页面元数据均无明确日期）。decomp.dev 诞生于 2024 年，为反编译进度匹配/社区协作提供集中化索引。时间锚：2026 年初 Opus 4.6 + GPT-5.4「似乎认识我们特定的工具链」，在干净代码库 + 详尽文档场景产出可用结果，但仍需人工清理、且会「作弊」（编译出相同机器码但显然非原开发者写法的代码），单任务成本高昂；近期 GPT-6-Astra：能理解复杂指引、交叉引用符号与调试信息、生成自然代码、是「exceptionally good permuters」（配合脚本穷举源码形态）、长程一致性更好、更快更便宜。作者结论："It is now clear that, with the right guidance, human input, and code reviews, AI can expedite the decompilation process in a significant way. What is also now clear is that the community aspect of decompilation has been broken."

**数据与证据**：公告列举三类滥用：①敌对 AI「补完」他人进行中的 decomp fork；②移植竞速——"anyone with an AI subscription can manage to create a port or static recompilation that functions at a basic level"；③混淆 decomp 与移植概念（"Sloptubers" 与 /r/decomps 一类社区），把社区变成 "hollow numbers game"（"burn tokens to make number go up"）。公开索引/排行榜「造成的伤害大于价值」。

**各方反应与争议点**：处置——既有项目 track、项目页与历史数据保留，主索引与新项目停用；明确禁止 fork（站点代码从未采用开源许可证、all rights reserved，且强调 "(entirely human written)"）；明确说明「为何不禁 AI」："AI is not the issue by itself"、slop 难以定义与执行审核、独力 hobbyist 没精力做仲裁。署名 @encounter。Ars Technica / 404 Media 等媒体报道与社区反应：未及抓取。

**与本团队关联**：对团队无直接业务影响（我们不做反编译）；价值有二：AI 能力曲线的一手从业者证言（2026 年初「能用但要人收拾」→ 近期「长程一致、更快更便宜」，与我们在其他条目观察到的曲线互证）；公开排行榜/数字面板防刷的教训——本雷达「每周人工筛 5~10 条」的机制恰好是反 hollow numbers game 的设计。

**对规约工作流的影响**：引用社区成果前先查许可证（无许可证=默认禁止复用，本例是活样本）；团队任何「数字看板」（雷达统计、CI 指标）都要防刷并注明口径；dev-standards-draft.md §2 闭源红线再确认——第三方未开源组件不进仓库。

## 条目 19｜GameLook：仅 8% 认可 AI，中国游戏圈为何不见“反AI浪潮”

- **类型**：评论文章（GameLook，腾讯新闻）
- **来源 URL**：https://news.qq.com/rain/a/20261130A0GL1K00
- **抓取日期**：2026-12-02（web_reader 原文全文；源文归档 sources/2026-12-02-gamelook-china-no-anti-ai-wave.md）

**事件与时间线**：GameLook 11-30 发文（publishedTime 2026-11-30T22:56:26+08:00）。背景：冯骥（《黑神话：悟空》制作人、游戏科学创始人）8000 字长文《后AI 时代最重要的问题》上周末刷屏、转发超 10 万；GameLook 认可其部分观点（AI 导致智力资本化、文娱产业撕裂与垄断），但指出文章已脱离游戏行业、未回答「从当下困境如何走向理想未来」。文内时间锚：11 月 17 日欧洲六国游戏行业工会联合声明呼吁抵制 AIGC。

**数据与证据**：「最近GDC的一项调查就显示，只有8%的3A游戏开发商认为生成式人工智能对游戏行业发展有正面影响」；红果 AI 短剧制作成本可能只有宣发成本的十分之一；蔡浩宇 2024 年观点：AIGC 只会留下 0.001% 顶尖从业者；海外各大游戏平台（甚至 Nexus 这样的 Mod 社区）已加入强制标注 AI 使用规定，itch.io 有一键屏蔽 AI 内容功能，而国内平台完全没有类似动作、许多厂商也不向玩家告知 AI 使用情况；「AI酒馆」已几乎能覆盖 RPG 玩家的角色扮演需求。

**各方反应与争议点**：文章核心论点：①「游戏的短剧化和短剧的游戏化」——AI 产能无差别轰炸用户注意力，变相降低所有开发者产品的曝光量，「尤其是没有太多能力进行营销推广的中小团队」；②中国缺自下而上的合力，只能靠厂商自律 + 玩家倒逼（二次元/头部精品在美术上谨慎，小游戏 AIGC 几乎成行业惯例）；③AI 增量不明确、主要是替代脑力劳动，加剧供需失衡；抽掉中低层岗位将毁掉人才培养土壤；④警示：避免像 Character.AI 案件那样等极端案例引发立法再补救。结语引冯骥理想与 9 月 DeepSeek V4.1 刘胜《我不得不把才华埋葬在昨天》呼应，「游戏可以说天然就是AI技术的完美试验场」。

**与本团队关联**：我们正是文中「没有太多能力进行营销推广的中小团队」——「中小团队曝光被无差别稀释」就是我们的处境，应对即如实披露 + 人工把关的品质差异化；面向 Steam/Itch 全球市场，海外披露与反 AI 情绪是我们的真实约束；未来若做国内发行，披露口径按 §6 从严不就低（国内平台无强制、厂商不告知是现状而非许可）。

**对规约工作流的影响**：8% + 0.001% 两个数字可作为团队内部「AI 使用边界」讨论的输入素材；「AI 参与点说明」字段在国内发行语境同样适用；行业雷达信息源增补中文源（GameLook 等游戏业媒体），覆盖国内侧 AI 舆论。

## 条目 20｜SAG-AFTRA 推出 Pre-Funding Pitch IMA：demo/vertical slice 可聘工会演员（窗口外自选）

- **类型**：新闻（GamesIndustry.biz）
- **来源 URL**：https://www.gamesindustry.biz/sag-aftra-launches-new-video-game-agreement-enabling-devs-to-hire-professional-actors-for-demos-and-vertical-slices
- **抓取日期**：2026-12-02（web_reader 原文全文，正文止于 "Mentioned in this article"，存在页面截断；源文归档 sources/2026-12-02-sagaftra-prefunding-ima-gibiz.md）
- **时点标注**：原文发布于 2026-11-06，在本日窗口（11-28~12-02）之外；侦察判断其与 Steam AI 披露生态直接相关，作为窗口外自选条目保留

**事件与时间线**：SAG-AFTRA 于 2026-11-06 前后推出 Pre-Funding Pitch Interactive Media Agreement，覆盖 demo、vertical slice、trailer、teaser、sizzle reel、可玩原型；资格条件：已锁定初始制作资金不超过 30%、成品不得「看起来已完成」；众筹发行的项目不合格；不得商业发行或公开可玩；部分满足条件的开发者 "may be eligible to seek a waiver"。背景时间线：2024–2025 年罢工 11 个月（争议点为薪酬、未受监管的 AI 使用、安全），此前已签 Interactive Media Agreement（涨薪、健康与退休金、AI safety guardrails）；罢工期间曾为学生项目与 game jam 发过两个专项协议。

**数据与证据**：Duncan Crabtree-Ireland（工会 national executive director & CEO）："streamlines the hiring of professional union talent... extra edge to get the backing they need in an extremely competitive industry"；Sean Astin（工会主席）："up their game... capturing both imaginations and funding"。开发者/出版商侧反应：未及抓取。

**各方反应与争议点**：目前入档的仅工会官方口径（见上引语）；资方与开发者反应未及抓取，无法呈现争议光谱。与 AI 议题的关联在于：该协议是 2024–2025 罢工（AI 使用是核心争议之一）后工会体系的延续——真人表演在早期融资阶段的用工被正规化。

**与本团队关联**：现阶段无配音/动捕管线，本条不触及当前业务；信号意义：demo/prototype 阶段的正式用工（含真人配音）正被工会条款正规化，未来若做北美发行并采用真人配音，需先查 SAG-AFTRA 条款适用性。

**对规约工作流的影响**：发行检查清单候选项：「北美发行 + 真人配音 = 查 SAG-AFTRA 条款」；概念区分——工会 AI 护栏（劳方协议）与平台强制披露（商店规则）是两条线，我们的 §6 披露合规是最低要求，不因项目非工会而豁免。
