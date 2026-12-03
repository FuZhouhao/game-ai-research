# 源文归档｜CounterStrike-25K：多视角对局大数据集（arXiv 2612.01376）

- **标题**：CounterStrike-25K: A Large, Multi-View Gameplay Dataset for Multi-Agent Imitation Learning & Shared World Modeling
- **原始 URL**：https://arxiv.org/abs/2612.01376
- **抓取日期**：2026-12-03（论文 v1 提交 2026-12-01 09:31:31 UTC，32,580 KB）
- **类型**：学术论文摘要页（cs.AI / cs.CV / cs.LG / cs.MA，arXiv abs 页逐字存档）
- **作者**：Anirudhh Ramesh（独立作者）
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 独立作者做出的大规模数据集：约 25,000 小时职业 CS2 对局视角素材、约 7,000 场比赛、约 130,000 回合；其中约 1,250 小时是十路第一人称视角全同步（≥2 视角同步约 3,250 小时）——「同一动作在不同视角下一致反映」的同步多视角数据此前几乎空白。
- 配套标注齐全：音频、replay 导出的操控、游戏状态与事件、玩家/武器分割掩码、相机参数与包围框，子集还有真值深度与 3D 姿态；数据集与渲染管线一并开源（GitHub + Hugging Face 链接在 abs 页可抓到）。
- 对多 agent 模仿学习与共享世界建模是新的基础设施级资源；对我们而言，更多是「replay 数据 → 同步多视角训练数据」的管线思路可借鉴（Godot replay 同样可回放生成任意机位视角）。

## 原文全文存档

> 以下为 2026-12-03 抓取的 arXiv abs 页元数据与摘要全文存档，保留原文措辞；版权归原发布方（arXiv / 作者），仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2612.01376] CounterStrike-25K: A Large, Multi-View Gameplay Dataset for Multi-Agent Imitation Learning & Shared World Modeling

- Authors: Anirudhh Ramesh
- Subjects: Artificial Intelligence (cs.AI); Computer Vision and Pattern Recognition (cs.CV); Machine Learning (cs.LG); Multiagent Systems (cs.MA)
- 提交历史：[v1] Tue, 1 Dec 2026 09:31:31 UTC (32,580 KB)

> Abstract: Action and world models are predominantly trained on single-view data, yet real environments involve multiple agents who cooperate and compete. Modeling these interactions requires synchronized observations: an action that changes the shared environment should be reflected consistently across viewpoints. Existing data collection approaches present challenges. Internet videos are difficult to synchronize, recording human participants is hard to scale, and scripted bots do not capture human behavior. We introduce CounterStrike-25K, a dataset of ~25,000 player-view hours of professional Counter-Strike 2 gameplay across ~7,000 matches and ~130,000 rounds. The dataset includes ~1,250 hours of synchronized gameplay with all ten first-person views available simultaneously (~3,250 hours with at least two views), paired with audio, replay-derived controls, game state and events, plus player and weapon segmentation masks, camera parameters and bounding boxes, as well as ground-truth depth and 3D poses for selected subsets. We release the dataset and its rendering pipeline to support multi-agent imitation learning and shared-world modeling.

- abs 页可见代码/数据链接：https://github.com/AnirudhhRamesh/CounterStrike-Dataset 、https://huggingface.co/datasets/ArnieRamesh/CounterStrike-Dataset

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的 arXiv abs 页快照，「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。数据集许可证条款、下载体量与渲染管线细节未及抓取（正文 PDF/HTML 未下载，GitHub/HF 仓库内容未展开核实）。

- **关联条目**：daily/2026-12-03.md 条目 19；详尽版 daily/details/2026-12-03-academic-art-audio.md
