# 源文归档｜AAAWorld：单条提示词生成 3A 游戏还有多远（arXiv 2611.38800）

- **标题**：AAAWorld: How Far Are We From Generating AAA Games With a Single Prompt?
- **原始 URL**：https://arxiv.org/abs/2611.38800
- **抓取日期**：2026-12-02（论文 v1 提交 2026-11-28 12:55:42 UTC，25,520 KB）
- **类型**：学术论文摘要页（cs.AI / cs.CV，arXiv abs 页逐字存档）
- **作者**：Pengfei Zhou, Yixing Ma, Weidong Tang, Hexin Wang, Shuo Liang, Yi Zhang, Ruizhi Qiu, Meng Luo, Yanlin Li, Hongzhan Lin, Bowen Li, Jiancheng Pan, Zhongjie Lao, Qinglong Cao, Zhengfeiyang Zhang, Haoyuan Chen, Bin Xu, Yingxuan Ren, Xiaoda Yang, Yuhui Xie, Jianye Pang, Siyao Wang, Chongbin Yu, Siyuan Ma, Jiachen Luo, Jiaqi Lang, Run Liu, Longtao Wu, Shusheng Li, Zeyu Yan, Da Peng, Xiao Cui, Zhaokai Wang, Mingyang Wang, Suhan Duan, Anqi Li, Jiangming Wang, Yixu Huang, Lekang Jiang, Yaxi Qu, Wentong Zhao, Chunlin Liu, Mo Zhang, Shengrui Han, Xinfeng Yang, Ruilin Tang, Zhenglin Wan, Yeying Jin, Kaipeng Zhang, Wangbo Zhao, Yang You（共 52 人）
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 「play-before-judge」评测协议：同步游玩录像+操作输入配对人工评分，度量 Reference Attainment（RA，相对参照游戏的质量百分比）——把「玩家体验」这种主观量转成可比较的百分比，对本团队评 agent 生成游戏是直接可抄的评测设计。
- 「玩家反馈 > Auto 报告驱动的 RSI 自我改进」这条结论直接影响我们迭代生成内容的工作流设计：先上人工试玩反馈闭环，再谈自动化自我改进。
- 自训 Game Reviewer Agent（GRA-35B / GRA-GRPO-9B）打分贴近人工（DEV/TEST MAE 6.92/7.45 与 7.58/7.85），给出「训练一个评审模型替代 LLM judge」的成本参照。

## 原文全文存档

> 以下为 2026-12-02 抓取的 arXiv abs 页元数据与摘要全文存档，保留原文措辞；版权归原发布方（arXiv / 作者），仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2611.38800] AAAWorld: How Far Are We From Generating AAA Games With a Single Prompt?

- Authors: Pengfei Zhou, Yixing Ma, Weidong Tang, Hexin Wang, Shuo Liang, Yi Zhang, Ruizhi Qiu, Meng Luo, Yanlin Li, Hongzhan Lin, Bowen Li, Jiancheng Pan, Zhongjie Lao, Qinglong Cao, Zhengfeiyang Zhang, Haoyuan Chen, Bin Xu, Yingxuan Ren, Xiaoda Yang, Yuhui Xie, Jianye Pang, Siyao Wang, Chongbin Yu, Siyuan Ma, Jiachen Luo, Jiaqi Lang, Run Liu, Longtao Wu, Shusheng Li, Zeyu Yan, Da Peng, Xiao Cui, Zhaokai Wang, Mingyang Wang, Suhan Duan, Anqi Li, Jiangming Wang, Yixu Huang, Lekang Jiang, Yaxi Qu, Wentong Zhao, Chunlin Liu, Mo Zhang, Shengrui Han, Xinfeng Yang, Ruilin Tang, Zhenglin Wan, Yeying Jin, Kaipeng Zhang, Wangbo Zhao, Yang You
- Comments: 27 pages. Project page: https://bench.cardinal-agi.com/aaaworld
- Subjects: Artificial Intelligence (cs.AI) ; Computer Vision and Pattern Recognition (cs.CV)
- 提交历史：[v1] Sat, 28 Nov 2026 12:55:42 UTC (25,520 KB)

> Abstract: As Large Language Models (LLMs) advance in programming, complex game generation has emerged as a challenging testbed for spatial reasoning capability. However, evaluating generated games beyond runnability remains difficult: existing benchmarks rely mainly on programmatic checks or LLM-as-judges, overlooking the open-ended, subjective nature of player experience. We introduce AAAWorld, a human-grounded benchmark of 1,001 games across 15 primary and 42 secondary genres. Our play-before-judge protocol pairs synchronized gameplay recordings and inputs with human ratings to measure Reference Attainment (RA), the percentage of quality achieved relative to the reference game. We propose an Efficient Elimination Evaluation (EEE) mechanism to facilitate game generation evaluation across Easy, Medium, and Hard tasks, plus a 15-task challenge comparing five harnesses and four-round feedback strategies. In the main study, certified annotators contributed 11,794 qualified evaluations over 979 playable versions across eight models and five harnesses. GPT-6 Astra achieves the highest RA in all three OpenCode tiers and outperforms Opus 5.5 on Easy and Medium despite lower Auto checklist scores. Multi-round analysis shows player feedback outperforms Reward-driven Self-Improvement (RSI) guided by Auto reports across both playability bottlenecks and overall experience. Our trained Game Reviewer Agent (GRA) produces scores closer to human judgments than those of the frozen baselines, with DEV/TEST mean absolute errors of 6.92/7.45 when scoring shared human replays (GRA-35B) and 7.58/7.85 when playing and scoring its own trajectories (GRA-GRPO-9B).

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的 arXiv abs 页快照，「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。项目页 https://bench.cardinal-agi.com/aaaworld 探测返回 308 重定向（2026-12-02），落地页内容「未及抓取」；论文数据集/标注协议细节「未及抓取（正文 PDF 未下载）」。

- **关联条目**：daily/2026-12-02.md 条目 23
