# 源文归档｜PRISM：游戏 VLA 的持久递归隐式流记忆（arXiv 2612.01586）

- **标题**：PRISM: Persistent Recursive Implicit Stream Memory for Gaming VLA
- **原始 URL**：https://arxiv.org/abs/2612.01586
- **抓取日期**：2026-12-03（论文 v1 提交 2026-12-01 11:34:16 UTC，11,720 KB）
- **类型**：学术论文摘要页（cs.AI，arXiv abs 页逐字存档）
- **作者**：Kailing Li, Ruoxuan Zhang, Zheyuan Zhou, Liang Du, Yuqian Fu, Lechao Zhang, Boyang Chu, Zixun Sun, Xiaoling Wang, Tianwen Qian（10 人）
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 双速记忆的具体实现模板：短期记忆高频吸收新证据，长期记忆低频巩固短期状态（GRU 式门控更新）——与 Lumine 2 的「近期 + 情景」两时间尺度互相印证，说明「分频更新记忆」已是 12 月游戏 agent 的共识设计。
- 训练信号廉价：从对局视频生成多粒度历史问答（multigranular history QA），不需要人工标注即可学「任务条件化的压缩 + 选择性递归更新」。
- MCU All 59.0% / MineDojo 44.5% 超最强基线，为实时 3D 游戏 VLA 的记忆模块提供了可比基准数字。

## 原文全文存档

> 以下为 2026-12-03 抓取的 arXiv abs 页元数据与摘要全文存档，保留原文措辞；版权归原发布方（arXiv / 作者），仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2612.01586] PRISM: Persistent Recursive Implicit Stream Memory for Gaming VLA

- Authors: Kailing Li, Ruoxuan Zhang, Zheyuan Zhou, Liang Du, Yuqian Fu, Lechao Zhang, Boyang Chu, Zixun Sun, Xiaoling Wang, Tianwen Qian
- Subjects: Artificial Intelligence (cs.AI)
- 提交历史：[v1] Tue, 1 Dec 2026 11:34:16 UTC (11,720 KB)

> Abstract: Vision-language-action (VLA) agents in 3D games need to retain past cues and track task progress, yet processing long visual histories increases latency and hinders real-time control. Existing approaches struggle to preserve this history in compact representations that can be updated continuously. Inspired by human memory's selective retention and forgetting across timescales, we present PRISM (Persistent Recursive Implicit Stream Memory), a memory-augmented VLA framework for real-time game control. Its Recursive Memory-Former (ReMe-Former) uses task instructions and stored memory to encode observations and executed actions into latent memory tokens. With GRU-style gated updates, short-term memory frequently incorporates new evidence, while long-term memory consolidates the short-term state less frequently to retain earlier events and task progress. Through multigranular history QA from gameplay videos, ReMe-Former learns task-conditioned compression and selective recurrent updates to maintain persistent implicit memory. Experiments show that PRISM achieves 59.0% success on MCU All and 44.5% on MineDojo, exceeding the strongest baselines, and leads on other in-domain tasks and OOD evaluation, highlighting the value of our stream memory. The project page is at https://teacher-tom.github.io/prism/.

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的 arXiv abs 页快照，「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。abs 页无 comments 字段、无代码链接；项目页 https://teacher-tom.github.io/prism/ 摘要中给出但内容未及抓取，代码是否公开未验证（正文 PDF/HTML 未下载）；消融与 OOD 任务明细未及抓取（正文未下载）。

- **关联条目**：daily/2026-12-03.md 条目 18；详尽版 daily/details/2026-12-03-academic-art-audio.md
