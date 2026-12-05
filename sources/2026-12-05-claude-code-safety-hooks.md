# 源文归档｜claude-code-safety-hooks：拦 agent 读出凭证「值」的 4 个 Claude Code hook（12-04 HN 提交）

## 元信息

- **原始URL**：https://github.com/alittlenerdy/claude-code-safety-hooks
- **抓取日期**：2026-12-05（curl 直取 raw README 逐字；tests/ 与 examples/ 未抓取）
- **GitHub API 元数据**（仓库类必填，2026-12-05 核查）：创建于 2026-11-26T03:03:42Z，最后 push 2026-12-03T22:51:13Z，stars 0，Python，MIT，topics：无
- **License**：MIT
- **类型**：开源仓库 / Claude Code hooks 工具（4 个无依赖 Python 脚本）
- **关联条目**：daily/2026-12-05.md 条目 1；详尽版 daily/details/2026-12-05-open-toolchain.md
- **窗口口径**：仓库最后 push 2026-12-03T22:51Z 略早于窗口（>12-04T01:00Z 约 2 小时），以 2026-12-04T14:07Z HN「Show HN」提交为窗口锚点
- **收录边界**：未实测安装（团队规约 §6 已有同等人工纪律，装不装属后续决策）；v1.1 wrapper 剥离列表的完备性以作者自测 136 用例为准，未独立复测；chrome-secret-redact 依赖浏览器自动化场景，团队未使用
- **存档目的**：防 link rot；把团队「凭证禁入提示词」从人工纪律升级为工具调用边界强制拦截的现成实现——与本机规约 §6 黑名单直接同构

## 借鉴要点

1. 与规约 §6 的关系：规约靠自觉（「Token 不写进提示词」），这套 hook 在 PreToolUse/UserPromptSubmit/PostToolUse/Stop 四个边界强制拦截；「Names are free, values are not」一句即可并入团队规约表述——agent 常常只需要知道有哪些变量名，从来不需要值。
2. v1.1 事故教训必须抄走：guard 能剥 `env`/`nice` 这类裸 wrapper，但 agent 用 `timeout 60 vercel env pull` 绕过，4 个项目生产值落盘。现在连 wrapper 自身的参数（`nice -n 10`、`timeout -k 5`）一起剥。团队若自制同类 hook，wrapper 表（timeout/flock/taskset/chrt/ionice/doas/chronic/unbuffer/watch）照抄。
3. 拦截面清单本身就是审计 checklist：不只 `cat .env`——Read/Edit/NotebookEdit 工具路径读 dotenv、`git show/log -p/diff`、`grep/rg/awk/sed` 打印匹配行、`python -c`/`node -e` 内联读取、`while read` 循环、`curl -v` 带 Authorization 头、各 secret manager 的 reveal 类命令、浏览器里读 API-key 页面（PostToolUse 重写输出）。拿这张表对照本机 `~/.git-credentials`/GITEA_TOKEN 的暴露面。
4. 三条设计规则可复用到任何 guard：fail open（坏 guard 会被删）；block 消息永不回显值（最多 3 字符掩码）；每条拦截必附合法替代命令且自测覆盖（「guard 不能拦自己的建议」）。允许名单保证 agent 有路可走：`vercel env ls`、`grep -oE '^[A-Z_]+'`、`cut -d= -f1`、`${v: -4}` 指纹查看。
5. 已知缺口作者自曝：树级 `grep -r SOME_NAME .` 撞上 dotenv 无法与合法代码搜索区分，故意放行；已入 transcript 的值无法撤回只能轮换。装了也不等于兜底，人仍是第一责任人。

## 原文全文存档（逐字）

> 以下为 2026-12-05 抓取的仓库 README 逐字文本（raw.githubusercontent 直取）；tests/ 与 examples/ 目录未存档，正文未作任何改写。

# claude-code-safety-hooks

Stop your AI agent from reading secret values out of `.env`, `vercel env pull`, `printenv` and 30+ workarounds. **Names are free, values are not.**

Four small, dependency-free Python hooks for [Claude Code](https://code.claude.com/docs/en/hooks):

| Hook | Event | What it does |
|---|---|---|
| `secret-exposure-guard.py` | `PreToolUse` | Blocks Bash commands and file reads that would put a secret **value** into the transcript, and tells the agent the names-only alternative. |
| `secret-guard.py` | `UserPromptSubmit` | Blocks a prompt that contains a pasted credential (the classic case: an editor line selection from `.env`). |
| `chrome-secret-redact.py` | `PostToolUse` | Redacts secret-looking values (known key prefixes, long hex, and key-shaped tokens on API-key pages) from browser-automation tool output before the model reads it. |
| `needs-you-gate.py` | `Stop` | When the agent ends a turn by handing work back to you ("Needs you", approval asks, click-through steps), makes it re-check once whether it could do the work itself. |

## Why

An agent that needs to know which environment variables exist almost never needs their values. But the obvious commands (`vercel env pull`, `cat .env.local`, `printenv`) dump every value into the session transcript. Transcripts persist, and rotating a credential does not scrub history. The cheap fix is to never read the value at all.

Telling the agent "be careful with `.env` files" does not hold up. It works around the instruction with `grep`, `python -c "open(...)"`, `find -exec cat` or a `while read` loop. These hooks enforce the rule at the tool-call boundary, and every block message hands the agent a safe command, so it can keep working.

### Why the wrapper fix (v1.1)

A guard that matches `vercel env pull` has to match it however it is launched. In our own setup an agent ran `timeout 60 vercel env pull ... --environment=production` to read a few counters, and the guard let it through: it stripped bare wrappers like `env` or `nice`, but not a wrapper that takes its own arguments. Every production value for four projects landed on disk (deleted within minutes, nothing printed, logged as an incident). The guard now strips `timeout`/`gtimeout DURATION`, `flock LOCK`, `taskset`, `chrt`, `ionice`, `doas`, `chronic`, `unbuffer` and `watch`, including their options and option values (`nice -n 10`, `timeout -k 5`). Six new test cases cover the exact shape plus allow cases (`timeout 60 npm run build`, `timeout 60 vercel env ls`).

### Why the browser redactor

Blocking shell reads doesn't cover an agent that opens a vendor's API-key page in a browser and reads the page text. It happened twice in one afternoon before `chrome-secret-redact.py` existed. The redactor rewrites the tool output, so the key never reaches the transcript. It can't redact a screenshot: pair it with a rule never to screenshot key pages.

## Install

Requires Python 3.9+ on your `PATH` as `python3`. No packages.

```bash
git clone https://github.com/alittlenerdy/claude-code-safety-hooks.git
mkdir -p ~/.claude/hooks
cp claude-code-safety-hooks/hooks/*.py ~/.claude/hooks/
```

Then merge this into `~/.claude/settings.json` (global) or `.claude/settings.json` (one project). The same block is in [`examples/settings.json`](examples/settings.json). Use only the hooks you want.

```json
{
  "hooks": {
    "UserPromptSubmit": [
      { "hooks": [ { "type": "command", "command": "python3 \"$HOME/.claude/hooks/secret-guard.py\"", "timeout": 10 } ] }
    ],
    "PreToolUse": [
      {
        "matcher": "Bash|Read|Edit|NotebookEdit",
        "hooks": [ { "type": "command", "command": "python3 \"$HOME/.claude/hooks/secret-exposure-guard.py\"", "timeout": 10 } ]
      }
    ],
    "Stop": [
      { "hooks": [ { "type": "command", "command": "python3 \"$HOME/.claude/hooks/needs-you-gate.py\"", "timeout": 10 } ] }
    ]
  }
}
```

Notes, checked against the [hooks reference](https://code.claude.com/docs/en/hooks):

- The `PreToolUse` matcher must list `Read`, `Edit` and `NotebookEdit` as well as `Bash`. Those tools take a file path rather than a shell command, so they leak a dotenv just as `cat` does.
- `Stop` and `UserPromptSubmit` do not take a matcher.
- Run `/hooks` inside Claude Code to confirm they loaded.

Verify the install:

```bash
HOOKS_DIR=~/.claude/hooks claude-code-safety-hooks/tests/run-hook-tests.sh
```

## What `secret-exposure-guard` blocks

- `vercel env pull` and `vercel env get` (use `vercel env ls`)
- Whole-environment dumps: `printenv`, bare `env`, bare `set`, `export -p`, `declare -p`
- Printers on a dotenv (`.env`, `.env.local`, `.env.production` at any path): `cat`, `head`, `tail`, `less`, `more`, `bat`, `strings`, `xxd`, `od`, `base64`, `nl`, `open`, `tee`, `pbcopy`
- Copiers on a dotenv: `cp`, `scp`, `rsync`, `install`, `ditto`
- Matchers that print the matching line, which carries the value: `grep`, `rg`, `awk`, `sed`, `perl`, `jq`, and `cut` on any field but 1
- `git show`, `git log -p` and `git diff` on a dotenv path, including `HEAD:.env`
- The same readers on other credential files: `~/.aws/credentials`, `.netrc`, `.npmrc`, `.pgpass`, `.pypirc`, `.git-credentials`, `~/.ssh/id_*`, `~/.config/gh/hosts.yml`, `~/.kube/config`, `*.pem`, `*.p12`, `service-account*.json`, `client_secret*.json` (`*.pub` keys are allowed)
- Evasions: `find -exec cat`, `| xargs cat`, `cat < .env.local`, `python3 -c "print(open('.env.local').read())"`, `node -e "...readFileSync('.env.local')..."`, a `while read` loop over a dotenv, `bash -lc "..."` wrappers, env-var prefixes, backslash-escaped commands, subshells and chains
- `echo` or `printf` of a secret-named variable (`$API_KEY`, `${SLACK_BOT_TOKEN}`)
- `curl -v` or `--trace` on a request that carries an Authorization header
- Secret managers: `supabase secrets list --reveal`, `gh secret list --json ...,value`, `security find-generic-password -w`, `op read`, `bw get password`, `aws secretsmanager get-secret-value`, `aws ssm get-parameter --with-decryption`, `gcloud secrets versions access`, `kubectl get secret -o yaml|json`, `doppler secrets`, `heroku config`, `stripe config --list`
- The `Read`, `Edit` and `NotebookEdit` tools on a dotenv or credential file. `Write` is allowed, because creating a dotenv sends a value out of the session, not in.

**Explicitly allowed** (covered by the self-test, so agents always have a legal move):

```bash
vercel env ls                              # names only
grep -oE '^[A-Z_]+' .env.local | sort -u   # names only
grep -c '^STRIPE_SECRET_KEY=' .env.local   # is it set? 0 or 1
cut -d= -f1 .env.local                     # names only
printenv | cut -d= -f1                     # names only
compgen -v                                 # shell variable names
node --env-file=.env.local script.js       # loads without printing
source .env.local                          # loads without printing
v="$API_KEY"; echo "len=${#v} ...${v: -4}" # fingerprint, not value
grep -rn API_KEY src/                      # searching code for a name
```

**Known gaps, on purpose:** `grep -r SOME_NAME .` across a tree that happens to contain a dotenv looks exactly like a legitimate code search. A guard that fires on every code search gets switched off, so this one stays open. And nothing here can retract a value that has already reached a transcript. If that happens, rotate it.

## Override

The human can bypass `secret-exposure-guard` deliberately:

```bash
CLAUDE_ALLOW_SECRET_EXPOSURE=1 vercel env pull .env.local
```

The hook honors the variable inline, as a prefix anywhere in the command, or exported in the environment Claude Code runs in. The exported form is the only one the path-addressed tools (`Read`, `Edit`) can see. Nothing stops an agent from typing the prefix itself. This is a speed bump against accidents, which covers almost every real leak, not a sandbox.

## Configuring `needs-you-gate`

It works with no configuration. To personalize it:

| Env var | Default | Meaning |
|---|---|---|
| `NEEDS_YOU_GATE_USER` | `the user` | Who the agent is handing work to |
| `NEEDS_YOU_GATE_DECISIONS` | `DECISIONS.md` | Your standing-decisions file, which the agent is told to search first |
| `NEEDS_YOU_GATE_CONFIG` | `~/.claude/needs-you-gate.json` | Optional JSON config file |

Config file:

```json
{ "user": "Sam", "decisions_path": "docs/DECISIONS.md", "extra_triggers": ["\\bover to you\\b"] }
```

Environment variables override the file. The gate blocks at most once per turn: the second stop (`stop_hook_active: true`) always goes through, so it cannot loop.

## Design rules

- **Fail open.** Malformed input, an internal error or a missing file allows the call. A guard that breaks sessions gets deleted.
- **Never echo the secret.** Block messages name the pattern, never the value. `secret-guard` shows at most a three-character masked preview.
- **Every block names a safe alternative**, and the self-test covers each alternative, so the guard cannot block its own advice.

## Tests

```bash
tests/run-hook-tests.sh
```

This runs every hook's `--self-test`, then checks that each hook fails open on malformed stdin. Current counts: `secret-exposure-guard` 136 cases (80 block, 51 allow, 5 end-to-end), `secret-guard` 15, `needs-you-gate` 13, `chrome-secret-redact` 5 (synthetic fixtures). CI runs the same script on Linux and macOS with Python 3.10, 3.12 and 3.13.

## License

MIT. See [LICENSE](LICENSE).

---

Built by [Playground Giants](https://playgroundgiants.com) · [@j1mmyhackett](https://x.com/j1mmyhackett)

本文档为研究用途的原文存档，版权归原方。
