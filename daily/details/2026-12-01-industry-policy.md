# 2026-12-01 详尽情报｜业界实践与政策（条目 15~18）

> 速览索引：../2026-12-01.md；本文是侦察完整报告的归档展开；源文原文归档见 sources/ 下 2026-12-01-*.md。
> 纪律：每条附原始 URL + 抓取日期（2026-12-01）；只录侦察时实际抓到的内容，缺失处明确写「未及抓取」，禁止编造补齐。

## 条目 15｜KRAFTON 首曝开源 LLM「Raon-1 Mini」：游戏公司反向做 AI 基座

- **类型**：工作室实践／公司 AI 战略（游戏公司自研开源大模型）
- **来源 URL**：http://www.gamelook.com.cn/2026/11/607497/
- **抓取日期**：2026-12-01（web_reader 原文全文，源文归档 sources/2026-12-01-gamelook-krafton-raon1-mini-open-llm.md）

**事件与时间线**：Krafton（PUBG 开发商）2026-11-25 发布 Raon-1 Mini 预览版——韩国游戏公司首个自研开源大语言模型。时间线：2022 年设 AI 研究组织 → 2025-06 加入韩国 MSIT「自主 AI 基础模型」项目（随 SK Telecom 联合体五进三晋级）→ 2026-01 Naver Cloud / NCSOFT 出局、Krafton 成「国家队」→ 2026-04-02 发布 Raon 品牌首批四款语音/视觉模型（Raon-Speech 进入 10B 以下开源语音第一梯队）→ 2026-11-25 LLM 预览版，正式版与更大模型待发。

**数据与证据**：Raon-1 Mini 约 30B 总参 MoE、推理仅激活约 4B、自研线性注意力；Apache 2.0 开源可商用，Hugging Face 可取。基准：MultiChallenge 64.9（比预览版 +5.9）、GDPVal 72.3、BrowseComp Plus 55.9（官方称后两项为同级 MoE 最高）。投入：约 1000 亿韩元建 GPU 集群、2026 年起每年约 300 亿韩元支持 AI 工具落地。CAIO 李康旭称「从设计到培训全过程自研」。

**各方反应与争议点**：文中点名基准「比较组选择」争议——激活 4B 的 Raon-1 Mini 对比激活仅 3.4B 的 Inkling 2 Mini（52.4）；同表 Qwen3.8-27B 得 63.6 与其 64.9 同水位而总参更小。厂商基准宣传需交叉核对激活参数量。

**与本团队关联**：游戏现金流反哺 AI 基座自研的行业信号；MoE 激活 4B 的定位说明端侧/低成本推理是游戏公司 AI 的务实路线，与团队 CPU-only runner 环境的「小模型特化」选型同向。

**对规约/工作流的影响**：若后续实验要接本地 LLM（如导表、NPC 台词筛选），可优先评估 Apache 2.0 小激活 MoE 路线；引用第三方基准数字时在笔记里同时记录总参与激活参数。

## 条目 16｜「AI 当内鬼」游戏《MIMESIS》获韩国国家级大奖、销量 240 万套

- **类型**：业界实践（AI 原生游戏获奖与销量）
- **来源 URL**：http://www.gamelook.com.cn/2026/11/607505/
- **抓取日期**：2026-12-01（web_reader 原文全文，源文归档 sources/2026-12-01-gamelook-mimesis-ai-native-award.md）

**事件与时间线**：KRAFTON 旗下 AI 创意工作室 ReLU Games 的《迷魅狩猎》（MIMESIS）获 2026 韩国游戏大奖优秀奖（文化体育观光部主办、韩国游戏产业协会主管的官方奖项）。2025-10 Steam EA 上线，50 天销量破 100 万，截至 2026-11 累计超 240 万份，1.1 万条评论好评率 82.5%。

**数据与证据**：AI 伪人不走大模型——小型神经网络每约 1/6 秒决策、输入超 4000 项特化数值；语音用玩家真实录音（AI 只「评估对话与状态、选台词」），非语音合成。开发流程：Seed 原型机制（1 人 5 天出原型、非程序员可借 AI agent 参与、允许人类后台扮演 AI），已跑 114 个 Seed 全部留档访谈；内部 AI 系统 Nolan 自动构建部署游戏 ZIP 供全室试玩。2026-08 开发 talk 预告「更人类化」AI 大型更新。

**各方反应与争议点**：奖项口径对照——同期的《Big Walk》仅因用 AI 修 Bug 被 IGF 除名，而 MIMESIS 以 AI 原生玩法获国家级奖：「AI 原生」与「AI 工具化」在评奖与社区舆论里被区别对待。玩家侧争议：后期内容重复、伪人强度曲线失衡（「只有前两个小时好玩」）、经济系统简陋。

**与本团队关联**：小团队低成本验证 AI 玩法的完整工作流范本（Seed 短周期原型 + 失败也归档）；「小模型+录音库」比大模型便宜可控的特化路线。

**对规约/工作流的影响**：exp 分支的轻量验证流程可借鉴 Seed 制——限定 1 人/5 天原型、验证记录（含失败）归档进 docs；AI 相关实验的验收口径建议区分「AI 进玩法」与「AI 进管线」两类分别评估。

## 条目 17｜Gravity 宣布 AI 驱动 Ragnarok IP 新作《Ragnarok Monster Marble》：AI 代理执行进官方规则

- **类型**：厂商实践（AI 代理进官方玩法规则／老 IP 改造）
- **来源 URL**：https://www.prnewswire.com/apac/news-releases/gravity-begins-development-of-new-ai-powered-ragnarok-ip-game-through-developer-rosewood-studio-302951060.html
- **抓取日期**：2026-12-01（web_reader 原文全文，源文归档 sources/2026-12-01-gravity-ai-ragnarok-monster-marble.md）

**事件与时间线**：Ragnarok IP 持有方 Gravity 于 2026-11-30 09:30 CST 经 PR Newswire 官宣（分发 ID AE06819）：将通过 LumiWave 旗下 Rosewood Studio 开发并发行休闲策略新作《Ragnarok Monster Marble》；Gravity 把 Ragnarok IP 授权给 Rosewood Studio 负责开发与服务运营；游戏在传统棋盘/弹珠玩法中引入「AI Player」，结合 Ragnarok IP 影响力与 LumiWave「IP-based Web3 业务」经验。

**数据与证据**：AI Player 设计：用户把 AI 助手连接到游戏账号，以对话指令执行分析对局记录、调整卡组、自动战斗等任务；流程为「用户设定目标 → AI 分析并推荐 → 用户审阅批准 → AI 执行已授权任务 → 汇报结果」。官方边界声明：「AI 整合功能在官方游戏规则与用户授权范围内运行」。当前版本 AI 仅提供游戏内信息与规则指引，账号绑定与行动执行「计划在后续更新中逐步引入」。引语：Gravity 全球移动业务单元 PM Seong-yeol Choi（AI 玩法支持让棋盘游戏区别于传统作品）。

**各方反应与争议点**：渐进放权节奏（先「顾问」后「代打」）可解读为对 AI 代玩/封号争议的规避设计；官方稿刻意强调规则内运行与用户授权，话术谨慎；Web3 + AI 组合的老 IP 改造自带争议面（社区对 NFT 系厂商的信任问题）。

**与本团队关联**：「建议→审批→执行→汇报」的审批制交互范式适用于任何把操作权交给 AI 的玩法实验；AI 只读建议先行、执行后置的上线节奏对中小团队同样适用（先验证建议质量再放权）。

**对规约/工作流的影响**：后续 AI 代理类实验的验收清单应加两条：权限分级（只读建议 vs 可执行操作分阶段）、用户审批环节是否显式存在；官方「规则内+授权内」边界声明可作为实验 UI 文案与合规参考。
## 条目 18｜Steam「Games Without AI」游戏节与 Showcase：社区自发「无 AI」认证档期

- **类型**：业界实践·平台活动（社区自发「无生成式 AI」游戏节 + Showcase，非 Valve 官方运营）
- **来源 URL**：https://store.steampowered.com/news/group/46307989/view/693152369910744308
- **抓取日期**：2026-12-01（curl 直取页面内嵌正文逐字入档；Steam 新闻页 JS 渲染、web_reader 仅返回元数据，源文归档 sources/2026-12-01-games-without-ai-steam-festival.md）

**事件与时间线**：Steam 团组 46307989（gameswithoutAI）组织三层档期：Showcase 首播 2026-11-25 19:00 GMT+2（IGN YouTube 首播）→ Steam Festival 2026-11-25 ~ 12-06 → 延长社区活动至 2027-02-25。活动发起在本次侦察窗口（11-29~12-01）之前，但 Festival 全程覆盖侦察窗口、且窗口内持续有官宣动作，特此注明时间口径。

**数据与证据**：公告原文要点——参与游戏「curated games, with submitted proof of NO AI usage」，须在活动 Discord 专用区提交无生成式 AI 使用证明；策展按 genre tab 人工分类（cozy/adventure/horror 等）；定位声明「no political agenda」；获奖最多游戏 Starcult: Night Twisted Age 携 45 分钟制作文档与无 AI 证明于活动内官宣 12-04 抢先体验；窗口内其他官宣：Hips N Noses（2027-03 发售）、Foxy Dumplings（活动内官宣 2027-02 日期）、Cliff Kingdom（大更新）、Crimson Furnace（2027 Q3 发售）。搜索阶段补充（WebSearch 摘要、未入档全文，需复核）：媒体/社区口径约 96~100 款过审游戏，主办方 Dev Land Marketing / All Ages of Geek / Dark Cocooning。

**各方反应与争议点**：与 Steam 官方 AI 披露字段（厂商自报）平行的社区「人力验证」轨道——要求证据而非自我声明；但认证标准、复核流程由活动方自行把握，透明度存疑；「no political agenda」的声明本身反映 AI 议题在独立社区的敏感度；shanethegamer.com 等第三方报道 URL 已在去重名单，本条以官方公告为准。

**与本团队关联**：对 2D 像素小团队是零门槛曝光渠道——不排斥工具、只排斥生成式 AI 内容，Aseprite/Tiled 手绘管线产品完全可投；「45 分钟制作文档 + 无 AI 使用证明」的背书包对纯手工团队是低成本信任资产。

**对规约/工作流的影响**：若团队 demo 参与同类档期，需为资产管线准备「人工来源证明」材料（.aseprite/.blend 源工程、提交记录），现有归档纪律（源文件进 MinIO、Git 只存脚本与 Markdown）正好支撑此类举证；「Steam AI 披露字段 vs 社区认证」双轨对页面转化率的影响可作为后续观察项。
