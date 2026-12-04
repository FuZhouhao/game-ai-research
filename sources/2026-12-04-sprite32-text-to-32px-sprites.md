# 源文归档｜sprite32：从零训练的文本→32×32 透明像素精灵扩散模型（开源权重 Apache-2.0）

## 元信息

- **原始URL**：https://github.com/danemarguglio/sprite32
- **README 原文**：https://raw.githubusercontent.com/danemarguglio/sprite32/HEAD/README.md
- **在线试用**：https://sprite32.com
- **抓取日期**：2026-12-04（curl 直取 raw README 逐字；页面框架、图片未存）
- **GitHub API 元数据**（2026-12-04 核查）：创建于 2026-11-16T00:51:42Z，最后 push 2026-11-28T12:37:46Z，stars 5，Python，Apache-2.0，topics 空
- **发布活动**：HN "Show HN" 2026-12-03T14:16 UTC（id 50746026，hn.algolia.com API 核查）
- **权重**：Hugging Face `danemarguglio/sprite32`（1.1 文件夹 0.6 GB；首次运行另拉 Qwen3-4B 约 8 GB + CLIP B/32；1.0 fast 全套约 2.3 GB）
- **License**：Apache-2.0（代码与权重；训练图集保留各自许可，不随仓库分发，NOTICE.md 说明）
- **类型**：开源模型权重 + 训练/采样代码 / 美术管线（文本→32×32 RGBA 精灵）
- **关联条目**：daily/2026-12-04.md 条目 16；详尽版 daily/details/2026-12-04-academic-art-audio.md
- **窗口口径**：仓库本体创建于 2026-11-16（窗外）；以窗口内的发布活动为锚——2026-12-03T14:16Z HN Show HN（北京时间 22:16，窗内），故收录并明注
- **收录边界**：只做 32×32 分辨率；1.1 仅在 Linux+GPU（RTX 5090/3080）实测过，CPU 实测数据只有 1.0（4.0 s/张 @16 核）与 1.0 fast（0.70 s/张、峰值 2.6 GiB）；1.1 的 57.5% 训练图来自 1.0 人工图、11.5% 曝光来自 AI 生成数据集 Angais/pixel-art-atlas-1.4m（卡面声明 CC0 但注明生成模型许可条款仍适用）——商用前需自查数据链
- **存档目的**：防 link rot；README 全文逐字存档，供「无美术小团队用开源扩散模型批量产 32px 图标/精灵」与「CPU-only CI 能否跑小扩散模型」的方法参考

## 借鉴要点

1. 从零训练而非微调大模型：160M 参数 UNet 直接在像素上工作，1.1 版 600k 步 / 单张 RTX 5090 约 26 小时——给了一个"小团队也能复现训练管线"的完整样板（hf_train/hf_sample/hf_eval + EDM 数学 + FID 基准全部开源）。
2. CPU-only CI 视角的关键数字：**1.0 fast 12 步、单张 16 核 CPU 0.70 s、峰值显存/内存 2.6 GiB、下载 2.3 GB**——本团队无 GPU runner 理论上能批量出图标小样；但 1.1（当前最好）只验证过 GPU 路径。
3. 文本写入能力是差异化点：把要写的字符串逐字符喂入 + 冻结 Qwen3-4B 文本编码器，招牌/告示牌文本 74% 逐字正确（1.0 为 41%）；负面代价是 FID 略差于 1.0（8.15 vs 6.83）——"可控性换保真度"的取舍有实测数字。
4. `scripts/consistent.py` 的"同噪声共享早期去噪步骤"做法：一套道具（剑/盾/钥匙）或一组告示牌从同一 noise 起步、形状与配色在早期步骤共享、后期分离，自动从 24 个 seed 里挑最像且文字正确的一组——解决"同一套素材风格不一致"的老问题，思路可直接搬到其他扩散管线。
5. 训练数据治理做得细：SOURCES.md 逐源列许可、attribution.tsv.gz 逐图归属、NOTICE.md 单独覆盖 share-alike/GPL 源与 AI 生成集、DATASHEET.md 写构造方法；1.1 里 AI 生成图占曝光 11.5% 且明确加权降权——对团队"AI 素材进正式管线的合规边界"是可对照的模板。
6. 团队落地路径：只值得试 1.0 fast（CPU 可跑）；1.1 需 GPU，先 sprite32.com 网页小样验证质量再决定；产出透明版是 `*.rgba.png`，prompt 按 "pixel art …" 风格词写效果更稳。

## 原文全文存档（逐字）

> 以下为 2026-12-04 curl 直取 raw README 逐字内容；页面框架（徽章、图片渲染）未存档。

# sprite32

Text in, 32x32 RGBA sprite out: pixel art, icons, emoji and short bits of text.

Try it online at [sprite32.com](https://sprite32.com).

![48 sprites drawn by sprite32 1.1](release/samples-1.1.png)

These are picked by hand from 16 seeds per prompt. The prompts and seeds are in
[release/samples-1.1.md](release/samples-1.1.md).

It is a diffusion model trained from scratch. The image side is a UNet that works directly on pixels
(160M parameters in 1.1, 143M in 1.0). Training 1.1 was 600k steps on one RTX 5090, about 26 hours; 1.0 was
500k steps, about 20 hours.

There are three versions:

| | sprite32 1.1 | sprite32 1.0 | sprite32 1.0 fast |
|---|---:|---:|---:|
| Text encoder | Qwen3-4B, frozen | Qwen3-4B, frozen | Qwen3-0.6B, fine-tuned to stand in for it |
| UNet passes per image | 70 | 70 | 12 |
| One sprite on an RTX 5090 | 1.0 s | 0.88 s | 0.16 s |
| One sprite on a 16-core CPU | not measured | 4.0 s | 0.70 s |
| Peak GPU memory | about as 1.0 | 9.1 GiB | 2.6 GiB |
| Download, text encoders included | about 8.8 GB | about 8.7 GB | about 2.3 GB |
| Training images | 2.6M, 1.39M of them AI-generated | 654k, none AI-generated | distilled from 1.0 |

**1.1** is the current model. It is 1.0's UNet with the string to write also given character by character,
the text encoder's layers averaged, and a larger training set. It spells held-out strings right 74% of the
time where 1.0 manages 41%, follows counts and positions, and puts fewer unwanted letters on signs. More than
half of its training images are AI-generated sprites from a public dataset, weighted down to 11.5% of what
the model was shown; 1.0 was trained without any. Its FID against the held-out set is worse than 1.0's
(see [Numbers](#numbers)).

**1.0 fast** is 1.0's UNet, trained a little further so that it gives the guided result in one pass instead
of two, and it gets by on 12 steps instead of 35. It is the quickest and the smallest download. There is no
fast version of 1.1.

## Run it

```sh
git clone https://github.com/danemarguglio/sprite32
cd sprite32
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
hf download danemarguglio/sprite32 --include "sprite32-1.1/*" --local-dir weights
python hf_sample.py weights/sprite32-1.1 --n 8 --seed 1 --out sword.png \
    --prompts "pixel art green sword sprite with a brown handle"
python hf_sample.py weights/sprite32-1.1 --n 8 --seed 1 --out shop.png \
    --prompts 'a wooden sign that says "SHOP"'
```

The weights are on [Hugging Face](https://huggingface.co/danemarguglio/sprite32). The folder of 1.1 is 0.6 GB;
its first run also fetches Qwen3-4B (about 8 GB) and the CLIP B/32 text model. Put a string that should be
written in double quotes.

For 1.0, download `sprite32-1.0/*` instead. For the fast version, download `sprite32-1.0-fast/*` (1.8 GB,
about 2.3 GB with CLIP) and add `--steps 12`. 1.0 runs on an Apple-silicon Mac too; the fast one has only been
tried on Linux, on a GPU and on the CPU. 1.1 has only been run
on Linux with a GPU (RTX 5090 and RTX 3080).

It writes `sword.png`, a grid of the sprites over white, and `sword.rgba.png`, the same grid with
transparency. The training captions say what the thing is and name a style ("pixel art", "flat emoji", "3D
icon", "line icon"), so write prompts that way.

`scripts/sprite_web.py` serves a small page for generating from a phone.

### Sprites that match

Two prompts that differ in one word give two different sprites, outline and all. `scripts/consistent.py`
draws a set from one template so that only the filled-in part changes:

```sh
python scripts/consistent.py weights/sprite32-1.1 --tries 24 \
    --template "yellow warning triangle with a black {}" --word SPRITE32 --out word/
```

![SPRITE32 on eight matching warning signs](release/sprite32_word.png)

All sprites of a set start from the same noise and share one image through the early, noisy steps, where the
shape and colours are decided; they separate for the late steps, where the letter appears. The script does
that for several seeds (24 here) and keeps the set that is most alike among those whose letters read right. `--items sword
shield key` fills the template with words instead of letters; that works less well, because items differ
in more than a small patch.

`scripts/consistent_web.py weights/sprite32-1.1` serves a page for the same thing: template
and word in, the picked set and every other seed it tried out.

## Numbers

10,000 samples per model, scored against 5,000 held-out images. One run each. 1.1 against 1.0, both with the
benchmark's sampler for FID (Heun, 20 steps):

| | 1.1 | 1.0 |
|---|---:|---:|
| FID, long captions | 8.15 | 6.83 |
| FID, short captions | 8.56 | 7.47 |
| Held-out strings spelled exactly right | 74% | 41% |
| ...in at least one of the seeds | 100% | 85% |
| Sprites that match the prompt (413 prompts, 16 seeds, judged by a vision model) | 0.899 | 0.793 |
| ...prompts with a count | 0.912 | 0.509 |
| ...two objects and a relation | 0.940 | 0.680 |
| ...one to three words, no style | 0.967 | 0.898 |
| Sprites with writing nobody asked for | 2.2% | 9.9% |
| Samples that copy their training caption's image | 1.15% | 2.1% |

The held-out set has nothing from the sources added in 1.1, and its captions are in 1.0's style; with the
captions edited the way 1.1's training captions were, 1.1 scores 7.00 / 7.55. 1.1 ignores one-token prompts
like "sword", so the released folder turns those into "a sword" before encoding; without that fix the one- to
three-word prompts score 0.438 and all prompts 0.853. The hit rates were measured on another EMA of the same
runs (0.99998) than the one that is released (0.9999).

1.0 against 1.0 fast, each with its own sampler:

| | 1.0 | 1.0 fast |
|---|---:|---:|
| FID, long captions | 6.61 | 6.88 |
| FID, short captions | 7.31 | 7.52 |
| Held-out strings spelled exactly right | 41% | 40% |
| Samples that copy their training caption's image | 2.1% | 1.4% |

A perfect model would score an FID of about 6.5 against a reference this small. A misspelled string is
usually one character off.

![the same 48 prompts from sprite32 1.0 fast](release/samples_fast.png)

The same prompts from the fast model, again picked from 16 seeds. It never got HELP right, so that square
says YES. It also had fewer good seeds to pick from for the wizard, the robot, the fox, the rain cloud and
the lava tile.

All three are 32x32 only. The rest is in [release/MODEL_CARD.md](release/MODEL_CARD.md).

## Data

**1.0:** 660,585 images from 270 sources. 60,000 are short strings rendered by a script in this repo. The
rest are public-domain, permissive, CC BY, share-alike and GPL-family art. None was made by another image
model.

**1.1:** 2,630,077 images from 301 source folders, by share of what the model was shown in training:

- 57.5%: the hand-made images of 1.0 (600,585);
- 9.5%: 87,069 hand-made images from 27 added sources;
- 11.5%: 1,405,308 **AI-generated** 16x16 sprites from the dataset
  [Angais/pixel-art-atlas-1.4m](https://huggingface.co/datasets/Angais/pixel-art-atlas-1.4m), which its card
  dedicates to CC0 while noting that the generating model's licence terms still apply;
- 9.5%: 150,000 images with counts and positions, composed by a script from sprites of the 1.0 set;
- 9.1%: 347,115 rendered strings;
- 2.9%: 40,000 buttons, signs and bubbles without wording, drawn by a script.

The images are not in the repo. Licence checking was best effort. [SOURCES.md](release/SOURCES.md) and
[SOURCES-1.1.md](release/SOURCES-1.1.md) have the licence of every source, `release/attribution.tsv.gz` and
`release/attribution-1.1.tsv.gz` have a row per image, [NOTICE.md](release/NOTICE.md) covers the share-alike
and GPL sources and the AI-generated set, and [DATASHEET.md](release/DATASHEET.md) says how the sets were put
together.

## Code

- `hf_train.py`, `hf_sample.py`, `hf_eval.py`: training, sampling and FID. `hf_common.py` has the UNet and
  the EDM maths, `hf_text.py` the text encoders, `hf_chars.py` the character tokens of 1.1, `hf_data.py` the
  dataset. Configs: `configs/sprite32.yaml` (1.0) and `configs/sprite32_v11.yaml` (1.1).
- `distill_text.py`, `distill_guidance.py`: how the fast version was made.
- `scripts/`: benchmark, web UIs and the steps before training (text cache, near-duplicate clusters).
- `BENCHMARK.md`: how the model is scored.

The training set is not in the repository; `release/DATASHEET.md` describes it. Config and benchmark refer to
it by its local folder names: `data_v13` is what 1.0 was trained on, `data_v15` what 1.1 was trained on,
`data_v12` an earlier collection that the benchmark holdout is drawn from, and `curation/` holds the lists
that go with them.

## Licence

Code and weights: [Apache-2.0](LICENSE). Copyright 2026 Dane Marguglio.

The training images keep their own licences and are not distributed here; [NOTICE.md](release/NOTICE.md)
says what they are. The fast version's text encoder is a fine-tuned copy of
[Qwen3-0.6B](https://huggingface.co/Qwen/Qwen3-0.6B) (Apache-2.0) and ships with the weights. Qwen3-4B and
CLIP B/32 are downloaded from their own repositories under their own licences.

---

本文档为研究用途的原文存档，版权归原方。
