# 2026-12-03 详尽情报｜行业与政策（条目 10~13）

> 速览索引：../2026-12-03.md；本文是侦察完整报告的归档展开；源文原文归档见 sources/ 下 2026-12-03-*.md。
> 纪律：每条附原始 URL + 抓取日期（2026-12-03）；只录侦察时实际抓到的内容，缺失处明确写「未及抓取」，禁止编造补齐。

本批共 **4 条**，主窗口 2026-12-02 ~ 12-03（约 48 小时；条目 12 按「较旧但重要」放宽收录）。本日行业与政策轨道的主线是「平台与巨头在 AI 冲击下重排规则」：Xbox 在 Steam 被 AI 生成游戏冲垮审批、Next Fest 被迫取消的背景下反向操作——砍掉概念审批、把发行流程做成 AI 代理可脚本化的 CLI，用「降门槛 + 保质量」抢开发者；Krafton 把 AI 当基础设施投下 5270 亿韩元建自有数据中心，头部发行商开始为算力付固定资产成本；中国区方面，《黑神话：悟空》制作人冯骥 8000 字长文把 AI 议题从效率工具推到分配与价值观之争，在国内行业刷屏。本批另收引擎政策跨引擎扩散事件：GameMaker 于 12-01 正式采纳 Godot 的 AI 贡献准则（条目 13，「15 行 trivial」阈值原样复用，Hacker News 12-02 达 201 分）。窗内 SAG-AFTRA、诉讼/监管、Epic 等子话题均无新事件（负发现见检索覆盖）。

## 条目 10｜Xbox 开发者新政：取消概念审批、发行流程 AI 代理化：平台在 Steam AI 洪流背景下反向降门槛

- **类型**：平台政策（主机/发行）
- **来源 URL**：https://www.gamesindustry.biz/xbox-announces-raft-of-dev-features-including-faster-approvals-ai-ready-workflows-and-easier-distribution-to-playtesters-and-reviewers
- **抓取日期**：2026-12-03

### 事件与时间线
- 2026-12-02 19:00 UTC，GamesIndustry.biz 报道 Microsoft 当日起滚动上线一批 Xbox 开发者向更新；完整清单见于同日 Xbox Wire 官方博客，署名为 Xbox CTO Scott Van Vliet（2026 年 3 月由 Asha Sharma 任命）。
- 关键节点：概念审批（up-front concept approval）取消；零售主机可转 devkit（ID@Xbox 成员当天即可启用）；12-04 起开放未发行游戏的单次使用评测码（single-use Playtest review codes）。
- 背景时间线：Sharma 与 Van Vliet 此前多次公开表示 Xbox 开发环境「过于复杂」；Van Vliet 近月连发帖称上架「应该比今天更容易」、评测「步骤太多」（导火索之一是今年《使命召唤：现代战争 4》发售前缺评测引发玩家不满）；前铁拳制作人原田胜弘近期公开批评 Series S「sucks」。

### 数据与证据
- 概念审批取消：「saves up to 14 business days of additional review」，提交表单大幅缩短；身份、法律、安全、发布认证检查保留。
- 图形/编译：AMD FSR 4.1.2 与 4.1.2 Lite 全量可用（GTA 6 在 Series S 上跑 1080p 所用的同一技术路线，但官方说明并非直接取自 Rockstar 的工作）；GDK 新增 xdxc.exe，采用基于 Mesa 的实验性 ACO 后端，「compiles 4-5x faster and delivers up to 16% performance gains at runtime」；PC 端经 Advanced Shader Delivery 自助预编译着色器，加快加载。
- PlayFab Foundation Mode：免费解锁跨平台核心服务（匹配、派对网络、进度、经济、live-ops 管理），面向所有 Xbox 游戏的全平台玩家。
- Playtest：未发行 build 可私有分发给最多 10,000 名玩家（PC + 主机），「without certification or a full Store product page」，支持批量创建测试账号；远端设备 setup 缩到约 1 分钟。
- Achievement/Gamerscore 政策更新：终止同体验跨平台重复成就；分层 Gamerscore 准入——无履历的开发者其分数在达到一定销量与参与度后才显示。
- CLI：「turns manual Partner Center tasks like game setup, sandbox configuration, test accounts and first sign-in into scriptable, agent-friendly workflows」。
- Van Vliet 表态：这些变化「a start」，未来几个月还有更多。

### 各方反应与争议点
- GI.biz 消息人士：这批改动多为长期积压的功能请求，在新管理层治下被优先，目的是把 Xbox 改造成对独立团队与 3A 都更友好的开发平台。
- 核心争议点：在 AI 生成游戏冲垮 Steam、导致审批大排队与 2027 年 2 月 Next Fest 取消的背景下，Xbox 反向砍掉前置审批。GI.biz 消息人士称 Xbox 有信心守住质量控制、避免重蹈 Steam 覆辙——这恰是本条目与「Steam AI 洪流」主线的对位：一边因 AI 内容收紧暂停节日，一边降门槛抢开发者。
- 原田胜弘对 Series S 的公开批评构成本次硬件/政策宽松化的反面声音（GI.biz 文中引用）。

### 适用边界
- 仅限 Xbox 平台（主机 + Xbox on PC 应用）；devkit 转换需加入 ID@Xbox；认证与身份/法律/安全检查不取消；内容质量准入标准（如何过滤 AI 粗制内容）官方未给出细则——未及抓取。
- 中国区 Xbox 发行是否同步适用：未及抓取。

### 与本团队关联
- 直接利好多平台策略：小团队上架 Xbox 的行政前置成本（最多 14 个工作日）消失，零售主机当 devkit 省下专用开发机开支；1 万玩家无认证 Playtest 让小团队也能做大规模测试。
- 「agent-friendly workflows」CLI 与本团队 CI 心智同构：我们把发布任务放在 Gitea Actions 里脚本化，Xbox 官方现在也在把 Partner Center 手动任务 CLI 化——若未来上主机平台，这套 CLI 可直接接进现有流水线。
- FSR 4.1.2 Lite 面向上采样省 GPU，与 CPU-only 无 GPU 的本机环境无关，但说明主机侧对低配设备的优化路线（可借鉴到像素游戏的缩放/锐化选项设计）。

### 对规约工作流的影响
- 短期无强制动作：团队当前发行目标不含主机。若立项多平台，把「Xbox CLI + Playtest」列入发行工具调研清单即可。
- 平台信号值得回写行业雷达认知：平台方正在为「AI 代理跑发行流程」修路，规约中「正式批量产出走 CI」的方向与平台演进一致，不需要调整。

## 条目 11｜Krafton 投 5270 亿韩元建自有 AI 基础设施与数据中心：头部发行商把 AI 当固定资产投

- **类型**：发行商公告 / 投资（韩国区）
- **来源 URL**：https://www.kedglobal.com/korean-games/newsView/ked202612020006
- **抓取日期**：2026-12-03

### 事件与时间线
- 2026-12-02 11:31 KST，KED Global 报道：PUBG: Battlegrounds 开发商 Krafton 计划投资 5270 亿韩元（约 3.97 亿美元）于 AI 基础设施，包括设立一家全资子公司建设并运营自有数据中心。
- 副题给出战略定位：设立专门子公司，把 AI 研究从自有模型扩展到实体机器人（physical robotics）。

### 数据与证据
- 投资额：5270 亿韩元 ≈ 3.97 亿美元（KED Global 原文口径）。
- 页面关键词标签披露参与方与方向：Krafton Grid（自建算力品牌）、GPU、Kakao Enterprise（合作方）、Ludo Robotics、physical AI、自研模型；人名标签 Lee Yong-min、Kim Chang-han（Krafton CEO）——正文未展开其角色，未及抓取更多。
- 背景参考（同站相关新闻，非本事件）：Krafton 2025-06 以 750 亿日元（5.17 亿美元）收购日本 ADK，走跨媒体内容集团路线。

### 各方反应与争议点
- 未及抓取：抓取页正文较短，未见分析师、投资者或同业评述；韩国数据中心板块股票行情为关联新闻，不属本事件。

### 适用边界
- 韩国发行商的公司战略，不构成行业规则或政策变化；对第三方工具生态无直接约束。
- 数据中心为 Krafton 自用（原文口径），未宣布对外提供算力服务。

### 与本团队关联
- 无直接可用产出；其意义在信号层面：头部发行商愿意为自有 GPU 算力付固定资产成本，说明「租云 API」与「自建算力」两条路线在大厂层面已分化。小团队几乎必然走前者，无需跟进。
- 间接影响：大厂自研模型 + 开源生态的竞争，中长期会改善小团队能买到的工具（翻译、语音、图像）质量与价格——保持观察即可。

### 对规约工作流的影响
- 无。规约「大资产不进 Git、正式产出走 CI」的工具成本模型不受此事件影响；仅需在行业雷达认知里记一笔：游戏公司 AI 化正从研发提效延伸到机器人/具身智能（Ludo Robotics、physical AI 标签）。

## 条目 12｜冯骥 8000 字长文《后 AI 时代最重要的问题》：《黑神话》制作人把 AI 议题推到分配与价值观之争（放宽收录）

- **类型**：行业人物言论 / 中国区动态
- **来源 URL**：https://www.ithome.com/1/033/927.htm（IT之家报道版；原文 2026-11-27 发于冯骥个人公众号「冯骥Yocar」）
- **抓取日期**：2026-12-03
- **放宽说明**：原文发布于 11-27、IT之家报道 11-28，早于主窗口约 5 天；因属国内游戏行业 AI 议题的现象级讨论、讨论仍在持续发酵，且代表中国区头部制作人的公开立场，按「较旧但重要」收录。

### 事件与时间线
- 2026-11-27：游戏科学创始人、《黑神话：悟空》制作人冯骥在个人公众号发《后 AI 时代最重要的问题》，约 8000 字。
- 11-27 ~ 11-29：引发全网热议；IT之家（11-28）等多家媒体跟进报道（36氪、经济观察网、腾讯新闻、东方财富等均有转载/报道，URL 已记录但未逐页抓取）。

### 数据与证据
- 核心论点一「迁徙的高地没了」：过去机器替代肌肉，人向更高脑力层级迁移；这轮算力正面攻占脑力本身，「我们身后并没有什么更高一层的『超脑力工种』可供几亿人集体转移」。文中引用 Robert C. Allen（2009）《Engels' pause》图表佐证「产出增长未必同步转化为工资增长」。
- 核心论点二「淘汰的时钟加速了」：新技术铺开从二三十年缩到以月计，「模型吞掉新技能的速度，比人报班拿证快上一个数量级」——任何留在屏幕上的操作路径都会变成训练数据，被下一代模型吸收为默认能力。
- 分配主张：从「由 AI 而非人类劳动」创造的超额社会财富中提取公共红利、按人头平均分配；坚持按劳分配为主体的前提下普惠每个人；「人不是生产的手段，人只能是生产的目的」。
- 结尾表态：「去死吧，赛博朋克。去死吧，黑暗启蒙。每个人自由发展的时代，必将到来！」

### 各方反应与争议点
- IT之家口径：「文章发出后，引发全网热议」。具体各方立场（支持/批评的从业者与媒体评论）未及抓取，不编造。
- 可指出的争议结构（基于原文自身内容）：其「全民分红」主张触及分配制度讨论，超出常规游戏行业言论范围，是它破圈的原因；微信长图部分（原文后半）IT之家未转文字版，完整原文形态未及抓取。

### 适用边界
- 个人公众号文章，代表冯骥个人立场，不代表游戏科学公司政策；无监管效力。
- 讨论语境为中国区社交平台；对海外社区的影响未及抓取。

### 与本团队关联
- 「模型吞掉新技能的速度比人报班拿证快一个数量级」对小团队是直白警示：像素美术、Godot 工程这类可被屏幕录制为训练数据的技能，护城河窗口在缩短——工具链经验要尽快转成成品、IP 与品牌，而不是停在技能层。
- 头部制作人公开站队「人本位」并抨击「黑暗启蒙」，说明国内一线创作者对 AI 的公开叙事已经从「用不用」转向「为谁用、归谁所有」；团队对外沟通中披露 AI 使用时，应预期玩家对「AI 替代人」的情绪敏感度较高，披露措辞要落在「人主导、AI 提效」上。
- 冯骥立场与团队规约「人是第一责任人」同构：AI 产出都是草稿、人工评审兜底——这条行业风向反而支持现有规约，无需改动。

### 对规约工作流的影响
- 无流程改动。可作为团队 AI 使用披露文案的价值锚点参考（人主导 + 人工评审 + 透明披露），在 future 的发行页/商店页文案评审时引用。

## 条目 13｜GameMaker 采纳 Godot AI 贡献准则：引擎厂商「人类贡献优先」政策首次跨引擎扩散

- **类型**：引擎官方政策博文（一手）+ 行业媒体报道（二手）
- **来源 URL**：https://gamemaker.io/en/blog/gamemaker-ai-contributions（官方博客，2026-12-01）；https://www.gamesindustry.biz/gamemaker-adopts-godot-engine-projects-ai-contribution-guidelines-to-protect-the-ongoing-stability-and-maintainability-of-its-engine（GamesIndustry.biz 报道，2026-12-02）
- **抓取日期**：2026-12-03（官方博客经 web_reader 逐字抽取；GI.biz 经 curl+HTML 去标签逐字存档）
- **源文归档**：sources/2026-12-03-gamemaker-official-blog-ai-contributions.md（官方博客全文）；sources/2026-12-03-gamemaker-adopts-godot-ai-guidelines.md（GI.biz 全文）

### 事件与时间线

- 2026-12-01 00:30 UTC：GameMaker 官方博客发布《AI-Assisted Contributions in GameMaker》，署名 Russell Kay（Head of GameMaker，从业 30+ 年，参与过 Lemmings / GTA / Medal of Honor 等）。背景是 GameMaker 正加大引擎源码与 runtime 的开放力度（Source Available），需在开放的同时防 AI 低质贡献污染核心代码库。
- 2026-12-02 08:50：GamesIndustry.biz（Sophie McEvoy）报道此事；同日 Hacker News 帖子达 201 分，进入本窗口热点。
- 准则源流：Godot 于 2026-06 更新贡献政策（回应「demoralising」的 AI 贡献：禁自主 AI agent、禁 vibe coding、要求全部代码人类编写）；GameMaker 是首个公开采纳该准则的外部引擎。

### 数据与证据

- 四条贡献者准则（官方原文细则）：①人际沟通禁用 AI 生成文本——须亲自参与讨论；官方自动化检查作 first-pass quality gate；提交须英文，机器翻译可用于人写文本的英译。②禁止 AI agent 代开发者提交 PR——必须本人 review 并理解所提交内容。③禁止 AI 生成 substantial code——**15 行以内视为 trivial（与 Godot 同一阈值），超过则逐案评估**；「substantial」指可能影响稳定性、可维护性或架构完整性的大改动。④禁止 AI 生成 user-facing 媒体——文档必须亲写（机器翻译可作初稿）、图片用真实截图、**不接受生成式 AI 图像与音频**。
- 立场引语（逐字）：「Humans should be the first and last stop for contributions in GameMaker.」「We do not believe in the 'No more hand-written code' that has been mandated by others. We also feel strongly about not forcing AI assisted workflows onto GameMaker users. We're not going to be removing editors and replacing them with chatbots.」「the decision of how high your character jumps isn't something that should be automated, experimentation and failure with code, art and audio is part of that process.」
- 官方同时声明：这些给贡献者的准则也是 GameMaker 内部团队的自我要求；政策为「guidelines for now」，将随社区反馈演进。

### 各方反应与争议点

- HN 12-02 帖子 201 分（热度数据点）；讨论区具体评论观点未及抓取。
- 行业背景：IWGB 工会 2026-11 发布生成式 AI 宣言（「Generative AI is currently harming the games industry, its workers and the games they produce」），工人侧与厂商侧对 AI 的张力同期升温。
- 结构性信号：引擎厂商 AI 贡献政策出现趋同——Godot 定标准（2026-06），GameMaker 全盘采纳（2026-12），「15 行 trivial 阈值」原样复用。这是「人类问责制」成为行业事实标准的过程，而非孤立事件。

### 适用边界

- 准则只约束**向 GameMaker 上游的贡献**：自用仓库、自研项目、自有 AI 工作流不受限。
- 官方明确不反对熟练开发者适度使用 AI（「a powerful tool when used appropriately by skilled developers」），反对的是无人问责的低质批量贡献与「全面 AI 化」两个极端。
- 「15 行 trivial」是上游贡献的门槛，不是团队内部开发的门槛。

### 与本团队关联

- 团队规约「人是第一责任人」（CLAUDE.md §0.2：Claude 产出都是草稿，进 main 前必须人工评审）与 GameMaker/Godot 准则同构——行业正在用政策语言固化我们已有的内部纪律。
- 本开发机已挂载 godot-ai MCP（46 个编辑器工具）做 Godot 工程 AI 辅助；若未来向 Godot/GDExtension 生态上游贡献（导出插件、本地化工具等），须先核对目标项目 AI 贡献政策——Godot 已禁自主 agent，回馈开源的路径已被政策收窄。
- 我们允许 AI 生成正式资产的前置条件（人工评审 + 源文件可追溯）可对照其第④条：GameMaker 连文档机翻都只收作「初稿」，比团队现行标准更严。

### 对规约工作流的影响

- settle_gate 的人工评审环节获得外部佐证：上游引擎社区与我们在「AI 产出必须人工把关」上同向，规约无需放松。
- 建议新增一条贡献前检查项：向上游开源项目提 PR 前先查其 AI 贡献政策（Godot/GameMaker 类项目会直接拒绝 AI 生成 substantial code）。
- 生成式 AI 图像/音频在「面向用户」场景的接受度正在收紧（GameMaker 明拒），团队对外发布物（文档、商店页素材）应保持人类制作或明确标注。

## 检索覆盖

### 已执行检索（WebSearch）
1. GamesIndustry.biz AI games news December 2026
2. Steam Valve AI disclosure policy news December 2 2026
3. Xbox developer tools faster approvals AI workflows announcement
4. SAG-AFTRA video game AI voice December 2026
5. itch.io Epic Games Store AI generated content policy December 2026
6. game AI lawsuit DMCA regulation December 2026
7. GameLook 游戏 AI 人工智能 政策 2026年12月
8. 冯骥 8000字 长文 AI 黑神话 游戏科学
9. PCGamer OR "Game Developer" AI games news December 2 2026

### 负发现
- **gameschart.com 域名过期**（前序会话已两次验证为 ERRP 过期页）：其「52.8%」Steam AI 相关数字无法核实，本日不再重试任何该域链接，按死链放弃纪律记录于此。
- **SAG-AFTRA**：窗口内无新动态（检索仅返回旧背景）。
- **诉讼 / DMCA / 监管**：窗口内无新事件。检索遇到的均为旧背景：美国第九巡回上诉法院 AI 代码 DMCA 相关裁决、EFF 2026-09 的 §1202 胜诉、ROSS Intelligence 案（2026-09）、截至 2026-03 全美约 87 起 AI 版权诉讼、律师 Haley MacLean 称反 AI 合同条款已属行业常态。均不满足窗内收录条件。
- **平台政策**：Epic Games Store 无新政策；itch.io 的 AI 内容清理与「No AI」搜索筛选发生在 2026-11-03（约一个月前），窗内未见增量事件，本日不收录。Steam 官方披露政策窗内无新事件；12-02 已收集的「披露占比 41%→455% 调查数据」与「Valve 取消 2027 年 2 月 Next Fest（三源合并）」两条已覆盖该主线。
- **去重判定**：GameLook 11-30《育碧要求新立项游戏用 AI、不用 AI 必须给解释》与 12-01 已收集的 Ubisoft GenAI pitch review 属同一事件，跳过；Mashable 的 Next Fest 取消报道与 12-02 三源合并条目重复，跳过。

### 未及抓取
- Xbox Wire 官方博客原文（GI.biz 报道已逐字归档且信息完整，官方原文未单独抓取）。
- Fortune 2026-12-02 文章（搜索摘要显示其为「AI slop 淹没 Steam、11 月新游中 83% 从未超过 10 同时在线」的数据报道；判定为已收集 Steam 主线的增量，本日未抓取存档，数字未经页面核实、不入正式条目）。
- 冯骥公众号原文全文（含结尾长图文字部分；本批归档为 IT之家报道版）。
- 36氪、经济观察网、腾讯新闻、东方财富对冯骥长文的报道页（仅记录线索，未逐页抓取）。
