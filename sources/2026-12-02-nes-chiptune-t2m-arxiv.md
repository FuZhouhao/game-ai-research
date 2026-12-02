# 源文归档｜NES 芯片音乐的文本到音乐模型对比（arXiv 2611.38394）

- **标题**：Text-to-Music Models for Chiptune Video Game Music Generation
- **原始 URL**：https://arxiv.org/abs/2611.38394
- **抓取日期**：2026-12-02（论文 v1 提交 2026-11-28 00:39:22 UTC，45 KB）
- **类型**：学术论文摘要页（cs.SD / cs.LG，arXiv abs 页逐字存档）
- **作者**：Igor Mattos dos Santos Varejão, Felipe Ferreira Marra, João Carlos Santana Silveira, Lucas Nascimento Ferreira
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点

- 选 NES 作为「标准化游戏音乐空间」（全部曲目只由四个合成器构成），把游戏音乐生成问题收窄成可控基准——这种「收窄动作空间再评测」的思路对本团队做 2D 像素游戏音频实验直接可抄。
- 三种表示（音频/MIDI/NES 机器码 NLM）+ 同构 transformer 三模型对比，结论：符号表示（MIDI/NLM）优于音频 token，神经网络编解码器（EnCodec/DAC）重构 chiptune 反而不如通用音乐。
- 对 CPU-only 团队的启示：走符号/序列表示（MIDI 路线）而非神经音频编码，是更匹配的工程路线。

## 原文全文存档

> 以下为 2026-12-02 抓取的 arXiv abs 页元数据与摘要全文存档，保留原文措辞；版权归原发布方（arXiv / 作者），仅供团队内部研究借鉴，完整论文以上方 URL 为准。

[2611.38394] Text-to-Music Models for Chiptune Video Game Music Generation

- Authors: Igor Mattos dos Santos Varejão, Felipe Ferreira Marra, João Carlos Santana Silveira, Lucas Nascimento Ferreira
- Comments: Project page: https://ivarejao.github.io/nes-music-gen/
- Subjects: Sound (cs.SD) ; Machine Learning (cs.LG)
- 提交历史：[v1] Sat, 28 Nov 2026 00:39:22 UTC (45 KB)

> Abstract: Modern text-to-music (T2M) models can generate music across different genres, but few have been explored for video game music. In this paper, we investigate autoregressive T2M models for Nintendo Entertainment System (NES) music, as the NES provides a standardized video game music space where all pieces are composed for four synthesizers. NES music is accessible in multiple representations: audio signal, MIDI, and synth machine code (NLM). Thus, we propose three transformer models with a shared architecture: an audio model and two symbolic models for MIDI and NLM. To support our audio model, we first evaluate EnCodec and DAC as neural audio codecs for NES music. While DAC outperforms EnCodec, both codecs perform worse on NES music than on general non-chiptune music (MTG-Jamendo). Using DAC as the neural codec for the audio model, we compare our three models against a MusicGen baseline. Results show that all of them outperform the baseline, and that the symbolic models outperform the audio-based one, even when it is pre-trained on MTG-Jamendo, suggesting that state-of-the-art neural codecs struggle to reconstruct chiptune video game music.

## 存档说明

本文为团队研究存档：上方「原文全文存档」为抓取时点的 arXiv abs 页快照，「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。项目页 https://ivarejao.github.io/nes-music-gen/ 探测返回 200（2026-12-02），页面内容「未及抓取（未展开读取）」。

- **关联条目**：daily/2026-12-02.md 条目 22
