# 源文归档｜GridProbe：诊断多模态 LLM「看得见 vs 会规划」的网格游戏基准（arXiv 2611.34152）

- **原始 URL**：https://arxiv.org/abs/2611.34152
- **抓取日期**：2026-11-28（论文 v1 提交 2026-11-25）
- **类型**：学术论文摘要页（cs.CV / cs.AI，经 arXiv export API 抓取）
- **作者**：Luoxi Zhang, Tianyi Tan, Jiawei Liu, Xingyu Zeng, Min Yang, Shiwen Ni
- **关联条目**：daily/2026-11-28.md 条目 16；详尽版 daily/details/2026-11-28-testing-evidence-arxiv.md
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 直指现有游戏类 MLLM 基准的通病："existing benchmarks mostly report end-to-end success rates, which hide whether a failure stems from visual perception, rule application, or multi-step planning"——只报端到端成功率，掩盖了感知/规则/规划哪一环在失败。
- GridProbe 设计：Sokoban + 迷宫两款网格游戏，四个探针（recognition、localization、single-step prediction、state tracking），每张棋盘同时给图像和等价文本网格；规则显式、求解器可验证每一步。
- 关键发现：相似成功率背后瓶颈完全不同——"proprietary models are limited by multi-step planning, whereas open-source models are limited by rule application or by visual grid indexing"。
- 反直觉量化："Planning failures also hide perception failures: when planning is easier, the visual cost of the same model grows from 7.6 to 37.7 points"——规划越容易，感知短板反而越显形。
- 干预验证闭环：只微调视觉模块做棋盘读入，Sokoban 交互成功率 5.8%→20.4%（3.5 倍），零样本迁移到未见过的迷宫游戏单轮成功率 13.8%→67.1%；同样数据对规则受限模型无效，用求解器解法训练无增益——「诊断出什么就练什么」。
- 基准与代码将发布：https://github.com/suat-llm/GridProbe。

## 原文全文存档

> 以下为 2026-11-28 经 arXiv export API（curl 直抓 Atom 源）提取的论文元数据与摘要全文存档，尽量保留原文措辞；版权仍归原发布方，仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2611.34152] Lost in the Grid: Where Multimodal LLMs Fail Between Seeing and Planning

- 提交时间：2026-11-25T10:46:43Z（v1，无后续修订）
- 分类：cs.CV, cs.AI
- Comments: 31 pages, 32 figures, 29 tables. Code: https://github.com/suat-llm/GridProbe

> Abstract: Multimodal large language models (MLLMs) excel at static visual understanding and are increasingly applied to spatial planning, where a model interprets a visual layout and outputs an action sequence to reach a goal. Grid games are a common testbed for this ability because their rules are explicit and a solver can verify every move. Yet existing benchmarks mostly report end-to-end success rates, which hide whether a failure stems from visual perception, rule application, or multi-step planning. We introduce GridProbe, a diagnostic benchmark that 1) locates the failing stage between visual perception and planning and 2) verifies the diagnosis by targeted fine-tuning. On Sokoban, GridProbe pairs end-to-end solving with four probes (recognition, localization, single-step prediction, and state tracking) and gives every board both as an image and as an equivalent text grid. Evaluating seven MLLMs on Sokoban and a maze game reveals distinct bottlenecks behind similar success rates: proprietary models are limited by multi-step planning, whereas open-source models are limited by rule application or by visual grid indexing, i.e., counting rows and columns. Planning failures also hide perception failures: when planning is easier, the visual cost of the same model grows from 7.6 to 37.7 points. The diagnosis identifies what to train: fine-tuning only the vision module of the perception-limited model on board reading raises its interactive Sokoban success 3.5-fold (5.8% to 20.4%) and transfers zero-shot to the unseen maze game (single-turn success 13.8% to 67.1%), whereas the same data does not help a rule-limited model and training on solver solutions brings no gain. We will release the benchmark and code at https://github.com/suat-llm/GridProbe.

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的元数据与摘要快照（arXiv export API 提取，非逐字节 HTML），「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。
