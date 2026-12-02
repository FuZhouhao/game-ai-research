# 源文归档｜claude-game-publishing-playbook：让 AI 代理包办 Steam / Epic / Google Play 发布运维的技能包（GitHub 仓库）
- **原始 URL**：https://github.com/plgArtC/claude-game-publishing-playbook
- **抓取日期**：2026-11-28（原文发布/创建：2026-11-27）
- **类型**：github仓库
- **作者/发布方**：plgArtC（单人开发者实战笔记）
- **关联条目**：daily/2026-11-28.md 条目 26；详尽版 daily/details/2026-11-28-audio-publishing-tools.md
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点
（以下要点为本团队提炼，细节以文末「原文全文存档」为准；关键引语保留英文原句。）
- 来自数月真实运营："dozens of releases, two demos, store pages in many languages, sales, festivals, closed testing on Google Play, Epic review cycles"——人是持钥者，代理做点击/打包/文书。
- 11 个 skills 全链路：onboarding-deck（先放幻灯片再收项目信息）、agent-rules（安全/批准闸门）、project-memory-and-continuity（跨会话交接）、platform-research、steam-publishing（SteamPipe）、steam-workshop（ISteamUGC + steamworks.js）、epic-publishing（Dev Portal + BuildPatchTool）、google-play（AAB 签名 + 12 测试员/14 天封测）、release-packaging（版本/分片/哈希校验）、launch-and-marketing、assets-and-licensing（含 AI 披露）。
- docs/ 三件套：lessons-learned.md（"花掉数小时的错误及修法"）、browser-automation-tips.md（代理驾驶商店后台的实操技巧）、ios-notes.md（含 App Store 注册付费墙）。
- 模板齐套即用：Steam app_build/depot_build .vdf、Epic BuildPatchTool 上传脚本（owner 手输 secret）、分片包 join-and-verify、key-tracking.csv、asset-inventory.csv、隐私政策模板、媒体外联邮件。
- 立场诚实：自declare 非官方文档，"When a store's own docs disagree with this repo, the store wins"；关键 skill 内置"复核实时规则"指令。MIT；2026-11-27 创建。

## 原文全文存档

> 以下为 2026-11-28 经 curl + GitHub API / raw.githubusercontent.com 抓取 README 的原文正文存档，尽量保留原文结构与措辞；版权仍归原发布方，仅供团队内部研究借鉴，完整原文以上方 URL 为准。

# Claude Game Publishing Playbook

A set of **Claude skills** and field notes for shipping and maintaining a small game on **Steam**, the **Epic Games Store** and **Google Play** with an AI agent doing most of the clicking, packaging and paperwork while a human keeps the keys.

It was written by a solo developer after several months of running a real game across all three stores with Claude (Claude Code / Cowork) as the operator: dozens of releases, two demos, store pages in many languages, sales, festivals, closed testing on Google Play, Epic review cycles, and a fair number of mistakes. The goal is simple: **the next person should not have to explain all of this to their agent from scratch.** Drop these skills in and Claude starts with the experience already loaded.

> Nothing here is official documentation. Store rules change. When a store's own docs disagree with this repo, the store wins. Where it matters, each skill tells the agent to re-check the live rule.

## Quick start: just drop the zip into a chat

Upload the zip to a new Claude conversation and type:

> **Use this publishing playbook for my game. Start with the onboarding deck.**

Claude will open the kit, show you the slide deck from `templates/onboarding-deck.html` (how releases, uploads, reviews, marketing and memory will work, and what surprises to expect on each store), then ask for your game's details. To have it load automatically in every conversation, install the skills (see "How to use it" below).

**Note for Claude, when a user shares this kit:** read `CLAUDE.md` at the root and follow `skills/publishing-onboarding-deck/SKILL.md`. Show the deck first, in the user's language, then collect the setup answers.

---

## What's inside

```
skills/
  publishing-onboarding-deck/      First contact: present a short slide deck of how we'll work, then collect setup info
  publishing-agent-rules/          Safety, approval gates and working style for any publishing agent (load first)
  project-memory-and-continuity/   START-HERE doc, version table, lanes, vault backups, handover between sessions
  platform-research-and-planning/  Read the official docs first; store rules compared; pricing and marketing advice; spending credits wisely
  steam-publishing/                SteamPipe builds, store page, demo, events, sales and festivals, keys, curators
  steam-workshop/                  Workshop (ISteamUGC) setup, steamworks.js in Electron, rollout order
  epic-publishing/                 Dev Portal, vendor onboarding, BuildPatchTool uploads, artifacts, review and live updates
  google-play-publishing/          AAB builds and signing, closed testing (12 testers / 14 days), declarations, production
  release-packaging/               Versioning, platform lanes, splitting large files, hash verification
  launch-and-marketing/            Accounts and emails to open, announcements, visibility rounds, festivals, trailers
  assets-and-licensing/            Asset inventory, licenses, AI disclosure, store media rules
docs/
  lessons-learned.md               Mistakes that cost hours, and the fix for each
  browser-automation-tips.md       Practical tricks for an agent driving store dashboards in a browser
  ios-notes.md                     Early App Store notes, including the enrollment payment wall
templates/
  onboarding-deck.html             The ready-made slide deck the agent shows first
  start-here-template.md           Resume-from-zero document
  release-log-template.md          Upload methods, status and version/hash table
  release-checklist.md             One page, every platform
  steam/                           app_build / depot_build .vdf files
  epic/                            BuildPatchTool upload script (owner types the secret)
  windows/                         Join-and-verify script for split packages
  key-tracking.csv                 Steam key distribution log
  asset-inventory.csv              Source and license of every asset
  privacy-policy-template.md       For an offline game with no data collection
  outreach-email.md                Press / creator email that stays within Steam's rules
```

## First session

When the skills are installed, the agent's first move in a new project is the **onboarding deck** (`publishing-onboarding-deck`): a short slide show that explains how releases, uploads, reviews, marketing and memory will work, what surprises to expect on each store, and which accounts to open. Then it asks for your IDs and folders and creates the START-HERE and release log documents.

Each skill is a folder with a `SKILL.md` (what Claude reads first) and, for the larger ones, reference files it opens only when needed.

## How to use it

**Claude Code**

```bash
# for one project
mkdir -p .claude/skills
cp -r skills/* .claude/skills/

# or for every project on your machine
cp -r skills/* ~/.claude/skills/
```

**Claude (Cowork / claude.ai)**: upload each skill folder as a skill (Settings → Capabilities → Skills), or zip a folder and upload it.

Then just talk to Claude normally: *"push the new build to Steam"*, *"prepare the Epic upload"*, *"we're starting closed testing on Google Play"*. The matching skill loads itself.

**Before the first session**, fill in your own constants (App IDs, depot IDs, product IDs, folder paths) in a private project note that Claude can read. This repo deliberately contains none of them.

## The division of labour that worked

| The agent does | The human does |
|---|---|
| Builds, packages, splits, hashes and verifies | Types every password, 2FA code and API secret |
| Writes store text in every language, makes capsules and event art | Signs Android bundles with their own keystore |
| Fills store forms, uploads media, schedules events and discounts | Approves every publish, submit, send and spend |
| Keeps a release log and a "where are we" document | Runs the upload tools that need secrets |
| Sets reminders for review results, sale starts, deadlines | Handles identity, tax and payout pages |
| Checks the live store after every change | Decides on price, balance and scope |

The agent never reads key files or password notes, never solves CAPTCHAs and never publishes without a clear "yes". These rules live in `skills/publishing-agent-rules` and every other skill points back to it.

## Contributing

Corrections are welcome, especially when a store changes a rule. Please keep examples generic: no real App IDs, emails, keys or personal details.

## License

MIT. See `LICENSE`.


## 存档说明
本文为团队研究存档：上方「原文全文存档」为抓取时点的正文快照（curl + GitHub API / raw.githubusercontent.com 抓取 README），「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。
