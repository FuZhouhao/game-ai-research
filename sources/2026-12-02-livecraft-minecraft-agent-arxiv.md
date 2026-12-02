# 源文归档｜LiveCraft：实时开放世界的长程视觉 agent 基准（arXiv 2611.40397）

- **标题**：LiveCraft: Benchmarking Long-Horizon Visual Agents in Real-Time Open Worlds
- **原始 URL**：https://arxiv.org/abs/2611.40397
- **抓取日期**：2026-12-02（论文 v1 提交 2026-11-30 04:19:18 UTC，2,850 KB）
- **类型**：学术论文摘要页（cs.AI / cs.CL / cs.CV，arXiv abs 页逐字存档）
- **作者**：Chengxing Xie, Deyao Hong, Erle Zhu, Mingyu Su, Tongkai Yang, Hongning Wang
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 「世界不停、agent 只能看截图+键鼠」的 Screen-RT 设定：把「实时性」作为一等评测维度（当前 agent 领域大多在暂停式静态环境里评测），对本团队做实机 agent 测试是关键的范式提醒。
- 独立 verifier 直接从游戏世界状态验证进度（不靠 agent 自报）——与 ADEPT「程序化专家读内部状态当裁判」同思路，Godot 侧可用 GDScript 暴露实现。
- 结论数据点：暂停世界反而降低单位游戏时间的死亡率；把截图+键鼠换成工具调用（Basic tools）实时分数提升 1.7-2.7 倍——「工具接口 vs 视觉接口」的收益差是可复用的实验设计结论。

## 原文全文存档

> 以下为 2026-12-02 抓取的 arXiv abs 页元数据与摘要全文存档，保留原文措辞；版权归原发布方（arXiv / 作者），仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2611.40397] LiveCraft: Benchmarking Long-Horizon Visual Agents in Real-Time Open Worlds

- Authors: Chengxing Xie, Deyao Hong, Erle Zhu, Mingyu Su, Tongkai Yang, Hongning Wang
- Subjects: Artificial Intelligence (cs.AI) ; Computation and Language (cs.CL); Computer Vision and Pattern Recognition (cs.CV)
- 提交历史：[v1] Mon, 30 Nov 2026 04:19:18 UTC (2,850 KB)

> Abstract: Large language model (LLM) agents often work in stable workspaces that remain unchanged while they think. However, many real-world tasks require real-time perception and interaction with dynamic environments. To evaluate this capability, we introduce LiveCraft, a benchmark for long-horizon visual agents in real-time open worlds. Built on the open-world game Minecraft, LiveCraft contains eight survival stages, a continuous mainline, and 70 community maps. The default task set, LiveCraft-Lite, contains the stages, the mainline and 20 Lite maps, and LiveCraft-Full adds the other 50 maps. The survival tasks follow the progression toward defeating the Ender Dragon, with checkpoints from built-in advancements and task-specific goals. Community maps add parkour, mazes, dropper challenges and puzzles with different task demands on reaction speed and memory. In the primary Screen real-time (Screen-RT) setting, agents access the game only through screenshots and keyboard-mouse actions while the world keeps running, and a separate verifier checks progress directly from the game's world state. We evaluate four frontier agent systems built on Claude Code and Codex. Under Screen-RT, Claude Opus 5.5 with Claude Code achieves the highest mean scores, 30.3 on the stages and 10.8 on the Lite maps out of 100. Pausing the world tends to lower the death rate per hour of game time. Basic tools, which replace screenshots and keyboard-mouse control with tool calls, raise real-time stage scores to 1.7-2.7x those of Screen-RT. Together, these results show that current agent systems still have substantial room for improvement in long-horizon visual interaction with real-time open worlds.

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的 arXiv abs 页快照，「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。abs 页无 comments 字段、无代码/项目页链接；基准是否开源「未及抓取（正文 PDF 未下载）」。

- **关联条目**：daily/2026-12-02.md 条目 24
