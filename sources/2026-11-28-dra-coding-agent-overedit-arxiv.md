# 源文归档｜DRA：编码智能体补丁「不必要编辑」的度量与归因（arXiv 2611.34875）

- **原始 URL**：https://arxiv.org/abs/2611.34875
- **抓取日期**：2026-11-28（论文 v1 提交 2026-11-25）
- **类型**：学术论文摘要页（cs.SE / cs.AI，经 arXiv export API 抓取）
- **作者**：Aakash Goel, Benjamin Steenhoek, Yu Hu
- **关联条目**：daily/2026-11-28.md 条目 17；详尽版 daily/details/2026-11-28-testing-evidence-arxiv.md
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 方法可复用：Delta Residue Attribution（DRA）"replays agent trajectories, traces every block (unit) of the final patch to the step that wrote it, reverts each unit, and reruns the task tests to decide whether the unit is needed"——给「编辑是否必要」一个可执行的因果判定。
- 规模：7,660 条已解决的 GitHub Copilot CLI 轨迹、18 个前沿模型（SWE-bench Verified 6,728 + DeepSWE 932），并用同一方法给开发者补丁打分对照。
- 反直觉发现："agents' code is on average at least as necessary as developers'"——NP_code 0.887 vs 0.864（SWE-bench Verified，18 模型中 11 个留下的不必要代码比开发者还少）、0.797 vs 0.785（DeepSWE）；"patch 大 = 过度编辑"的直觉不成立。
- 残留问题仍在：平均 11% 的代码 unit 仍不必要，且其中 89% 改变行为；debug 步骤几乎不产生不必要代码；必要性与 resolve rate 在 SWE-bench Verified 上无关、在 DeepSWE 上负相关（Spearman -0.59, p = 0.01）。
- 可落地结论：用 agent 可见测试做 DRA 剪枝——"removes the majority of unneeded code but also some needed code (67% recall, 46% precision), and 89% of pruned patches still resolve the task"；让 agent 自审 diff 更精准但更弱（36% recall, 66% precision）。
- 对自建评测体系的建议直接可抄："benchmarks report code necessity next to resolve rate"、把过度编辑交给 "model training and harness-level pruning"。

## 原文全文存档

> 以下为 2026-11-28 经 arXiv export API（curl 直抓 Atom 源）提取的论文元数据与摘要全文存档，尽量保留原文措辞（含原始记号）；版权仍归原发布方，仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2611.34875] How Much Do Coding Agents Over-Edit, and Why? An Empirical Study of Unneeded Edits in Repository-Level Agent Patches

- 提交时间：2026-11-25T18:37Z（v1）
- 分类：cs.SE, cs.AI

> Abstract: Agent patches are larger than developers', which is widely read as over-editing. But patch size does not say whether the extra edits are needed, what they are, or where they come from. We introduce Delta Residue Attribution (DRA), which replays agent trajectories, traces every block (unit) of the final patch to the step that wrote it, reverts each unit, and reruns the task tests to decide whether the unit is needed. We apply DRA to 7,660 resolved GitHub Copilot CLI trajectories from 18 frontier models on SWE-bench Verified (6,728) and DeepSWE (932), and grade developer patches using the same method. Agent patches do change more lines than developers'; on SWE-bench Verified the majority of extra edits add tests (61%) and documentation (13%) while on DeepSWE, most extra edits are code (58%). On both benchmarks, agents' code is on average at least as necessary as developers' (mean $NP_{code}$ 0.887 vs. 0.864 on SWE-bench Verified, where 11 of 18 models leave less unneeded code than developers, and 0.797 vs. 0.785 on DeepSWE). On average, 11% of an agent patch's code units on SWE-bench Verified are still unneeded, and 89% of those change behavior. Debug steps write almost none of the unneeded code. Code necessity differs substantially by model; it is unrelated to resolve rate on SWE-bench Verified and negatively correlated with it on DeepSWE (Spearman -0.59, p = 0.01). On SWE-bench Verified, pruning with DRA using only the tests the agent can see (its own tests and the repository's) removes the majority of unneeded code but also some needed code (67% recall, 46% precision), and 89% of pruned patches still resolve the task; asking the agent to audit its own diff is more precise but less effective (36% recall, 66% precision). We recommend that benchmarks report code necessity next to resolve rate and that over-editing be addressed through model training and harness-level pruning.

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的元数据与摘要快照（arXiv export API 提取，非逐字节 HTML），「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。
