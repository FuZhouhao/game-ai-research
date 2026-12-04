# 2026-12-04 详尽情报｜行业与政策（条目 10~13）

> 速览索引：../2026-12-04.md 第二节「行业与政策」（条目 10~13）；本文是侦察完整报告的归档展开；事实与引文一律出自 sources/ 下 2026-12-04-*.md 源文档案的「原文全文存档（逐字）」区。
> 纪律：每条附原始 URL + 抓取日期（2026-12-04）；抓取窗口 ≥2026-12-03T01:00Z（北京 12-03 09:00），各条窗口口径以源档元信息为准；只录档案实际抓到的内容，缺失处明确写「未及抓取」，禁止编造补齐。

本批共 **4 条**，窗口 2026-12-03 ~ 12-04（条目 11 的投票本身发生在 11 月下旬，两篇报道均为窗内首发跟进；条目 13 文内案例为 12-03 前数周现象，本篇是窗内对它们的权威综述）。主线三条：其一，AI 治理从公开倡议进入「合同与许可文本」阶段——Activision QA 工会把「单方面 AI 部署护栏」写进首份集体合同并获批准（条目 10），BitCraft 把「禁止用其资产训练 AI 模型」写进开源许可的不允许清单（条目 12），一管雇佣关系、一管资产许可，同窗互证；其二，劳工线的另一面是组织失败样本——Rockstar 工会认可投票 75% 被否（条目 11，Eurogamer + IGN 双源并档），奖金恐惧与对工会能力的疑虑压倒代表意愿，与条目 10 的成功样本同周对位；其三，GI.biz 评论把 AI 克隆的冲击从宣发推到「indies 能做什么游戏」的设计层（条目 13）。建议分级：条目 10 / 12 / 13 值得深挖，条目 11 仅存档。

## 条目 10｜Activision QA 工会首份合同：AI 单方部署护栏首次写进集体协议

- **类型**：行业 / 劳工组织与 AI 用工政策（媒体报道，RPS 单源）
- **来源 URL**：https://www.rockpapershotgun.com/activision-qa-worker-union-secure-guaranteed-pay-rises-limits-on-mandatory-crunch-and-guardrails-on-unilateral-ai-implementations-in-first-contract
- **抓取日期**：2026-12-04
- **源文归档**：sources/2026-12-04-activision-qa-union-ai-guardrails-rps.md（RPS RSS 发布 2026-12-03 16:59 UTC，窗内）

### 背景定位

游戏行业第一份把「对职场单方面 AI 部署的护栏」写进集体谈判协议并获批准的合同：AI 用工治理从公开信与行业宣言阶段，进入可执行、可申诉的合同条款阶段。谈判主体 AQAU-CWA（Activision Quality Assurance United-CWA）2024 年成立时约 600 人，背后是 Communications Workers of America（CWA）——CWA 系工会近年在微软游戏部门的 Blizzard、ZeniMax、Raven Software 已陆续成会并批准合同，本合同是该序列在 QA 群体上的延伸，且是在微软游戏部门 3200 人裁员推进的同期谈成的。

### 机制与数据

- 合同覆盖 260+ 名 QA 测试员，谈判历时两年；条款含保证涨薪、强制加班上限、just cause 解雇保护、正式申诉流程、裁员召回权，以及「guardrails on unilateral AI implementations in the workplace」。
- AI 护栏是罢工筹码级诉求：谈判停滞时工人压倒性投票授权罢工，合同批准后罢工解除——AI 条款与薪酬、加班同列核心筹码，不是点缀条款。
- 源档收录边界注记：同题 GameDeveloper 报道（Imran Khan，2026-12-03）已抓取但更短、未并档；其独有事实为合同期三年（源档判断：AI 护栏由此锁定到 2029 年前后）及 QA Jenna Huffman、CWA 主席 Claude Cummings Jr. 引语，已核入源档借鉴要点并标注出处。
- 合同文本原文（CWA press release 全文）未及抓取，「护栏」的具体执行细则（如何告知、如何协商）源档未载。

### 原文引文

> Just cause protections, formal grievances processes, recall rights in the event of any layoffs, and "guardrails on unilateral AI implementations in the workplace" round out the inclusions in the contract which the Communications Workers of America (CWA) have outlined in a press release . "When contract negotiations stalled, workers overwhelmingly voted to authorise a strike . Now that workers have secured a contract, a strike has been averted," the union wrote.

（转注：解雇正当性保护、申诉流程、裁员召回权与「单方面 AI 部署护栏」共同构成合同条款；谈判停滞时工人压倒性授权罢工，合同落地后罢工解除。）

### 团队关联

- 本团队 AI 工具使用纪律（含用量台账）正在规约讨论中：本条给了现成的成文参照——「unilateral AI implementations」的反面即「引入先告知、经协商，不单方面上线」，用量台账正是「告知」可留痕的凭证层，两者可绑成一条纪律。
- 源档借鉴要点的原判断对小团队直接适用：若未来把 QA / 本地化等环节外包或雇美国远程用工，AI 工具使用边界会被视为默认谈判项；该英文措辞可作自有合同模板的参考文本。
- 对外沟通面的提示：头部厂在裁员潮背景下谈出 AI 护栏，说明「AI 引入」与「岗位安全」已被摆上同一张谈判桌——团队对外披露 AI 使用时的敏感语境有了新的行业注脚。

### 建议动作

值得深挖：①把「部署前告知/协商」框架写进正在讨论的团队 AI 使用纪律条目，与用量台账绑定成一条；②后续雷达跟踪两件事：CWA 合同原文全文（本批未及抓取，留增量归档线索）、其他工作室是否复制该条款。

## 条目 11｜Rockstar 工会投票被否：奖金恐惧叙事 vs 一线员工实名受访（双源并档）

- **类型**：行业 / 劳工组织（双源并档：Eurogamer 转述 Bloomberg 调查为主报 + IGN 一线员工实名访谈为辅）
- **来源 URL**：https://www.eurogamer.net/rockstar-union-vote-gta-6-bonuses-iwgb（Eurogamer 主报，2026-12-03 11:47 UTC）＋ https://www.ign.com/articles/gta-6-rockstar-unionizing-why-vote-failed（IGN，RSS 2026-12-03 11:42 UTC / 页面标注更新 11:43am）
- **抓取日期**：2026-12-04
- **源文归档**：sources/2026-12-04-rockstar-union-vote-bonus-fears-eurogamer.md ＋ sources/2026-12-04-rockstar-union-vote-worker-voices-ign.md（一个条目覆盖两份档案）

### 背景定位

Rockstar Game Workers Union 的工会认可投票于 11 月下旬结束，两篇窗内报道（均 12-03）是其首发深度跟进。这是本日劳工线的「组织失败样本」，与条目 10 Activision 的「谈判成功样本」正好构成一对——同一周内，游戏行业劳工组织「成」与「败」的两个最大样本同时落地。两档均无 AI 角度，按劳工主线收录；一个条目并两份档案：Eurogamer 承担 Bloomberg 调查深度（动因、法律窗口、仲裁案），IGN 承担一线员工实名受访原话。

### 机制与数据

- 结果：75% 反对认可（1163 票反对 vs 381 票赞成）；若通过，IWGB 本将代表英格兰/苏格兰 1600+ 员工（Rockstar 全球雇员 4711 人）谈判薪酬、福利与工作条件。
- 主因（Eurogamer / Bloomberg 侧）：高管告诉员工若工会通过将无法再个别谈判奖金（IGN 补充法律口径为「legally prohibited」）；GTA6 发售在即放大奖金预期——GTA6 首日 3250 万份、近 40 亿美元收入，史上最大娱乐发行（Eurogamer 口径）。
- 次因（两档互补）：Eurogamer 侧——即便支持工会化的员工也怀疑 IWGB「不具备能力」应对 1600 人的具体需求、「准备不足」、对薪资谈判与远程办公影响无满意答复，资深员工「公开敌对」＋反工会传单；IGN 侧——作者 Rhiannon Bevan 归纳失败三因：仲裁案迫使 IWGB 对 Rockstar 姿态激进、投票恰逢 GTA6 发售、行业剧烈动荡下就业安全感低（Rockstar 是近年少数未大规模裁员的公司）。
- 后续未关死：IWGB 诉 Rockstar 解雇仲裁案（union-busting 指控 vs Discord 保密信息抗辩）待判决；英国 2026-10-30 起新规允许未获认可的工会请求进入工作场所接触员工；IWGB 将继续代表个人成员，并对投票反馈「反思」。

### 原文引文（双源各一段）

Eurogamer 档（转 Bloomberg，组织侧动因）：

> According to Bloomberg , and "people familiar with the negotiations", Rockstar executives told employees they wouldn't be able to individually negotiate bonuses if the union vote passed, because the union would negotiate on everyone's behalf. This suggestion "spooked many workers who were expecting to receive significant bonuses following the successful release of Grand Theft Auto 6", Bloomberg wrote.

（转注：高管告知员工「工会通过后不能再个别谈奖金」，这一说法让期待 GTA6 奖金的员工被「吓退」。）

IGN 档（一线员工实名受访，现状满意型反对）：

> "During my 17+ years at Rockstar I have felt respected, valued, and well-looked after," production coordinator Matthew Timewell said. "Our working conditions are top notch, with strong benefits even for our families, and hard work is well-rewarded.

（转注：司龄 17+ 年的制作协调 Timewell 实名表态「受尊重、待遇顶尖」——一线「现状满意」叙事的代表样本。）

### 团队关联

- 直接可用产出为零（源档明注），对本团队的价值在机制层：2D 像素小团队若从合伙走向雇人、谈收益分成，「奖金/分成结构 vs 集体谈判」的张力迟早要面对——条目 10 提供成功样本的条款清单，本条提供失败样本的完整动因链（组织侧恐惧 + 个体侧满意 + 时机不利），是工作室化路径讨论的两面教材。
- 双源并档本身是雷达工作方法样本：组织侧叙事与个体侧实名叙事各执一半，拼起来才是完整因果链，任何单源都会偏——后续重大劳工事件沿用此法。
- 仲裁案判决与英国新规的实际执行案例留后续雷达低频跟踪，不预设结论。

### 建议动作

仅存档：①归档为「工作室化路径 / 奖金分成结构讨论」的引用材料，届时引用双叙事；②后续雷达只低频跟两件事——IWGB 仲裁案判决、英国「未认可工会请求入场」新规的首批实际案例。

## 条目 12｜BitCraft Online 客户端全量开源：代码 Apache 2.0 + 资产许可明文禁止 AI 训练

- **类型**：官方公告 / 开源与 IP 许可政策（一手）
- **来源 URL**：https://bitcraftonline.com/news/the-whole-game-is-yours-to-explore-bitcraft-s-client-goes-open-source-tomorrow
- **抓取日期**：2026-12-04
- **源文归档**：sources/2026-12-04-bitcraft-client-opensource-ai-ban.md（公告页发布于开源日前夕，明文「as of tomorrow December 4, 2026」——12-04 当天事件，窗内首发）

### 背景定位

Clockwork Labs 的单世界 MMO BitCraft Online 于 12-04 将客户端全量开源（服务端已开源近一年）。这是目前少见的大型「开源游戏许可带 AI 条款」样本：代码走 Apache 2.0（可商用、可拿去做自己的游戏），美术/IP 走 BitCraft Community License（仅个人非商业），并把「Train AI models on BitCraft's IP, art, or assets」写进不允许清单末位——「开源代码 + 禁 AI 训练资产」成对条款，与条目 10 的合同护栏同窗互证：AI 治理正在写进法律文本而非停留于声明。

### 机制与数据

- 开源范围分层：客户端 Unity 项目（代码＋美术、模型与世界数据）、各类服务（login and purchases、NPC and animal behavior、map generation、模块间 relay）、工具（world generation、game data editors）全开放；不开放的只有不可再分发的付费第三方资产与完整 commit 历史。仓库 https://github.com/clockworklabs/BitCraftPublic。
- 双许可「允许/不允许」逐条清单：允许读改代码、在自己的生产游戏中用代码、本地跑、作参考、用自己的 IP 做并卖一款类似 BitCraft 的游戏、非商业用美术（学习/练习/fan art）；不允许商用资产或再分发资产文件、用商标与冒充官方、外散 exploit 信息、开私服、改客户端连官服，以及训练 AI 模型。
- 安全数据点：服务端开源近一年，官方明说 exploit 数量不升反降（「更早被抓」），并承认部分探测可能来自「人或 AI 梳理服务器代码」；配合 SECURITY.md 私报通道＋已验证报告给游戏内唯一奖励。
- 收录边界：仅官方公告本身；GitHub 仓库 12-04 后的实际文件清单与 license 原文未抓取（源档明注，后续可增量归档）；公告未涉及社区贡献中 AI 生成代码的处理政策，不得引申。

### 原文引文

> We've had a few issues with exploits both before and after the open sourcing, and we didn't see any increase in the number of exploited bugs (item duplication, speed hacking etc.) after the code was made available publicly. In fact the number of actual exploits went down because we caught them sooner.

（转注：开源前后 exploit 数量没有上升，实际数量反而因更早被发现而下降——对「开源＝更易被攻击」直觉的有数据反驳。）

不允许清单的最后两条（「Train AI models」列在末位）：

> - Create a modified version of the client and connect it to the official servers
> - Train AI models on BitCraft's IP, art, or assets

（转注：代码随便拿去商用，资产不许喂模型——同一份许可里的一对显式矛盾位。）

### 团队关联

- 直接模板价值：团队若开源任何 exp 沉淀物（未来可能的 Godot 工具、插件、小项目），「能开全开、付费资产除外」的范围清单写法与「代码/资产/商标/私服/AI 训练」分层禁止清单可直接照抄结构；这与本团队 Git/Gitea 工作流天然分层一致——代码进 Git、大资产进 MinIO 的边界，对应到开源许可里就是「代码宽松、资产收紧」的两栏。
- 与开源协作 AI 贡献政策话题的衔接：公告明说欢迎社区贡献与协作，但方向由 Clockwork Labs 主导；其仓库对 AI 生成贡献的处理未在公告中出现（未及抓取）——团队若向其提 PR，先核对仓库政策，与 12-03 档「向上游提 PR 前先查 AI 贡献政策」是同一条纪律。
- 安全叙事可复用：未来开源自家工具时，「exploit 不升反降」是现成的对内说服材料。

### 建议动作

值得深挖：①把 BitCraft 双许可清单（含 AI 训练禁令原文位置）收进团队开源预案模板库，与 12-03 档 threadbare 的 REUSE＋代码/资产分许可样板并读互补；②增量归档：抓取 GitHub 仓库实际 license 原文与文件清单，核对 Community License 全文与公告摘要的一致性。

## 条目 13｜GI.biz 观点：AI 克隆意味着「简单游戏」时代的终结

- **类型**：观点 / 行业分析（GI.biz Opinion 专栏，署名 Christian Fonnesbech，IP 顾问）
- **来源 URL**：https://www.gamesindustry.biz/does-ai-cloning-mean-the-end-of-simple-games-opinion
- **抓取日期**：2026-12-04
- **源文归档**：sources/2026-12-04-ai-cloning-end-of-simple-games-gibiz.md（发布 2026-12-03T11:00:00Z，窗内首发；文内案例为 12-03 前已发生的现象，本篇是窗内对它们的权威综述）

### 背景定位

AI 克隆讨论里把因果讲得最完整的单篇：作者以 IP 顾问立场论证，「AI 使克隆先于原作发售」的冲击不止于宣发环节，会反压「indies 能做什么游戏」的设计决策本身。源档元信息将其定位为 12-03 期 GameMaker/Godot AI 贡献准则条目的上游动因——AI 复制速度倒逼开发与宣发规则重写。对正处 Steam＋itch.io 发行准备期的 2D 像素小团队，本批四条里它离自己最近。

### 机制与数据

- 案例四连（均为 12-03 前数周现象）：Drunken Goddess Reflux 取消公开 Steam Next Fest demo；Probably Stolen 公开窗口压缩到不到三个月；Needle In A Haystack Simulator 被克隆游戏淹没；Return of the Obra Dinn 作者 Lucas Pope 明说不再愿谈论开发中的作品（WIP）。
- 机制：新 AI 工具使「预告片＋demo」足以让克隆在原作发售前完成——传统「开发归开发、宣发归宣发」的分工被打破，克隆威胁反压开发决策（做什么、做多深），而不只是决定预告片内容。
- 对策两条腿：①「build more than we show」——玩法机制与进程深度要超过单支预告片/demo/Steam 页所能覆盖的量（「玩过第一小时的抄袭者不该拿到后十小时的蓝图」）；简单核心机制可支撑复杂进程，不必堆新功能。②storyworld 护城河——角色、世界观、基调、情感转折点；文内水下打捞虚拟案例证明低成本可行：几艘沉船＋两个给玩家发短信的角色即可成立。
- 商业条件：Take-Two CEO Strauss Zelnick 的「Clones don't sell」被作者修正——发售前克隆仍能抢点击与愿望单；深度只有在让人想要「我们游戏里才有之物」时才变成商业优势。

### 原文引文

> In recent weeks, we've seen the public Steam Next Fest demo of Drunken Goddess Reflux cancelled. Probably Stolen had its reveal window cut to under three months. Needle In A Haystack Simulator was swamped by copycat games. And Return of the Obra Dinn creator Lucas Pope now says he's less willing to talk about work in progress because it could be copied.

（转注：四连案例——demo 取消、公开窗口压缩、被克隆淹没、作者不再公开谈 WIP，「先展示后发售」的默认节奏失效。）

> Maybe not. But the era in which you could make money from a game whose entire appeal could be understood from a 30-second trailer might be coming to an end.

（转注：标题之问的答案——「简单游戏」未必死，但「整个卖点能被 30 秒预告片理解就能赚钱」的时代可能正在关闭。）

### 团队关联

- 直接约束发行准备期的披露纪律三件事：预告片信息密度（卖点不被 30 秒看完）、demo 时机（Next Fest demo 不再是默认安全动作）、WIP 公开度（收紧＋分层揭示，Lucas Pope 案例为锚）。这三件应作为发行检查单新增行组，与已识别的「备份渠道预案」待补项并排进同一张正在起草的表。
- storyworld 半边对 2D 像素叙事游戏是低成本的：按文内案例，给场景物件写历史、两个远端角色发短信即可成立钩子；原文建议可逐字级采纳——尽早（storyboard 即可）实验「承诺给市场什么」，找不到可吊胃口又不泄露的点，就回去改游戏而不是改预告片。
- 与团队 AI 披露口径（规约讨论中）的衔接：对外披露固定在「人主导、AI 提效」，而 WIP 细节按本条纪律控制节奏——披露「用了什么」与披露「做了什么」分层管理。

### 建议动作

值得深挖：①在起草中的发行检查单新增「披露清单」行组：预告片卖点密度自查、demo/Next Fest 时机决策项、WIP 公开度分级；②下次预告片/Steam 页文案评审时按文内「谋杀疑案类比」三问自查：给出玩这一款的理由了吗、泄露结论了吗、有让人愿意等六个月的东西吗（第三问对应原文结句对「你的沉船、你的世界、你的角色」的追问）。
