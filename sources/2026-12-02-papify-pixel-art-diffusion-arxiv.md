# 源文归档｜PAPify：免训练约束让通用扩散模型产出合规像素画（arXiv 2611.40102）

- **标题**：Image Diffusion Models Are Training-Free Pixel Art Generators If Constrained
- **原始 URL**：https://arxiv.org/abs/2611.40102
- **抓取日期**：2026-12-02（论文 v1 提交 2026-11-29 22:07:24 UTC，11,859 KB）
- **类型**：学术论文摘要页（cs.CV，arXiv abs 页逐字存档，CC BY 4.0）
- **作者**：Arthus de Senneville, Adhemar de Senneville
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 「通用扩散模型 + 推理期约束」路线的正名：通用模型在提示跟随上本就强于窄数据集特调模型，缺的只是网格对齐、网格尺寸、调色板三项硬约束；PAPify 不训练任何权重，在去噪过程中把中间图像预测投影到固定网格 + 固定调色板，让模型自己适应约束。
- 对本团队「云端扩散出图 + 本地清理像素化」路线是直接升级项：把网格/调色板投影从「事后清理」挪进「去噪循环内」，有望减少 Aseprite 侧手工重绘量；方法自称简单、快、计算高效，落地成本在推理算力而非训练，契合 CPU-only CI 的分工（重活留在云端扩散，本地只做投影后处理与校验）。
- SOTA 声明的对标对象是此前专门 pixelization/生成方法——落地前需复核其评测集与指标口径（正文未下载）。

## 原文全文存档

> 以下为 2026-12-02 抓取的 arXiv abs 页元数据与摘要全文存档，保留原文措辞；版权归原发布方（arXiv / 作者，CC BY 4.0），仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2611.40102] Image Diffusion Models Are Training-Free Pixel Art Generators If Constrained

- Authors: Arthus de Senneville, Adhemar de Senneville
- Subjects: Computer Vision and Pattern Recognition (cs.CV)
- License: CC BY 4.0
- 提交历史：[v1] Sun, 29 Nov 2026 22:07:24 UTC (11,859 KB)

> Abstract: Pixel art uses a coarse grid and a limited color palette to depict recognizable objects with very few pixels. It remains widely used in video games, digital icons, embroidery, and bead mosaics. General-purpose diffusion models are, on the surface, good pixel art generators. They can reproduce pixel art conventions such as crisp outlines, simplified shading, and dithering. Also, unlike specialized models trained on narrow pixel art datasets, they can follow a wide range of prompt instructions. However, upon closer inspection, the generated pixel art fails to meet the basic requirements for grid alignment, grid size, and color palette that downstream applications depend on. In this work, we propose PAPify, a training-free method that constrains a diffusion model at inference time to meet these requirements. PAPify projects intermediate image predictions onto a fixed grid and palette during denoising, allowing the model to adapt the image to those constraints. Despite being simple, fast, and computationally efficient, PAPify achieves state-of-the-art performance compared with previous specialized pixelization and generation methods.

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的 arXiv abs 页快照，「借鉴要点」为本团队提炼；版权归原发布方（CC BY 4.0），仅供团队内部研究借鉴。abs 页无 comments 字段、无代码链接，是否开源「未及抓取（正文 PDF/HTML 未下载）」；投影算法细节、网格/调色板指定方式与定量指标「未及抓取（正文未下载）」。

- **关联条目**：daily/2026-12-02.md 条目 29
