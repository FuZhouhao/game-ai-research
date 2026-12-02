# 源文归档｜Tells of a Lying Machine：中文狼人杀中 LLM 策略对话的语言学分析（arXiv 2611.33747）

- **原始 URL**：https://arxiv.org/abs/2611.33747
- **抓取日期**：2026-11-28（论文 v1 提交 2026-11-25）
- **类型**：学术论文摘要页（cs.CL，经 arXiv export API 抓取）
- **作者**：Xian Cui, Gan Yang, Dongqi Han, Han Zhu, Bo Zheng, Jianhui Zheng, Xiaoyong Li
- **关联条目**：daily/2026-11-28.md 条目 22；详尽版 daily/details/2026-11-28-agent-gameplay-arxiv.md
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 规模可观的对局语料：**5,404 条公开发言 / 150 局中文狼人杀 / 12 个模型**，只比较普通狼与普通村民（排除特殊角色），控制了发言长度与模型效应。
- 方法论警示（对所有游戏化欺骗评测适用）："these findings describe role-associated language rather than verified lying"——没有任何发言被验证为真/假；论文主张欺骗评测必须 "argue for explicit comparison groups and lexicon sensitivity checks"。
- 核心发现：模型与长度校正后，狼的发言在 certainty 与 uncertainty 上**双双更高**（+0.074 / +0.072）——不是"更笃定"，而是两种语言标记都更频繁。
- Emotional intensification 秩双列相关最大（r=.145），但论文自曝其短：只依赖单个程度标记，且与人工情感评分弱相关——单一词典标记不可靠。
- 人工+LLM 双评：3 名标注者评 392 条发言，狼在四个行为维度得分更高；5 个 LLM 评委在共享评测集上 60.8%–70.2% 准确率。
- 生成探针（因果方向证据）：让 6 个模型持狼身份但按村民目标发言、固定公开上下文，certainty +0.164、emotional intensification +0.095。
- 数据与代码：https://github.com/justinchoi929/Tells-of-a-Lying-Machine

## 原文全文存档

> 以下为 2026-11-28 经 arXiv export API（curl 直抓 Atom 源）提取的论文元数据与摘要全文存档，尽量保留原文措辞；版权仍归原发布方，仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2611.33747] Tells of a Lying Machine: Analyzing LLM-Generated Strategic Dialogue in Chinese Werewolf

- 提交时间：2026-11-25T04:08Z（v1）
- 分类：cs.CL
- Comments: 23 pages
- 数据与代码：https://github.com/justinchoi929/Tells-of-a-Lying-Machine

> Abstract: Social-deduction games give models opposing objectives, but they also give roles different information and speaking obligations. We analyze 5,404 public utterances from 150 Chinese Werewolf games played by 12 models, comparing ordinary wolves with ordinary villagers so that special roles are excluded. Private knowledge and goals still differ, and no utterance is verified as true or false. After model and length adjustment, wolf utterances score higher on both certainty and uncertainty (coefficients +0.074 and +0.072). Emotional intensification has the largest rank-biserial effect (r = .145), but it depends on a single degree marker and correlates weakly with human-rated affect. Three annotators' ratings of 392 utterances show higher wolf scores on four behavioral dimensions, and five LLM judges reach 60.8%-70.2% accuracy on a shared evaluation set. In a generation probe that prompts six models with a wolf identity but a villager speaking goal under fixed public context, certainty (+0.164) and emotional intensification (+0.095) increase. These findings describe role-associated language rather than verified lying, and they argue for explicit comparison groups and lexicon sensitivity checks in game-based deception evaluation. Data and code are available at https://github.com/justinchoi929/Tells-of-a-Lying-Machine

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的元数据与摘要快照（arXiv export API 提取，非逐字节 HTML），「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。
