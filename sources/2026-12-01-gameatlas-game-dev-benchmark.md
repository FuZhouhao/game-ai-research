# 源文归档｜GameAtlas：游戏开发八阶段 91 项可验证任务基准（arXiv 2611.36351）

- **原始 URL**：https://arxiv.org/abs/2611.36351
- **抓取日期**：2026-12-01（论文 v1 提交 2026-11-26）
- **类型**：学术论文摘要页（web_reader 抓取 arXiv abs 页）
- **作者**：Yusong Sun, Jingtan Chen, Zixuan Zhang, Jay Li, Haoyi Wu, Yang Xiao, Wenyang Hui, Shujun Liu, Lichi Zhang, Chengyue Jiang, Chuan Mu
- **关联条目**：daily/details/2026-12-01-academic-art-audio.md 条目 31
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 「八阶段 × 91 项独立可验证任务」直接把专业游戏开发流程变成 agent 能力显微镜：不评端到端成品，而评单阶段交付物，可定位 agent 具体哪一环弱。
- 评分方式值得抄：游戏开发专家把视觉/空间约束翻译成**可执行判据**直接给提交物打分，无 LLM judge；任务内允许检查产物、改代码、在提交预算内反复提交隐藏测试。
- 实测结论冷静：17 个模型，最强的 GPT-6-Astra 首次提交 55.95 → 最后提交 69.10/100——即便给了反复测试修正的机会，前沿编码 agent 仍难满足专业级视觉/空间约束。

## 原文全文存档

> 以下为 2026-12-01 经 web_reader 抓取的 arXiv abs 页元数据与摘要全文存档，保留原文措辞；版权归原发布方（arXiv / 作者），仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2611.36351] GameAtlas: Bringing LLM Agents Back to Basics in Visual Coding and Spatial Reasoning for Game Development

- 提交时间：2026-11-26 16:30:14 UTC（v1，3,183 KB）
- 作者提交：From: Yusong Sun

> Abstract: Games are a compelling showcase for frontier coding agents. The result is immediately visible and playable, while building a complete game demands long-horizon visual coding and spatial reasoning. Existing game-generation benchmarks often focus on end-to-end performance. In a finished game, the effects of many interdependent decisions are difficult to disentangle, making it hard to measure individual capabilities consistently and objectively or pinpoint where an agent falls short. One-shot generation is also a poor proxy for professional production, where the value of a deliverable depends on whether it can be refined and used in the next stage. The distinct stages of professional game development offer a natural framework for assessing these capabilities individually. We introduce GameAtlas, a benchmark that breaks down eight stages of professional game development into 91 independently verifiable tasks. Each task requires an agent to satisfy specific visual or spatial constraints through code. Game development experts translate these constraints into executable criteria that score the submitted artifacts directly, without an LLM judge. Agents can inspect their artifacts, revise their code, and resubmit to hidden tests within each task's submission budget. This design lets us measure both the accuracy of an agent's initial implementation and its ability to correct errors using feedback. We evaluate 17 models on GameAtlas. GPT-6-Astra achieves the highest final score, improving from 55.95 on its first submission to 69.10 out of 100 on its last. Even with repeated opportunities to test and refine their work, frontier coding agents still struggle to satisfy the precise visual and spatial constraints of professional tasks.

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的 arXiv abs 页快照（web_reader 原样提取），「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。
