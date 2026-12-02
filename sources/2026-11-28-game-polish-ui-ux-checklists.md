# 源文归档｜game-polish：引擎无关的游戏 UI/UX 与手感审计技能（38 份 pass/fail 清单）（GitHub 仓库）
- **原始 URL**：https://github.com/nhnpro/game-polish
- **抓取日期**：2026-11-28（原文发布/创建：2026-11-27）
- **类型**：github仓库
- **作者/发布方**：nhnpro
- **关联条目**：daily/2026-11-28.md 条目 14；详尽版 daily/details/2026-11-28-testing-evidence-arxiv.md
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点
（以下要点为本团队提炼，细节以文末「原文全文存档」为准；关键引语保留英文原句。）
- 引擎无关："rules are measurements, ratios, timings and behaviours"——不绑定具体引擎 API，只约束 UI/UX 与 game feel 的可度量规则。
- 结构：SKILL.md（declare→build→audit→report 工作流 + 非协商项 + 清单索引）、checklists/ 38 份按场景 pass/fail 清单（屏幕、组件、玩法时刻、常开关注）、reference/ 22 份带理由/检查/示例/出处的规则文件、examples/ 错误与正确对照页、sources.md 全出处。
- 关注点风格：居中靠目测、计数器不抖动、无重叠、每个状态都被设计、焦点始终可见、"every hit felt"。
- 安装：拷 SKILL.md、checklists/、reference/、examples/、sources.md 到 ~/.claude/skills/game-polish/。2026-11-27 创建（无 license 字段，引用时注意）。

## 原文全文存档

> 以下为 2026-11-28 经 curl + GitHub API / raw.githubusercontent.com 抓取 README 的原文正文存档，尽量保留原文结构与措辞；版权仍归原发布方，仅供团队内部研究借鉴，完整原文以上方 URL 为准。

# game-polish

A skill for AI coding agents. It makes them build game UI and gameplay
feedback with the care a skilled game UI/UX designer would: centred by
eye, counters that do not jitter, nothing overlapping, every state
designed, focus always visible, every hit felt.

It is engine-agnostic: rules are measurements, ratios, timings and
behaviours.

## What is in it

- `SKILL.md` — the workflow (declare, build, audit, report), the
  non-negotiables, and the index of checklists. Start here.
- `checklists/` — 38 pass/fail checklists by case: screens,
  components, gameplay moments, and always-on concerns.
- `reference/` — 22 files of rules with reasons, checks, examples and
  sources.
- `examples/` — wrong and right side by side; open `index.html`.
- `sources.md` — every source cited.

## Install

Claude Code: copy `SKILL.md`, `checklists/`, `reference/`, `examples/`
and `sources.md` to `~/.claude/skills/game-polish/`.

Any other agent: put the same files in the project and tell the agent
to read `SKILL.md` before any UI or gameplay-feedback work, for
example from `AGENTS.md` or a rules file.

## Maintain

Checklists are generated. Edit `docs/checklist-src/*.txt`, then:

```
python3 scripts/build_checklists.py
python3 scripts/lint.py
```

`lint.py` checks the item format, that every pointer resolves to a
reference section, that every rule has its five fields, and that no
engine-specific wording has crept in.

Research notes behind the rules are in `docs/research/`.


## 存档说明
本文为团队研究存档：上方「原文全文存档」为抓取时点的正文快照（curl + GitHub API / raw.githubusercontent.com 抓取 README），「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。
