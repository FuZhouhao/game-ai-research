# 源文归档｜GameStation：130 任务 ×9 游戏的多模态智能体长时程基准（12-04 公告批次补窗）

## 元信息

- **原始URL**：https://arxiv.org/abs/2612.05164
- **抓取日期**：2026-12-05（curl 直取 export.arxiv.org 的 abs 页存 scoutC 会话工作区，python3 -I 结构化提取标题/作者/摘要，逐字入档）
- **GitHub API 元数据**（仓库类必填，2026-12-05 核查）：不适用（arXiv 论文，abs 页未附代码/数据链接，无公开仓库）
- **License**：未声明（arXiv 页面无 license 字段；未附代码）
- **类型**：arXiv 论文（cs.AI，交叉 cs.CV/cs.LG 由关键词命中方向推断），交互基准论文
- **关联条目**：daily/2026-12-05.md 条目 26；详尽版 daily/details/2026-12-05-academic-art-audio.md
- **窗口口径**：提交于 2026-12-03（abs 页 dateline「Submitted on 3 Dec 2026」），随 2026-12-04T01:00Z arXiv 公告批次发布——早于本日严格窗口起点（>2026-12-04T01:00:00Z），系 12-04 日报未覆盖的公告批次补窗（12-03 日报有「补入」先例），按 仅存档 收录
- **收录边界**：摘要级信息（标题/作者/类目/摘要逐字），正文 PDF 未抓取；基准本体未开源，不可复用；评级 仅存档（无代码 + 学术线本日为负发现日，仅补窗留档）
- **存档目的**：防 link rot；游戏智能体评测基准谱系留档，「harness 设计影响任务成绩」与四类能力任务分类学对团队「AI 玩自己的游戏」实验有方法论参考价值

## 借鉴要点

1. 基准规模与构成：130 个任务、9 款游戏，覆盖四类能力——谜题与空间推理、战略规划与长期决策、组合动作执行、感觉运动控制；任务由模板程序化生成、可扩展——这套能力分类可直接借用为团队「AI 测试自己的游戏」的维度划分。
2. GameStationHarness（GSH）的卖点是长时程可靠交互：支持数百到数千轮的稳定执行，并有对照实验证明相对既有 harness 的增益——长时程 agent 测试 harness 的工程参考。
3. 硬数据（摘要原文）：最强模型也难以完成任务，模型间总分差超 40 分；「harness 设计影响所测任务表现」——评测工具本身是被测变量，做 AI 游戏测试实验时必须报告 harness 配置。
4. 无代码留档口径：摘要未附仓库链接，截至抓取时点基准不可复用；若后续开源再升级评级（本条不追踪，由后续雷达自然覆盖）。

## 原文全文存档（逐字）

> 以下为 2026-12-05 从 export.arxiv.org 抓取的 abs 页关键字段逐字文本，正文未作任何改写。

### arXiv:2612.05164 abs 页（标题/作者/日期/类目/摘要逐字）

**Title**: GameStation: A Multi-Game Benchmark for Multi-Modal Agents in Long-Horizon Interactive Environments

**Authors**: Xiaoran Shang, Runnan Li, Xingchen Li, Zhuo Jiang, Yifan Jia, Minghao Han, Kairong Nuan, Sunhao Dai, Wenxuan Ao, Jiangning Chen, Chen Hu, Wentao Zhang

**Dateline**: Submitted on 3 Dec 2026

**Subjects**: cs.AI

**Abstract**: Large multimodal models have demonstrated strong performance in vision-language tasks, yet their capabilities in complex game environments that demand long-horizon reasoning, strategic planning, and precise control remain underexplored. We introduce GameStation, a large-scale benchmark for evaluating multimodal agents across diverse interactive games, comprising 130 tasks from 9 distinct games spanning puzzle and spatial reasoning, strategic planning and long-term decision-making, combinatorial action execution, and sensorimotor control. Tasks are procedurally generated from templates and extensible. We further present GameStationHarness (GSH), a unified and extensible framework that supports reliable execution of hundreds or thousands of interaction rounds. Systematic evaluation across state-of-the-art multimodal models reveals that even the strongest models struggle to complete tasks, with total scores varying over 40 points across models. Controlled comparisons show that harness design materially affects measured task performance, with GSH yielding consistent gains over existing harnesses, establishing it as a robust evaluation infrastructure for future research on multimodal agents in games.

本文档为研究用途的原文存档，版权归原方。
