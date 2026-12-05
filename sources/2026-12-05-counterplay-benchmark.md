# 源文归档｜CounterPlay（Who Stole My Gravity?）：615 任务 ×108 游戏的智能体交互适应力探针（12-04 公告批次补窗）

## 元信息

- **原始URL**：https://arxiv.org/abs/2612.05882
- **抓取日期**：2026-12-05（curl 直取 export.arxiv.org 的 abs 页存 scoutC 会话工作区，python3 -I 结构化提取标题/作者/摘要，逐字入档）
- **GitHub API 元数据**（仓库类必填，2026-12-05 核查）：不适用（arXiv 论文，abs 页未附代码/数据链接，无公开仓库）
- **License**：未声明（arXiv 页面无 license 字段；未附代码）
- **类型**：arXiv 论文（cs.AI 主类目 + cs.CV + cs.LG），交互基准论文
- **关联条目**：daily/2026-12-05.md 条目 27；详尽版 daily/details/2026-12-05-academic-art-audio.md
- **窗口口径**：提交于 2026-12-03（abs 页 dateline「Submitted on 3 Dec 2026」），随 2026-12-04T01:00Z arXiv 公告批次发布——早于本日严格窗口起点（>2026-12-04T01:00:00Z），系 12-04 日报未覆盖的公告批次补窗（12-03 日报有「补入」先例），按 仅存档 收录
- **收录边界**：摘要级信息（标题/作者/类目/摘要逐字），正文 PDF 未抓取；基准本体未开源，不可复用；评级 仅存档（无代码 + 学术线本日为负发现日，仅补窗留档）
- **存档目的**：防 link rot；游戏智能体评测谱系留档；其「反事实任务变体配对比较」方法学与三条失败补救路径对团队 AI 游戏测试实验有方法参考价值

## 借鉴要点

1. 基准规模：615 个任务、108 款视频游戏，含诊断子集——对机制/目标/约束做反事实变更的配对任务，把「策略复用」与「交互中适应」区分开——这是比总分更锋利的评测设计，团队做 AI 玩家测试时可抄这种「改一个变量出配对任务」的方法。
2. 硬数据（摘要原文）：六个前沿模型中 GPT-6 Astra 综合领先，但在反事实适应、快速反应、长期记忆三类场景仍远低于人类；所有模型初始任务成功率均偏低。
3. 失败可部分挽回的三条路径有实验支撑：放慢交互节奏（slowdown）、保留反馈的重试、探索精炼的代码（exploration-refined code）——对「AI 通关自家游戏」实验，这三条是现成的干预手段清单。
4. 方法论可借鉴点：matched comparisons 把表现变化连接到任务条件、反馈类型与响应时间——失败归因的实验设计模板。
5. 无代码留档口径：摘要未附仓库链接，截至抓取时点基准不可复用；若后续开源再升级评级。

## 原文全文存档（逐字）

> 以下为 2026-12-05 从 export.arxiv.org 抓取的 abs 页关键字段逐字文本，正文未作任何改写。

### arXiv:2612.05882 abs 页（标题/作者/日期/类目/摘要逐字）

**Title**: CounterPlay: Who Stole My Gravity? Probing Interactive Adaptation of Multimodal Agents in Video Games

**Authors**: Mingyu Zhang, Yue Peng, Yue Wen, Zhenglin Wan, Yichen Zhu, Jiaming Guo, Jiaqi Wang, Xinda Zhu, Xiaojie Wang, Xin Tang, Chi Zhang, Ming Tang, Chunhua Shen, Feng Zhu, Rui Wang

**Dateline**: Submitted on 3 Dec 2026

**Subjects**: cs.AI; cs.CV; cs.LG

**Abstract**: Learning to play video games is a longstanding and challenging goal for artificial intelligence. Recent frontier multimodal models have substantially advanced general game-playing capabilities, yet existing evaluations provide only a coarse-grained picture of agent performance within games. We present CounterPlay, a large-scale benchmark of 615 tasks spanning 108 video games with an interactive adaptation diagnostic subset, where paired counterfactual variants of tasks perturb mechanics, goals, or constraints. This design separates strategy reuse from within-interaction adaptation, enabling detailed analysis of agents' game-playing abilities. Evaluation across six frontier multimodal models, with GPT-6 Astra leading overall, reveals that even the strongest agents remain far below human performance in counterfactual adaptation, rapid reaction, and long-term memory, and all models exhibit low success rates on initial tasks. We further show that some of these initial failures can be partially recovered through slowdown, feedback-retaining retries, and exploration-refined code, and matched comparisons connecting changes in performance to task conditions, feedback types, and response times. These findings delineate current capabilities and failure modes of multimodal agents as general game players and chart directions toward agents capable of genuine interactive adaptation.

本文档为研究用途的原文存档，版权归原方。
