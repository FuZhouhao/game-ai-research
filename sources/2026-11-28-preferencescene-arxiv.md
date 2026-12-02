# 源文归档｜PreferenceScene：从多轮反馈学习隐藏偏好的个性化室内场景合成（arXiv 2611.32099）

- **原始 URL**：https://arxiv.org/abs/2611.32099
- **抓取日期**：2026-11-28（论文 v1 提交 2026-11-24）
- **类型**：学术论文摘要页（cs.CV / cs.AI / cs.GR，经 arXiv export API 抓取）
- **作者**：Seongrae Noh, RyunHa Lee, HyeongYeop Kang
- **关联条目**：daily/2026-11-28.md 条目 6；详尽版 daily/details/2026-11-28-art-pixel-3d-pipeline.md
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 问题设定贴近真实用户："the room that a particular person wants rarely comes across fully in words: many preferences surface only when the person sees a concrete room and can point to what they like and dislike in it"——隐藏偏好的多轮个性化场景合成，用户只看渲染图、给简短自由反馈 + 满意度分。
- 核心难点定义清晰："bring the whole room toward the user's preferences from feedback that comments on only part of it at a time"，且偏好不只关于单个物体，还包括 "the look and atmosphere that surfaces, lighting, textiles, furniture and their arrangement create together"。
- 机制：LLM 对房间**每个设计属性**维护显式偏好估计，每轮推断反馈背后的品味并修订整体估计——包括反馈未提及的部分；场景实例化模块把每个估计值建为房间的独立部分，使各部分可分别跟随偏好。
- 基准：320 实例、十种房型的测试集，模拟用户 + 基于渲染的评估器。
- 战绩："matches the hidden preferences better than five published text-to-scene baselines adapted to the same interaction, and its match rises with every turn"；甚至当基线直接拿到偏好时仍被超越；VLM 评其场景最真实、最有功能性。
- 项目页：https://seongraenoh.github.io/preferencescene/（据论文页面信息）。

## 原文全文存档

> 以下为 2026-11-28 经 arXiv export API（curl 直抓 Atom 源）提取的论文元数据与摘要全文存档，尽量保留原文措辞；版权仍归原发布方，仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2611.32099] PreferenceScene: Personalized Indoor Scene Synthesis from Feedback

- 提交时间：2026-11-24T07:19Z（v1）
- 分类：cs.CV, cs.AI, cs.GR
- 项目页：https://seongraenoh.github.io/preferencescene/

> Abstract: Text-to-scene methods turn a short instruction into a furnished 3D room, but the room that a particular person wants rarely comes across fully in words: many preferences surface only when the person sees a concrete room and can point to what they like and dislike in it. We therefore study personalized indoor scene synthesis under hidden user preferences: over several turns, a system shows a 3D scene, and the user, who sees only rendered images of the scene, replies with brief free-form feedback and a satisfaction score. The system must therefore bring the whole room toward the user's preferences from feedback that comments on only part of it at a time. It must also be able to change every part of the room, because a preference concerns not only single objects but the look and atmosphere that surfaces, lighting, textiles, furniture and their arrangement create together. We present PreferenceScene, in which a large language model keeps an explicit estimate of the user's preferences for every design attribute of the room and, after each turn, infers the taste behind the feedback and revises the whole estimate, including the parts that the feedback does not mention. A scene instantiation module builds every estimated value as its own part of the room, so that each of these parts can follow the user's preferences. We evaluate on the test set of a benchmark with 320 instances in ten room types, with a simulated user and a render-based evaluator. PreferenceScene matches the hidden preferences better than five published text-to-scene baselines adapted to the same interaction, and its match rises with every turn. It even surpasses them when they are given the preferences directly, and a vision-language model rates its scenes as the most realistic and functional.

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的元数据与摘要快照（arXiv export API 提取，非逐字节 HTML），「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。
