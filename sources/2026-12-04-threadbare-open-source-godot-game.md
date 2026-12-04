# 源文归档｜threadbare（Endless Access）：开源协作叙事 Godot 游戏（pre-alpha 每 2–3 周发布，REUSE 许可标注）

## 元信息

- **原始URL**：https://github.com/endlessm/threadbare
- **README 原文**：https://raw.githubusercontent.com/endlessm/threadbare/HEAD/README.md
- **抓取日期**：2026-12-04（curl 直取 raw README 逐字；页面框架、图片未存）
- **GitHub API 元数据**（2026-12-04 核查）：endlessm/threadbare 创建于 2025-03-03T11:08:00Z，最后 push 2026-12-03T18:51:09Z，stars 210，GDScript，License MPL-2.0，topics：coding-education / godot / godot4 / godotengine / rpg
- **Release**：v0.2.5（2026-11-25，窗口外）；README 自述每 2–3 周发 pre-alpha，Web 端 play.threadbare.game + /branches/ 分支预览持续可玩
- **License**：MPL-2.0（代码）+ CC-BY-SA-4.0（原创美术/叙事资产），仓库用 REUSE 标注逐文件声明
- **类型**：开源仓库 / 开源游戏项目（协作叙事 RPG，Godot 4，社区共建）
- **关联条目**：daily/2026-12-04.md 条目 25；详尽版 daily/details/2026-12-04-game-practices.md
- **窗口口径**：长期项目（2025-03 创建），最近一次 Release 在窗口外，以窗口内 push（2026-12-03T18:51:09Z）与持续发布节奏为收录锚点，README 为当前版本
- **收录边界**：游戏本体不含 AI 玩法（lane ④ 非 AI 游戏实践收录）；社区贡献流程、资产许可逐文件标注情况以 README 自述为准未逐条核验
- **存档目的**：防 link rot；团队 Steam+itch.io 发布准备期的开源游戏工程样本——Git LFS 大资产管理、REUSE 机器可读许可标注、Web 分发、每 2–3 周 pre-alpha 节奏、UGC 任务设计与社区运营结构

## 借鉴要点

1. 大资产与许可的工程化解法：Git LFS 管美术/音频大文件 + REUSE 机器可读许可标注（SPDX 文件头 / `.license` 旁文件 / REUSE.toml）——比团队「大资产不进 Git」规约更进一步：资产进库但许可状态可被脚本全量校验，开源游戏可直接照抄。
2. 持续可玩发布节奏：每 2–3 周一个 pre-alpha + Web 即玩（play.threadbare.game，按分支 /branches/ 预览）+ Flathub 打包——对应团队 exp→Demo 流程，「每轮实验都产出可玩包」的成熟先例。
3. UGC 任务分层：社区非正典 StoryQuest 与正典任务并存、规划中的 LoreQuests 承接用户生成叙事——协作叙事游戏的社区内容进主线方式，做创意工坊/UGC 时可参照。
4. 社区运营结构完整：good first issue 标签引流、GitHub Discussions 分区（ideas/show and tell/q&a）、Discord——2 人以上小团队开源协作入口的标配配置。
5. 许可组合模板：MPL-2.0（代码，文件级 copyleft）+ CC-BY-SA-4.0（资产）+ REUSE 标注——团队未来开源游戏脚手架的许可结构直接可用。

## 原文全文存档（逐字）

> 以下为 2026-12-04 curl 直取 raw README 逐字内容；页面框架（徽章、图片渲染）未存档。

# Threadbare

A story-driven, collaborative game where players don’t just explore a world—they co-create it. In Threadbare, players rebuild a world unraveling at the seams by recovering knowledge, crafting stories, and designing characters, quests, and cultures drawn from their own lives.

**Threadbare is currently in pre-alpha** and being used in select learning programs as a scaffolded learning experience. Learners create non-canon StoryQuests that live alongside the canon narrative. In the future, contributors will be able to contribute canon LoreQuests to the core narrative of Threadbare.

[Play the current pre-alpha release of Threadbare](https://play.threadbare.game/), or [play development versions](https://play.threadbare.game/branches/). New pre-alpha releases are published every 2–3 weeks.

<a href="https://flathub.org/apps/org.endlessaccess.threadbare">
  <img width="240" alt="Get it on Flathub" src="https://flathub.org/api/badge?locale=en"/>
</a>

## Help Build Threadbare!

Threadbare is open source! We invite interested learners, educators, or game developers to follow along with its development and get involved where possible. The core team determines the overall game design and direction (ensuring it serves both players and learners), but anyone can join the community to find a place to help out:

- [Share playtest feedback](https://github.com/endlessm/threadbare/discussions/categories/playtest-feedback)
- [Ask and answer questions](https://github.com/endlessm/threadbare/discussions/categories/q-a)
- [Browse good first issues](https://github.com/endlessm/threadbare/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22good%20first%20issue%22) to find something to tackle
- [Join our Discord](https://discord.gg/mNtzvvaFXF) to discuss the project with the team in real-time

Threadbare's code, comments, and development discussion are written in English.
If English is not your first language, don't worry: it's not the first language
for about half of the core team at Endless Access either, and we will be happy
to hear from you.

(We hope to add translations for the game itself in the medium term.)

## Getting the Source Code

Threadbare uses Git Large File Storage (LFS) to store large assets, such as
music and artwork. You must [install and configure Git
LFS](https://github.com/endlessm/threadbare/discussions/772) before you clone
the Threadbare repository.

## License

Threadbare's original source code in Threadbare itself is covered by [Mozilla
Public License Version 2.0](./COPYING).

Threadbare's original assets are covered by [Creative Commons
Attribution-ShareAlike 4.0 International](./LICENSES/CC-BY-SA-4.0.txt).

Threadbare includes third-party assets and addons that are covered by different
licenses. Using the [REUSE](https://reuse.software/) specification, all files in
the repository are labelled with their license in a machine-readable way,
through a combination of comments in the files themselves, supplementary
`.license` files, and [REUSE.toml](./REUSE.toml).

<!--
SPDX-FileCopyrightText: The Threadbare Authors
SPDX-License-Identifier: MPL-2.0
-->

---

本文档为研究用途的原文存档，版权归原方。
