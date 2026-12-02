# 源文归档｜game-skills：来自真实 Godot 4 + Rust 项目的 8 个 Claude Code skills

## 元信息

- **原始URL**：https://github.com/Invictus2076/game-skills
- **README 原文**：https://raw.githubusercontent.com/Invictus2076/game-skills/HEAD/README.md
- **抓取日期**：2026-12-02（curl 直取 raw README 逐字；页面框架未存）
- **GitHub API 元数据**（2026-12-02 核查）：创建于 2026-11-30T07:19:14Z，最后 push 2026-11-30T07:19:22Z，stars 0
- **License**：MIT（README 标明）
- **类型**：开源仓库 / Claude Code skills 集合（每 skill 一个独立 plugin）
- **关联条目**：2026-12-02 详尽「AI 应用实践与开源工具链」条目 41
- **去重注记**：与本日另一归档 `sources/2026-12-02-claude-gamedev-skills.md`（ThiinkMG/claude-gamedev-skills，参考文档站）**非同一仓库**，两者互为参照。
- **窗口口径**：仓库创建 2026-11-30，在本日窗口内
- **存档目的**：防 link rot；README 全文逐字存档供后续检索与 skills 设计参考

## 借鉴要点

1. 出自一个真实项目（Godot 4 前端 + Rust 确定性模拟核的港湾小镇 builder），每条 skill 都是实战提炼而非理论清单——与本团队「实验先行、沉淀收敛」同构。
2. 8 个 skill 各自成 plugin，独立安装：`claude plugin marketplace add Invictus2076/game-skills` + `claude plugin install <name>@game-skills`。
3. 测试三件套可直接借鉴：godot-rust-architecture（GDExtension + 确定性模拟 + 数据驱动包）、golden-port-tests（逐字段 golden 测试 + simulation-fact tests）、deterministic-screenshot-tests（冻结时钟 + CLI flag 播种场景 + per-machine 基线 + headless 自测）。
4. game-performance-budgets 把 GPU time per pass、主线程、输入延迟、启动、内存做成带里程碑 profiling 的预算表——比「优化感觉」更可执行。
5. 手感与体验 skill：placement-feedback（放置反馈链：contact squash→世界一分钟后再回应）、building-sounds（五层声 contact/body/settle/tone/space，随手势速度适配）、game-accessibility（视觉/听觉/敏感度/运动/晕动/光敏/认知表）、cozy-loop-design（wishes 代货币、温和结局、无教学关 onboarding）。

## 原文全文存档（逐字）

> 以下为 2026-12-02 curl 直取 raw README 逐字内容；页面框架（HTML、徽章、图片渲染）未存档。
# game-skills

**8 Claude Code skills taken from real projects, not written from scratch.** They come from a calm harbour-town builder with a Godot 4 front end and a Rust simulation core. Each skill captures the parameters that worked, the bugs that cost a day, and the checklists that came out of them.

**Each skill is its own plugin**, so you install only the ones you want.

## Install

```sh
claude plugin marketplace add Invictus2076/game-skills
claude plugin install godot-rust-architecture@game-skills   # any skill name from the table below
```

Or, inside a session, run `/plugin marketplace add Invictus2076/game-skills` and browse them in `/plugin`.

Installed skills load on their own when a task matches their description. You can also run one directly, for example `/godot-rust-architecture:godot-rust-architecture`.

## Games: Godot + Rust and game feel

From a calm harbour-town builder with a Godot 4.7 front end and a Rust simulation core.

| Skill | What it covers |
|---|---|
| [`godot-rust-architecture`](plugins/godot-rust-architecture/skills/godot-rust-architecture/SKILL.md) | Godot 4 presentation over an engine-independent Rust simulation core via GDExtension, with deterministic simulation and data-driven packs. |
| [`golden-port-tests`](plugins/golden-port-tests/skills/golden-port-tests/SKILL.md) | Golden tests that hold a port or rewrite to the original implementation, field for field, plus simulation-fact tests. |
| [`deterministic-screenshot-tests`](plugins/deterministic-screenshot-tests/skills/deterministic-screenshot-tests/SKILL.md) | Screenshot regression for games: frozen clock, seeded scenes from CLI flags, per-machine baselines and headless engine self-tests. |
| [`game-performance-budgets`](plugins/game-performance-budgets/skills/game-performance-budgets/SKILL.md) | Performance budgets for games: GPU time per pass, main thread, input latency, start-up, memory, with presets and milestone profiling. |
| [`placement-feedback`](plugins/placement-feedback/skills/placement-feedback/SKILL.md) | An ordered feedback chain for placing and removing things in builder games, from contact squash to the world answering a minute later. |
| [`building-sounds`](plugins/building-sounds/skills/building-sounds/SKILL.md) | Five-layer building sounds (contact, body, settle, tone, space) that adapt to gesture speed and stay pleasant after thousands of repeats. |
| [`game-accessibility`](plugins/game-accessibility/skills/game-accessibility/SKILL.md) | A must-have accessibility table for games: vision, hearing, sensitivity, motor, motion, photosensitivity and cognition. |
| [`cozy-loop-design`](plugins/cozy-loop-design/skills/cozy-loop-design/SKILL.md) | Core-loop design for calm builders: wishes instead of currencies, a gentle ending, tutorial-free onboarding and respectful inspirations. |

## License

MIT, see [LICENSE](LICENSE).

---

本文档为研究用途的原文存档，版权归原方。
