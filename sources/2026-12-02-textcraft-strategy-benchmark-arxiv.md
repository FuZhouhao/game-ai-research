# 源文归档｜TextCraft：面向语言模型的文本原生策略基准与训练场（arXiv 2611.41328）

- **标题**：TextCraft: A Text-Native Strategy Benchmark and Training Ground for Language Models
- **原始 URL**：https://arxiv.org/abs/2611.41328
- **抓取日期**：2026-12-02（论文 v1 提交 2026-11-30 14:51:16 UTC，1,924 KB）
- **类型**：学术论文摘要页（cs.AI / cs.MA，arXiv abs 页逐字存档）
- **作者**：Alejandro H. Artiles, Amit Sinha, Martin Weiss, Anirudh Goyal, Nasim Rahaman
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 「规则简单到弱模型与前沿模型能放进同一把尺、又丰富到模型变强后仍有区分度」的基准设计准则，且 Python 引擎 CPU 可跑——对本团队做 CPU-only 的 agent 评测/训练环境是最直接的对标（我们无 GPU，TextCraft 明确验证了这条路线可行）。
- 「handbook 蒸馏」：从弱模型自己的对局蒸馏自然语言手册、零权重更新，就能让 Claude Haiku 4.5 与 GPT-5.6 Luna 打赢从未交手的中游对手；而只按规则写的手册一场不赢——「从经验提炼策略文档 > 从规则写文档」对 agent 工作流（prompt/手册迭代）是直接可抄的方法。
- 2v2 聊天实验：沟通只在成员对好计划时才有用，最强的阵容聊天反而有害，把一句代价高昂的「达成一致」从对话中删掉后同一信道变成优势——多 agent 协作设计的可量化教训。

## 原文全文存档

> 以下为 2026-12-02 抓取的 arXiv abs 页元数据与摘要全文存档，保留原文措辞；版权归原发布方（arXiv / 作者），仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2611.41328] TextCraft: A Text-Native Strategy Benchmark and Training Ground for Language Models

- Authors: Alejandro H. Artiles, Amit Sinha, Martin Weiss, Anirudh Goyal, Nasim Rahaman
- Comments: 40 pages, 16 figures, 20 tables
- Subjects: Artificial Intelligence (cs.AI) ; Multiagent Systems (cs.MA)
- 提交历史：[v1] Mon, 30 Nov 2026 14:51:16 UTC (1,924 KB)

> Abstract: AI agents act in the real world, where decisions require balancing long-term planning against short-term execution, reasoning under uncertainty, and adapting to a changing environment and other agents. Competitive games offer a non-saturating way to measure these capabilities, but existing multi-agent games either delegate tactical control to scripts, restrict a model to a single unit, or bury strategic reasoning under complex human interfaces. We introduce TextCraft, an open, text-native real-time strategy environment built around this combination of demands: a single model runs an entire side, making both long-term economic and unit-level tactical decisions under partial observability, simultaneous moves, and an opponent that reacts. Its rules are simple enough that weak and frontier models fit on one scale, yet rich enough to remain discriminative as models improve, in a Python engine that runs on a CPU. In a 900-game tournament of 18 models, win rates span 4% to 96%, although every model we quiz reads the text interface with 96-100% accuracy. Beyond ranking models, TextCraft lets us study behaviors in agents and teams. A strategy can be handed to a weak model, but the ability to adapt it cannot: natural-language handbooks distilled from a weak model's own games, with no weight updates, let Claude Haiku 4.5 and GPT-5.6 Luna beat mid-ranked opponents they never trained against, whereas a handbook written from the rules alone wins nothing, and no handbook overcomes the most adaptive opponent. Communication helps a team only when its members agree on a good plan: in 2v2 play, chat hurts our strongest roster until a single costly agreement is edited out of their conversation, which turns the same channel into an advantage. Because difficulty comes from the opponent and new mechanics are easy to add, TextCraft is designed to grow with the models' capabilities.

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的 arXiv abs 页快照，「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。摘要称 "open, text-native real-time strategy environment"，abs 页未附仓库链接，开源地址「未及抓取（正文 PDF 未下载）」。

- **关联条目**：daily/2026-12-02.md 条目 27
