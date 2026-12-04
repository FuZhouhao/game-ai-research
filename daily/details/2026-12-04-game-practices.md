> 速览索引：../2026-12-04.md 第四节「非 AI 优秀游戏实践」（条目 25~31）；本文是该节的详尽展开；源文原文归档见 sources/ 下 2026-12-04-*.md。
> 纪律：抓取窗口 ≥2026-12-03T01:00Z（北京 12-03 09:00），原文发布在窗外的条目按其档案内的窗内锚点时间自注口径；每条「原文引文」逐字摘自对应 sources/2026-12-04-*.md 的「原文全文存档（逐字）」区，英文原样保留、不得改写；只录侦察时实际抓到的内容，缺失处明确写「未及抓取」，禁止编造补齐。

# 2026-12-04 详尽情报｜非 AI 优秀游戏实践（条目 25~31）

**主线综述**：本窗口（2026-12-03~12-04）非 AI 游戏实践侧可归为三层。工程层：threadbare 与 samenland 给出两个互补的开源游戏仓库样本——前者示范「资产进库但许可可校验」（Git LFS + REUSE 逐文件机器可读标注 + 每 2–3 周一个 pre-alpha 的持续可玩节奏），后者示范「状态是推导的不是存储的」确定性架构与 AGENTS.md 随目录放置的 AI 协作仓库组织法。方法论层：DromEd 访谈把 28 年前的工具忠告（给用户 CLI 与脚本、别自己写 undo、可视化必须同期立项）直接对到团队薄 MCP「只传参数 + CLI 优先」规约与 CI 快反馈的投资逻辑上。发行层：Horses、Switch 2 三形态算账、Xbox 成就堆叠三案并读是同一句话——平台规则由平台单方掌握且持续收紧，小团队的对策是备份渠道预案、发行形态算账与成就结构合规；工作室集体（条目 31）再补上渠道与资金之外的第四个变量：组织形态。

## 条目 25｜threadbare — 开源协作叙事 Godot 游戏（Endless Access，pre-alpha 每 2–3 周发布）

- **类型**：非 AI 游戏实践（开源协作叙事 RPG，Godot 4 / GDScript，社区共建）
- **来源 URL**：https://github.com/endlessm/threadbare
- **抓取日期**：2026-12-04
- **建议分级**：值得深挖

### 背景定位
Endless Access（Endless OS 背景）的开源协作叙事游戏：玩家不只探索世界，而是共同创造——在正典叙事旁创建自己的非正典 StoryQuest，恢复知识、crafting stories、设计角色/任务/文化。目前处于 pre-alpha，并在 select learning programs 中被用作脚手架式学习体验；未来规划中的 LoreQuests 让贡献者向核心正典叙事提交内容。对非 AI 线的价值不在玩法而在工程：它是本窗口内最完整的「开源游戏仓库规范」活样本。窗口口径自注：项目 2025-03-03 创建，最近一次 Release v0.2.5（2026-11-25）在窗外，以窗内 push（2026-12-03T18:51:09Z）与 README 自述的持续发布节奏为收录锚点，README 为当前版本。210★，MPL-2.0（GitHub API 口径）+ 原创资产 CC-BY-SA-4.0。

### 机制与数据
- 发布节奏：README 明示每 2–3 周发布一个新 pre-alpha；Web 端 play.threadbare.game 即玩 + /branches/ 分支开发版预览 + Flathub 打包——「每一版都可玩」的持续交付链。
- 资产工程：Git LFS 管音乐/美术等大文件，clone 前必须先安装配置 Git LFS。
- 许可结构：原创代码 MPL-2.0、原创资产 CC-BY-SA-4.0、第三方资产与 addon 各自许可；全仓按 REUSE 规范做机器可读许可标注，三种方式并用（文件内注释、`.license` 旁文件、REUSE.toml）。
- 社区运营：GitHub Discussions 分区（playtest feedback / q&a 等）、good first issue 标签引流、Discord 实时讨论；核心团队定整体设计方向，任何人可参与。
- 语言纪律：代码、注释、开发讨论全英文（README 注明约半数核心团队非英语母语）。
- 档案收录边界：社区贡献流程、资产许可逐文件标注情况以 README 自述为准，未逐条核验。

### 原文引文
> Threadbare's original assets are covered by [Creative Commons Attribution-ShareAlike 4.0 International](./LICENSES/CC-BY-SA-4.0.txt). Threadbare includes third-party assets and addons that are covered by different licenses. Using the [REUSE](https://reuse.software/) specification, all files in the repository are labelled with their license in a machine-readable way, through a combination of comments in the files themselves, supplementary `.license` files, and [REUSE.toml](./REUSE.toml).

中文转注：原创资产按 CC-BY-SA-4.0、第三方素材各自带许可，全仓以 REUSE 规范逐文件做机器可读许可标注——许可状态可被脚本全量校验。

> Threadbare uses Git Large File Storage (LFS) to store large assets, such as music and artwork. You must [install and configure Git LFS](https://github.com/endlessm/threadbare/discussions/772) before you clone the Threadbare repository.

中文转注：大资产（音乐/美术）进 Git LFS，clone 前必须先装好并配置 Git LFS。

### 团队关联
- 团队是 2D 像素小团队 + Godot 4.7.2 2D 非 .NET，threadbare 是同引擎（Godot 4 / GDScript）的开源游戏仓库规范样本：Git LFS 大资产管理 + REUSE 逐文件许可标注 + 代码/资产分许可，对本团队 Gitea+MinIO 大资产规约有直接参照价值——「资产许可状态可被脚本全量校验」可对照 settle_gate 资产审计脚本评估补齐点。
- 「每 2–3 周发 pre-alpha + Web 即玩 + 分支预览」对应团队 exp→Demo（MinIO build-exp）流程的成熟先例。
- 团队处于 Steam+itch 发布准备期：本档与条目 12 BitCraft（Apache 2.0 + 资产 AI 训练禁令）并读，构成开源许可预案的两个模板（分许可+REUSE vs 单许可+使用限制声明）。

### 建议动作
值得深挖：(1) clone 仓库（研究用途）后打 zip 归档进 MinIO research-media/code，抽取 REUSE.toml 与 `.license` 样例各一份，评估在团队 Godot 工程落地的最小改动；(2) 对照 settle_gate 资产审计脚本，起草「许可标注机器可读校验」检查项草案（走 PR 流程，不直接改规约）；(3) 把「每轮实验产出可玩包」对照 exp_pipeline 输出物，写进实验工单验收方式示例。

## 条目 26｜samenland — 无引擎 2:1 等距共享定居点模拟（状态是推导的不是存储的）

- **类型**：非 AI 游戏实践（多人共享定居点模拟，Web，无游戏引擎，TypeScript）
- **来源 URL**：https://github.com/retrogames23/samenland
- **抓取日期**：2026-12-04
- **建议分级**：值得深挖

### 背景定位
retrogames23 的共享定居点模拟：北德意志约 1500 年背景的 slow、cozy 多人游戏——在大共享地图上种一颗种子，看着 hamlet 实时生长为 village、market town，最终成为 Hanseatic city；不看它也在长。技术上是「无游戏引擎」的 Web 实现（HTML5 Canvas 渲染器 + TanStack Start/React 19）。对非 AI 线的价值不在功能规模（7★ 早期项目）而在架构宣言：README 写死的仓库级设计原则「game state is derived, not stored」。窗口口径自注：仓库 2026-11-06 创建，以窗内 push（2026-12-04T01:11:58Z）为收录锚点，README 为当前版本；live 实例 samenland.app。许可注意：GitHub API license 字段为 NOASSERTION，README 明示 MIT 且覆盖代码与全部资产——引用其资产前以仓库 LICENSE/README 原文为准。

### 机制与数据
- 推导式状态：镇 = 种子坐标 + 建立时间的纯函数，所有玩家看到完全相同的镇、离线进度一致；生长、村民、货物与事件全部从种子与共享时钟计算，数据库只存玩家决策——存档不膨胀、多人无需状态同步。
- 共享时钟 NPC：四个 regional realms 各有时钟；每个居民有住所、手艺、日常、礼拜日、婚礼、疾病与节庆，全部从共享时钟推导——NPC 生命周期便宜且可复现。
- 渲染：2:1 isometric canvas renderer，sprites 图层 + 夜景窗光图层 + 深度排序遮挡；昼/夜/四季/天气，每 realm 用真实日出日落时间。
- 历史设定层：教会节庆、三圃制轮作、行会、领主宫廷、火灾/洪水/袭掠。
- 工程面：8 语言 i18n（含阿拉伯语 RTL、Hindi、简中、日文）；AGENTS.md 设计文档随目录放置，改游戏逻辑前先读对应目录的规则；Vitest 测试；Supabase 兼容后端 via Lovable Cloud。
- 档案边界：游戏本体无 AI 玩法；README 如实记录开发过程用 Lovable 辅助，作为开发侧 AI 辅助旁证一并记录；架构描述以 README 自述为准，未读源码核验。

### 原文引文
> Design rules for each area are documented in the `AGENTS.md` files throughout the repository — please read them before changing game logic. The key principle: **game state is derived, not stored.** Growth, villagers, goods and events are computed from seeds and the shared clock; the database stores only player decisions.

中文转注：仓库各目录的 AGENTS.md 写明该区设计规则，核心原则是「游戏状态是推导的不是存储的」——生长、村民、货物与事件全部从种子与共享时钟计算，数据库只存玩家决策。

> **Real-time, deterministic growth** – towns are a pure function of their seed position and founding time, so every player sees exactly the same town, even offline.

中文转注：实时确定性生长——镇是「种子位置 + 建立时间」的纯函数，离线玩家看到的镇也完全一致。

### 团队关联
- 「推导式状态」对团队放置/模拟/养成类玩法的存档体积与多人同步是根本性简化；需在 Godot 4.7.2 上评估可行域：纯函数重推导的算力成本、时钟推进粒度、浮点确定性风险（跨平台重推导一致性）。
- 无引擎 2:1 等距 canvas 渲染器可与 Godot 2D 等距方案（TileMap + Y-sort）对比取材——「不引引擎做等距」的参考实现。
- AGENTS.md 随目录放置（进哪个目录读哪份规则）与团队「规约落仓库」（CLAUDE.md / .claude/rules）同款思路，其粒度（每个游戏子系统目录一份设计规则）值得对照。
- 复用其 sprites/音乐/文本前先读仓库 LICENSE 原文确认资产覆盖范围，不凭 API 字段（NOASSERTION）下结论。

### 建议动作
值得深挖：(1) 写一页「推导式存档在 Godot 的可行域」评估（种子选择、时钟粒度、确定性风险），作为 exp 工单候选；(2) clone + zip 归档进 MinIO research-media/code 前先读 LICENSE 原文并留档结论；(3) 把「AGENTS.md 随目录」的粒度写法对照团队 .claude/rules 现状做一次小对照笔记（随下次规约 PR 走流程）。

## 条目 27｜DromEd 与 ShockEd — 《Thief》《System Shock》背后的工具方法论（28 年前）

- **类型**：非 AI 游戏实践（经典工具史访谈，Game Developer 深度特稿）
- **来源 URL**：https://www.gamedeveloper.com/programming/behind-dromed-and-shocked-the-tools-that-made-thief-and-system-shock
- **抓取日期**：2026-12-04
- **建议分级**：仅存档

### 背景定位
Game Developer「经典游戏工具」系列访谈：记者 David Lightbown 访 Looking Glass 设计师/程序员 Marc LeBlanc，讲《Thief》与《System Shock》背后的 DromEd/ShockEd 编辑器与 Dark Engine。窗口口径自注：原文发布 2026-12-01T15:08:23Z 在窗外，以窗内 HN 提交（item 50753012，2026-12-03 21:55 UTC）为锚放宽收录。档案定位：近年少见的经典游戏工具口述史；收录目的是工具程序员方法论与 ECS 前身设计经验，非引擎复刻素材。历史事实以访谈原话为准（系列前四篇访过 John Romero/Tim Sweeney/Chris Norden/NetImmerse 团队）。

### 机制与数据
- 物理令牌版控：SourceSafe 合并不了 DromEd 关卡，团队给每张关卡发一个带名牌的手办（如 "Bafford's Manor"）；对象层级文件的令牌是大脑形 Nerf 橄榄球——改库先抢脑。
- 对象系统 = ECS 的曾祖父：对象只是 ID、无强制属性，属性挂继承树（crate 在 barrel 之下、undead 是生物大类）；贴图也有原型层级——金属网格贴图可继承「什么能附着、踩上去什么声音」。
- Act/React 刺激-响应系统：Ken Levine 构想；整个战斗系统由刺激传播构成（打击 = bash/slash/poke stim、水箭 = 水刺激接触源）；刺激有生命周期（脉冲间隔、强度衰减、触发次数）；响应端叫 receptron。弱点：系统完全不 contemplate rendering，创建时不可见，调试要另想办法。
- 迭代回路：DOS 版无菜单只有命令行，敲 `portalize` 重建渲染几何，大关卡是「真实的一步」；迭代一圈约 5 分钟；全员单色显示器专职挂调试器；多通道日志运行时启停捕获。
- 一引擎两游戏：DromEd 与 ShockEd 本无区别，游戏逻辑在 DLL，改 cam.cfg（"game dark" ↔ "game shock"）即切换游戏；Thief 2 的 DromEd 本质就是 ShockEd。命名梗：Dark Camelot 截成 "dark camel"，编辑器得名于 dromedary 骆驼，cam.cfg = camel.cfg。
- 工具程序员四条忠告：①最不要自己写的是 "undo"，改现成工具或写导出器（Photoshop 当 2D 关卡编辑器、Excel 画格子关卡）；②做新工具前先看旧工具为何那样设计；③拥抱行业 UI 范式（dockable windows）；④给用户 CLI 与脚本能力，宁可多给不可少给。

### 原文引文
> Don't be afraid to let people write code. Give people command line interfaces and let them write scripts. Err on the side of giving people power. Make the thing that makes people stretch a little bit. If you have to rein it in later, that's fine.

中文转注：不要怕让用户写代码——给他们命令行接口、让他们写脚本，宁可多给能力；之后若要收紧，那也没关系。（与团队薄 MCP「只传参数、CLI 优先」的选型逻辑 28 年后同构。）

> The object hierarchy file's token was a Nerf football shaped like a brain. Whenever you wanted to change this database of stuff, you had to get the brain.

中文转注：对象层级文件的版控令牌是一个大脑形 Nerf 球——想改这份数据库，先拿到「大脑」。

### 团队关联
- 第四条忠告是团队「薄 MCP 只传参数 + CLI 优先」规约的原文级先例；①②③可直接当自建工具/skill 评审的 checklist（不重写 undo、先看旧工具、拥抱行业范式）。
- 物理令牌版控直译到现代：二进制关卡/工程文件没有文本合并时，「锁 + 独占持有」仍是现实方案；团队二进制源文件（.blend/.aseprite）走 MinIO 版本化，同理要明确「谁持有谁可写」。
- Act/React 的教训：设计数据驱动的行为系统时，可视化/渲染表现必须同期立项，否则调试成本极高；portalize 之痛对应团队投资逻辑——小团队最该投资的是缩短「改→看结果」回路（headless 冒烟 + CI 快反馈）。
- 对象继承树模型在 Godot 里可用 Resource + 自定义继承结构直接套用（2D 团队可用）。

### 建议动作
仅存档：(1) 四条忠告内化——下次自建 MCP/skill 评审时引本档当 checklist，不新建文件；(2) 「二进制资产谁持有谁可写」记入 MinIO 版本化使用说明的待补项（随下次规约 PR 走流程）。

## 条目 28｜《Horses》— 被 Steam/Epic 拒发后获 GOG 周年版 + Preservation Program（售 1.8 万份，工作室已停运）

- **类型**：非 AI 游戏实践（发行渠道 / 内容政策，小团队发行风险案例）
- **来源 URL**：https://www.rockpapershotgun.com/santa-ragiones-horses-gets-a-special-anniversary-edition-about-a-year-after-being-barred-from-steam-and-the-epic-store
- **抓取日期**：2026-12-04
- **建议分级**：值得深挖

### 背景定位
恐怖游戏《Horses》（Santa Ragione）发行风险案例的完整闭环：2025 年因成人内容规则被 Steam 与 Epic 先后拒绝上架；开发者把角色外观改到「明显超过 20 岁」、申辩性虐待描写非情色/非美化，两平台仍维持原判；约一年后（本窗口 2026-12-03T16:00 UTC，RPS 窗内）GOG 发行周年特别版并进入 Preservation Program。对非 AI 线的价值：这是「主渠道被拒 → 备份渠道承接 → 保存计划」的成体系参照，且给出了残酷的量化结局——拒发不至于卖不动，但足以杀死工作室。收录边界：RPS 单源；Kotaku 对总监 Pietro Righi Riva 的更新访谈未另抓（RPS 已引原话）；当年 Steam/Epic 拒发事件的详细旧报道不在本档范围。

### 机制与数据
- 周年版内容：GOG 发行——原生 macOS build、9 种新语言、玩法改进、原声带与幕后花絮。
- GOG Preservation Program：承诺保持现代硬件可运行 + 玩家遇到问题可由商店方直接提供技术支持——平台方背书的「保存」位。
- 结局数据：被主流渠道拒发的情况下售出 1.8 万份；但 Santa Ragione 于 2025 年底（《Horses》发行后不久）停止运营——团队「都有了真正的工作」，Riva 本人维持「亮灯」状态处理既有合同、目录维护与本次周年版，无活跃或新项目；同时表示团队对《Horses》的 launch 结果与自己的工作「very happy」。
- 内容边界判断：由平台单方掌握，实质让步 + 创作意图申辩均不改判。

### 原文引文
> In the end, despite the developers altering the game to make all the characters visibly over 20 years old and arguing that their portrayals of sexual abuse weren't intended to titillate people or glorify such things, both Steam and Epic stuck to their stances.

中文转注：即使开发者把所有角色外观改到明显超过 20 岁、并论证性虐待描写并非情色或美化，Steam 与 Epic 仍维持拒发立场。

> "I keep the lights on to honor existing contracts, manage the catalogue, do maintenance, and run initiatives like this anniversary edition," he said. "We still work with our longtime collaborators on these things, but there are no active or new projects, and it’s unlikely that will change in the immediate future."

中文转注：Riva 自述靠「亮灯」维持合同、目录维护与周年版这类事项；没有活跃或新项目，短期也不太会变。

### 团队关联
- 团队发行检查单正在起草，本档贡献两条待补项之一——「备份渠道预案」：题材敏感或边界模糊的作品须在立项期评估 Steam/Epic 之外的承接位（GOG/itch），并把 GOG Preservation Program 列入承接选项（附保存承诺与渠道背书）；多渠道上架的材料复用成本一并评估。
- 数字层面：1.8 万份说明拒发 ≠ 卖不动；工作室停运说明拒发足以破坏现金流结构——立项期的内容边界自评应写进检查单，而不是留到送审被拒后。
- 团队作品不含敏感题材时此风险低，但「单渠道依赖」的一般化教训成立：备份渠道是低成本的保险，不是敏感题材专属。

### 建议动作
值得深挖：(1) 在发行检查单草稿新增「备份渠道预案」一节：GOG（含 Preservation Program 门槛与材料要求）/itch 承接位 + 多渠道复用成本；(2) 深挖时补抓 Kotaku 更新访谈与当年 Steam/Epic 拒发旧报道（本档未抓，明确记为未及抓取）。

## 条目 29｜Switch 2 三形态单位经济学 — GKC 是对第三方最贵的发行形态（Kirby GKC $80 vs 数字 $70）

- **类型**：非 AI 游戏实践（发行渠道 / 平台经济学，GameFile 报道的 Eurogamer 转述）
- **来源 URL**：https://www.eurogamer.net/nintendo-game-key-cards-profit-digital-kirby
- **抓取日期**：2026-12-04
- **建议分级**：仅存档

### 背景定位
Eurogamer（2026-12-03T14:45 UTC 窗内）转述 GameFile（Stephen Totillo）报道的 Switch 2 三种发行形态单位经济学。触发事件：任天堂确认 2027 年 Switch 2 独占 Kirby and the World Beyond 只出 Game-Key Card（GKC），再度引发玩家不满。背景张力：Sony 等平台准备「全数字未来」，任天堂则在实体与数字之间找针穿的路线。收录边界：GameFile 原始报道未另抓，账目数字以 Eurogamer 转述为准；任天堂官方声明以 Eurogamer 引文为准。仅存档——数字基准备查。

### 机制与数据
- 三形态算账（$60 售价口径）：全数字——30% 平台税给任天堂，发行商约剩 $42；全实体——64GB 卡带制造成本 $17–20，零售商再抽成，发行商约剩 $22–25（约为数字版一半）；Game-Key Card——卡带制造成本照付，25–100GB 下载另收 $10/份、任天堂直接拿走——三形态中对发行商最贵。
- 成本转嫁玩家：Kirby and the World Beyond 的 GKC 实体版定价 $80，比数字版 $70 贵 $10——差价直接对应下载费，是 GKC 成本进入定价的公开先例。
- 任天堂策略逻辑（Totillo 判断）：全数字化对任天堂更有利，坚持 GKC 是为换取零售渠道的强势存在感；官方口径「按各作内容决定最合适形态」；10 月拉美 VP Bill van Zyll 重申无全面数字化计划——但其「实体」口径包含 GKC。
- 争议未平：GKC 依赖任天堂服务器，保存与所有权担忧持续；2025 年官方问卷后政策未变；预计后续作品仍有争议。

### 原文引文
> A fully-physical game requires a charge of $17-20 (for a 64 GB cartridge), then, and retailers also take a cut, leaving approximately $22-25 left for the publisher if sold at full price.

中文转注：全实体形态下，64GB 卡带制造成本 $17–20、零售商再抽成，全价售出时发行商约剩 $22–25。

> "The game-key card isn't quite as cheap for publishers as I thought," wrote Totillo. "Fully physical games, though, are quite pricey. And the cheapest way to go is definitely fully digital."

中文转注：Totillo 总结——GKC 对发行商没有想象中便宜，全实体游戏相当贵，最便宜的路径绝对是全数字。

### 团队关联
- Switch 2 三形态算账是团队发行形态决策基准：三形态单位经济学差距近一倍，纯数字是第三方小团队最优路径；引用本档测算时注明口径（GameFile 报道、Eurogamer 转述、$60 售价假设）。
- 实体溢价定价先例（$80 vs $70）：若未来评估上 Switch 2，定价模型要把形态差价算进去，GKC 成本可部分转嫁给玩家。
- 与条目 28 互为注脚：平台依赖越深（GKC 依赖任天堂服务器），自有备份渠道与自有资产渠道（MinIO）的价值越大。

### 建议动作
仅存档：(1) 在发行检查单草稿「发行形态」小节预留三形态算账表（数字 $42 / 实体 $22–25 / GKC 三栏），引用本档并标注口径；(2) 若真启动 Switch 2 发行评估，先核对 GameFile 原始报道（本档为转述口径）。

## 条目 30｜Xbox 终结「成就堆叠」— 同一游戏多 SKU 刷 Gamerscore 的政策空间关闭

- **类型**：非 AI 游戏实践（平台政策 / 开发者发行规则）
- **来源 URL**：https://www.eurogamer.net/xbox-achievement-stacking-gamerscore-changes-microsoft
- **抓取日期**：2026-12-04
- **建议分级**：仅存档

### 背景定位
微软终结「成就堆叠（achievement stacking）」（Eurogamer 2026-12-03T11:52 UTC 窗内）：同一游戏以多 SKU（Xbox One / Series X|S / Microsoft Store PC）各挂一套相同成就列表、供成就猎人买多份刷 Gamerscore 的做法被叫停；关联为单一 SKU 后仍可多平台发行。同向趋势：Sony 已先在 PS Store 收紧反 shovelware 发行准则——两大平台同步清理「低质刷分成」行为。收录边界：微软官方开发者博客原文未另抓（Eurogamer 已逐字引 Xbox CTO 关键表述）；TrueAchievements 的 10 月预警为 Eurogamer 转述；GI.biz 同题报道（2026-12-02T19:00 UTC）在窗外，仅记录不并档。

### 机制与数据
- 政策内容：多 SKU 重复成就列表被叫停；同一游戏仍可跨微软多平台发行，前提是全部关联为单一 SKU。
- 官方定调：Xbox CTO Scott Van Vliet 在官方博客末尾的说明——成就是玩家成就的记录，这个记录应当有意义，正在更新商店/成就/Gamerscore 政策来保护它。
- 程序细节：TrueAchievements 称微软 10 月已预警开发者——发布「don't provide distinct experiences」的游戏违反政策；堆叠虽主要由低 effort shovelware 使用，但任何跨世代/跨平台多版本游戏都可能涉及。同日微软还公布发行提速、评审者/试玩者分发等开发者侧功能更新。
- 背景数据：Xbox 处于重组期——新 CEO Asha Sharma 推「reset」回归盈利，3200 人裁员过半已执行，拟剥离 Undead Labs / Ninja Theory / Double Fine / Compulsion Games 等工作室，Obsidian 与 Bethesda 合并，Halo 移交其他工作室。

### 原文引文
> Xbox CTO Scott Van Vliet wrote: "Achievements are a record of what players have accomplished, and that record should mean something. We're updating our store, Achievement, and Gamerscore policies to protect it."

中文转注：Xbox CTO 定调——成就是玩家成就的记录，这个记录应当有意义；正在更新商店/成就/Gamerscore 政策来保护它。

### 团队关联
- 团队发行检查单第二条待补项——「成就结构合规」：多平台/多版本发行时成就结构按单 SKU 设计、不靠重复列表刷量；发行前核对各平台 SKU 关联与成就列表唯一性。
- 大趋势判断：平台对「低 effort 发行」的审查 2026 下半年全面趋严（Steam AI 披露、PS/Xbox 反 shovelware 同向）——检查单的政策合规项应按「会继续收紧」而非「当前口径」来写。
- 团队 2D 像素游戏单版本发行场景下直接风险小；价值在于检查单的结构设计（成就/披露/内容分级三类合规位各自留空待填）。
- 档案另录 Xbox 重组背景（裁员/工作室剥离），与条目 31 的行业「destructive reset」框架同属行业结构主线。

### 建议动作
仅存档：(1) 发行检查单新增「成就结构合规」自查项：多版本发行前核对 SKU 关联与成就列表唯一性；(2) 把政策更新源（Xbox 官方开发者博客 / TrueAchievements）记入检查单的「政策更新源」清单，便于后续跟踪收紧动向。

## 条目 31｜工作室集体（studio collectives）— 并购之外的第三条路（三种可复制结构）

- **类型**：非 AI 游戏实践（行业 / 资金与组织形态，GI.biz 深度特稿）
- **来源 URL**：https://www.gamesindustry.biz/the-old-ways-of-doing-things-in-the-games-industry-are-dying-studio-collectives-offer-an-alternative-path-forward
- **抓取日期**：2026-12-04
- **建议分级**：仅存档

### 背景定位
GI.biz 深度特稿（2026-12-03T15:51 UTC 窗内）：卖身大厂未必安全（2000 年以来三分之一被收购工作室最终关闭），独立独行又朝不保夕——第三条路是 studio collectives：正式联合又保留各自独立性的工作室群，共享成功收益、交换知识、共用营销与发行的中央资源池。样板 Kepler Interactive（2021 年由 Kowloon Nights 联合创始人 Alexis Garavaryan 牵头，Clair Obscur: Expedition 33 / Rematch / Pacific Drive 背后，成员平等话语权与平等收益）；本期访谈三种结构各异的集体：Isle of Strays、Nova Assembly、Indie Asylum。无 AI 角度，按非 AI 资金/组织实践收录；报道框架是行业「destructive reset」（裁员潮 + 资金紧缩）下的求生路径，与 Xbox 重组（条目 30）同属行业结构主线。收录边界：文中引述的 2021 年 Kepler 创始人访谈与「1/3 被收购工作室关闭」的历史分析为旧引文，未另抓。

### 机制与数据
- Isle of Strays（瑞典，2025 创立，已从 3 家扩至 10 家）：股份互换——集体持各工作室小股、创始人反向持有集体股份，互相持有彼此；共享社区经理（约 12 人级工作室雇不起全职）等后台能力、联合 game jam；另起「半出版」服务（内容创作+社媒运营，非全案发行，定位为 self-publishing 的加强替代）。
- Nova Assembly（塞浦路斯，2026 年创立）：控股公司持五家工作室（Unfrozen / Sad Cat Studios / VEA Games / Game Garden / Weappy）各 51% 股份，工作室主人反向持有控股公司股份；规划中央 HR/法务/营销/视频制作/移植 + 出版部门（先服务内部作品）；各工作室自有预算、保留多数游戏收入，部分收入入控股公司，董事会决定支出，一部分进财困支持基金（无成文规则、逐案协商）；治理靠事先法律机制 + 熟人互信，「一家暴富几家输血」的心理问题被明确讨论，暂不扩张成员。
- Indie Asylum（蒙特利尔，2018 起，非营利，约 300 名开发者同楼）：四步流程——bootcamp（本地大学承办、15 周商业课，学费近 CA$1,000）→ 孵化最长 9 个月（至 CA$10,000 市场验证经费，用 Steam 愿望单/Kickstarter 验证）→ 约 40 人天使圈（单笔至 CA$500,000；够到加拿大媒体基金门槛——自筹 25% 可撬 CA$150 万）→ 加速期配 CFO/高级制作人，保按时按预算交付、无 feature creep。经费会费 + 公共资金（蒙特利尔市/魁省/加拿大媒体基金）各半；富者多缴费的梯度会费；排斥激进免费+重氪金模式的成员作品。
- 方法论：「进入游戏业的门槛是活过第一款游戏」——99% 工作室死在第一款游戏后，第一款还在线上时就要启动第二款并完成过渡。

### 原文引文
> "Isle of Strays takes a small stake in the indie studio, and the indie studio founders get a stake in Isle of Strays, and effectively all the studios own a piece of each other," explains Stjärnljus. "It's a more formalised way of building a strong collective."

中文转注：Isle of Strays 持各工作室小股，工作室创始人反过来持有集体股份——等于所有工作室互相持有彼此；这是把「集体」形式化的做法。

> "And it's not like we don't make mistakes," adds Yanovich, "but at least when you are figuring something out on your own and make mistakes, you learn from them. When a publisher or external partner makes mistakes, they aren't really accountable. You just suffer from the consequences. And we figured that, OK, we'll definitely make mistakes, we definitely have a lot to learn, but at least it's going to be on our own terms. At least we're going to gain experience, at least we're going to learn from these mistakes."

中文转注：Nova Assembly 的 Yanovich 谈脱离发行商自担一切的逻辑——自己犯错能学到东西，外部合作方犯错却无需担责、后果全由自己承受；至少按自己的条款犯错、自己长经验。

### 团队关联
- 团队是 2D 像素小团队，短期无并购/集体议题；本档价值是「扩张路径讨论」时的选项库：共享后台能力（法务/QA/社区经理/发行）+ 风险分散 + 保留创作主权，三种已运行结构各给了一份可对照的持股与治理细节。
- Indie Asylum 的「活过第一款游戏」方法论对小团队直接适用：第一款还在线上时启动第二款；市场验证（Steam 愿望单/Kickstarter）先行、再谈融资——与团队「实验先行、验证成功的才沉淀」的立项纪律同构。
- 「排斥激进免费+重氪金」的成员作品价值观，可作为团队未来选择合作方/发行商时的对齐标准之一。
- 与 Xbox 重组（条目 30）并读：「destructive reset」之下，平台与发行商侧在收缩，工作室侧的组织创新在扩张。

### 建议动作
仅存档：(1) 团队扩张/融资路径讨论时引用本档三种结构与「1/3 被收购工作室已关闭」数据点；(2) 「第一款还在线上时启动第二款」写进发行检查单的时间线项（第二款启动节点），随检查单草稿一起走 PR。
