# 源文归档｜quest-system：Godot 4.4+ 模块化任务系统插件（窗口内刚发布 2.0.3.4_4）

## 元信息

- **原始URL**：https://github.com/shomykohai/quest-system
- **README 原文**：https://raw.githubusercontent.com/shomykohai/quest-system/HEAD/README.md
- **抓取日期**：2026-12-04（curl 直取 raw README 逐字；页面框架、图片未存）
- **GitHub API 元数据**（2026-12-04 核查）：创建于 2023-09-03T15:29:00Z，最后 push 2026-12-03T22:30:25Z，stars 480，GDScript，MIT，topics：game-development / gamedev / gdscript / godot / godot-4 / godot-addons / godot-engine / godot-plugin / quest-manager / quest-system / quests-addon
- **Release**：2.0.3.4_4，发布于 2026-12-03T22:30:26Z（窗口内发布，与 push 同秒）
- **License**：MIT
- **类型**：开源仓库 / Godot 插件（任务系统 addon）
- **关联条目**：daily/2026-12-04.md 条目 1；详尽版 daily/details/2026-12-04-open-toolchain.md
- **窗口口径**：2023 年起长期维护的项目；本档以窗口内的 2.0.3.4_4 发布（2026-12-03T22:30:26Z）为收录锚点，README 为当前 main 分支版本
- **收录边界**：面向 Godot 4.4+（4.0–4.3 需切 v1.x 分支）；团队实机 4.7.2 未实测（README 声明 4.4+ 兼容，接入前需本机冒烟）；只管任务状态/序列化/本地化的插件层，不含任务内容设计
- **存档目的**：防 link rot；团队任务/剧情系统选型候选，记录其 API 设计（全类型化、CSV+POT 本地化、GDUnit4 测试）与生态（awesome-godot 收录、Pandora 集成教程）供实现参考

## 借鉴要点

1. 定位「最小而模块化」：任务为 Resource、单例完全可自定义、与其他 addon 兼容——比一体化剧情框架侵入性低，适合按需挂进团队现有 autoload 结构，而不是被框架接管场景结构。
2. 工程质量信号齐全：API 全 typed（类型安全）、CSV + POT 双本地化管线、序列化/反序列化开箱即用、GDUnit4 测试覆盖——本地化、存档、测试三项都对应团队规约里的现成轮子。
3. 4.4+ / v1.x 双线维护：Godot 4.0–4.3 用户走 v1.x 分支，main 跟进 4.4+；团队 4.7.2 直接用 main，接入前照例先 `godot --headless` 冒烟（runbook 有现成路径）。
4. 学习路径完整：官方 wiki（shomykohai.github.io/quest-system/）+ 两个示例工程（quest-system-example 基础版、advanced-quest-system-example 演示与 Pandora 等插件集成）+ Trobugno 视频教程（youtu.be/bc_lB8LNup0）。
5. 安装零依赖：下载 zip 拷 `addons/` 目录进工程即可；awesome-godot 收录背书。

## 原文全文存档（逐字）

> 以下为 2026-12-04 curl 直取 raw README 逐字内容；页面框架（徽章、图片渲染）未存档。

<h1  align="center">
<image src="./icon.svg" alt="QuestSystem" width=128><br>
📜 QuestSystem 📜
</h1>

[![Awesome](https://awesome.re/badge.svg)](https://github.com/godotengine/awesome-godot)
[![BSkyShomy](https://img.shields.io/badge/-shomy-1185FE?style=flat&logo=bluesky&logoColor=white&labelColor=1185FE)](https://shomy.bsky.social)
[![GodotEngine](https://img.shields.io/badge/-Godot%204-250a78?style=flat&logo=godotengine&logoColor=white&labelColor=250a78)](https://godotengine.org/)

# QuestSystem for Godot 4.4+

QuestSystem is a minimal, powerful and modular addon for [Godot 4.4+](https://godotengine.org/) that simplifies the creation of custom quest, with an easy to use API, resource based quests and completely compatible with other addons with its modularity.

For the Godot 4.0-4.3 version, switch to the v1.x branch.

## Features

* ✨ Easy to use API
* 🛠️ Support for custom quests
* 🗃 Completely modular and customizable singleton
* ⚖️ Fully typed API for type safety
* 🌐 Support for CSV and POT localisation
* 🗃️ Easy serialization & deserialization
* 🧪 Tested API with [GDUnit4](https://github.com/MikeSchulze/gdUnit4)

## Installing

1. Download a [copy](https://codeload.github.com/shomykohai/quest-system/zip/refs/heads/main) of the addon
2. Copy the `addons` folder from the downloaded file to your project directory

## Documentation

You can find more detailed documentation on the [wiki](https://shomykohai.github.io/quest-system/) page.

Main pages:

* [How to install the addon](https://shomykohai.github.io/quest-system/#/installing)
* [Localisation](https://shomykohai.github.io/quest-system/#/translations)
* [API](https://shomykohai.github.io/quest-system/#/api/)

## Examples

Additionally you can find a basic example project on the [quest-system-example](https://github.com/shomykohai/quest-system-example) repo,<br>
and a more advanced project on the [advanced-quest-system-example](https://github.com/shomykohai/advanced-quest-system-example) (Note: This one integrates other addons with QuestSystem).

## Video guides

* [How to create a quest with Quest System and Pandora | Arkaruh's Tale](https://youtu.be/bc_lB8LNup0) by Trobugno

<a href="https://youtu.be/bc_lB8LNup0"><img src="docs/assets/videos/trobugno_qs_pndr.jpg" width=512></a>

## License

This project is under the MIT license, see [LICENSE](LICENSE)


---

本文档为研究用途的原文存档，版权归原方。
