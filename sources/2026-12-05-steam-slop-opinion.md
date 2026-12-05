# 源文归档｜GamesIndustry.biz：评论——Steam 的 slop 问题不能靠算法解决（2026-12-04T11:10Z）

## 元信息
- **原始URL**：https://www.gamesindustry.biz/steams-slop-problem-wont-be-solved-by-an-algorithm-opinion
- **抓取日期**：2026-12-05（curl 抓取页面 HTML→python3 解析正文，scoutB2）
- **发布时间**：2026-12-04T11:10Z（feed pubDate，UTC）
- **媒体**：GamesIndustry.biz　**类型**：行业评论（平台政策）
- **关联条目**：daily/2026-12-05.md 条目 15；详尽版 daily/details/2026-12-05-industry-policy.md
- **窗口口径**：窗口 >2026-12-04T01:00:00Z；锚点为 feed pubDate
- **收录边界**：署名评论（观点文），非中立报道；文中事实（Next Fest 取消、itch 新政、Rokky 调查、Apple +84%）均有可查出处，但因果解读属作者立场
- **存档目的**：防 link rot；12-03 Steam 取消 Next Fest 事件的最完整行业分析，直接支撑团队的发行窗口策略

## 借鉴要点
1. 核心论点：Steam slop 洪水不能靠算法解决——slop 正由"被训练成迎合算法奖励"的模型生产；Valve 取消 2027-02 Next Fest 却绝口不提 AI 这个根因，只怪"上架量激增拖慢审核"，不点名问题令人怀疑其解决意愿。
2. itch.io 反向操作：Next Fest 取消数日内宣布自己的新游戏节，要求 AI 披露+质量指南+人工资格审核（"low effort, spammy pages, bulk submissions are not allowed"），明示"有人在看"——把人工策展当卖点，是小团队最直接的利好信号。
3. 关键区分：审核（review，决定能不能卖）≠策展（curation，决定被看见）；Apple 人工审核在"vibe-coded 应用单季 +84%"洪水下也在打摆（开发者反映卡审核数周，目标 48 小时），证明人工审核规模化有极限，但 Apple 有编辑团队补位——Steam 两者都缺。
4. 数据点：Rokky 调查 69% Steam 用户会站外买游戏（56% 图便宜，多为 Steam key）——玩家离开的是商店不是平台；AI 已摧毁"janky 截图/烂 key art"这类低 effort 识别线索，listing、截图、预告都能生成得像模像样，误导概率上升。
5. 可行动结论：发行策略上把 itch.io 人工策展渠道当一级阵地；Steam 侧押注垂类策展活动而非算法推荐；利基商店（恐怖/视觉小说/策略/cosy）用清晰策展建立信任，可能"蚕食" Steam 的发现性角色——小团队选商店时应把策展质量纳入考量。

## 原文全文存档（逐字）
> 以下为 2026-12-05 curl 抓取页面后解析的正文；页面导航、站内推荐链接未存；页内与正文重复的拉引（pull quotes）未存。

Back in October, I wrote about the "slop grenade" problem facing digital storefronts – the flood of AI-generated games that was overwhelming the input channels of platforms like Steam, which had shown little sign of having a workable plan to actually deal with all of it. The trigger for that column was criticism of the recent Steam Next Fest, which had turned out to be riddled with lazily churned out titles stuffed with AI assets. This week, the grenade went off; Valve has cancelled February's Next Fest entirely.

Valve's explanation was weird, in that it completely skirted around the incredibly obvious root cause of the cancellation. It blamed a substantial increase in games coming to the platform and new developers signing up, causing delays in its review process. It pointedly did not say anything about the reason for that spike in volume – a failure to name the problem which doesn't inspire confidence in the company's will to solve it.

Developers and publishers who spoke to this site about the cancellation were less coy. Some reactions were sympathetic – even hopeful that the cancellation meant Valve was taking the situation seriously and working to update its discoverability strategy for the AI age. It's hard to disagree with the point made by No More Robots' Mike Rose, though: that Valve responded to its pipeline being clogged with slop by axing a marketing beat that thousands of legitimate developers were relying on and planning around.

Whether the cancellation of Next Fest represents Steam trying to grapple with the torrent of AI slop or simply surrendering to it is, for now, largely a matter of perspective. Until we see how the company plans to replace Next Fest and overhaul its review processes, everything is speculation. However, the platform's competitors aren't standing still. If Valve has been caught wrong-footed by the unprecedented challenge of ensloppification, there are others who will be quick to step into the breach.

Itch.io was the first to throw its hat into the ring, announcing its own festival for new games and demos within a few days of Next Fest's cancellation. The submission guidelines make the intention clear. Entries must comply with Itch's quality guidelines and provide AI disclosure, and the platform will review submissions for eligibility, stating that "low effort, spammy pages, [and] bulk submissions are not allowed." Ordinarily a modest set of rules, but in today's context it feels pointed. Itch wants to be clear that someone – a human person – will be looking at what goes into this event and making a judgement about it. In saying this, Itch has taken a gleeful fistful of precisely the nettle that Valve is still desperately trying not to grasp.

That nettle is human curation, and it's the theme that ran through almost every response to Next Fest's cancellation. PlayStack's Harvey Elliott argued that curation will become increasingly important as volume grows; former Assassin's Creed director Alexandre Amancio called for editorial curation to filter out slop; Simon Byron from Yogscast pointed out that their experience running curated events showed players engage far more with a focused collection than with thousands of unfiltered demos; and Size Five's Dan Marshall admitted he'd long hoped Steam would work its way back to a more curated storefront.

Curation has been floated as the answer to discoverability problems for as long as there have been discoverability problems. It has never really been embraced by store operators, for two reasons. The first is that doing it properly is hard and expensive, and involves paying fleshy humans to make the judgements – something many tech companies find almost physically painful, convinced as they are that every problem will eventually yield to a sufficiently well-tuned algorithm. The second is that even after storefronts like Steam abandoned meaningful human review processes, there was still a gatekeeper of sorts in place: making a game, even a terrible one, took time, skill, and some proficiency with development tools.

That second barrier is now gone. The only thing standing between an unscrupulous operator and releasing several cloned, copied, low-effort games every week is a submission fee and a bill for LLM credits.

It's not just about volume, either. AI tools have also demolished many of the heuristics that once made low-effort games easy to spot. Janky screenshots, horrible key art, trailers cobbled together from asset store footage – those were all useful tells, both for consumers and for anyone trying to moderate a storefront. Now an operator can generate a listing, screenshots, and even a trailer that look genuinely professional at first glance. The problem has ballooned not just in scale, but in complexity, and in the likelihood of customers being misled.

What hasn't grown, on the other side of the equation, is the willingness to throw warm bodies at the problem. It doesn't help that there's still a live argument about where to draw the line on AI content in the first place – a real triumph for the obfuscation strategy of pretending that every kind of deep learning model, neural network, or code completion tool is technically and ethically equivalent to generative systems that copy art, music, and even people's voices.

To its credit, Valve has been responsive to consumers' desire to see AI content labelled, but there's little to suggest that it's willing to move back towards a human curation layer. If anything, the signals point the other way; Valve's recently announced overhaul of Steam's Discount & Events section promises a more "dynamic and personalised" system that will surface far more games each day.

It's a typical tech company move, fuelled by the belief that the only way to stop bad guys with algorithms is a good guy with an algorithm. Valve's historic instinct on curation has been to outsource it – to algorithms, to the Steam Curators system, to user reviews, to the wisdom of the crowd – rather than to build in-house, human-led systems. In this era, that's doomed to failure, not least because the slop is being produced by models trained to look exactly like the things those algorithms reward.

Steam's dilemma is real enough. The scale of its platform makes human curation into a mammoth, incredibly expensive task, not to mention that the breadth of content it needs to accommodate makes establishing any kind of consistent human review policy very daunting.

It's instructive to look at how other platforms are handling – or not handling – the pressure. Apple's App Store has always relied on human review, and it has been having a rough time of it. Developers report apps stuck in review for weeks (Apple's stated target is to review most submissions within 48 hours) after a wave of "vibe-coded" apps reportedly increased new submissions by 84% in a single quarter. Apple says that every app is held to the same standards regardless of how it was built, and that it's evolving its process to cope with growth.

Apple's experience shows that human review at scale is possible – but it buckles under a sufficiently large flood. More importantly, though, review isn't curation. Apple's reviewers check whether an app works, follows the rules, and isn't a scam; they don't decide whether it deserves anyone's attention. The App Store pairs review with a dedicated editorial team – and editorial picks aside, much of the store remains a sea of low-effort clones. Review decides what can be sold; curation decides what gets seen. Steam needs to think hard about the second of those, not just the first.

This is where Steam's position starts to look a lot more fragile than its dominance would suggest. Steam has been the default PC storefront for so long that it's hard to imagine anything replacing it – but unlike the stores on consoles or mobile devices, there's no hardware lock-in protecting it, no walled garden keeping players in and competitors out. People use Steam because it offers good service and good value. That's a strong position, but it's a position that must be continually re-earned.

It's also a position that increasingly rests on Steam the client – the library, launcher, friends list, achievements – rather than Steam the store. This week a survey from distributor Rokky found that 69% of Steam users buy games off-platform, with 56% citing lower prices as their main reason. The caveat is that the vast majority of those off-platform purchases are still Steam keys. Players aren't leaving the Steam platform; they're leaving the Steam store.

Right now, that off-platform behaviour is driven by price. It's not hard to imagine it being driven by curation instead. If Steam's storefront becomes a discoverability nightmare filled with slop, the role of telling players what's worth their time – and the revenue that comes with that role – is up for grabs.

The challenge for Steam is that its own sheer ubiquity may be a disadvantage in that fight. A storefront that must serve everyone, everywhere, across every genre and taste, can't easily curate for anyone in particular. It has to please all the people all of the time, which means falling back on algorithms and broad-brush rules. A smaller storefront focused on horror, visual novels, deep strategy games, or cosy titles can curate with a clear sense of who it's serving and what they value, and build exactly the kind of trust that Steam's algorithmic front page cannot.

Meanwhile, the actual nuts and bolts of running a digital storefront are nothing like the challenge they were when Steam launched. Content delivery, payment processing, account systems, cloud hosting – all of it is commoditised now, available off the shelf at modest cost. The hard part of building a curated niche store isn't the technology, it's the taste. That's precisely the bit that Valve has spent two decades trying to automate away.

I don't imagine any single competitor unseating Steam. But being nibbled to death by a flock of smaller storefronts, each optimising its curation for a specific audience and quietly taking over the discovery role while Steam is left as the plumbing, is absolutely on the cards. In an age of artificiality, consumers are going to value human judgement more and more – and right now, Steam simply isn't built to provide it.
