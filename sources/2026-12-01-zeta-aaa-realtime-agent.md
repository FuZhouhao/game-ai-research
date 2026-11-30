# 源文归档｜ZETA：自研 VLM 双系统架构通关 GTA V 主线 20 小时（arXiv 2611.36517）

- **原始 URL**：https://arxiv.org/abs/2611.36517
- **抓取日期**：2026-12-01（论文 v1 提交 2026-11-26）
- **类型**：学术论文摘要页（cs.AI，web_reader 抓取 arXiv abs 页）
- **作者**：Jiahao Lu, Shicheng Fang, Jiajun Chen, Chuanyuan Tan, Chunbiao Feng, JingJing Gong, Yining Zheng, Yuxin Wang, Xipeng Qiu
- **关联条目**：daily/details/2026-12-01-academic-art-audio.md 条目 32
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 双系统架构（System 1 快速反应控制 / System 2 长程推理+记忆管理）是"实时性 vs 长程性"矛盾的工程解法，比单一大模型循环更可落地。
- 双路推理基础设施解决「历史压缩导致的 KV cache 不一致」——长时游戏会话的推理工程坑点已被公开标注。
- 发布物：双系统 agent 框架 + 推理基础设施开源，MOSS-ZETA-preview 权重待官方发布；另放出 GTA VI 实机采集的游戏轨迹数据集（供世界模型研究）。

## 原文全文存档

> 以下为 2026-12-01 经 web_reader 抓取的 arXiv abs 页元数据与摘要全文存档，保留原文措辞；版权归原发布方（arXiv / 作者），仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2611.36517] ZETA: Towards Real-time AGI in the Frontier AAA Game with Zeroth Embodied Task Agent

- 提交时间：2026-11-26 18:24:22 UTC（v1，9,693 KB）
- 分类：cs.AI

> Abstract: Frontier AAA games provide a challenging testbed for artificial general intelligence (AGI), requiring agents to master diverse skills, interact with dynamic environments in real time, and pursue complex objectives over extended temporal horizons. While recent game agents have demonstrated promising capabilities in small-scale games and isolated segments of AAA titles, sustained gameplay remains challenging due to highly state-dependent action semantics and the tension between real-time responsiveness and long-horizon reasoning. To address these challenges, we introduce ZETA (Zeroth Embodied Task Agent), a generalist embodied agent powered by our trained vision-language model, MOSS-ZETA-preview. ZETA adopts a dual-system architecture that decouples fast, reactive control (System 1) from long-horizon reasoning and memory management (System 2), allowing the agent to respond to immediate environmental changes while maintaining persistent task awareness. Furthermore, we introduce a dual-path inference infrastructure that addresses KV cache inconsistency arising from history compression, enabling efficient inference over prolonged interactions. ZETA successfully completes 20 hours of main-story gameplay in Grand Theft Auto V (GTA V) and demonstrates promising cross-game generalization to Grand Theft Auto VI (GTA VI) in live-streamed gameplay. We release our dual-system agent framework and inference infrastructure, with the model weights to follow upon the official model release. As a bonus, we release gameplay trajectories collected by ZETA in GTA VI to facilitate future research on world models.

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的 arXiv abs 页快照（web_reader 原样提取），「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。
