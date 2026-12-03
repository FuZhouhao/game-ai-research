# 源文归档｜ArkBench：LLM agent 能否在组合决策空间中发现协同（arXiv 2612.00888）

- **标题**：ArkBench: Can Agents Discover Synergy in Combinatorial Decision Spaces?
- **原始 URL**：https://arxiv.org/abs/2612.00888
- **抓取日期**：2026-12-03（论文 v1 提交 2026-12-01 04:05:16 UTC，5,320 KB）
- **类型**：学术论文摘要页（cs.AI，arXiv abs 页逐字存档）
- **作者**：Tianai Sheng, Liangyu Li, Ruijia Feng, Peijia Hou, Yihua Lu, Haoxiang Xu, Zherui Zhao（7 人）
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 「协同感知」作为可量化评测维度：优势组合分 + 空间组合分，衡量 agent 能否利用「卡片组合增益」——把「配合收益」从直觉变成指标的做法可直接搬到任意带组合机制的玩法评测。
- 评测数据来自 446 份专家实战末期对局记录（折合 325 小时），其中固定 403 份用于估计联盟对权重：用真实专家数据给组合打权重的校准方法值得复用。
- 基于 Arknights 的可并行模拟器 + 视觉解耦接口：可并行化意味着 CI 批量评测友好。

## 原文全文存档

> 以下为 2026-12-03 抓取的 arXiv abs 页元数据与摘要全文存档，保留原文措辞；版权归原发布方（arXiv / 作者），仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2612.00888] ArkBench: Can Agents Discover Synergy in Combinatorial Decision Spaces?

- Authors: Tianai Sheng, Liangyu Li, Ruijia Feng, Peijia Hou, Yihua Lu, Haoxiang Xu, Zherui Zhao
- Subjects: Artificial Intelligence (cs.AI)
- 提交历史：[v1] Tue, 1 Dec 2026 04:05:16 UTC (5,320 KB)

> Abstract: When LLM agents cooperate, they may overlook dependencies, make incompatible choices, or fail to maintain a shared plan. To better identify these problems and advance agent collaboration, we introduce ArkBench, which quantifies agents' synergy awareness by evaluating whether they can leverage the gains that arise from combining cards. We build a parallelizable simulator based on Arknights with a visual decoupled agent interface and use it to evaluate eight models across 112 valid episodes at difficulty 12. ArkBench evaluates advantage and spatial composition, which capture agents' synergy awareness to select and position units. We compile 446 last-battle records representing 325 hours of expert gameplay. We use a fixed subset of 403 records to estimate alliance-pair weights for the advantage composition score. Our analysis identifies the observed failure mode.

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的 arXiv abs 页快照，「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。abs 页无 comments 字段、无代码链接，是否开源未及抓取（正文 PDF/HTML 未下载）；「观察到的失败模式」具体是什么、模拟器是否公开均未及抓取（正文未下载）。

- **关联条目**：daily/2026-12-03.md 条目 21；详尽版 daily/details/2026-12-03-academic-art-audio.md
