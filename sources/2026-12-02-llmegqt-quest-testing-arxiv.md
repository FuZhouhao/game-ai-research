# 源文归档｜LLMEGQT：基于 LLM 的自动化游戏任务（Quest）测试框架（arXiv 2611.41413）

- **标题**：A Large Language Model-Based Framework for Automated Game Quest Testing
- **原始 URL**：https://arxiv.org/abs/2611.41413
- **抓取日期**：2026-12-02（论文 v1 提交 2026-11-30 15:34:01 UTC，1,195 KB）
- **类型**：学术论文摘要页（cs.SE / cs.AI，arXiv abs 页逐字存档）
- **作者**：Enhong Mu, Nianyu Li, Jinyu Cai, Mingyue Zhang, Kenji Tei, Jialong Li
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 面向 RPG/模拟/沙盒游戏的任务（quest）测试自动化：LLM 把 quest 文本描述解析为子目标→转可执行动作，不训练不写脚本，快速适配迭代。
- 多轮生成 + Monte Carlo 采样构建状态-动作库与状态转移图，再用路径规划算法生成执行路径，提升状态/路径覆盖。
- 实验称在多个复杂 quest 场景中任务完成率与预定义目标覆盖率均更高。

## 原文全文存档

> 以下为 2026-12-02 抓取的 arXiv abs 页元数据与摘要全文存档，保留原文措辞；版权归原发布方（arXiv / 作者），仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2611.41413] A Large Language Model-Based Framework for Automated Game Quest Testing

- Authors: Enhong Mu, Nianyu Li, Jinyu Cai, Mingyue Zhang, Kenji Tei, Jialong Li
- Comments: 28 pages, 5 figures
- Subjects: Software Engineering (cs.SE) ; Artificial Intelligence (cs.AI)
- 提交历史：[v1] Mon, 30 Nov 2026 15:34:01 UTC (1,195 KB)

> Abstract: Quests are central to the experience of many role-playing, simulation, and sandbox games. In modern titles, quests are often complex and frequently updated, which substantially increases testing difficulty. Traditional script-based testing is inefficient and struggles to keep pace with rapid iteration, while existing agent-based methods can discover defects but require time-consuming training and generalize poorly to new quests. To address these challenges, this paper proposes an automated game quest testing framework based on large language models (LLMs), called LLMEGQT. The framework uses the natural language understanding and reasoning abilities of LLMs to parse quest descriptions into sub-goals and transform them into executable actions; combines multi-round generation with Monte Carlo sampling to build a state-action library and a state transition graph; and finally applies path-planning algorithms to generate execution paths. The method enables rapid quest completion verification and improves coverage over a broader range of states and paths. Experimental results show that the framework achieves higher task completion rates and predefined target coverage across multiple complex quest scenarios, improving the automation of game quest testing.

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的 arXiv abs 页快照，「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。abs 页未附代码/项目页链接，正文是否开源「未及抓取（正文 PDF 未下载）」。

- **关联条目**：daily/2026-12-02.md 条目 21
