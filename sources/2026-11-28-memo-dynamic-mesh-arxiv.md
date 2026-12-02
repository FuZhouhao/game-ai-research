# 源文归档｜MEMO：多相机动态场景逐帧网格重建与 Blender-Moments 基准（arXiv 2611.34939）

- **原始 URL**：https://arxiv.org/abs/2611.34939
- **抓取日期**：2026-11-28（论文 v1 提交 2026-11-25）
- **类型**：学术论文摘要页（cs.CV / cs.GR，经 arXiv export API 抓取）
- **作者**：Roy Or-El, Jeong Joon Park, Ira Kemelmacher-Shlizerman
- **关联条目**：daily/2026-11-28.md 条目 5；详尽版 daily/details/2026-11-28-art-pixel-3d-pipeline.md
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 任务定位：从多相机同步拍摄的**完整动态场景**逐帧提取网格。现有动态 Gaussian splatting "either model appearance alone or target isolated objects segmented by foreground masks"，且取网格全靠 TSDF fusion 或 Poisson reconstruction，"whose fixed grids limit the detail they can capture"。
- 核心机制：受高斯过程启发的 per-Gaussian 运动模型——"represents each Gaussian's position and rotation over time as a combination of temporal Gaussian kernels"；每个高斯全程保持有效表面元素并携带动态几何的隐式表示，"so a mesh can be derived at any time"。
- 针对真实采集常见但该领域通常忽视的**大而快的运动**：track-based 初始化方案，"fits each Gaussian's initial trajectory to point tracks in closed form"（闭式解）。
- 发布新基准 **Blender-Moments**：nine animated scenes with ground-truth meshes at every frame——动态场景逐帧 GT 网格基准此前稀缺，这个基准对 4D/资产管线评测有复用价值。
- 结果："reconstructs the most accurate geometry among state-of-the-art methods, and remains competitive in novel-view synthesis and training time"——几何精度 SOTA，新视角合成与训练时间不掉队。
- 项目页：https://memo-4d.github.io

## 原文全文存档

> 以下为 2026-11-28 经 arXiv export API（curl 直抓 Atom 源）提取的论文元数据与摘要全文存档，尽量保留原文措辞；版权仍归原发布方，仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2611.34939] A Mesh for Every Moment

- 提交时间：2026-11-25T18:59Z（v1）
- 分类：cs.CV, cs.GR
- 项目页：https://memo-4d.github.io

> Abstract: We present MEMO (a Mesh for Every MOment), a method that reconstructs the geometry of complete dynamic scenes, captured by multiple synchronized cameras, and extracts a mesh at every frame. Existing dynamic Gaussian splatting methods either model appearance alone or target isolated objects segmented by foreground masks, and all of them recover meshes by TSDF fusion or Poisson reconstruction, whose fixed grids limit the detail they can capture. At the core of MEMO is a per-Gaussian motion model inspired by Gaussian processes, which represents each Gaussian's position and rotation over time as a combination of temporal Gaussian kernels. The model keeps every Gaussian a valid surface element throughout the sequence and carries an implicit representation of the dynamic geometry, so a mesh can be derived at any time from a field defined by the Gaussians. Although common in real captures, large and fast motion poses a challenge that dynamic Gaussian splatting methods usually overlook. To account for it, we design a track-based initialization scheme that fits each Gaussian's initial trajectory to point tracks in closed form. We evaluate MEMO on Blender-Moments, a new benchmark of nine animated scenes with ground-truth meshes at every frame, and on two real-world datasets. MEMO reconstructs the most accurate geometry among state-of-the-art methods, and remains competitive in novel-view synthesis and training time. Project page: https://memo-4d.github.io

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的元数据与摘要快照（arXiv export API 提取，非逐字节 HTML），「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。
