# 2026-12-05 详尽情报｜行业与政策（条目 10~17）

> 速览索引：../2026-12-05.md 第二节「行业与政策」（条目 10~17）；本文是速览的归档展开；事实与引文一律出自 sources/ 下 2026-12-05-*.md 源文档案的「原文全文存档（逐字）」区。
>
> 纪律：每条附原始 URL + 抓取日期（2026-12-05）；抓取窗口 >2026-12-04T01:00:00Z（北京 12-04 09:00），各条窗口口径以源档元信息为准；只录档案实际抓到的内容，缺失处明确写「未及抓取」，禁止编造补齐。

本批共 8 条（条目 14、16 为双源并档），报道集中在 2026-12-04T11:10Z~21:22Z；两处事件本体更早：条目 16 的破产申请实际发生于 8 月（12-04 才被媒体确认），条目 14 的 DCMS 研究为 2024 年委托、条目 15 背景事件（Next Fest 取消）发生于 ~12-03。四条主线：① GDC 年度调查双卷（条目 10 AI 使用/态度卷、条目 11 劳动市场卷——同一报告的不同数据卷，数字分开引用、绝不混算）；② 组织形态信号（条目 12/17/16：上市公司把「更小自治团队」写进裁员理由、老将判断行业转向 single-A/AA 小团队、平台级宏大愿景工作室破产）；③ 人工终审门槛成为事后复盘标准动作（条目 13/15：CK3 道歉重写、itch 人工策展对标 Steam 算法）；④ 发行合规线（条目 14：英国战利品箱四点计划 + 欧盟 DFA 提案）。分级：条目 10 / 12 / 13 / 15 / 17 值得深挖；条目 11 / 14 / 16 仅存档。

## 条目 10｜GDC 年度调查：gen AI 使用率 36%→40%，55% 从业者认为影响负面

- **类型**：数据复盘（GDC State of the Games Industry 2026-11 报告的 AI 使用/态度卷）
- **来源 URL**：https://www.gamesradar.com/games/more-game-devs-are-using-gen-ai-compared-to-last-year-but-survey-finds-most-still-think-it-has-a-negative-impact-on-the-industry/
- **抓取日期**：2026-12-05
- **源文归档**：sources/2026-12-05-gdc-survey-genai.md（发布 2026-12-04T21:22Z，GamesRadar+）

### 背景定位

GDC 每年 11 月发布 State of the Games Industry 报告，本条是其 AI 使用与态度数据卷：2,600 名「game industry professionals」受访，gen AI 使用率连续第二年上升（36%→40%），但对行业影响的负面评价同步飙升（18%→55%）。本次最尖锐的信号是「用的人也觉得有害」——使用者与批评者高度重叠。样本口径必须带出：约 63% 受访者居住在美国（档案明言这会塑造报告观点，美亚市场对 AI 的态度差异极大，外推需谨慎）。与条目 11 同属 GDC 2026-11 报告、但为不同数据卷，本文所有百分比只属本卷，与条目 11 的劳动数据分开引用、绝不混算。

### 机制与数据

- 使用率：36%→40%；美国以外 44%；男 45% vs 女 33%。
- 用途分布（本研究直接可用作团队 AI 用途清单的参照表）：research/brainstorming 73%、data analysis/summarization 62%、code generation/debugging 56%、proofreading/editing 42%；production art/final game assets 仅 8%、promotional images or video 仅 11%——玩家最可见、最易被批评的层恰好是使用率最低的层（100%-8%=92% 回避生产美术，为推导值）。
- 态度迁移（2024→2026）：正面 21%→8%、混合 57%→35%、负面 18%→55%。
- 新增关切：skill atrophy（技能萎缩）今年首次进入报告；10% 受访者反对任何 gen AI 使用，另有一小群人「不想用但工作中不得不用」。
- 报告自己的判断：从业者态度「更细致化而非全有全无」（more nuanced... rather than an all-or-nothing stance）——自动化繁琐任务+保留创意控制权被接受，「所有产品终将趋同」被担忧。
- 增量缺口：GDC 报告原文本次未抓取（只存了 GamesRadar+ 转述档），原始问卷口径未及抓取。

### 原文引文

> Devs are most often using AI for "research / brainstorming" (73%), "data analysis and summarization" (62%), "code generation / debugging" (56%), and "proofreading / editing" (42%). Only a small group of devs say they use it for "production art / final game assets" (8%) or "promotional images or video" (11%), which tend to be among the most visible, readily criticized AI-generated elements.
>
> （转注：用途分布原文——研究/头脑风暴 73%、数据分析与摘要 62%、代码生成/调试 56%、校对/编辑 42%；生产美术/最终游戏资产仅 8%、宣传图或视频仅 11%，而后两者恰是最显眼、最易被批评的 AI 生成元素。）

> Yet even some of the people using AI believe it's bad for the games industry. In 2024, opinions on AI were split between 21% positive, 57% mixed, and 18% negative. That has now shifted to 8% positive, 35% mixed, and 55% negative, according to the GDC's report.
>
> （转注：连部分使用者都认为 AI 对行业有害；态度从 2024 年的 21% 正面/57% 混合/18% 负面，迁至 8%/35%/55%。）

### 团队关联

这份用途分布表是我们制定 AI 用途清单的最直接年度基准：行业主流用法（调研、头脑风暴、代码调试、校对）与我们「AI 产出皆草稿、人终审」的规约完全同向；而「对外可见资产」是全行业公认的雷区（生产美术仅 8% 使用）。我们是 Steam + itch.io 发行准备期的 2D 像素小团队，商店页、封面、预告片属「11% 宣传资产」层，任何 AI 生成痕迹都可能触发差评与平台标记。

### 建议动作

值得深挖：① 把 73/62/56/42/8/11 这组用途分布作为基线数字写进团队 AI 用途清单，每年 GDC 报告（11 月）发布后复核一次趋势；② 维持「对外可见资产默认不用 AI 生成」红线不松动；③ 增量：GDC 报告原文未及抓取，引用大数字做对外材料前，如需原始口径可补抓 GDC 官方报告页。

## 条目 11｜GDC 调查：两年内 34% 从业者被裁、81% 担忧行业前景

- **类型**：数据复盘（GDC State of the Games Industry 2026-11 报告的劳动市场卷）
- **来源 URL**：https://www.gamesradar.com/games/34-percent-of-game-devs-were-laid-off-in-the-past-2-years-gdc-survey-finds-and-over-80-percent-of-developers-are-concerned-about-their-future-in-games/
- **抓取日期**：2026-12-05
- **源文归档**：sources/2026-12-05-gdc-survey-layoffs.md（发布 2026-12-04T17:28Z，GamesRadar+）

### 背景定位

同一份 GDC 2026-11 报告的劳动市场卷（与条目 10 不同数据卷，数字分开引用）：34% 从业者过去两年至少被裁一次，裁员速度还在加快——过去 12 个月被裁占比是前一年的两倍。样本口径：2,600 人、63% 美国，其次加拿大 7%、英国 6%；性别构成 62% 男 / 28% 女 / 8% 非二元 / 3% 未披露 / 1% 其他。报告还点名了 AI×劳动的交叉点：部分工作室在裁高薪资深、拆晋升通道的同时，在以前用作新人 onboarding 的领域改用 gen AI——入门岗位正被 AI 直接替代。

### 机制与数据

- 裁员面：34% 过去两年至少一次（其中 79% 一次、17% 两次、3% 三次以上；美国 39% vs 美国外 26%）。
- 公司面：49% 受访者所在公司过去 12 个月有裁员（美国 55%）。
- 恶化速度：过去 12 个月被裁占比 68% vs 前一年 32%；对照 2025 报告「过去一年被裁 11%」（3000+ 样本），陡峭恶化。
- 再就业：被裁者 54% 尚未找到工作（美国 59%）；27% 投出 100+ 份申请、8% 投 300+。
- 在职者心态：仅 45% 认为「未来 12 个月工作安稳」；73% 不同意「我对行业走向抱有希望」；81% 担心自己在行业的未来；87% 担心就业机会；但只有 29% 预计一年内离开行业。
- 匿名引述（报告内开放题，个体言论不具统计代表性）：中国外包从业者「裁员→质量降→收入降→再裁员」恶性循环；内华达独立创始人「吃种子粮」之喻。

### 原文引文

> "Game workers were twice as likely to have been laid off in the past 12 months (68%) rather than the year prior (32%)," the report reads.
>
> （转注：报告原文——从业者过去 12 个月被裁的概率（68%）是前一年（32%）的两倍。）

> Some game studios are simultaneously cutting senior talent who are paid more, dismantling pathways to seniority, and in some cases relying on gen AI in areas previously used as onboarding for new hires.
>
> （转注：一些工作室同时在裁薪资更高的资深人才、拆除通往资深的晋升路径，并且在部分过去用于新人入职培养的领域改用 gen AI。）

### 团队关联

组织风险的行业底噪，与条目 12（Playtika 归因 AI 的裁员）、16（PlayerUnknown 破产）、17（老将谈组织形态）并读才完整。对小团队的两个侧面：当前是买方人才市场（资深可遇可求，含美术/音频外包）；但 junior 供给管道收窄是全行业长期风险——我们未来扩编时的培养成本会更高。中国外包从业者的恶性循环引述值得引以为戒：裁员省下的成本若以质量下降的形式回流，是负向飞轮。

### 建议动作

仅存档：① 五个锚点数字（34% / 81% / 54% / 45% / 68%-32%）与条目 12、16、17 并引，作为组织风险讨论的参照系，引用时注明「63% 美国样本」口径；② 每年 11 月 GDC 报告发布后归档劳动卷，跟踪 junior 岗位与 AI 替代的年度变化。

## 条目 12｜Playtika 年内第二次裁员 15%：CEO 明确归因「AI 成熟 → 更小自治团队」

- **类型**：行业新闻（上市公司裁员公告 + CEO 员工信）
- **来源 URL**：https://www.gamesindustry.biz/playtika-reduces-headcount-by-15-for-second-time-this-year-around-375-jobs-at-risk
- **抓取日期**：2026-12-05
- **源文归档**：sources/2026-12-05-playtika-layoffs.md（发布 2026-12-04T12:15Z，GamesIndustry.biz）

### 背景定位

手游公司 Playtika 年内第二次裁员 15%（约 375 个岗位受影响），这是 2022-06 关闭蒙特利尔/洛杉矶/伦敦办公室以来的第五轮（2023-12 裁 600+、2024-01 裁 10%、2024-06 波兰/以色列约 160 人、2026-01 裁 15% 约 450 人、成本 $12-15M）。罕见点在归因：CEO Robert Antokol 的员工信把原因明确写成两条——有机产品组合收入承压 + 把 AI 整合进运营模式，并把「更小、更敏捷、更自治的团队」直接写进裁员理由。来源层级必须注明：CEO 信原文经由以色列媒体 Calcalistech 二手转引（GI.biz 报道本身标注 via），引用时保留该注记。

### 机制与数据

- 裁员：15%、约 375 人，年内第二次（2026-01 那轮为 15%、450+ 人、成本 $12-15M）。
- 财务背景（Q3 财报）：营收 $673.8M（同比持平、环比 -7.8%），净利润 $40.4M（+3%），DTC 收入 +31.4%；2024 年以 $700M 收购的 SuperPlay 与《June's Journey》仍在增长——「增长业务保留、有机老盘收缩 + AI 提效」的组合。
- CEO 信关键表述（可引用）：「AI tools and agents have matured and are reshaping how we operate」「Almost every employee is using AI daily」「evolving toward smaller, more agile, and autonomous teams」。
- 与条目 10 的呼应关系：GDC 数据卷说「用的人也觉得有害」，Playtika 则是公司层面把全员日用 AI 写成战略——两卷数字不混算，个案对基线。

### 原文引文

> In a letter to employees (via tech site Calcalistech), Playtika CEO Robert Antokol attributed the decision to cut 15% of its workforce on ongoing revenue challenges "across much of [its] organic portfolio" and integrating AI into its operating model.
>
> （转注：CEO Antokol 在致员工信中（经以色列科技媒体 Calcalistech 转引）把裁 15% 的决定归因于「大部分自有产品组合」持续的营收压力，以及把 AI 整合进运营模式。）

> "AI is changing our world and our business. AI tools and agents have matured and are reshaping how we operate," said Antokol. "Almost every employee is using AI daily. By integrating advanced capabilities into our workflows, we are evolving toward smaller, more agile, and autonomous teams."
>
> （转注：「AI 正在改变我们的世界和业务。AI 工具与智能体已经成熟，正在重塑我们的运营方式」「几乎所有员工每天都在用 AI」「通过把先进能力整合进工作流，我们正在演进为更小、更敏捷、更自治的团队」。）

### 团队关联

「更小的自治团队」从行业观察变成了上市公司裁员信里的正式战略表述——这是条目 11 底噪与条目 17 老将判断之间的个案实证。我们自己就是小自治团队形态，巨头侧的组织收缩反而是我们的机会窗口：内容差异化与发行敏捷度。风险读法也有：当「AI 提效」成为裁员的通用叙事时，它同时是财务压力的遮羞布，Antokol 信里营收承压排在 AI 之前，两个归因的权重外界无法验证。

### 建议动作

值得深挖：① 引用时作为组织形态三源（11/12/17）之一，CEO 表述必须带「via Calcalistech 二手转引」注记；② 低频跟踪 Playtika 后续财报或公开材料是否披露量化的 AI 提效数据（若有，可校准「AI 提效→小团队」叙事的成色）；③ 与条目 10 并读时只作个案对照，不并入任何百分比。

## 条目 13｜CK3 总监承认 AI 辅助撰写新事件剧情质量不达标：公开道歉并全部重写

- **类型**：行业新闻（一线工作室 AI 内容事故的完整公开复盘）
- **来源 URL**：https://www.eurogamer.net/crusader-kings-3-director-ai-new-scenes
- **抓取日期**：2026-12-05
- **源文归档**：sources/2026-12-05-ck3-ai-scenes.md（发布 2026-12-04T20:08Z，Eurogamer）

### 背景定位

CK3「Silk and Silver」更新的部分事件文本由游戏总监 Alexander Oltner 用 AI 辅助（ideation + 措辞建议）撰写，玩家反弹后 Oltner 发布公开说明承认质量不达标、道歉，全部事件将由其他设计师重写、圣诞前替换。事故根因不是 AI 本身而是流程缺口：他的签核即终审，自己的产出反而没有「第二双眼睛」把关——生成者与终审者重合是这套流程里唯一没设防的位置。分类处理要分清：被重写的是事件文本（玩家可见内容层）；工作室并不整体反对 AI，引擎代码、修 bug、解决 OOS 问题、组织性事务仍明确允许——红线只在内容层。

### 机制与数据

- 流程缺口：内容本应经内部评审（编辑、验证、批准）才能上线；这批事件例外的原因是负责人就是总监本人，签核即视为已评审。
- 漏检机制：总监自认个人文风与 AI 文本高度接近（snappy、'witty'、轻场景铺垫、可预测公式），修订时放行了过多 AI 片段，且自己的编辑把文本进一步推向 AI 风格——审校者风格与 AI 相近是最高危环节。
- 补救：所有涉事事件由其他设计师重写、圣诞前替换；未来一切内容「由团队多名成员评审」。
- 允许边界（原文列举）：引擎代码、bug 修复、解决 OOS 问题、削减基础组织事务耗时。
- 铁律：「游戏中每一段内容都有唯一人类负责人」，理由是「a computer cannot be held accountable」。

### 原文引文

> "For this handful of events, however, the writing was mine, and I used AI along the way to help with ideation and to suggest phrasings. As game director, my sign-off is final, so once I'd approved the events, they were treated as reviewed. That's how our process is designed to work, but it meant that my work never got the second pair of eyes that everyone else's work does."
>
> （转注：「但这几篇事件的文字出自我手，过程中我用 AI 辅助构思并建议措辞。作为游戏总监，我的签核就是终审，所以我一批准，这些事件就被视为已评审。流程本是这样设计的，但这意味着我的作品从未得到其他人的作品都会有的第二双眼睛。」）

> "That's where it went wrong," he continued. "My personal taste in writing is very close to how a lot of AI text sounds: snappy, 'witty', with light scene-setting and following a predictable formula. Because of this, when I revised the text I let more AI-suggested fragments through than I should have, and in hindsight, some of my edits pushed the writing further in that direction rather than away from it."
>
> （转注：「问题正出在这里。我的个人文风与很多 AI 文本非常接近：干脆、『机智』、轻量场景铺垫、遵循可预测的公式。因此修订时我放行了过多 AI 建议的片段，回头看，我的一些编辑反而把文字进一步推向那个方向。」）

> Still, the studio has one "firm rule" about the tech: "A human is responsible for every single piece of content in the game." Oltner believes the rule to be useful because "a computer cannot be held accountable" and AI tools lack the perspective of human designers who understand why other humans play games: "Our players are who we make our games for, and they deserve content that comes from people who care about it."
>
> （转注：工作室对这项技术仍有一条「铁律」：「游戏中每一段内容都由一个人类负责。」Oltner 认为这条规则有用，因为「计算机无法被问责」，且 AI 工具缺乏人类设计师那种理解玩家为何游戏的视角：「我们的玩家是我们做游戏的对象，他们理应得到来自在乎它的人的内容。」）

### 团队关联

这是「AI 辅助创作 + 人类问责制」迄今最完整的公开复盘，可直接当小团队 AI 使用政策的参考模板。对我们就三件事：生成者≠终审者（对应团队规约「人是第一责任人、AI 产出皆草稿」的可执行化）；允许/禁止清单按层划分（工程层允许、玩家可见内容层从严）；署名问责（每段内容有唯一人类负责人）。特别警惕 Oltner 式盲区：团队里文风最接近 AI 输出的那个人，恰恰最不适合独自终审 AI 辅助文本。

### 建议动作

值得深挖：① 在 commit/PR 模板加「AI 辅助产出：是/否 + 终审人」字段，终审人不得为生成者本人；② 把 CK3 的允许清单（引擎代码/修 bug/OOS/组织事务）与禁止场景（玩家可见文本无第二双眼睛不放行）整理成团队 AI 使用规范草稿，进开发规范；③ 低频跟踪 Paradox 多人评审机制的后续落地细节，作为流程迭代的参照。

## 条目 14｜英国政府战利品箱四点计划：45% 儿童为其花过真钱（双源并档）

- **类型**：政策（双源并档：GI.biz 政策细节与官方原话 + Eurogamer 欧盟 DFA 增量）
- **来源 URL**：https://www.gamesindustry.biz/45-of-uk-children-spend-money-on-loot-boxes-according-to-government-research-four-point-plan-implemented-to-strengthen-safeguards ；https://www.eurogamer.net/uk-government-loot-boxes-report
- **抓取日期**：2026-12-05
- **源文归档**：sources/2026-12-05-uk-lootbox-gibiz.md（发布 2026-12-04T15:12Z，GamesIndustry.biz）；sources/2026-12-05-uk-lootbox-eurogamer.md（发布 2026-12-04T12:03Z，Eurogamer）

### 背景定位

英国 DCMS（数字、文化、媒体与体育部）发布战利品箱四点计划，要求行业加强保护。双源分工：GI.biz 档提供政策细节与部长 Ian Murray、UKIE CEO Nick Poole 的原话；Eurogamer 档的增量是欧盟侧立法动向（Digital Fairness Act 提案）。样本口径注意：两家对同一研究的写法不同——GI.biz 写「over 2,500 children and 2,300 parents」，Eurogamer 写「more than 2300 parents and nearly 2500 children」，数字排序互换；安全口径取「约 2500 名儿童、约 2300 名家长」（2024 年委托的研究）。部长头衔两家写法亦不同：GI.biz 作「Creative Industries minister」，Eurogamer 作「Minister for State in the Department for Digital, Culture, Media and Sport」，引用时按所引档案照录。

### 机制与数据

- 研究结论：45% 儿童为战利品箱花过真钱；1/3 家长对战利品箱连基本理解都没有，对赌博成瘾等关联风险的认知「low」。
- 四点计划：增强年龄验证工具（enhanced age assurance tools）、改进风险认知（improved risk awareness）、更清晰透明的信息（clearer information）、新的监测与报告义务（monitoring and reporting requirements）；UKIE 牵头行业落地。
- 已生效变化：10 月起（16 日）PEGI 把含战利品箱的纯数字发行游戏提为 16+ 分级（Eurogamer 档点名 EA Sports FC 系列从 3+ 跳变）；2022 年 DCMS 已认定购买战利品箱者更易遭遇赌博、心理健康、财务与问题游戏伤害。
- 欧盟 DFA（注意状态：提案，经讨论期后才成欧洲法律，尚未生效）：18 岁以下默认关闭战利品箱；为所有人提供「kill switch」；付费虚拟货币同样拟对未成年人默认关闭；FOMO 式回访机制（限时奖励/折扣压力）被点名。
- 监管外溢链条：PEGI 分级改革 → 英国四点计划 → 欧盟 DFA 提案；Eurogamer 档判断外溢效应可能推动全球性变化。

### 原文引文

> "Gaming is a major growth opportunity, and a creative export we can be immensely proud of. But no industry should profit at the expense of children's safety," said Creative Industries minister Ian Murray.
>
> "Children must be able to enjoy gaming without being exposed to avoidable risks, and parents must have the tools and information to make informed decisions. That's why we're calling on the industry to deliver stronger protections around loot boxes, and we will hold them to account."
>
> （转注：出处 sources/2026-12-05-uk-lootbox-gibiz.md——创意产业部长 Ian Murray：「游戏是重大增长机会，是我们无比自豪的创意出口。但任何行业都不应靠牺牲儿童安全牟利」「儿童必须能在不受可避免风险伤害的情况下享受游戏，家长必须拥有做出知情决策所需的工具和信息。这就是为什么我们呼吁行业围绕战利品箱提供更强保护，而且我们会追究他们的责任」。）

> "The UK games industry takes its responsibility to protect players seriously," Ukie CEO Nick Poole said, "and we share the government's objective that no child should be able to buy a paid random item in a game without a parent or carer's knowledge or consent.
>
> "We welcome the government's recognition of the measures already in place. We will build on that progress by working with DCMS on an action plan that sets out how the industry will deliver lasting protections for players."
>
> （转注：出处 sources/2026-12-05-uk-lootbox-eurogamer.md（原文拼写 Ukie 照录）——UKIE CEO Nick Poole：「英国游戏业认真对待保护玩家的责任，我们与政府目标一致：任何儿童都不应在没有家长或监护人知情同意的情况下购买游戏中的付费随机物品」「我们欢迎政府认可已有措施，并将与 DCMS 合作制定行动计划，写明行业将如何为玩家提供持久保护」。）

> The European Commission's proposed Digital Fairness Act took this a step further, recommending loot boxes be turned off in games by default for people under the age of 18. It also said games should contain a "kill switch" to turn off loot boxes for everyone. These proposed changes will become European law after a period of discussion, and the knock-on effect could result in worldwide changes for loot boxes in games.
>
> （转注：出处 sources/2026-12-05-uk-lootbox-eurogamer.md——欧盟委员会的 Digital Fairness Act 为提案：建议 18 岁以下默认关闭战利品箱、游戏应含面向所有人的「kill switch」；这些拟议改动将在一段讨论期后才成为欧洲法律——引用时必须注明「提案、未生效」。）

### 团队关联

我们当前是纯买断制 2D 像素游戏，不受四点计划与 DFA 直接约束；但这是概率付费/平台披露合规链条的起点档案：若未来做任何随机性付费内容（F2P、DLC 抽奖、随机掉落付费），年龄分级（PEGI 16+）、清晰披露、家长知情同意是设计前置项，不是上线后补项。Steam 页面披露义务也在同一监管方向上（AI 披露与随机付费披露）。

### 建议动作

仅存档：① 作为概率付费合规参照归档（四点计划 + PEGI 现行 16+ 规则 + DFA 注明「提案、未生效」状态），引用时不与已生效法规混写；② 若未来立项任何随机付费设计，重读本条并核查当时法规状态；③ 低频跟踪欧盟 DFA 立法进展，一旦进入生效程序即升级为合规清单项。

## 条目 15｜GI.biz 评论：Steam 的 slop 问题不能靠算法解决

- **类型**：行业评论（署名观点文，非中立报道）
- **来源 URL**：https://www.gamesindustry.biz/steams-slop-problem-wont-be-solved-by-an-algorithm-opinion
- **抓取日期**：2026-12-05
- **源文归档**：sources/2026-12-05-steam-slop-opinion.md（发布 2026-12-04T11:10Z，GamesIndustry.biz）

### 背景定位

GI.biz 署名评论，写作背景是 Valve 取消「February's Next Fest」（按发布时间即 2027-02 档期）——Valve 归因于上架量与新开发者激增拖慢审核，绝口不提 AI 这个根因，作者认为不点名问题令人怀疑其解决意愿。数日内 itch.io 宣布自己的新游戏节，要求 AI 披露 + 质量指南 + 人工资格审核。本条必须区分两层：事实骨架（Next Fest 取消、itch 新政、Apple 数据、Rokky 调查）有可查出处；因果解读（slop 由迎合算法的模型生产、Valve 不想解决、算法路线注定失败）是作者立场。行业反应面：PlayStack Harvey Elliott、Alexandre Amancio、Yogscast Simon Byron、Size Five Dan Marshall、No More Robots Mike Rose 等发声支持策展路线。

### 机制与数据

事实层（有出处）：
- Valve 取消 2027-02 Next Fest，官方解释为提交量激增导致审核延迟；同时宣布的 Discount & Events 改版方向是更「dynamic and personalised」。
- itch.io 新游戏节规则：遵守质量指南 + 提供 AI 披露 + 平台人工审核资格（"low effort, spammy pages, bulk submissions are not allowed"）。
- Apple App Store：人工审核在「vibe-coded」应用潮下单季新增提交 +84%，开发者反映卡审核数周（官方目标 48 小时）；Apple 有编辑团队补位。
- Rokky 调查：69% Steam 用户会站外买游戏（56% 图便宜），且大多数站外购买仍是 Steam key——玩家离开的是商店不是平台。

立场层（作者判断）：
- AI 已摧毁「janky 截图/烂 key art」这类低 effort 识别线索，listing、截图、预告都能生成得像模像样，误导概率上升。
- 核心区分：review（审核，决定能不能卖）≠ curation（策展，决定被看见）；Steam 两者中缺的是后者。
- 利基商店（恐怖/视觉小说/深度策略/cosy）可用清晰策展建立信任，「蚕食」Steam 的发现性角色。

### 原文引文

> Itch wants to be clear that someone – a human person – will be looking at what goes into this event and making a judgement about it. In saying this, Itch has taken a gleeful fistful of precisely the nettle that Valve is still desperately trying not to grasp.
>
> （转注：itch 想说清楚的是：会有一个活人审视进入这个活动的内容并作出判断。它借此痛快地抓住了 Valve 仍在拼命回避的那株荨麻——人工策展。）

> That second barrier is now gone. The only thing standing between an unscrupulous operator and releasing several cloned, copied, low-effort games every week is a submission fee and a bill for LLM credits.
>
> （转注：第二个门槛（做游戏所需的时间、技能与工具熟练度）已经消失。在不法运营者与「每周发布数款克隆抄袭低努力游戏」之间，只剩一笔提交费和一张 LLM 账单。）

> Review decides what can be sold; curation decides what gets seen. Steam needs to think hard about the second of those, not just the first.
>
> （转注：审核决定什么能卖；策展决定什么被看见。Steam 需要认真想想后者，而不只是前者。）

### 团队关联

直接支撑我们的发行窗口策略（Steam + itch.io 双平台准备期）：itch 人工策展活动是小团队最一级的发现渠道——人工审核对我们是准入门槛，更是信任背书（同为「有人看过」的作品）。Steam 侧则不能押注算法推荐，应押注垂类策展活动；商店页与预告制作上，AI 已让「像模像样」不再可信，我们真人手作像素美术的 disclosed 身份本身就是差异化资产。作者立场部分（算法路线必败）采信需谨慎——那是观点不是数据。

### 建议动作

值得深挖：① 发行检查清单加「平台发现策略」行：itch 策展活动列一级阵地、Steam 押垂类活动与 TAG 显式标签、不押算法；② 起草 itch 提交用的 AI 披露措辞（对应我们「AI 产出皆草稿、人终审」规约的对外表述版本），进发行材料；③ 跟踪 Next Fest 替代方案与 itch 游戏节的实际执行细则（审核时长、通过率），取得第一手数据后再定 2027 年发行节奏。

## 条目 16｜PlayerUnknown Productions 破产：PUBG 之父「重造互联网」梦断（双源并档）

- **类型**：行业新闻（双源并档：Eurogamer 静默破产时间线 + Game Developer 备案细节与归因）
- **来源 URL**：https://www.eurogamer.net/brendan-greene-playerunknown-productions-brankruptcy ；https://www.gamedeveloper.com/business/playerunknown-productions-from-pubg-creator-brendan-greene-files-for-bankruptcy
- **抓取日期**：2026-12-05
- **源文归档**：sources/2026-12-05-playerunknown-bankruptcy-eurogamer.md（发布 2026-12-04T15:48Z，Eurogamer；URL 中 brankruptcy 为原文拼写错误，如实保留）；sources/2026-12-05-playerunknown-bankruptcy-gamedev.md（发布 2026-12-04T17:00Z，Game Developer，署名 Imran Khan）

### 背景定位

PUBG 创造者 Brendan Greene 的独立工作室 PlayerUnknown Productions 已向荷兰政府提交破产申请。关键口径（引用时必须保持）：破产申请实际发生于 8 月（由 Kotaku 发现），Greene 与工作室至今零公告——6 月还只宣布「重组缩小团队」并把 Prologue: Go Wayback 转为免费；「关停」未经官方宣布，且 Eurogamer 档明确记录部分 LinkedIn 资料仍显示在职、记者正在求证，故表述一律用「备案确认破产、关停细节未官宣」。工作室脉络（gamedev 档）：2019 年以 Krafton 子公司 PUBG Special Projects 起家，后拆分为独立实体，Krafton 仍输血但非控股股东；三部曲路线 Preface（2024 年 EA，机器生成世界可玩 demo）→ Prologue: Go Wayback（2025-08 公测）→ Artemis（行星级虚拟世界），配自研 Melba 引擎，终极目标是「用这套技术把 HTTP 互联网协议在 3D 里重造一遍」。

### 机制与数据

- 破产归因（备案原文）：Artemis 完成度约 30% 时停摆；归因于 F2P 游戏 Prologue: Go Wayback 收入过低 + 拉不到新投资。
- Greene 2025 年（Epic Game Store 访谈）自省：「We didn't have a serious plan」；初创领导层「making games 经验不足」；自己缺带队经验。
- 证据链（Eurogamer 档）：前创意总监 Scott Davidsona 三个月前 LinkedIn 原话「With PlayerUnknown Productions coming to an end...」；时间线与破产申请大致吻合，但不精确。
- 现状：Go Wayback 仍可下载，但预计不再获得支持；三部曲与 Melba 引擎大概率弃置。
- 资本结构线索：Krafton 部分持股反而形成「既不全力救也不放手」的中间态。

### 原文引文

> The bankruptcy filing, spotted by Kotaku, occurred some months ago in August, though no announcement has been made by Greene or PlayerUnknown Productions in relation to it since. The last we heard was in June when PlayerUnknown Productions announced it was entering a period of restructuring to reduce its operation to a smaller team.
>
> （转注：出处 sources/2026-12-05-playerunknown-bankruptcy-eurogamer.md——破产申请由 Kotaku 发现，发生于数月前的 8 月，此后 Greene 或工作室未作任何公告；上次消息是 6 月宣布进入重组期、把运营缩到更小的团队。）

> "We didn't have a serious plan," he told the interviewer. "The leadership team I had at the start, up until a year and a half ago, it wasn't the right team to lead the studio. They didn't have enough experience making games. I don't think they accepted the vision fully from my side." Greene added that his lack of experience leading the studio was a problem. The bankruptcy filing notes that Artemis was about 30 percent complete when the studio closed down, which itself was attributed to low revenue from the free-to-play Prologue: Go Wayback and a lack of new investors.
>
> （转注：出处 sources/2026-12-05-playerunknown-bankruptcy-gamedev.md——Greene 2025 年自省：「我们没有认真的计划」「最初的领导团队……不是带领这个工作室的合适人选，他们做游戏的经验不够，我认为他们也没有完全接受我的愿景」；他并承认自己缺带队经验。备案记录：工作室停摆时 Artemis 完成度约 30%，归因于免费游戏 Prologue: Go Wayback 收入过低与拉不到新投资。）

### 团队关联

组织风险的反面案例，与条目 11/12/17 并读：技术愿景叙事（生成式世界、行星级开放空间）在当前资本市场已不可融资，当下叙事窗口明确偏向「AI 提效、小团队出好内容」（条目 12 的 Playtika 信、条目 17 的 single-A/AA 判断同向）。方法论启示：F2P 长线运营撑不起重资产自研引擎；小团队宜把生成技术嵌进买断制内容而非押注平台级愿景——这正好是我们 Godot 4.7.2 + 内容差异化的路线。

### 建议动作

仅存档：① 作为组织风险反面案例与条目 11/12/17 并引，引用时保持「备案确认破产、关停细节未官宣、部分员工状态仍在求证」口径；② 低频跟踪 Greene 下一步动向与荷兰破产程序中 Melba 引擎/IP 的处置；③ 不写「已官宣关停」，不把「AI 导致破产」强加给本条（归因是 F2P 收入与投资，非 AI）。

## 条目 17｜GI.biz 对谈 Bing Gordon × Danny Bilson：AI 工具、游戏教育与「好莱坞模式」

- **类型**：行业访谈（人物观点；分上下两篇，本篇为上篇）
- **来源 URL**：https://www.gamesindustry.biz/theyre-making-entertainment-in-a-factory-not-a-studio-veteran-execs-bing-gordon-and-danny-bilson-on-ai-tools-education-and-the-benefits-of-the-hollywood-model
- **抓取日期**：2026-12-05
- **源文归档**：sources/2026-12-05-gibiz-ai-factory-bilson.md（发布 2026-12-04T17:05Z，GamesIndustry.biz）

### 背景定位

GamesIndustry.biz 深度访谈（上下两篇，本篇上篇）对谈两代 EA 核心创意管理层：Bing Gordon——1982 年 EA 创立不久加入、2008 年以首席创意官（CCO）离任、现做风投（主会话口径另称「EA 首任编剧」，档案正文只载明上述履历，引用时以档案为准）、2005-2008 年任 USC 首任 game design endowed chair；Danny Bilson——电影编剧出身（The Rocketeer 1991、Da 5 Bloods 2020），2000 年加入 EA、后至 THQ，2019 年起任 USC Games 主任。收录边界：两人判断属经验之谈而非数据；引述的外部数据（Amir Satvat 的 4%）另有出处。核心意象来自 Bilson 回忆初入 EA 的震惊：「they're making entertainment in a factory, not a studio」——如今好莱坞项目制（组队/散伙/个体创业者化）正被应用到游戏业，而他不怕这个转向。

### 机制与数据

- 教育端：Amir Satvat 在 Gamescom Dev 演讲中的数据——无经验应届生 12 个月内找到游戏工作的概率仅 4%（外部数据，转引需注明）；USC 学生在校管理 10-20 人团队项目，Gordon 原话「They're just mostly not human anymore」——学生管理的是 AI agent 阵容。
- 落点判断（经验之谈）：「single-A, double-A world... small teams, new tools, and really strong creative」。
- 组织模型：传统工作室制「每个工作室要同时养 2-3 个项目才能运转，风险极高」（Bilson）；合理化驱动力判断（Gordon）：「电影业是 Netflix，游戏业多半是 Roblox 和 TikTok」。
- AI 生产力判断（Gordon）：头号价值是「更短时间内给创意过程更多备选」——Brian Reynolds 过去设计完要等美术两年，现在想法一天/一周就能上屏；预计 AI 带来更高质量、更多实验、更多备选；同时承认「LLMs are pretty crappy at creative writing」。
- 边界与合规（Bilson 一手观察）：腾讯 AAA 项目里 AI 生成内容一律单独文件、标注为 AI、单独记录（版权归属考虑）；Bilson 本人不用 AI 做内容创作，只用于执行与研究。

### 原文引文

> He says he was shocked by the system he found at EA. "I was like, wait a minute, they're making entertainment in a factory, not a studio." As such, he's not scared of the transition we're seeing, where the Hollywood model is being applied to games.
>
> （转注：Bilson 说他初到 EA 时被那套体制震惊：「等等，他们是在工厂里制造娱乐，不是在工作室里。」因此他不害怕眼下这场把好莱坞模式应用于游戏业的转变。）

> Bilson says it's his "number one concern" that students find jobs after they graduate USC, and he tries to prepare them with creative leadership skills that will be useful in the current environment. "I do think that the single-A, double-A world is going to be a place for them to create in the next few years, with small teams, new tools, and really strong creative," he says.
>
> （转注：Bilson 说学生毕业后能否找到工作是他的「头号担忧」，他试图用创意领导力技能武装学生。「我确实认为，未来几年 single-A、double-A 世界将是他们创作的地方——小团队、新工具、真正强的创意。」）

> "In the era of fast tools," says Gordon, "the victory goes to the better prompter."
>
> （转注：Gordon 收尾金句：「在快工具的时代，胜利属于更好的提示词写手。」）

### 团队关联

「single-A/AA + 小团队 + 新工具 + 强创意」是对我们组织定位（2D 像素小团队、Godot 4.7.2、Steam + itch.io）的外部印证——但注明这是两位老将的经验判断，不是数据。可用素材三点：① AI 的正确定位是「拉平想法到可玩的周期、增加备选」，不是替代创意判断——与我们「AI 产出皆草稿」规约同构；② 腾讯的「AI 生成内容单独文件 + 标注 + 单独登记」实践是资产管线 AI 标注的可借鉴样本（转述，一手来源为 Bilson 口述）；③ 创意判断力是稀缺项——Gordon 的 prompter 金句与 CK3 案例互为表里：会写提示词的人多了，能为人负责的人稀缺。

### 建议动作

值得深挖：① 把「single-A/AA + 小团队 + 新工具 + 强创意」归档为定位引用素材（对外/对内陈述团队形态时引用，注明属经验判断非数据）；② 将「AI 输出单独标注 + 登记」（腾讯实践，转述）作为资产管线 AI 标注候选，与条目 13 的「终审人」字段合并成一条开发规范草案；③ 访谈下篇发布后补抓归档（本篇为上篇，源档已注明分两篇发布）。

---
