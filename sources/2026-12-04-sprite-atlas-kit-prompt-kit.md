# 源文归档｜sprite-atlas-kit：生图模型产出引擎就绪精灵图集的提示词工程套件（1 角色 → 9 动画 57 帧 8×9 网格，纯文本无运行时，MIT）

## 元信息

- **原始URL**：https://github.com/one241/sprite-atlas-kit
- **README 原文**：https://raw.githubusercontent.com/one241/sprite-atlas-kit/HEAD/README.md
- **抓取日期**：2026-12-04（curl 直取 raw README 逐字；页面框架、徽章图片未存）
- **GitHub API 元数据**（2026-12-04 核查）：创建于 2026-12-03T06:24:18Z（北京时间 14:24），最后 push 2026-12-03T06:24:58Z，stars 0，主语言未识别（纯文本仓库），MIT，topics：codex-skill / game-assets / image-generation / pixel-art / prompt-engineering / sprite-atlas / sprite-sheet
- **License**：MIT
- **类型**：提示词工程套件（规格 JSON + prompt 模板 + 布局参考图清单，无运行时代码）/ 美术管线（生图模型 → 可切片图集）
- **关联条目**：daily/2026-12-04.md 条目 19；详尽版 daily/details/2026-12-04-academic-art-audio.md
- **窗口口径**：仓库创建 2026-12-03T06:24:18Z（UTC，北京时间 14:24），晚于窗口起点 2026-12-03T01:00Z，窗内收录
- **收录边界**：示例角色是宠物/吉祥物类（Codex 桌面宠物格式），换人物/道具需重写 `pet_notes` 与风格契约；生图对"精确 8 帧"计数只能近似，帧数与对齐需人工或脚本复核；拼图集与抠背脚本不在仓库内需自备；示例图集 1536×1872（约数 MB PNG）未下载，按大资产纪律不入 Git
- **存档目的**：防 link rot；README 全文逐字存档，供「用生图模型批量产角色动画图集时保一致性/保帧数/保可切性」的方法论参考

## 借鉴要点

1. 把"生图做角色动画"的三大失败拆开各治一条：角色不像同一只 → canonical base + identity lock；帧数说不清 → 规格落成数据 `spec/atlas.json`（每状态帧数/格子位置/安全边距写死，prompt 只是把规格念给模型）；出图不能切 → 每次附 layout guide 规定帧数/槽位/居中/留白。这个"失败模式分解"框架可整体搬进团队任何生图管线。
2. 四段式 prompt 结构是可复用模板：身份锁（只改姿态不改角色，禁止重设头型/配色/描边）→ 风格契约（粗 1-2px 阶梯描边/有限色板/平涂赛璐璐 + 明确禁止项清单）→ 帧数与排布（精确帧数、单行左到右、等宽等高）→ 输出约束（只要精灵条，不出文字/标尺/说明框）。
3. `spec/jobs.json` 把生成写成 10 任务 DAG（1 base + 9 行，带 `depends_on` 与并行标记）——"生成任务即流水线"的思路与团队 CI 心智一致：base 是关键路径，9 行动画可并行，天然映射到 exp 分支上的批量生图脚本。
4. 「经验」四条都是踩坑结晶，可直接进团队 prompt 规范：base 决定上限（含糊细节会被 9 行放大 9 倍）；一次只出一行（多状态一起要会糊掉行数/帧数/细节）；guide 只管间距别学样式（prompt 里必须明写"不要把参考线画进输出"）；宁可动作幅度小（动作一大模型就开始改角色外形）。
5. 团队补全路径明确：仓库只给规格与提示词，拼合/去背需自备脚本——团队 runner 上已有 `magick`（ImageMagick），cyan `#00FFFF` 抠背 + 192×208 网格切图各是一条命令的事，正好补齐它的缺口。
6. 零运行时、纯文本仓库（MIT）——无许可负担、无大资产，适合直接 fork 一份进 exp 分支当 prompt 模板库改。

## 原文全文存档（逐字）

> 以下为 2026-12-04 curl 直取 raw README 逐字内容（中文原文照录）；页面框架（徽章、目录树渲染样式）未存档。

# Sprite Atlas Kit

用生图模型产出一张**可直接进引擎的精灵图集**：一张角色参考图，跑出 9 组动画、57 帧、8×9 网格。

一套可复用的提示词工程：图集规格 + 基础角色 prompt + 逐行动画 prompt + 对齐用的布局参考图 + 生成任务清单。

[English](README.en.md) · [MIT](LICENSE)

![license](https://img.shields.io/badge/license-MIT-2ea44f)
![atlas](https://img.shields.io/badge/atlas-8%C3%979%20%C2%B7%20192%C3%97208-1f6feb)
![type](https://img.shields.io/badge/type-prompt%20kit-8957e5)

---

## 它解决什么

用生图模型做角色动画，常见的失败是三件事一起发生：**每一帧长得不像同一个角色**、**帧数说不清**、**出图不能直接切**。

本套件把这三件事拆开治：

- **像同一个角色** —— 先出一张 canonical base（角色基准图），之后每一行都以它为身份锚点，prompt 里用 identity lock 明确禁止重设角色。
- **帧数说不清** —— 图集规格是数据（`spec/atlas.json`），每个状态的帧数、格子位置、安全边距都写死，prompt 只是把规格念给模型听。
- **出图不能直接切** —— 每次出图都附一张布局参考图（layout guide）规定帧数、槽位间距、居中与留白；输出保持等宽等高的横条，切图脚本不需要猜。

## 图集规格

| 项 | 值 |
| --- | --- |
| 网格 | 8 列 × 9 行 |
| 单元格 | 192 × 208 px |
| 整图 | 1536 × 1872 px |
| 状态 | 9 组，共 57 帧 |
| 背景键 | `#00FFFF`（cyan，用于去背） |

| 行 | 状态 | 帧数 | 用途 |
| --- | --- | --- | --- |
| 0 | `idle` | 6 | 呼吸 / 眨眼待机循环 |
| 1 | `running-right` | 8 | 向右移动循环 |
| 2 | `running-left` | 8 | 向左移动循环 |
| 3 | `waving` | 4 | 打招呼后收回 |
| 4 | `jumping` | 5 | 预备 / 起跳 / 顶点 / 下落 / 落地 |
| 5 | `failed` | 8 | 沮丧、失败、泄气 |
| 6 | `waiting` | 6 | 小幅动作的等待循环 |
| 7 | `running` | 6 | 工作中 / 进行中循环 |
| 8 | `review` | 6 | 专注查看 / 复核循环 |

规格的唯一定义在 [`spec/atlas.json`](spec/atlas.json)，改图集尺寸只需要改这里，再按需重生成。

## 工作流

```text
① base 角色            一张干净的角色基准图（身份锚点，之后所有行动画的参照）
     │
② 逐行动画条          每个状态一条横向 sprite strip，帧数与布局由 layout guide 约束
     │
③ 拼图集 / 去背       按 8×9 网格拼合，cyan 抠背，输出透明 PNG 与元数据
```

`spec/jobs.json` 把这三步写成 10 个任务（1 个 base + 9 行动画），带 `depends_on` 与可并行标记，可直接喂给支持批量的生图宿主。

## 提示词结构

每一行 prompt 都是同一套四段式，这是质量稳定的关键：

1. **身份锁（identity lock）** —— 只改姿态，不改角色；头型、耳朵、五官、花纹、配色、描边粗细、体块比例、道具都必须与 base 一致；宁可动作幅度小，也不许改动角色身份。
2. **风格契约（style contract）** —— pixel-art-adjacent 低分辨率吉祥物：粗 1–2px 深色阶梯描边、有限色板、平涂赛璐璐、最多一个高光一个阴影；明确列出禁止项（精细插画、厚涂、动漫立绘、3D 渲染、矢量图标感、柔和渐变、写实毛发）。
3. **帧数与排布** —— 精确帧数、单行从左到右、等宽等高、居中、安全边距。
4. **输出约束** —— 只输出精灵条，不出现文字、标尺、参考线、说明框。

## 目录

```text
spec/
├── atlas.json          图集规格：网格、帧数、状态表、调色、参考图清单
└── jobs.json           生成任务 DAG：base → 9 行
prompts/
├── base-pet.md         canonical base 角色 prompt
└── rows/
    ├── idle.md  running-right.md  running-left.md  waving.md  jumping.md
    └── failed.md  waiting.md  running.md  review.md
references/
├── reference-01.png    角色参考（身份来源）
└── layout-guides/      9 张布局参考图：帧数 / 槽位 / 居中 / 安全边距
```

## 用法

1. **读规格**：先看 `spec/atlas.json`，确认网格、帧数、调色板。
2. **出 base**：用 `prompts/base-pet.md` + `references/reference-01.png` 生成角色基准图，确认身份锚点。角色不对，后面 9 行全废。
3. **逐行出动画**：每行带上 base、角色参考、该行的 layout guide 与 `prompts/rows/<state>.md`。一次一行，不要一次要 9 行。
4. **拼图集去背**：按 192×208 单元格对齐网格拼合，cyan 抠背，输出透明 PNG。

换角色时只改 `prompts/base-pet.md` 与 `spec/atlas.json` 里的 `pet_notes` / `style_notes`，逐行 prompt 的骨架不用动。

## 经验

- **base 决定上限**。base 里含糊的地方（耳朵形状、眼睛高光、尾巴）会在 9 行里被放大 9 次。
- **一次一行**。一次要多个状态，模型会把行数、帧数、角色细节全部糊掉。
- **布局参考图要带但别学**。guide 只用于帧数与间距，prompt 里必须明确"不要把参考线画进输出"。
- **宁可动作小**。动作幅度一大，模型就开始改角色外形，这是最常见的崩点。

## 已知限制

- 以宠物 / 吉祥物类角色为示例（Codex 桌面宠物格式），换成人物或道具需重写 `pet_notes` 与风格契约；流程不变。
- 提示词为英文：生图模型对英文风格契约更稳定，中文 README 只做解释。
- 生图模型对"精确 8 帧"这类计数只能近似，仍需人工或脚本复核帧数与对齐。
- 图集拼合与抠背需自备脚本；本仓库只提供规格与提示词，不含运行时。

## 贡献

欢迎新增角色模板、其他网格尺寸的规格变体、拼图与抠背脚本。提交前请确认不含个人路径、账号标识与客户素材。

## License

[MIT](LICENSE)

本文档为研究用途的原文存档，版权归原方。
