# 源文归档｜Claude Game Dev Skills — 游戏开发 Claude Code 技能套件的参考文档站

- **标题**：Claude Game Dev Skills — 游戏开发 Claude Code 技能套件的参考文档站
- **原始 URL**：https://github.com/ThiinkMG/claude-gamedev-skills
- **抓取日期**：2026-12-02
- **类型**：GitHub 仓库（纯文档，CC BY 4.0；文档所述技能本体不在本仓库分发）
- **存档目的**：防源页失效（link rot），保留可复用细节
- **归档方式**：GitHub API 抓取 raw README 全文原样入档

## 借鉴要点
1. 三层入口设计：/start-game-dev 前门（"Asks one question, routes to the right skill. No work of its own"）→ /49-game-dev 工作区（创建/列出/恢复/改名/移动游戏项目）→ /ai-gamedev-workflow 八问 intake + 从 27 个分析过的教程视频取答案；另有 7 个通用 agent（会话记录、安全审计、机密、视频剪辑、叙事、法务、深调研）。
2. 文档纪律严格：每页固定 13 节同序模板；引用政策 "videos are always credited to their channel... Links are never constructed or guessed"——URL 确认不了就只署频道+标题，绝不拼造；创作者观点冲突时两面并陈不站队。
3. 上游指针：78 技能项目模板来自 Donchitos/Claude-Code-Game-Studios（第三方独立授权，本仓库不含其技能）；相关目录 JrLordMoose/Advanced-Claude-Sub-Agent-Directory 可继续挖。

## 原文全文存档

> 版权归原方所有，仅供团队内部研究使用。以下为 GitHub API 抓取的 README 原样（https://github.com/ThiinkMG/claude-gamedev-skills，抓取 2026-12-02）。

# Claude Game Dev Skills

Beginner-friendly reference documentation for a suite of [Claude Code](https://code.claude.com/docs) skills for building games with AI.

**📖 Read the docs: [docs/index.md](docs/index.md)** — or browse the published site once GitHub Pages is enabled.

---

## What this is

A set of Claude Code skills built around one idea: **you shouldn't have to remember which tool does what.** You type one command, answer one question, and the right skill takes over.

| Layer | Skill | Does |
|---|---|---|
| **Front door** | [`/start-game-dev`](docs/skills/start-game-dev.md) | Asks one question, routes to the right skill. No work of its own |
| **Workspace** | [`/49-game-dev`](docs/skills/49-game-dev.md) | Creates, lists, resumes, renames and moves game projects |
| **Decisions** | [`/ai-gamedev-workflow`](docs/skills/ai-gamedev-workflow.md) | Eight-question intake, per-project context, and answers from 27 analysed tutorial videos |

Plus seven universal agents — session logging, security auditing, secrets, video editing, storytelling, legal workflows and deep research — and an overview of the 78-skill project template that lands inside every new game.

## Start here

| Page | For |
|---|---|
| [Quick Setup Guide](docs/setup.md) | Install to first workflow, in about ten minutes |
| [Slash Command Glossary](docs/slash-commands.md) | Every command on one page |
| [Glossary](docs/glossary.md) | The jargon, in plain language |
| [Augment & Tailor](docs/augment-and-tailor.md) | Copy-paste prompts to adapt the skills to your project |
| [MCP Servers](docs/mcp-servers.md) | The three that matter for game work |
| [Related Tools](docs/related-tools.md) | Adjacent tooling, with honest install-state notes |

## Repository layout

```
docs/
├── index.md                 Home
├── setup.md                 Quick Setup Guide
├── glossary.md
├── slash-commands.md
├── augment-and-tailor.md
├── mcp-servers.md
├── related-tools.md
├── skills/                  One page per skill
├── _template.md             The 13-section page template (not published)
└── _config.yml              Jekyll config for the published site
.github/workflows/
└── pages.yml                Builds docs/ and deploys Pages on merge
LICENSE                     CC BY 4.0
```

Every skill page uses the same 13 sections in the same order, so you can jump straight to what you need. If you only read two, read **"When to use (and when not to)"** and **"Things to keep in mind"**.

## GitHub Pages

**Publishing is automated.** A workflow at `.github/workflows/pages.yml` builds `docs/` with Jekyll and deploys it, and it runs `actions/configure-pages` with `enablement: true` — so Pages switches itself on the first time the workflow succeeds on `main`. There is nothing to set in Settings.

It triggers on a push to `main` that touches `docs/`, or manually from the Actions tab.

If you would rather do it by hand, the branch route still works: **Settings → Pages → Deploy from a branch → `main` + `/docs`**. See [GitHub's documentation](https://docs.github.com/en/pages) for the current steps.

### Why `_template.md` isn't on the published site

Jekyll skips files beginning with an underscore, so the page template is deliberately absent from the built site while staying readable [here on GitHub](docs/_template.md). It is an authoring artifact, not a page.

## License

The documentation in this repository is licensed under [CC BY 4.0](LICENSE) — reuse and adapt it, with attribution.

The skills it documents are personal tooling and are not distributed here. The CCGS project template is upstream third-party work with its own licence: [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios).

## A note on sources

Guidance referenced here comes from **27 analysed tutorial videos**, catalogued with their topics, costs and contradictions. Where creators disagree — and they often do — the documentation states both sides rather than picking one.

**Citation policy:** videos are always credited to their channel, with a URL where one is confirmed. If a URL cannot be confirmed, the channel and title are cited alone. Links are never constructed or guessed.

**No video files are hosted in this repository.** They are third-party content and are only ever linked.

## Related

- [JrLordMoose/Advanced-Claude-Sub-Agent-Directory](https://github.com/JrLordMoose/Advanced-Claude-Sub-Agent-Directory) — a broader directory of Claude sub-agents and skills

## Status

Documentation for a personal skill suite, published as a reference. The skills themselves are not distributed here — the pages tell you what each one does and how to set up your own.

---

- **关联条目**：daily/2026-12-02.md 条目 11
