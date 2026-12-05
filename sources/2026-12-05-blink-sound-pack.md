# 源文归档｜blink-sound-pack：纯 numpy 合成的 15 条机械/科幻 SFX，30 秒离线生成（窗内新建）

## 元信息

- **原始URL**：https://github.com/NeuralDEEPnet/blink-sound-pack
- **抓取日期**：2026-12-05（curl 直取 raw README 逐字 + GitHub core API 元数据，无鉴权公开端点）
- **GitHub API 元数据**（仓库类必填，2026-12-05 核查）：创建于 2026-12-05T00:39:32Z，最后 push 2026-12-05T00:40:21Z（创建与 push 相差约 1 分钟，首日发布），stars 0，Python，MIT，topics 未设置
- **License**：MIT（「the sound pack, source code and player are MIT」——代码与音频本体同许可）
- **类型**：开源仓库 / 生成式音频资产包（合成脚本 + WAV 产物 + 播放器）
- **关联条目**：daily/2026-12-05.md 条目 24；详尽版 daily/details/2026-12-05-academic-art-audio.md
- **窗口口径**：2026-12-05T00:39:32Z 创建，全部活动在严格窗口（>2026-12-04T01:00:00Z）内，新建即锚点
- **收录边界**：面向 AI 助手/机器人/桌面伴侣场景（blink 常驻记忆框架的配套音效包），非游戏专用音频库；15 条音色未实测听感，团队可用子集需实听筛选；WAV 产物未下载（音频本体不进本仓库，红线）；stars 0、发布首日仓库，成熟度未知
- **存档目的**：防 link rot；团队音频基建为零，此包提供一条 CPU-only、零依赖、许可干净（MIT 含音频）的 SFX 补货路径——`python3 make_sounds.py` 30 秒量产 44.1kHz WAV，合成参数即资产

## 借鉴要点

1. 零门槛量产路径完全贴合本机约束：纯 numpy 合成、无采样文件，`python3 make_sounds.py sounds/` 在 Raspberry Pi 4 上约 30 秒产出全部 44.1kHz 16-bit 单声道 WAV——无 GPU、无网络、无大资产下载，与本机 CPU-only runner 和「大资产不进 Git」红线天然兼容（脚本进 Git，WAV 按需重生成或进 MinIO）。
2. 许可干净是稀缺点：代码、音效包、播放器全部 MIT——开源游戏音频包常见「代码 MIT 但音频 CC BY-NC」的坑在此不存在，可直接商用进正式版本。
3. 音色清单对机械/科幻角色直接可用：hello 2.3s / comm 0.8s / data 2.1s / think 3.4s / scan 1.9s / warp 3.6s / transform 3.6s / transform_back 2.9s / success 2.0s / error 1.4s / power_down 2.4s，外加 servo/ratchet/hydraulic/clank 四条约 1.2s 的短机械音——机器人角色 SFX 与 UI 反馈音（成功/失败/上电/断电）现成。
4. fx.py 播放器设计可抄：单声道独占（新音效打断旧音效）、可选每分钟播放上限（防骚扰循环）、`on_play` 回调在起播瞬间触发（外部监听避免把扬声器输出又录回麦克风）——小型 SFX 触发管理器的最小参考实现。
5. 合成脚本即资产的思路：改音色 = 改 numpy 参数重新生成，没有采样库的许可与体积包袱；团队若要批量做风格化 SFX（8-bit 化、变调家族），以该脚本为骨架扩展比采买/拼凑采样更快。

## 原文全文存档（逐字）

> 以下为 2026-12-05 抓取的 README 逐字文本（raw.githubusercontent 直取），正文未作任何改写。

# blink-sound-pack

15 original **space + mechanical-transform** sound effects for robots and desk companions, synthesized from scratch with
numpy (no samples, no licences to worry about), plus a tiny player module for any ALSA speaker on a Raspberry Pi.

Made for **Blink**, our robot ball: it whirs, warps and "transforms" when an AI agent starts a job, and powers down when it goes quiet.

| Sound | Length | Idea |
|---|---|---|
| hello | 2.3 s | an agent connects |
| comm | 0.8 s | a single tool call |
| data | 2.1 s | a burst of activity |
| think | 3.4 s | a model is thinking |
| scan | 1.9 s | reading / looking |
| warp | 3.6 s | a big job launches |
| transform / transform_back | 3.6 / 2.9 s | robot transform and back |
| success / error | 2.0 / 1.4 s | result ready / something failed |
| power_down | 2.4 s | back to idle |
| servo, ratchet, hydraulic, clank | ~1.2 s | short mechanical accents |

## Use

```bash
pip install numpy
python3 make_sounds.py sounds/          # 44.1 kHz 16-bit mono WAVs, ~30 s on a Pi 4
aplay sounds/transform.wav
```

`fx.py` plays them from Python: one sound at a time (a new one cuts the old one), a per-minute limit, and an `on_play`
callback so a microphone or clap sensor can ignore the robot's own sounds.

```python
import fx
f = fx.Fx({"fx": {"enabled": True, "device": "default"}})
f.play("warp")
```

Any ALSA output works: the Pi's 3.5 mm jack with a small powered speaker, a USB speaker (`"device": "plughw:1,0"`), or an I2S amp.

---
Designed and built by Neural Deep Net — [neuraldeep.net](https://neuraldeep.net)

