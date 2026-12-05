# 源文归档｜Godot Foundation 获捐 W4 Games 主机移植技术：导出模板 MIT 开源（12-04 官方新闻）

## 元信息

- **原始URL**：https://godotengine.org/article/godot-foundation-receives-donation-of-console-porting-technology-from-w4-games/
- **抓取日期**：2026-12-05（curl 直取页面后 python3 -I 剥标签取正文，逐字；页面框架/图片未存）
- **GitHub API 元数据**（仓库类必填）：不适用（官方新闻页，非仓库）
- **License**：不适用（新闻文本；文中移植中间件的授权模式见要点）
- **类型**：文章 / 引擎官方公告（Godot Foundation × W4 Games 联合署名）
- **关联条目**：daily/2026-12-05.md 条目 30；详尽版 daily/details/2026-12-05-game-practices.md
- **窗口口径**：文章落款 4 December 2026，在窗口内；HN 提交 2026-12-04T06:11Z（6 pts）
- **收录边界**：未覆盖移植工具实际能力边界（文章未给技术细节）；中间件仅向持主机厂商授权的开发者开放，不代表「人人可用」；2027 年 rollout 前一切以实际发布为准；团队未验证任何环节
- **存档目的**：防 link rot；Godot 商业化最大短板（主机出口）被补齐的一手声明，团队中长期上主机路线的可行性依据

## 借鉴要点

1. 核心事实：W4 Games 把投了数百万美元、5 年工程的主机移植中间件（源码+工具链+基础设施完整所有权）捐给 Godot Foundation；此前已用它在数十款 Godot 游戏上过审主机。
2. 授权结构值得注意（对商业判断关键）：导出模板（export templates）由 Foundation 接手维护并公开源码、MIT 许可、免费；移植中间件本身仍只对持 PlayStation/Xbox/Nintendo 厂商授权的开发者开放——开源的是外围，机密平台层按厂商规则走。
3. 时间线与范围：项目处过渡期，2027 年内 rollout；PS5 与 Xbox Series X|S 近期支持，Switch 在积极推进；W4 Games 留任推荐企业服务伙伴（工程支持/咨询/定制）。
4. 对团队的意义：近期（Steam/itch.io）无影响；中长期若出主机版，Godot 4.x 路线从「基本不可行（需 W4 商业合同）」变为「Foundation 官方通道、零软件许可费」——引擎选型风险评估表应更新这条。
5. 生态信号：与 12-03 forma、godot-cef 等对照，Godot 商业基础设施在加速收敛到 Foundation 手里；后续盯 Foundation 仓库里 export template 源码公开的 commit/PR 作为落地进度锚点。

## 原文全文存档（逐字）

> 以下为 2026-12-05 抓取的官方公告正文逐字文本（curl 直取后剥离导航/样式）；页面框架与图片未存档，正文未作任何改写。

This blog post is the result of a collaboration.
Godot Foundation Receives donation of console porting technology from W4 Games
By:
Godot Foundation
4 December 2026
News
The
Godot Foundation
and
W4 Games
are pleased to announce that W4 Games has donated its commercial console porting technology to the Foundation. This major contribution will allow the Godot Foundation to make console porting tools available free of charge to authorized developers. The Foundation will thus be able to provide support for PlayStation®5 and XBOX Series X|S consoles in the near future and it is actively working on being able to do this also for Nintendo Switch™ consoles.
W4 Games has invested millions of dollars and five years of engineering work into developing this porting middleware, which have already helped bring dozens of Godot games to consoles. The donation transfers ownership of the complete technology, including its source code, associated tooling, and infrastructure, to the Godot Foundation.
The Godot Foundation is very grateful to W4 Games for this gift to the Godot community. As the original developer of this technology, W4 Games will also remain the Foundation’s recommended enterprise service partner for the console porting technology, offering professional engineering support, consulting, and customization to developers who need additional assistance.
The Godot Foundation will take over maintenance and improvement of the export templates and provide access to their source code, free of charge and under the MIT license (except for elements that are subject to other licenses). Access to the porting middleware will be restricted to developers who are licensed by the relevant console manufacturer.
The project is currently in a transition phase and will be rolled out sometime in 2027. Interested studios, publishers and porting houses are encouraged to contact the Godot Foundation at
[email protected]
for further information.
By removing software licensing costs for console porting technology, this initiative will help more Godot developers reach console audiences and expand the commercial opportunities available to their games.
The Godot Foundation is a Dutch non-profit organization that financially supports the Godot Project, an open source game engine, organizes its software repository and promotes the project throughout the world.
W4 Games is a commercial company founded by key members of the Godot Project and is the leading enterprise services provider in the Godot ecosystem. W4 Games provides engineering expertise to larger game studios as well as tech and industrial companies to successfully develop, release and scale their Godot games and products.

本文档为研究用途的原文存档，版权归原方。
