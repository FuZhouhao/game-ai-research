# 源文归档｜PlaySmith：自构代码世界模型让 VLM 免逐帧调用打游戏（arXiv 2611.35702）

- **原始 URL**：https://arxiv.org/abs/2611.35702
- **抓取日期**：2026-12-01（论文 v1 提交 2026-11-26）
- **类型**：学术论文摘要页（cs.AI，web_reader 抓取 arXiv abs 页）
- **作者**：Yao Tong, Jiaxin Qi, Yan Cui, Yuhua Zheng, Jianqiang Huang
- **关联条目**：daily/details/2026-12-01-academic-art-audio.md 条目 30
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 核心思路「把 VLM 的游戏知识编译成可复用代码」：评估期零 VLM token、单步延迟 4.526s→0.293s——把"每步都问大模型"换成"离线编译世界模型+本地推演"，对反复部署场景（如回归测试）成本结构完全不同。
- 关键技术点 ACD（action-conditioned displacement）：把动作和物体位移关联，区分「玩家动作驱动的运动」与「自主物理运动」，这正是纯录像学不出来的转移动态。
- 八款 2D 浏览器小游戏验证，与同 backbone 的直接 VLM 玩法得分相当——2D 小游戏正是本团队的主场，测试自动化可借鉴此"编译摊销"思路。

## 原文全文存档

> 以下为 2026-12-01 经 web_reader 抓取的 arXiv abs 页元数据与摘要全文存档，保留原文措辞；版权归原发布方（arXiv / 作者），仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2611.35702] From Watching to Playing: Auto-Playing Video Games with a Self-Constructed Code World Model

- 提交时间：2026-11-26 07:46:29 UTC（v1，3,997 KB）
- 分类：cs.AI
- 许可：CC BY 4.0

> Abstract: Vision-language model (VLM) agents can play video games by selecting actions from successive screenshots, but calling a VLM at each decision step incurs prohibitive time and token costs. Compiling a VLM's game knowledge into reusable code would amortize these costs, yet raw visual gameplay entangles autonomous physics with player actions, obscuring the transition dynamics a compiled model needs. To address both challenges, we present PlaySmith, an agent harness that constructs three modules from visual gameplay. First, a visual Observer detects game objects and tracks them across frames with persistent identity. Second, action-conditioned displacement (ACD) links actions to object motion, guiding construction of a stateful Predictor that distinguishes action-driven motion from autonomous physics. Third, a controller uses the Predictor to evaluate candidate action sequences multiple steps ahead and executes the selected action. Across eight 2D browser games, PlaySmith achieves competitive scores relative to direct VLM gameplay using the same backbone, while consuming no VLM tokens during evaluation episodes per game and reducing mean per-step latency from 4.526 to 0.293 seconds. These results demonstrate that a self-constructed code world model can be more practical than direct VLM play in settings requiring repeated deployment.

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的 arXiv abs 页快照（web_reader 原样提取），「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。
