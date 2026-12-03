# 源文归档｜3AGameFactory-GameBench：LLM 真实游戏开发能力全流程基准（arXiv 2612.01413）

- **标题**：3AGameFactory-GameBench: A Benchmark for Evaluating LLMs' Real-World Game Development Capabilities
- **原始 URL**：https://arxiv.org/abs/2612.01413
- **抓取日期**：2026-12-03（论文 v1 提交 2026-12-01 09:44:50 UTC，3,683 KB）
- **类型**：学术论文摘要页（cs.AI，arXiv abs 页逐字存档）
- **作者**：Yifan Yang, Bohan Zeng, Kaixin Zhu, Tianqi Xiao, Yuanyi Yan, Jinhang Liu, Dongge Yu, Zhou Liu, Chengyu Shen, Zeli Su, Mingkun Chang, Daili Hua, Zihao Wu, Yifan Dai, Yuran Wang, Chengzhuo Tong, Hao Liang, Xiaochen Ma, Ruichuan An, Zhen Hao Wong, Mingrui Chen, Yang Shi, Hongcheng Gao, Heng Chang, jinhaozhang, Tianyi Bai, Zeno Zeng, Penghao Zhao, Yuanbo Peng, Key Zhang, Qihui Zhao, Wentao Zhang（32 人）
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 首个覆盖完整生产管线的游戏生成基准：白盒构建 → 独立资产生成 → 试玩与打磨三阶段分解，既做阶段级诊断又保留「最终整合成游戏」为终极目标——阶段化评测框架可直接映射到我们的 exp→沉淀流程。
- 三条摘要级结论全是反自动化乐观的证据：引用一致性普遍弱、白盒质量在模型间波动大、高质量独立资产不保证整合成功——对我们「AI 生成资产进正式管线必须人工评审」的规约是学术侧佐证。
- 「资产好 ≠ 整合好」提醒验收要以可玩整合体为最终断言，而非逐资产质检。

## 原文全文存档

> 以下为 2026-12-03 抓取的 arXiv abs 页元数据与摘要全文存档，保留原文措辞；版权归原发布方（arXiv / 作者），仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2612.01413] 3AGameFactory-GameBench: A Benchmark for Evaluating LLMs' Real-World Game Development Capabilities

- Authors: Yifan Yang, Bohan Zeng, Kaixin Zhu, Tianqi Xiao, Yuanyi Yan, Jinhang Liu, Dongge Yu, Zhou Liu, Chengyu Shen, Zeli Su, Mingkun Chang, Daili Hua, Zihao Wu, Yifan Dai, Yuran Wang, Chengzhuo Tong, Hao Liang, Xiaochen Ma, Ruichuan An, Zhen Hao Wong, Mingrui Chen, Yang Shi, Hongcheng Gao, Heng Chang, jinhaozhang, Tianyi Bai, Zeno Zeng, Penghao Zhao, Yuanbo Peng, Key Zhang, Qihui Zhao, Wentao Zhang
- Subjects: Artificial Intelligence (cs.AI)
- 提交历史：[v1] Tue, 1 Dec 2026 09:44:50 UTC (3,683 KB)

> Abstract: Recent advances in large language models (LLMs) and multimodal generative models have made automated game creation increasingly promising. However, whether current systems can build a complete, complex game remains unclear, as the long production pipeline makes end-to-end evaluation difficult and existing benchmarks cover only short or narrowly scoped game-generation tasks. We present \textit{3AGameFactory-GameBench}, a full-cycle game benchmark and, to our knowledge, the first to evaluate the capability of current models to build games across the entire production pipeline. Rather than judging only the final outcome, 3AGameFactory-GameBench decomposes game production into three stages: white-box construction, standalone asset generation, and playtesting with refinement. This design enables stage-level diagnosis while retaining the final integrated game as the ultimate evaluation target. We construct multiple complex game-production cases that cover a wide range of assets and refinement tests, and evaluate LLM-based agents and state-of-the-art generative models at each stage. Our results show that current systems remain far from reliably producing complete games: reference consistency remains generally weak, while white-box quality varies substantially across models. Moreover, high-quality standalone assets do not guarantee successful integration into a playable game. We hope 3AGameFactory-GameBench provides a foundation for diagnosing bottlenecks and guiding future research on full-cycle game generation.

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的 arXiv abs 页快照，「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。abs 页无 comments 字段、无代码链接，是否开源未及抓取（正文 PDF/HTML 未下载）；具体游戏工坊案例数、各阶段评分细则与各模型得分表未及抓取（正文未下载）。

- **关联条目**：daily/2026-12-03.md 条目 17；详尽版 daily/details/2026-12-03-academic-art-audio.md
