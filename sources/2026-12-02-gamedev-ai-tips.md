# 源文归档｜gamedev-ai-tips：与 AI 结对做游戏的实战规则集（Claude Code skill）

## 元信息

- **原始URL**：https://github.com/saturadev/gamedev-ai-tips
- **README 原文**：https://raw.githubusercontent.com/saturadev/gamedev-ai-tips/HEAD/README.md
- **抓取日期**：2026-12-02（curl 直取 raw README 逐字；页面框架未存）
- **GitHub API 元数据**（2026-12-02 核查）：创建于 2026-12-01T13:07:41Z，最后 push 2026-12-01T18:07:39Z，stars 2
- **License**：MIT（README 标明）
- **类型**：开源仓库 / Claude Code skill + 实践规则清单
- **关联条目**：2026-12-02 详尽「AI 应用实践与开源工具链」条目 46
- **口径注记**：仓库 description 写 "ten working rules"，但 README 正文实含 **11 条** agent 规则 + 3 条给人（非进 skill）的规则——以 README 为准。
- **窗口口径**：仓库创建 2026-12-01，在本日窗口内
- **存档目的**：防 link rot；README 全文逐字存档供后续检索与团队 AI 工作流规约参考

## 借鉴要点

1. 11 条 agent 规则里最能对齐本团队规约的：从问题出发不要从画面出发；不写代码注释；复杂特性先深度研究、研究前不决策；先粗糙后变好；多变体由人挑；不给时间预估；每个任务单独方法；修正堆积时重启（重开上下文而非无限修补）；在极限处打磨；用代码找异常不用肉眼读。
2. 三条「给人不进 skill」的规则价值更高：①提示词每个字都重要——给问题 + 症状 + 查因要求 + 质量线，**不喂现成解法**（原文示例 "players say the character sometimes falls through the floor after a jump. find out why and make it f**king great"）；②开 code mode：code mode + exec 型 MCP 把多个动作合并成单脚本（示例：6 个动作 1 次请求）；③保持 auto-compact 开（/config，上下文满自动摘要续跑不中断）。
3. 与本团队现状的对照点：本团队 ~60 skills + 9 个 godot 专项代理已是重装配，此仓库反过来证明「轻规则清单 + 好 prompt 纪律」同样成立，可作为规约回写时的反面校准。

## 原文全文存档（逐字）

> 以下为 2026-12-02 curl 直取 raw README 逐字内容；页面框架（HTML、徽章、图片渲染）未存档。
# gamedev-ai-tips

A skill for Claude Code and other agents that read `SKILL.md`: eleven working rules for making games with AI coding
agents, in Unity or any other engine. The agent follows them itself and corrects your requests when they break one:
ask it for code comments or a time estimate, or name a fix before anyone knows the cause, and it shows a better version
before it starts.

1. Start from the problem, not the frame
2. No code comments
3. Deep research for every complex feature
4. No decisions before research
5. Rough first, then better
6. Several variants, you pick
7. No time estimates
8. Every task gets its own approach
9. When corrections pile up, restart
10. Polish at the limit
11. Find anomalies with code, not by reading

## Three more tips for you

These are about how you work, so they are not in the skill.

**Every word in a prompt matters.** How you write the prompt changes the result a lot. Give the problem, the symptom,
an ask to find out why, and a quality bar. Don't hand the agent a ready-made solution.

```
players say the character sometimes falls through the floor after a jump. find out why and make it f**king great
```

**Turn on code mode.** In Claude Code, use code mode and MCP servers with an exec mode. The agent then batches its
actions into one script instead of one tool call per action: six actions in one request instead of six.

**Keep auto-compact on.** In Claude Code, open `/config` and check that Auto-compact is on. When the context fills
up, the session summarizes itself and keeps going instead of stopping in the middle of a long task.

## Install

Tell your coding agent:

```
Install the skill from https://github.com/saturadev/gamedev-ai-tips
```

For the agent: copy the `gamedev-ai-tips/` folder into the skills folder (Claude Code: `~/.claude/skills/` for all
projects, or `.claude/skills/` in one project). It then loads on its own, or with `/gamedev-ai-tips`.

## License

MIT

---

本文档为研究用途的原文存档，版权归原方。
