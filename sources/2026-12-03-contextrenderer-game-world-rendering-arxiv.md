# 源文归档｜ContextRenderer：交互式游戏世界的动态上下文视频生成（arXiv 2611.25838）

- **标题**：ContextRenderer: Dynamic-Context Video Generation for Interactive Game Worlds
- **原始 URL**：https://arxiv.org/abs/2611.25838
- **抓取日期**：2026-12-03（论文 v1 提交 2026-11-19 09:53:53 UTC，31,856 KB；v2 修订 2026-12-01 15:17:19 UTC，35,473 KB——按窗口放宽规则经 v2 收录，v1 早于常规窗口）
- **类型**：学术论文摘要页（cs.CV / cs.GR，arXiv abs 页逐字存档）
- **作者**：Runze Wang, Fei Zha, Bing He, Ke Xu, Zhongyuan Wu, Yuxuan Xie, Wenzheng Wu, Zhongyuan Liu, Youcheng Cai, Ligang Liu（10 人）
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 「引擎代理 = 逻辑真值，视频模型 = 生成式渲染器」分工的工程化推进：游戏引擎只跑代理表示，视觉细节由扩散模型按条件渲染——正是 CPU-only 团队可拆分的架构（引擎侧 CPU 可跑，渲染侧留在云端）。
- 三个组件命名清晰可查：DCL（chunk 级交互监督）、RHC（有界 token 预算内的递归历史压缩，兼顾条件更新与视觉连续性）、CRFA（跨代理表示的流对齐，经由共享高保真重建连接代理重建与外观/交互变化）。
- WorldPrism 数据集来自 agent 建造世界 + AAA 对局 + 开源视频，带 chunk 级标注——「代理表示 ↔ 真实渲染」成对数据的构建配方。

## 原文全文存档

> 以下为 2026-12-03 抓取的 arXiv abs 页元数据与摘要全文存档，保留原文措辞；版权归原发布方（arXiv / 作者），仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2611.25838] ContextRenderer: Dynamic-Context Video Generation for Interactive Game Worlds

- Authors: Runze Wang, Fei Zha, Bing He, Ke Xu, Zhongyuan Wu, Yuxuan Xie, Wenzheng Wu, Zhongyuan Liu, Youcheng Cai, Ligang Liu
- Subjects: Computer Vision and Pattern Recognition (cs.CV); Graphics (cs.GR)
- 提交历史：[v1] Thu, 19 Nov 2026 09:53:53 UTC (31,856 KB)；[v2] Tue, 1 Dec 2026 15:17:19 UTC (35,473 KB)

> Abstract: Interactive game world models separate executable world evolution from visual generation, using video models as generative renderers to turn engine proxies into detailed observations. During sustained gameplay, however, existing renderers struggle to track evolving conditions without losing long-horizon continuity, and rarely generalize across diverse proxy formats and target styles. We therefore introduce ContextRenderer, an autoregressive video diffusion framework designed for both dynamic conditioning and cross-proxy generalization. It couples Dynamic-Context Learning (DCL) for chunk-level interaction supervision with Recurrent History Compression (RHC) to follow condition updates while preserving visual continuity within a bounded token budget. Across proxy representations, Cross-Representation Flow Alignment (CRFA) connects proxy reconstruction with appearance and interaction variation through a shared high-fidelity reconstruction. WorldPrism, our interaction-centric dataset constructed from agent-built worlds, AAA gameplay, and open-source videos, supplies the corresponding renderings and chunk-level annotations for these learning tasks. Experiments on GWM-Bench and Solar-Bench show improved reconstruction and visual quality, while qualitative results demonstrate minute-long interactive rendering under changing prompts and subject references.

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的 arXiv abs 页快照，「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。v2 相对 v1 的具体改动未及抓取（未逐版 diff，正文 PDF/HTML 未下载）；GWM-Bench / Solar-Bench 指标数值、WorldPrism 规模与代理表示的具体格式未及抓取（正文未下载）；abs 页无 comments 字段、无代码链接，是否开源未及抓取。

- **关联条目**：daily/2026-12-03.md 条目 20；详尽版 daily/details/2026-12-03-academic-art-audio.md
