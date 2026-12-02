# 源文归档｜Alpha-Kitten：联盟自博弈在随机不完全信息卡牌游戏上击败开源 LLM（arXiv 2611.40291）

- **标题**：Alpha-Kitten: League Self-Play Beats Open-Source LLMs at a Stochastic Imperfect-Information Card Game
- **原始 URL**：https://arxiv.org/abs/2611.40291
- **抓取日期**：2026-12-02（论文 v1 提交 2026-11-30 02:34:49 UTC，2,037 KB）
- **类型**：学术论文摘要页 + 代码仓库 README（cs.AI / cs.GT / cs.LG / cs.MA，arXiv abs 页逐字存档）
- **作者**：Karthik Ragunath Ananda Kumar（独立作者）
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 全流程单人可复现的 RL 管线范本：Phase 1 五种算法专家（PPO/GRPO/DPO/SAC/DREAM）→ Phase 2 蒸馏进 6 专家 MoE 再联盟自博弈；代码 + checkpoint 全公开，是「小算力做游戏 RL」的直接参考实现。
- 反直觉结论三条：①固定外部对手训练的配方「最难被外部对手打败」但在 20 agent 季后赛里平均只排 17.7；②五算法+规则 bot 蒸馏出的学生弱于其最好老师，单算法 6 checkpoint 蒸馏反而更强；③「谁是最好 agent」取决于计胜方式（50 agent 循环赛中第一名按胜局数计、第八名按击败对手数计，top-20 抽出的三元组 15% 出现互克循环）——直接适用于本团队做 agent 对战评估时的排名协议设计。
- 开源 30B 级 LLM（Qwen3-30B-A3B、Gemma-4-31B）在完全相同观测下被训练 agent 8.5:1 / 6.5:1 碾压，且 LLM 有 74-84% 能赢规则 bot——「LLM 会玩但玩不精」的量化证据。

## 原文全文存档（arXiv abs 页）

> 以下为 2026-12-02 抓取的 arXiv abs 页元数据与摘要全文存档，保留原文措辞；版权归原发布方（arXiv / 作者），仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2611.40291] Alpha-Kitten: League Self-Play Beats Open-Source LLMs at a Stochastic Imperfect-Information Card Game

- Authors: Karthik Ragunath Ananda Kumar
- Comments: 27 pages, 9 figures, 13 tables, 23 references. Code: https://github.com/Karthik-Ragunath/alpha-kitten ; Checkpoints: https://huggingface.co/KarthikRagunathAnandaKumar/alpha-kitten
- Subjects: Artificial Intelligence (cs.AI) ; Computer Science and Game Theory (cs.GT); Machine Learning (cs.LG); Multiagent Systems (cs.MA)
- 提交历史：[v1] Mon, 30 Nov 2026 02:34:49 UTC (2,037 KB)

> Abstract: We train league self-play agents for Exploding Kittens, a two-player card game with hidden information, 186 discrete actions and a $\pm1$ reward only at the end of each game. Ten training runs cover five recipes, and we evaluate the agents over 1.33 million games. Two open-weight LLMs that see exactly what the agents see lose 8.5:1 (Qwen3-30B-A3B) and 6.5:1 (Gemma-4-31B). We then study three parts of the recipe. Keeping fixed outside opponents in training makes a recipe the hardest to beat for every outside opponent we tested, but its agents average 17.7th of 20 in a playoff against the other trained agents. Distilling five different algorithms and a rule-based bot into a six-expert mixture gives a student weaker than its best teacher, and after self-play, agents distilled from six checkpoints of one algorithm beat those distilled from the varied teachers. The mixture-of-experts gate picks different experts in different game phases, but using one expert instead of two changes only 1.3-2.7% of moves. Finally, the best agent depends on how wins are counted: in a 50-agent round robin, one agent is first by games won but eighth by opponents beaten, and in 15% of the trios drawn from the top 20, the three agents beat each other in a circle.

## 原文全文存档（GitHub README 节选）

> 以下为 2026-12-02 抓取的仓库 README 开头部分逐字存档（截取至 Phase-2 配方表格，后文有实验细节与复现说明，未全录）；仓库地址 https://github.com/Karthik-Ragunath/alpha-kitten 。

# Alpha-Kitten: League Self-Play for Exploding Kittens

This repo trains reinforcement-learning agents to play the two-player base game
of **Exploding Kittens**: hidden hands, a shuffled deck, 186 discrete actions,
and a reward of ±1 only at the end of the game. It has two phases:

1. **Phase 1:** train five specialist agents separately (PPO, GRPO, DPO, SAC, DREAM).
2. **Phase 2:** build a mixture-of-experts "super-agent", copy the specialists
   into it (distillation), then train it by league self-play with GRPO or PPO.

The full write-up is in [`paper/alpha_kitten.pdf`](paper/alpha_kitten.pdf).
[`paper/alpha_kitten.md`](paper/alpha_kitten.md) is a Markdown copy of the
same paper.

The trained checkpoints are on Hugging Face:
[huggingface.co/KarthikRagunathAnandaKumar/alpha-kitten](https://huggingface.co/KarthikRagunathAnandaKumar/alpha-kitten).

---

## Results

All numbers come from the paper. The evaluation played 1,326,300 games in
total.

### Trained agents vs. LLMs

Both LLMs get exactly the same information as the agents (the observation
written out as text, plus the list of legal moves). Each LLM played 4,400 games.

| | Qwen3-30B-A3B (MoE, 3B active) | Gemma-4-31B (dense, FP8) |
|---|---:|---:|
| LLM's score vs. the 20 best trained agents | 10.5% | 13.3% |
| Trained agents win by | **8.5 : 1** | **6.5 : 1** |
| LLM vs. `rule_based` | 74.0% | 84.0% |
| LLM vs. `random` | 50.0% | 66.0% |
| Replies that could not be read as a move | 0.0% | 0.0% |

The trained agents also use **Attack stacking** (playing Attack while already
owing turns, which passes the whole debt on) in 31.9% of their attacks.
Qwen3-30B does it in 0.6%, less often than random play (6.8%), and
Gemma-4-31B in 3.7%.

### Phase-1 specialists (win rate vs. `random`)

| PPO | GRPO | SAC | DREAM | DPO |
|---:|---:|---:|---:|---:|
| **84.1%** | 82.4% | 77.8% | 73.6% | 63.0% |

### Phase-2 recipes

Five recipes, each trained twice (once with GRPO, once with PPO), for ten runs
of 1.25M games each:

| Recipe | Teachers (distillation) | League pool | What is different |
|---|---|---|---|
| `A` | 5 specialists + rule-based bot | 30 fixed opponents | baseline |
| `A-plus` | same as `A` | 30 fixed opponents | at least 40% of games vs. fixed opponents (`--min-fixed-fraction 0.40`) |
| `B-grpo` | 6 GRPO checkpoints | 26 fixed, GRPO only | single algorithm |
| `B-ppo` | 6 PPO checkpoints | 26 fixed, PPO only | single algorithm |
| `D` | none (random weights) | 1 fixed (`random`) | no distillation |

> （README 后续章节——季后赛排名、MoE 门控分析、复现命令等——未全录，见仓库原文。）

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的 arXiv abs 页与 GitHub README 快照，「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。训练超参、MoE 结构细节「未及抓取（正文 PDF 未下载，README 未全录）」。

- **关联条目**：daily/2026-12-02.md 条目 25
