# 源文归档｜Lumine 2：通关完整 3A 游戏的开放通用 agent（arXiv 2612.02332）

- **标题**：Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games
- **原始 URL**：https://arxiv.org/abs/2612.02332
- **抓取日期**：2026-12-03（论文 v1 提交 2026-12-01 18:01:24 UTC，17,080 KB）
- **类型**：学术论文摘要页（cs.AI / cs.CL，arXiv abs 页逐字存档）
- **作者**：Weihao Tan, Zhiyuan Hu, Bairen Yi, Longtao Zheng, Yuze Ma, Wentao Zhang, Liyuan Tan, Rundong Wang, Huihui Li, Qi Xiong, Rui Huang, Hongnan Ma, Siyuan Li, Xinrun Wang, Bo An, Mengyue Yang, Yingtian Zou（17 人）
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 两条时间尺度记忆（24 秒近期 + 多分钟情景）+ SASH 推理引擎，在单张消费级 RTX 5090（与游戏共享）上实时运行：长会话记忆管理的工程模板。
- 训练数据 10,000+ 小时 / 134 款游戏；结论「低层控制不再是瓶颈，多模态记忆与上下文学习是下一个前沿」——对 agent 评测的启示是把考核重心从操作精度移向记忆与泛化。
- 权重、对局数据、训练配方、推理引擎全部开放，是该方向罕见的全开源基座。

## 原文全文存档

> 以下为 2026-12-03 抓取的 arXiv abs 页元数据与摘要全文存档，保留原文措辞；版权归原发布方（arXiv / 作者），仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2612.02332] Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games

- Authors: Weihao Tan, Zhiyuan Hu, Bairen Yi, Longtao Zheng, Yuze Ma, Wentao Zhang, Liyuan Tan, Rundong Wang, Huihui Li, Qi Xiong, Rui Huang, Hongnan Ma, Siyuan Li, Xinrun Wang, Bo An, Mengyue Yang, Yingtian Zou
- Subjects: Artificial Intelligence (cs.AI); Computation and Language (cs.CL)
- 提交历史：[v1] Tue, 1 Dec 2026 18:01:24 UTC (17,080 KB)

> Abstract: We introduce Lumine 2, an open generalist agent that completes full-length modern AAA games in real time and generalizes across seen and unseen worlds. Operating directly from raw pixels to keyboard and mouse actions, Lumine 2 pairs a 24-second recent history with a multi-minute episodic history. Together with a custom serving engine, our Sliding-And-Sawtooth Hybrid (SASH) inference maintains this two-timescale memory over arbitrarily long sessions while running in real time on a single consumer-grade RTX 5090 GPU shared with the game. Trained on over 10,000 hours of gameplay across 134 games, Lumine 2 is, to our knowledge, the first agent to complete the entire main storylines of modern AAA games, finishing Cyberpunk 2077 in 23.7 hours and Marvel's Spider-Man 2 in about 23 hours. Starting from a fresh account, it completes the Mondstadt storyline of Genshin Impact in 14.3 hours. Notably, it also completes the main storyline of the Cyberpunk 2077: Phantom Liberty expansion, which was never seen during training. Beyond these titles, Lumine 2 delivers strong performance and makes hours of meaningful progress across more than 30 additional games spanning diverse genres, including World of Warcraft, Black Myth: Wukong, The Witcher 3, Diablo IV, and Death Stranding 2, as well as unseen titles such as Honkai: Star Rail and Phantom Blade Zero. Our analysis shows that low-level control is no longer the primary bottleneck; instead, recurring failures point to multimodal memory and in-context learning as the next frontier. We openly release the model weights, gameplay data, training recipe, and inference engine as a shared foundation toward multimodal intelligence living in continuous worlds.

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的 arXiv abs 页快照，「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。abs 页无 comments 字段；abs 页代码链接一栏为空，开源状态依据摘要明文（权重/数据/配方/引擎全开放），仓库地址未及抓取（正文 PDF/HTML 未下载）；SASH 推理细节、训练配方与各游戏完整成绩表未及抓取（正文未下载）。

- **关联条目**：daily/2026-12-03.md 条目 16；详尽版 daily/details/2026-12-03-academic-art-audio.md
