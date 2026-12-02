# 源文归档｜ReMeDi：金属/介质双假设重参数化的单图 PBR 材质估计（arXiv 2611.34284）

- **原始 URL**：https://arxiv.org/abs/2611.34284
- **抓取日期**：2026-11-28（论文 v1 提交 2026-11-25）
- **类型**：学术论文摘要页（cs.CV / cs.GR，经 arXiv export API 抓取）
- **作者**：Fan Fei, Xin Huang, Yixin Zhu, Jiawei Lu, Xin Yang, Jinglin Liang, Ruining Tang, Yifei Feng, Boxin Shi, Chunchao Guo
- **关联条目**：daily/2026-11-28.md 条目 4；详尽版 daily/details/2026-11-28-art-pixel-3d-pipeline.md
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 提出 "intended metalness"（意图金属度）概念：任何决定 albedo 的图输出都隐含一个金属度决策——"producing any map that determines albedo involves a decision on metalness"；意图金属度不匹配时 "yields physically implausible or misinterpreted materials"。这是生成式材质管线里普遍存在但少被点名的隐性坑。
- 现有 metallic-roughness 工作流 "makes metalness explicit and thus encourages base color to match it, but does not enforce this match, especially for automated methods directly predicting each map"——自动逐图预测恰好是最容易失配的场景。
- 方法第一件：把 base color 重参数化为两个变体的 metalness 加权混合，分别在全金属（all-metal）与全介质（all-dielectric）假设下估计。
- 方法第二件：两套独立网络各锁定一种假设——"available supervision cannot teach a single network both hypotheses at every pixel"，单网络双假设训不好，分而治之反而每张材质图都更准。
- 效果："outperforms state-of-the-art methods in both material accuracy and relighting fidelity"——材质精度与重光照保真双超 SOTA，可直接服务重光照、材质编辑与 3D 内容创作。
- 项目页：https://costrice.github.io/remedi/（据论文页面信息）。

## 原文全文存档

> 以下为 2026-11-28 经 arXiv export API（curl 直抓 Atom 源）提取的论文元数据与摘要全文存档，尽量保留原文措辞；版权仍归原发布方，仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2611.34284] ReMeDi: Single-Image PBR Material Estimation via Reparameterization between Metal and Dielectric Hypotheses

- 提交时间：2026-11-25T12:37Z（v1）
- 分类：cs.CV, cs.GR
- Comments: 27 pages, 16 figures
- 项目页：https://costrice.github.io/remedi/

> Abstract: Physically based rendering (PBR) material estimation facilitates relighting, material editing, and 3D content creation. As the reflectance of a surface heavily depends on whether it is a metal or a dielectric, producing any map that determines albedo involves a decision on metalness, which we call the "intended metalness" of the map. Rendering maps with mismatched intended metalness yields physically implausible or misinterpreted materials. The metallic--roughness workflow makes metalness explicit and thus encourages base color to match it, but does not enforce this match, especially for automated methods directly predicting each map. Therefore, we propose ReMeDi, which enforces the match through two components. First, we reparameterize base color as a metalness-weighted blend of its two variants, estimated under the all-metal and all-dielectric hypothesis, respectively. Second, as available supervision cannot teach a single network both hypotheses at every pixel, we restrict each of two separate networks to one hypothesis, so that each variant is ensured to follow its hypothesis. Besides enforcing the match, this also improves each estimated material map. Experiments show that ReMeDi outperforms state-of-the-art methods in both material accuracy and relighting fidelity.

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的元数据与摘要快照（arXiv export API 提取，非逐字节 HTML），「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。
