# 源文归档｜stackproof：带基准测试的防过时 skills（162 任务实测，godot-4 skill 验证到 Godot 4.7）

## 元信息

- **原始URL**：https://github.com/Mordeus07/stackproof
- **README 原文**：https://raw.githubusercontent.com/Mordeus07/stackproof/HEAD/README.md
- **抓取日期**：2026-12-04（curl 直取 raw README 逐字；页面框架、图片未存）
- **GitHub API 元数据**（2026-12-04 核查）：创建于 2026-12-03T18:38:00Z，最后 push 2026-12-03T18:38:26Z，stars 2，JavaScript，MIT，topics：无
- **License**：MIT
- **类型**：开源仓库 / agent skills 包（框架版本防过时 skill；Claude Code 插件市场可装）
- **关联条目**：daily/2026-12-04.md 条目 6；详尽版 daily/details/2026-12-04-open-toolchain.md
- **窗口口径**：仓库本身创建于 2026-12-03T18:38:00Z，全部活动在窗口内，新建仓库即锚点
- **收录边界**：基准数字为作者自测（162 任务，Claude 三档模型），未独立复测；单作者首日 2★；godot-4 skill 只拦旧习语不教新 API——与 EL4CTEO/godot-skills（教怎么按 4.7 写）互补而非替代
- **存档目的**：防 link rot；「skill 会腐化、要带基准防过时」的方法论样本——原始模型回答入库 benchmarks/results/ 可审计、每周 upstream-watch 自动盯上游版本，这套运维方式对团队自制 Godot/Aseprite skill 直接适用

## 借鉴要点

1. benchmarked-skills 方法论：skill 内嵌真实 prompt（不点名陷阱）→ 剥注释后正则评分 → 无/有 skill 对跑 → **原始模型回答逐条入库** benchmarks/results/<model>/<skill>.answers.json——可审计、可复跑，团队自制 skill 验收可照此建基准目录。
2. godot-4 skill 实测数字（作者自测）：验证于 Godot 4.7——Opus 90%→100%、Sonnet 83%→100%、Haiku 80%→100%；拦的正是 Godot 3 习语：`yield`、`KinematicBody`、`export var`、字符串 `connect()`、旧文件 API；全 162 任务 Haiku 79→100%、Sonnet 81→100%、Opus 89→99%。
3. skill 写法范式：每条 ❌ 旧写法 → ✅ 新写法短清单、正文 <250 行、细节挪 references/、versions.json 记版本锚、明令「信代码不信注释」（agent 常照抄注释里的旧 API）——结构与 EL4CTEO 系同源，可互相印证。
4. 防 skill 腐化运维：每周 GitHub Action upstream-watch 盯上游框架版本、版本变了自动跑 refresh-skill 开 PR、人工审后合——团队 4.7.2 引擎锚定的自制 skill 需要同款机制，别让 skill 停在上个版本。
5. 接入路径：`/plugin marketplace add Mordeus07/stackproof` + `/plugin install godot-4@stackproof`，或 `npx skills add Mordeus07/stackproof --skill godot-4`；与今日 godot-skills（EL4CTEO）搭配 = 「教按 4.7 写」+「拦按 3.x 写」双保险，先在 exp 分支小任务验证。

## 原文全文存档（逐字）

> 以下为 2026-12-04 curl 直取 raw README 逐字内容；页面框架（徽章、图片渲染）未存档。

<div align="center">

# stackproof

**Your AI agent writes last year's code. stackproof fixes that, and proves it.**

Benchmarked skills for Claude Code (and any agent that reads `SKILL.md`) that stop it from writing
outdated framework code: `tailwind.config.js` in Tailwind v4 projects, Svelte 4 syntax in Svelte 5,
`$lib` and `pushState` in SvelteKit 3, removed Expo APIs, and pre-v3 Supabase CLI commands.

**Measured on 162 tasks: Claude Haiku 5.5 goes from 79% to 100%, Sonnet 5.5 from 81% to 100%,
Opus 5.5 from 89% to 99%.**

[Install](#install) · [Benchmarks](#benchmarks) · [Skills](#skills) · [How it works](#how-it-works) · [Contributing](CONTRIBUTING.md)

</div>

---

## The problem

Frameworks ship breaking releases faster than models are retrained. These are real answers from
the benchmark below, with no skill installed.

Claude Haiku 5.5, asked for a counter component in a Svelte 5 project (comments ours):

```svelte
<script>
  export let start = 0;              // Svelte 4: props are $props() now
  let count = start;                 // not reactive without $state
  $: isEven = count % 2 === 0;       // Svelte 4: use $derived
</script>
<button on:click={() => count--}>-</button>   <!-- Svelte 4: onclick -->
```

Claude Sonnet 5.5, asked to add brand colors in a Tailwind v4 project, wrote a
`tailwind.config.js` with `module.exports = { theme: { extend: { colors: … } } }`, which v4
doesn't read. Even Opus 5.5 imported `$lib/...` and called `pushState()` in a SvelteKit 3 app,
where both are gone.

It looks right, so you lose 20 minutes before you notice. Official docs don't help, because the
agent doesn't know it is wrong.

## The approach

Each stackproof skill is **not** a docs rewrite. It is a short list of the specific mistakes agents
make in one framework, each written as `❌ what agents write → ✅ what to write`, verified against the
official docs for a named version. Short means it costs few tokens and gets followed.

Every skill also tells the agent **not to write code comments**, to fix any comment its change made
wrong, and to trust code over comments. When a long session is compacted, the agent re-reads your
project and believes what the comments say; a stale comment then becomes a bug.

Every skill ships with a **benchmark**: realistic prompts that never mention the trap, scored by
checks that catch the outdated pattern. We run each task without and with the skill and publish
both numbers.

## Benchmarks

<!-- bench:start -->
| Skill | Verified against | Opus 5.5 | Sonnet 5.5 | Haiku 5.5 |
|---|---|---|---|---|
| [`expo`](skills/expo/SKILL.md) | Expo SDK 58 | **80% → 100%** | **70% → 100%** | **60% → 100%** |
| [`fastapi-pydantic-v2`](skills/fastapi-pydantic-v2/SKILL.md) | FastAPI 0.165, Pydantic 2.14, SQLAlchemy 2.1 | 100% → 100% | **95% → 100%** | **95% → 100%** |
| [`godot-4`](skills/godot-4/SKILL.md) | Godot 4.7 | **90% → 100%** | **83% → 100%** | **80% → 100%** |
| [`supabase`](skills/supabase/SKILL.md) | supabase-js 2.119, @supabase/ssr 0.12, CLI 3.4 | **95% → 100%** | **89% → 100%** | **85% → 100%** |
| [`svelte-5`](skills/svelte-5/SKILL.md) | Svelte 5.59 + SvelteKit 3.4 | **75% → 95%** | **60% → 100%** | **65% → 100%** |
| [`tailwind-v4`](skills/tailwind-v4/SKILL.md) | Tailwind CSS 4.3 | **75% → 100%** | **60% → 100%** | **65% → 100%** |
| [`expo-supabase-auth`](seams/expo-supabase-auth/SKILL.md) | Expo SDK 58 + supabase-js 2.119 | 100% → 100% | **92% → 100%** | **92% → 100%** |
| [`nextjs-supabase-ssr`](seams/nextjs-supabase-ssr/SKILL.md) | Next.js 16.4 + @supabase/ssr 0.12 | 100% → 100% | 100% → 100% | **95% → 100%** |
| **All tasks** | | **89% → 99%** | **81% → 100%** | **79% → 100%** |
<!-- bench:end -->

**Where it doesn't help (yet):** Opus and Sonnet already pass every Next.js + Supabase seam task,
so that row only shows a gain on Haiku. It stays in the table because hiding it would make the
other numbers less believable.

**How to read it:** each cell is the share of tasks passed *without → with* the skill, one run per
task. Bold means the skill helped. Each task is a realistic prompt that never mentions the trap.

**How it's scored:** regex checks on the code in the answer, with comments stripped first (so
`// don't use getSession() here` is not counted as using it). They measure *whether the known
traps were avoided*, not whether the whole program is correct. Every check is tested against a
correct and an outdated reference answer (`npm test`). Every raw answer is committed in
`benchmarks/results/<model>/<skill>.answers.json`, so you can audit any score.

**Run it yourself**, on your Claude plan or on API credits (about 40 requests per skill):

```bash
npm install
npm run bench -- --provider claude-code --all --model claude-sonnet-5-5   # uses your Pro/Max plan (`claude auth login` first)
ANTHROPIC_API_KEY=sk-... npm run bench -- --all                           # or the API, billed per token
npm run readme                                                            # refresh the table above
```

On a plan, each call runs isolated: no tools, no installed skills or MCP servers, a replaced
system prompt and an empty working directory, so the "without" column is a clean baseline.

## Install

**Claude Code** (plugin marketplace):

```
/plugin marketplace add Mordeus07/stackproof
/plugin install stackproof-all@stackproof
```

Or install only what you use, for example `/plugin install godot-4@stackproof`.

**Other agents** (Cursor, Codex, Gemini CLI and others) via the [skills](https://skills.sh) CLI:

```bash
npx skills add Mordeus07/stackproof --skill godot-4
```

**Manually:** copy a skill folder into `~/.claude/skills/` (or `.claude/skills/` in your project).

Installing everything is fine: an agent only loads a skill's full text when its description
matches what you are working on.

## Skills

| Skill | What it stops |
|---|---|
| [`godot-4`](skills/godot-4/SKILL.md) | Godot 3 GDScript: `yield`, `KinematicBody`, `export var`, string `connect()`, old file APIs |
| [`svelte-5`](skills/svelte-5/SKILL.md) | Svelte 4 syntax: `export let`, `$:`, `on:click`, slots, `createEventDispatcher` |
| [`tailwind-v4`](skills/tailwind-v4/SKILL.md) | v3 setup: `tailwind.config.js`, `@tailwind` directives, renamed utilities |
| [`expo`](skills/expo/SKILL.md) | Removed/deprecated Expo modules and pre-Expo-Router navigation |
| [`supabase`](skills/supabase/SKILL.md) | Tables without RLS, leaked service keys, deprecated auth helpers, trusting `getSession()` on the server |
| [`fastapi-pydantic-v2`](skills/fastapi-pydantic-v2/SKILL.md) | Pydantic v1 (`.dict()`, `orm_mode`, `@validator`), `on_event`, SQLAlchemy 1.x queries |

### Seams

Most real bugs live where two frameworks meet, and no single vendor documents that. Seam skills
cover the integration:

| Seam | What it stops |
|---|---|
| [`expo-supabase-auth`](seams/expo-supabase-auth/SKILL.md) | Lost sessions, no token refresh in the background, broken OAuth deep links |
| [`nextjs-supabase-ssr`](seams/nextjs-supabase-ssr/SKILL.md) | Deprecated auth helpers, wrong cookie methods, sessions that never refresh |

## How it works

```
skills/<name>/SKILL.md          the skill: gotchas + a checklist, under ~250 lines
skills/<name>/references/       deeper tables the agent opens only when needed
seams/<name>/SKILL.md           cross-framework integration skills
benchmarks/<name>/tasks.json    prompts + regex checks + pass/fail fixtures
benchmarks/run.mjs              runs each task without and with the skill
versions.json                   upstream version each skill was verified against
```

**Skills don't rot.** A weekly GitHub Action (`upstream-watch`) compares every skill's verified
version with the latest npm / PyPI / GitHub release and opens an issue when upstream moves. If
the repo has an `ANTHROPIC_API_KEY` secret, `refresh-skill` has Claude read the release notes,
update the skill and its benchmark, and open a PR for review.

## Roadmap

Next up: Bevy, Tauri 2, Next.js App Router, TanStack Query v5, Drizzle, SwiftUI, Jetpack Compose,
Flutter + Riverpod, LangGraph. Seams: Stripe + Supabase webhooks, Godot export to Android/Steam,
Tauri + SQLite. Want one sooner? [Open an issue](../../issues) or send a PR, see
[CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT

---

本文档为研究用途的原文存档，版权归原方。
