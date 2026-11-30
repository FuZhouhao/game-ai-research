# 2026-12-01 详尽情报｜开源工具链（条目 1~14）

> 速览索引：../2026-12-01.md；本文是侦察完整报告的归档展开；源文原文归档见 sources/ 下 2026-12-01-*.md。
> 纪律：每条附原始 URL + 抓取日期（2026-12-01）；只录侦察时实际抓到的内容，缺失处明确写「未及抓取」，禁止编造补齐。

---

## 条目 1｜cosprite：AI 与人协作的像素画本地编辑器

- **类型**：GitHub 仓库（本地 Web 编辑器 + Claude Code/Codex/Gemini CLI 集成）
- **来源 URL**：https://github.com/gracelungu/cosprite
- **抓取日期**：2026-12-01
- **背景定位**：本周「AI 画 + 人精修」同画布品类三连发之一（另两条见条目 8），但 cosprite 是唯一以「项目文件夹里的 sprite 文件」为协作界面、编辑器只做可视化评审的实现。
- **机制与数据**：README 开宗明义："Cooperative sprite making with AI. Claude Code (or Codex, or Gemini CLI) designs, draws and animates your game art in your project folder; cosprite is where you see it, organise it, review it and make the small, precise changes. Everything the agent writes appears live in the editor and stays undoable with ⌘Z."。chat 模式底层跑 `claude -p --output-format stream-json`（或 `codex exec --json`），且明确 "it never asks for or stores API keys"。文件格式自定义 `cosprite/sprite@1`："Size, palette, layers, frames (with durations), tags, pivot, and one row string per pixel row: easy to diff and easy for agents to write"——一像素行一字符串，为 Git diff 和 agent 读写双向优化。安全面："only listens on `127.0.0.1`...（host and origin checks, sandboxed file serving, path checks）"；Node 20+，端口 4777。预览不止 sprite：Aseprite 文件、Tiled/LDtk 地图、tracker 音乐、体素模型都能看。项目内 `.claude/skills/` 带 4 个技能（pixel-sprite、animation-cycle、tileset、sprite-from-reference），agent 规范集中在 `.studio/agent-guide.md`，另有 helper CLI `node bin/sprite.mjs info|render|from-png|new`。仓库 TypeScript、MIT、61★、创建/最近推送 2026-11-29。
- **与本团队关联**：我们是 2D 像素小团队，Aseprite 是主力绘制工具；cosprite 补的正是「agent 批量产 sprite → 人逐个评审微调」缺的那一环，且 sprite@1 格式与我们「文本配置进 Git、大资产进 MinIO」的分法天然契合。本地 127.0.0.1 监听 + 不碰 API key，符合本机工具边界规约。
- **对规约或工作流的影响**：若引入，sprite 类实验产物可直接落 `cosprite/sprite@1` 文本格式进 Git diff 评审，像素级评审从「打开 Aseprite 逐个看」升级为「编辑器里过一遍 + ⌘Z 撤 agent 的手笔」；`.studio/agent-guide.md` 的「项目级 agent 规范文件」写法可借鉴进 exp-template。
- **建议动作**：试。Node 20+ 依赖轻、MIT、纯本地；先在一条 exp 分支用 `bin/sprite.mjs` 命令行验证 sprite@1 与我们 Godot 4.7.2 导入链是否打通，再决定是否进日常流程。

---

## 条目 2｜gemini-antigravity-game-studios：CLAUDE.md 工作室体系到 Antigravity 的移植层

- **类型**：GitHub 仓库（Claude Code / Antigravity 双格式 agent 工作室模板）
- **来源 URL**：https://github.com/aziib/gemini-antigravity-game-studios
- **抓取日期**：2026-12-01
- **背景定位**：v1.4.0 自述 "49 agents / 78 skills / 12 hooks / 15 rules / 60+ templates"，价值不在规模，而在它是一份逐条对照的「Claude Code 资产 → Google Antigravity 资产」移植表，暴露了两套 agent 宿主的能力差异面。
- **机制与数据**：核心映射行："CLAUDE.md (with `@file` imports) | AGENTS.md (with `@[label](path)` imports, staying under the 24 KB per-file cap)"——Antigravity 有每文件 24 KB 上限；hooks 转 `.agents/hooks.json` 再经 `hooks/ag-hook.py` Python 适配器执行；Claude 的 `` !`command` `` 前导变成 "A Run first block the agent executes with run_command"；参数占位 "$ARGUMENTS | {ARGS}"；模型映射 "Opus / Sonnet / Haiku | Gemini 4 Carbon / Neon / Hydrogen (+ Orchestrator) via pro / inherit / flash"，且 "Tier-1 Directors (creative-director, technical-director, producer) and lead-programmer use model: pro; all other 45 specialists use model: inherit"。作者如实列出移植丢的东西："There is no pre-compaction, notification, or subagent-stop event in Antigravity"、"Skill tool restrictions (allowed-tools) and per-skill model: pins have no Antigravity equivalent and were dropped"。流程纪律统一为 "Every task follows Question → Options → Decision → Draft → Approval. Agents ask \"May I write this to [filepath]?\" before writing"；验收走 /prototype："Scripted key presses in a headless browser show it opens with no errors and responds, and every line of the brief is marked built, missing or broken."。Shell、MIT、13★、创建 11-29/推送 11-30。
- **与本团队关联**：我们的规约主体（CLAUDE.md + .claude/rules/）就是同构的「规则文件 + agent 组织」体系；这份对照表等于别人替我们踩了一遍「换 agent 宿主要改什么」，24 KB 文件上限和缺失事件类型是硬情报。headless browser 验收与我们 CPU-only runner 的 `godot --headless` 冒烟是同一思想。
- **对规约或工作流的影响**：若未来评估 Antigravity/OpenClaw 之外的第二 agent 宿主，直接引用其映射表做迁移工作量估算；反过来它提醒我们把 CLAUDE.md 单文件体积控制在 24 KB 内以保持可移植。「Question → Options → Decision → Draft → Approval」可对照我们 §5「方案先出、人工确认」写法。
- **建议动作**：试（读，不装）。作为对照资料归档即可，不必引入其 49-agent 全家桶——我们团队规模用不上；但「能力差异清单」一段值得抄进 docs/research 当迁移参考。

---

## 条目 3｜Sonar2D Generator：单图生成 2D 骨骼动画与 Godot 关卡

- **类型**：GitHub 仓库（Python/Gradio 生成管线）
- **来源 URL**：https://github.com/STARFALLS-STUDIOS/Sonar2D-Generator
- **抓取日期**：2026-12-01
- **背景定位**：把「一张立绘 → 可用动画帧 + autotile 图集 + 关卡」整链做成的开源管线，且导出目标精确覆盖 Godot 三代 API。
- **机制与数据**：技术栈 Python/Gradio，设计环境 Google Colab GPU T4。绑骨骼的 profile 库："Starter rig profiles cover: Humanoids, Quadrupeds, Six-legged insects, Serpents, Fish, Birds, Plants and grass, Hinged props"（8 类），动作侧 "The action library includes 62 named presets plus a custom mode"。作者对原理限制直言："A single flat image cannot reveal the real geometry or appearance of unseen sides. Rig-based turns use 2.5D deformation cues."——转身帧是 2.5D 变形近似不是真 3D。系统支持 1–4 个骑乘位独立动画轨道。关卡生成 Level Forge "supports 1–64 rooms, up to 64 reference images, and up to 256 room connections"；地形分割靠 "optional DPT ADE20K semantic segmentation can suggest likely ground and platform regions. Treat these as editable suggestions, not authoritative collision data"，mask 用 SAM 2.1。Autotile："generate a 47-variant 3×3-minimal atlas from a periodic texture sample"。Godot 导出三代全覆盖："Godot 3.5 / 3.6 | TileSet and TileMap; Godot 4.0–4.2 | TileMap terrain sets; Godot 4.3+ | TileMapLayer"。授权 GPLv3 + 资产 CC BY-SA 4.0，2★，创建/推送 11-29。
- **与本团队关联**：我们缺的正是「立绘 → 骨骼动画」这一段（Aseprite 手 K 帧慢）；其 Godot 4.3+ TileMapLayer 导出与我们的 4.7.2 直接对口，47-variant autotile 也是 Tiled 工作流的常见痛点。全程「AI 产物是可编辑建议」的措辞与我们「人是第一责任人」完全同构。
- **对规约或工作流的影响**：需要 GPU（Colab T4 起步），不能直接进 CPU-only runner；只能本地或 Colab 出料、产物回 Git/MinIO。若引入，碰撞/地形分割必须人工复核后才进 Godot 工程，与其 README 声明一致。
- **建议动作**：试（Colab 小样）。先用其 demo notebook 跑一张团队立绘验证骨骼质量，达标再谈接流程；不装进 coder-host（无 GPU）。

---

## 条目 4｜pixel-artist-skill：自带 CNN 风格批评家的像素画技能

- **类型**：GitHub 仓库（Claude Code plugin / skill + 小型 CNN 模型）
- **来源 URL**：https://github.com/leonardo-moraes360/pixel-artist-skill
- **抓取日期**：2026-12-01
- **背景定位**：AI 像素画「清洗/质检」方向的第三块拼图（另两块：条目 9 调色板缩减、条目 12 图集校验）——它做的是风格质检：用小模型判断 sprite 是否有典型新手缺陷。
- **机制与数据**：README 为葡萄牙语。定位："Skill **pixel-artist** para agentes (Claude Code, claude.ai e compatíveis): cria e revisa pixel art de jogos — personagens, NPCs, tiles, props, animações e spritesheets — em modo chibi, realista ou hiper-realista, para Aseprite e engines 2D/2.5D"。核心是自带批评家模型："~290 mil parâmetros"（约 29 万参数），训练集 "dataset de 3.045 sprites com licença aberta"，split 按来源组划分防泄漏。critic 头职责："detecta em um recorte 32×32 se a arte está limpa ou tem um defeito típico (sombreamento flat, pillow shading, bandas largas, chuvisco, contorno preto chapado, reamostragem)"——flat shading、pillow shading、宽色带、噪声、死黑描边、重采样痕迹 6 类；另有 8 类类别头："personagem, NPC/monstro, prop, tile, efeito, UI, retrato ou cenário"。安装一行："claude plugin marketplace add leonardo-moraes360/pixel-artist-skill" + "claude plugin install pixel-artist@pixel-artist-skill"，或直接拷 `~/.claude/skills`。数据授权逐项保留："CC0 para Dungeon Crawl e Superpowers; OGA-BY / CC-BY / CC-BY-SA / GPL para os personagens LPC"。代码 MIT，Python，1★，创建 11-29/推送 11-30。
- **与本团队关联**：29 万参数意味着 CPU 可训可推，我们的 coder-host 就能跑推理当 CI 门；6 类缺陷正是 AI 生成像素画最常见的翻车点，与 Aseprite 手工修图 checklist 高度重叠。
- **对规约或工作流的影响**：可在 settle_gate 加一条可选「风格批评家」步骤：AI 批量产 sprite 后先过 critic，flag 出缺陷类型再人工复核，减少人眼工作量。数据集授权清点做法（逐项保留原授权）应写进我们的资产审计脚本参考。
- **建议动作**：试。先拉模型权重在本地对 20 张团队 sprite 跑推理，看误报率是否可接受；skill 本体一行可装，随时可卸。

---

## 条目 5｜ref2game-godot：参考图 → Blender → Godot 可玩切片的技能包

- **类型**：GitHub 仓库（Claude Code skill，fork 自 studioigor/ref2game）
- **来源 URL**：https://github.com/nik48rus/ref2game-godot
- **抓取日期**：2026-12-01
- **背景定位**：与我们技术栈最对口的一条：Blender 建模 → .glb → Godot 4.7 全自动管线 + Godot 无头自动 QA，等于一份「别人家的 exp_pipeline」参照实现。
- **机制与数据**：方法层继承上游："study the reference, ask instead of guessing, a style bible, AI-generated art, critics at gates, measured QA"。QA 实现是最大增量："Automated QA in Godot (scripts/qa.sh + game/qa.gd): runs every game state at fixed fps, saves frames and `report.json`, measures foot slide, loop seams, player scale, missing/non-looping animations, frame cost, and clipped or off-screen UI text"——脚滑、循环缝、比例、缺动画/不循环动画、帧耗、UI 裁切全部量化。"Silent QA: runs with `--audio-driver Dummy`"；"Web renderer QA (`--compat`): catches shader bugs that appear only in the browser build"。游戏侧只需挂钩 `qa_stats()` / `qa_check(state)`。pitfalls 文化：`references/pitfalls.md` 记真实上线踩坑 "touch double-fire, pinch zoom, build-vs-pan on phones, undo/demolish, glTF UV direction, web-only depth shaders, transparent water flicker, settings menus, localization"。安装 `cp -R ref2game-godot ~/.claude/skills/ref2game`；要求 Godot 4.7 + Blender 4.x/5.x，Blender 可走 MCP live 或 headless。fork 关系：上游 studioigor/ref2game 325★，forked da2978f 2026-10-15；本仓库 11-30 创建/推送、1★、Python。
- **与本团队关联**：qa.sh + qa.gd 的「每个状态定帧渲染 + 量化指标 + report.json」几乎可以直接改造进 settle_gate 的快照验证；`--audio-driver Dummy` 与 `--compat`（web 渲染器抓 shader bug）是我们 headless 冒烟没覆盖的两个开关。pitfalls.md 与我们 runbook「发现新坑回写」文化同款。
- **对规约或工作流的影响**：settle_gate.yml 可新增资源引用校验之外的「动画完整性 + UI 裁切」量化检查（直接借 qa.gd 思路）；exp 阶段的 Demo 验证记录可套用其 report.json 结构。
- **建议动作**：装（skill 拷贝试跑）+ 拆用 QA 脚本。skill 本体与我们的 Blender CLI + Godot 4.7.2 兼容；qa.sh/qa.gd 单独评估后改写进 scripts/audit/。

---

## 条目 6｜godot-mcp-extended：213 工具按需激活的 Godot 4.7+ MCP 服务器

- **类型**：GitHub 仓库（Godot addon + Go MCP 服务器）
- **来源 URL**：https://github.com/reaver961025/godot-mcp-extended
- **抓取日期**：2026-12-01
- **背景定位**：当前覆盖面最大的 Godot MCP（213 工具），且用「按需分组激活」正面回答了工具数爆炸问题；另有 GDScript 单文件扩展机制。
- **机制与数据**：定位 "An MCP (Model Context Protocol) server for Godot 4.7+"，共 "**213 tools** in total"。冷启动面刻意收窄："Small always-on surface: only meta + file + core editor tools are visible at startup; the on-demand groups... are activated in one call when needed, so the tool list stays readable"。扩展模型是亮点："Extensible in GDScript: drop one .gd file in your project and its tools appear in the server — no Go code, no rebuild"。安全默认："Safe by default: the addon listens on loopback with per-instance token auth; file operations are sandboxed to the project directory and `.git`/`.godot`/`project.godot` are protected"。meta 工具 search_tools / discover_tools / refresh_tools / get_status，discover 后发 tools/list_changed 通知宿主刷新。分组构成：8 file + 51 editor（scenes 10、nodes 14）+ 18 个 engine 组 + 3 个扩展适配器（Better Terrain、Dialogic 2、Nexus Quest Weaver）。runtime 走 WebSocket hub：editor 频段 6650-6669、runtime 6670-6689。与调试器的配合："The agent never runs inside the editor and keeps serving while the game is frozen, so freeze/step work"。传输 `--transport stdio|http|all`、`--token`、`--read-only`（"Disable every mutating tool"）；线上名字用 `_`（node.create→node_create）。GDScript+Go、MIT，作者对 Godot 4.7.2-stable headless 做过冒烟。0★（新仓库），11-30 创建/推送。
- **与本团队关联**：我们的薄 MCP 规约（只传参数不收动态代码）与其「GDScript 声明式定义工具」兼容——.gd 文件是静态代码入 Git，不是运行时拼代码；loopback + token + `--read-only` 三件套正好是 mcp-and-headless.md 缺的具体安全参数样板。
- **对规约或工作流的影响**：若引入，可在 exp 分支用它替代手写 MCP 封装做本地调试；`.git`/`.godot`/`project.godot` 保护清单应抄进我们的 MCP 安全规约作为最低要求。213 工具按需激活的元工具设计可对照 Claude Code 的 deferred tools 机制。
- **建议动作**：试。exp 分支装 addon + stdio 模式跑通 scene/node 组即可评估；不建议直接进 CI（其定位是本地调试，与「正式批量走 CI」规约不冲突）。

---

## 条目 7｜EngAixt：Windows 离线单机游戏的十引擎 AI 翻译工具

- **类型**：GitHub 仓库（Python 桌面工具，v1.1.22）
- **来源 URL**：https://github.com/disuzhuanjiao-debug/engaixt
- **抓取日期**：2026-12-01
- **背景定位**：游戏本地化方向的工程化开源实现：十个引擎的文本提取/回写矩阵 + 三种回写路线，且红线条款写得完整。
- **机制与数据**：中文 README 自述："EngAixt 是面向 Windows 本地离线单机游戏的 AI 翻译工具：识别引擎、提取文本、交给在线或本地模型翻译，再通过静态补丁、运行时 Hook 或显示层把译文送回游戏，并尽量保留控制符、占位符与原有格式"。引擎矩阵（按 README）：RPG Maker XP/VX/VX Ace/MV/MZ 静态提取与回写；Unity 运行时注入；Ren'Py / BGI / Ethornell / Wolf / TyranoScript 静态处理；KiriKiri 运行时 Hook、实验性 XP3 回写；Godot 静态、部分运行时；GameMaker 运行时；Unreal 静态文本资源。范围红线原文："仅用于本机已安装的离线单机游戏，不用于联网游戏、反作弊、账号或授权绕过、DRM、受保护资源解密"。仓库从 kbq1790595929-code/engaixt 迁移而来；GPLv3、Python、1★、11-30 创建/推送。
- **与本团队关联**：我们的游戏若做多语言（中/英），其「保留控制符与占位符」「静态补丁 vs 运行时 Hook vs 显示层」的取舍表就是现成设计输入；Godot 静态提取路线与我们引擎一致。
- **对规约或工作流的影响**：工具本身面向「他人游戏」的中文化，与我们自研管线是两个用途，不进 CI；但其 scope 红线段落的措辞可作我们工具类仓库合规段落的范本。若做自有游戏本地化，参考其控制符保护实现。
- **建议动作**：忽略（装/试都不需要）+ 留档。用途与团队主线不重合；价值在文档结构与合规措辞，已归档进 sources/，需要时再翻。

---

## 条目 8｜pixel_drawer + pixelpad-mcp：AI 与人同画布协作像素编辑器（两条实现合并）

- **类型**：GitHub 仓库 ×2（pixel_drawer：TS Web 编辑器 + MCP Streamable HTTP；pixelpad-mcp：零依赖 Node stdio MCP）
- **来源 URL**：https://github.com/NgnPhcHung/pixel_drawer ＋ https://github.com/Giel981327w6/pixelpad-mcp
- **抓取日期**：2026-12-01
- **背景定位**：与条目 1 同品类：「AI 画 + 人精修」共享画布。本周同一 pattern 出现三个独立实现，是本 lane 最强的趋势信号，故两仓库合并为一个条目。
- **机制与数据**：PixelDrawer 自述 "A free pixel art editor in your browser, where your AI can draw with you"。链路："POST /api/mcp/token (MCP Streamable HTTP)" → Vercel function → Redis list → 浏览器 "long-poll /api/relay/poll"，工具真正在浏览器页面里执行后再回帖——agent 无头、画布有头，靠短 TTL 中继解耦。工具三个：get_document_info / get_region / apply_ops，"A batch is all-or-nothing and is one undo step"。限制：画布 256×256、8 层、256 色、单批 "up to 1,000 operations and 65,536 points"、get_region ≤64×64、Redis 条目 "expire after 60 seconds"。接入 `claude mcp add --transport http pixel-drawer <link>`。PixelPad 自述 "A tiny pixel-art editor that AI agents and people draw in together, like the Blender MCP but for sprites"；零依赖 Node 18+，接入 `claude mcp add --scope user pixelpad -- npx -y pixelpad-mcp`。工具按 Canvas/Drawing/Detail/Layers/Reference/Animation/Looking 分组；核心 `draw` "takes one text row per pixel row"：`rows: ["..00..", ".0110.", "011110"]`，字符 0-9/a-v 是调色板槽位、"." 跳过、"_" 擦除。官方工作法："work in passes: reference → palette/ramps → layers → big shapes → flats → light → outline → details, looking with `view` after each pass"；view 有 compare（对参考图）/ frames（看动画帧）模式；本地端口 7777。README 注明 "All examples were drawn by Claude through the MCP."。pixel_drawer 2★（11-28/11-29）、pixelpad 0★（11-29/11-29）。
- **与本团队关联**：pixelpad 的 pass-by-pass 纪律（参考→调色板/色阶→图层→大形→平涂→光→描边→细节，每 pass 后 view 回看）是可以直接写进我们像素画 skill 的提示词工程；pixel_drawer 的 Vercel+Redis 中继架构对我们无用（我们不需要云部署），但其「批量=单步撤销」约束值得抄。
- **对规约或工作流的影响**：两者都属「本地小样调试」档，不进 CI。若引入 pixelpad，注意其端口 7777 与本机其他服务冲突检查；pass 工作法应沉淀进 `.claude/skills` 或 exp-template 的 agent 指南。
- **建议动作**：试 pixelpad（零依赖一行起，先画 48×48 验证 pass 流程）；忽略 pixel_drawer 的云架构（本地场景 pixelpad 已覆盖，除非需要 claude.ai 网页端直接画）。

---

## 条目 9｜aseprite-reduce-colors：OKLab 确定性调色板缩减（AI 像素画清洗）

- **类型**：GitHub 仓库（Aseprite Lua 脚本，v1.3+）
- **来源 URL**：https://github.com/MericKarabulut/aseprite-reduce-colors
- **抓取日期**：2026-12-01
- **背景定位**：AI 像素画清洗管线的「去色噪」环节：专治生成图几百个近似色的问题，是本周开源工具里与我们 Aseprite 工作流最贴身的一条。
- **机制与数据**：自述 "**Reduce Colors** is a free Aseprite script that cuts an image with hundreds of near-identical colours down to a small, clean palette (for example 16, 24 or 32 colours) **without dithering**. It is made for **AI-generated pixel art**... looks **hand-drawn**"；实例图注 "an AI-generated pixel art portrait reduced from 201 colours to 24 colours"。要求 Aseprite v1.3+（用 Lua 5.4 整数运算）。算法七步，关键三处：起点选取是确定性 k-means++，"first the most used colour, then each time the colour with the highest distance to the nearest chosen colour × pixel count"；代表色 "every group is replaced by its **most used real colour**. Averages of brown and red look like neither"——取组内最多用的真实颜色而非均值；flatten 去噪 "a pixel takes the colour that is most common among its 8 neighbours when that colour appears more often there than its own colour **and** the two colours are close in OKLab (distance below flatten / 100)... (at most 8 passes)"。参数敏感度写明：flatten 0–20 默认 4，"around 7 even slightly different shading merges and above about 9 thin outlines may start to break"；孤立像素清理默认关，因为它 "removes AI noise, **but also single-pixel highlights such as eye shines**"。批处理入口："aseprite -b input.aseprite --script-param colors=24 --script-param flatten=4 --script-param clean=1 --script-param out=output.aseprite --script reduce_colors.lua"。输出索引 0 透明、其余按 OKLab 亮度排序；GUI 内整次操作单步撤销；确定性输出（无随机种子）。MIT，Lua，1★，11-28 创建/推送。
- **与本团队关联**：直接对接我们 Aseprite CLI：`aseprite -b --script-param` 批处理可原样进 exp_pipeline 或 settle_gate 做「AI 生成 sprite → 调色板规范化」批量步骤；我们本机 Aseprite 为源码自编译 1.x-dev，需先验证 Lua 5.4 整数运算可用。
- **对规约或工作流的影响**：若进管线，建议默认 colors=24/flatten=4 并把「7 会并阴影、9 会断描边」写进脚本注释；脚本只动颜色不动像素结构，可放在人工修图之前当粗洗。
- **建议动作**：装。单文件 Lua 拷进 Aseprite scripts 目录即可，先用 3~5 张 AI 生成 sprite 对比 flatten=0/4/7 三档出图，确认手绘感达标再批量。

---

## 条目 10｜makehuman-mcp：MCP 操控 MakeHuman 捏人并导出 GLB

- **类型**：GitHub 仓库（MCP 服务器 + MakeHuman 1.3.0 插件）
- **来源 URL**：https://github.com/Empty100527/makehuman-mcp
- **抓取日期**：2026-12-01
- **背景定位**：把 20 年历史的老 Qt 软件（MakeHuman 1.3.0）接进 Claude Code 的完整案例：兼容层设计 + 修了一个上游渲染回归，工程细节密度高。
- **机制与数据**：中文 README 定位："让 Claude Code 通过 MCP 直接操控 MakeHuman Community 1.3.0:捏脸/改体型、换发型服装皮肤姿势、控制相机、截图回传给 AI 看、存取 .mhm、走 FBX→Blender→GLB 导出管线、加载插件、以及 `run_python` 逃生舱"。架构四层："Claude Code ──stdio(uv + mcp SDK)──> makehuman_mcp 服务器 ─ NDJSON over TCP 127.0.0.1:12346 → 插件 9_ai_mcp(py3.7 纯标准库) ─ mh.callAsyncThread → Qt 主线程执行"——插件侧被宿主锁死在 Python 3.7，语法门禁 "必须 py3.7 能编译(禁 walrus 等 3.8+ 语法)"。23 个工具，要点：`mh_set_modifiers`（"values 批量，一次 applyAllTargets"）；`mh_screenshot`（"返回图片给 AI 直接看；square=true 人像特写"）；`mh_export`（"format: glb 走 Blender 管线约 30-60s / fbx / obj..."）；`mh_run_python`（"主线程执行，预注入 G/app/human/mh/gui3d/os/json/importlib/getpath"）。取值域：宏 modifier 0..1（Age 0=1岁 / 0.5=25岁 / 1=90岁）。上游修复（重要）：1.3.0 alpha 把 3D 视口从 QGLWidget 换成 QOpenGLWidget 后，"合成控件树后会把 GL_DEPTH_TEST/深度写入关掉 → 从第二帧起整个 3D 场景在没有深度测试的情况下绘制"，表现为眼球/牙/舌透脸、头发糊脸；补丁是在 `drawBegin` 每帧清屏后加 `glEnable(GL_DEPTH_TEST)` + `glDepthMask(GL_TRUE)`。测试：8 项 MCP 协议单测 + 30 项插件离线单测（桩 MakeHuman + 真实 TCP 往返）。已知限制："AI 的 modifier 直改不走 Ctrl+Z"。Python，2★，11-27 创建/推送。
- **与本团队关联**：NDJSON-over-TCP + 旧 Python 版本约束的兼容层，是我们未来给老工具（如自编译 Aseprite、Tiled）加 agent 接口时最可能的路径；glb 走 Blender 管线导出与我们的 Blender CLI 链路一致，产物可直接进 Godot。
- **对规约或工作流的影响**：QOpenGLWidget 深度丢失回归是「依赖库升级→渲染回归」的活案例，值得进 runbook；「AI 直改不走撤销栈」提醒：凡 agent 改状态的宿主，都要有 .mhm 式的「重载即回滚」兜底，对应我们 Git/MinIO 的版本化兜底。
- **建议动作**：忽略（暂不装）+ 收案例。团队角色不是捏人流水线，MakeHuman 本体用不上；但其兼容层与回归修复是高价值参考，已全文归档。

---

## 条目 11｜godotwright-gameoptimizer：审计-修复-基准证明的 Godot 4 性能 MCP

- **类型**：GitHub 仓库（MCP 服务器 + CLI + Claude Code 插件，v0.3.0）
- **来源 URL**：https://github.com/laaielichter/godotwright-gameoptimizer
- **抓取日期**：2026-12-01
- **背景定位**：把 web/infra 界「benchmark-prove-the-fix」纪律完整搬进 Godot 性能优化的首个开源实现：每次修改都要用基准+截图证明没有变差，否则 undo。
- **机制与数据**：定位："Find what makes a Godot 4 game slow, fix it, and prove the fix with a benchmark. An MCP server and CLI for coding agents... Made for heavy open worlds"。静态审计不依赖 Godot："The audit needs no Godot. On the 19 368-node demo world it takes under a second"；所有修改可回滚："Every change is journaled; `undo` restores every byte"。工作流闭环：optimizer_status → audit → bench label=baseline → fix（先 dry_run）→ bench → compare → keep or undo，纪律是 "Keep a fix only when `compare` says 'improvement, picture unchanged'"。demo 审计结果 "score 7/100 high 4 medium 7 low 5"，典型发现："16k identical meshes are separate nodes"、"260 of 260 omni and spot lights never fade out (260 cast shadows)"。demo 实测（2.4km 世界无头）：p50 8.19→1.31ms、p99 19.66→5.31ms、hitches 66→5、nodes 19371→7877；诚实的反面记录：900m instancing 提速 "+13%" 但 "regression on this renderer: undone"，且 "The picture comparison caught three real mistakes"——截图像素门真拦住了三次错误修改。profiling probe "splits every frame into script, physics, CPU rendering and GPU time"。CI 集成："`check` fails the pull request that breaks a budget and puts the findings on it as SARIF"（SARIF 2.1.0，exit 0/1/2；预算 JSON：static 侧 score_min / findings_max / texture_vram_mb_max + measured 侧 frame_ms_p50_max / hitches_max / draw_calls_max / video_mem_mb_max）。在 4 核无 GPU 机器用 llvmpipe 软件 Vulkan 跑实测。要求 Godot 4.3+（拒绝 Godot 3，作者对着 4.7.2 开发）。Claude Code 分发：4 skills + game-optimizer subagent + `/gameoptimizer:perf-check`，安装 "`/plugin marketplace add laaielichter/godotwright-gameoptimizer`"。JavaScript，0★，11-27 创建/11-30 推送。
- **与本团队关联**：与我们 coder-host 同款约束（CPU-only）下验证可用——作者自己就是在软渲染上测的，且明确记录软渲染上的回退并 undo，说明其结论分档意识好。SARIF 预算门 + 「改前 bench baseline、改后 compare」可直接对齐 settle_gate 的快照构建步骤；4 skills + subagent + slash command 的插件打包方式是 Claude Code 插件市场的标准形态。
- **对规约或工作流的影响**：settle_gate 可引入其 budgets JSON 思路：帧耗/hitches/draw calls 设上限，超限即挂 PR；「软渲染上的基准不可外推到真机」应写成 runbook 条款（与本机温度/并行约束条款并列）。
- **建议动作**：装（插件形式，exp 分支先试）。0.3.0 早期版本，先只开 audit + bench 只读路径观察误报，`fix` 的写路径等人工评审后再放行——与「不自动接受修改」规约一致。

---

## 条目 12｜spritedash-mcp：2D 图集校验与 Godot 4/Phaser 3 导出

- **类型**：GitHub 仓库（MCP 服务器 + CLI + 技能，npm 0.1.0 未发布）
- **来源 URL**：https://github.com/15564412316-blip/spritedash-mcp
- **抓取日期**：2026-12-01
- **背景定位**：AI 像素画清洗管线的「图集正确性」环节：校验 spritesheet 声明与实际像素的一致性（越界、基线裁切等），并直接导出双引擎可用资源。
- **机制与数据**：定位："Validate a 2D sprite sheet, export it to Phaser 3 or Godot 4, and start a playable Phaser scene from your coding agent... The local tools need no SpriteDash account, API key, or hosted generation"。Node 22+。校验规则用 fixture 演示："The fixture reports `BASELINE_CLIPPING`: frame 2 extends 8 px below the declared baseline, with a 2 px limit. The checker exits with `0` for a valid input, `1` for a validation failure, or `2` for usage or operational errors. Add `--json`"——退出码三态明确，CI 可直接判。本地工具三个：local_validate_atlas / local_export_engine_atlas（engine 参数 phaser3|godot4）/ local_scaffold_whitebox。接入 `claude mcp add --transport stdio spritedash -- node /absolute/path/to/spritedash-mcp/bin/spritedash-mcp.mjs`。Godot 产物用法："**Godot 4** uses `frames.tres` and its sibling `sheet.png`. Copy both into the same folder in the Godot project and assign the resource to an `AnimatedSprite2D` node's **Sprite Frames** property"；Phaser 侧 `this.load.atlas('hero', ...)`、帧名 practice_0000。技能化分发："npx skills add /absolute/path/to/spritedash-mcp --skill spritedash-2d-pipeline"（另有 game-sfx-craft 技能）。鉴权边界："Leave `SPRITEDASH_API_KEY` unset for the three local tools"；生态注记："Smithery ended its managed connections, CLI and accounts on October 31, 2026"。npm 包 0.1.0 尚未发布（只能本地路径安装）；Apache-2.0；JavaScript，0★，11-27 创建/11-30 推送。
- **与本团队关联**：free-tex-packer-cli 出的图集目前靠人工抽检，其 BASELINE_CLIPPING 式校验（帧内容超出声明边界）正是缺的那道机器门；Godot 4 的 frames.tres + sheet.png 产物与我们 4.7.2 的 AnimatedSprite2D 直接对接。
- **对规约或工作流的影响**：可在 settle_gate 的资产审计后追加图集校验步骤（借其 exit 0/1/2 约定）；npm 未发布意味着引入即 vendor 进仓库或走 MinIO，按「大资产不进 Git」需权衡——代码本身小，vendor 代码可接受。
- **建议动作**：试（本地路径安装）。先对现役图集跑 validate 看误报率；导出链我们已有 free-tex-packer-cli + Godot 导入配置，其导出功能仅在 validate 通过后再评估是否替换。

---

## 条目 13｜awesome-ai-game-dev：给 AI agent 读的游戏开发手册

- **类型**：GitHub 仓库（知识库 / handbook，MIT + CC BY 4.0）
- **来源 URL**：https://github.com/borsuczyna/awesome-ai-game-dev
- **抓取日期**：2026-12-01
- **背景定位**：自称 "awesome" 但明确反链接列表化：整库是「写给 AI agent 执行的指令集」，且对每部分的可信度做了显式自标——知识库工程的范本。
- **机制与数据**：自述 "A handbook for making games with AI"；开篇立场："This repo is not a list of links. It is a set of instructions that your AI agent reads and follows, so that it builds your game with you step by step instead of trying to generate everything from one prompt"。结构五层：ai/（项目规则层，Unity + Blender + AI over MCP）、handbook/（28 篇主题指南）、references/、examples/、tools/。可移植性声明："If you use another engine, keep the handbook and adapt the Unity parts of `ai/` and `AGENTS.md`."。安装哲学面向 agent："**Just ask your AI to install it.** It will know how."（INSTALL.md 是写给 agent 的）。启动行为有约束："The agent should not start building everything. It should explain how the process works, ask you about the game and its art style, and then make the first small batch of models"。ai/INDEX.md 按任务映射到具体文件；ai/START_HERE.md 是流程入口；ai/GAME_BRIEF_TEMPLATE.md "where the agreed decisions are written down"——共识决策落文件。handbook 主题覆盖 ai-workflow、mcp-automation、ai-anti-patterns、game-architecture、optimization、testing-validation、npc-behaviour、audio-design、music-composition 等；review 主题含 "Subagent review of models and animations"。可信度自检："python tools/check_repo.py"（"checks links, section structure, file lengths and that the reference list is up to date. **None of them proves that the advice is right**"）。Status 段自曝边界：建模规则来自真实 stylized low-poly 项目；"The workflow in `START_HERE.md` is new and has not yet been tested on a game from scratch"；[Illustrative] 样例 "have not been compiled or run"。Python（工具）、MIT + CC BY 4.0，3★，11-26 创建/推送。
- **与本团队关联**：分层结构（引擎无关 handbook / 引擎绑定 ai/）正是我们规约的镜像——我们 CLAUDE.md 的「通用条目 / 仓库语境条目 / 工具实操条目」同构；「None of them proves that the advice is right」的可信度自标值得写进 docs/research 的编写规范。GAME_BRIEF_TEMPLATE 的「共识落文件」对应我们的实验工单。
- **对规约或工作流的影响**：不引入其 Unity 规则层；借鉴三件事：(1) handbook 与 ai/ 分层 + INDEX 按任务映射；(2) check_repo.py 式结构自检脚本（只验结构、不背书内容）；(3) Status 段显式声明哪些部分被实测过。
- **建议动作**：忽略（直接使用）+ 摘编。作为文档范式归档即可；若我们要建 Godot 版团队 handbook，按其分层与自检思路自己写，不搬运 Unity 内容。

---

## 条目 14｜Orca：Godot 编辑器原生的 AI 开发 agent

- **类型**：GitHub 仓库（Godot 编辑器插件 / agent，MIT）
- **来源 URL**：https://github.com/cold-atom/Orca
- **抓取日期**：2026-12-01
- **背景定位**：编辑器内嵌 agent 路线（对照条目 6 的外挂 MCP 路线）：agent 住在 Godot 里，权限分级比外挂更细。创建于 2026-09-28，在 11-25 基线窗口之外，但 11-30 有新推送（60★、对标 Godot 4.7.2），且从未进过基线 known-urls，按「新鲜活动增量」如实入选。
- **机制与数据**：自述 "**The open-source AI development agent that feels at home in Godot.**"；设计立场："Orca is not a general chatbot placed beside Godot. It is a Godot development tool designed around scenes, scripts, resources, project settings, editor state, and safe project changes."。权限模型三层："**Plan mode** is read-only. **Work mode** defaults to reviewed changes with Apply and Reject decisions."；"optional Auto apply covers only explicitly authorized, bounded script changes. Scene and configuration changes retain review."——只有脚本可开自动应用，场景与配置一律人工。运行能力有界化："Run a saved scene in a bounded Orca-owned process and inspect captured diagnostics without handing Orca arbitrary commands or process IDs."。provider 抽象含 "Anthropic / Claude native Messages API"、Ollama `http://127.0.0.1:11434/v1`、LM Studio `http://127.0.0.1:1234/v1`；对本地模型的处理很诚实："Local and editable profiles begin in Chat mode. To enable Agent tools, run **Test & Enable Agent tools**... This bounded compatibility check does not guarantee that a model will use tools reliably on real tasks."。安全细节："Project access is confined to `res://`; symbolic links and Orca's own add-on directory are protected."；"Known unsaved scripts and scenes are not overwritten by disk proposals."；对话历史 "stored locally as plaintext JSON"。安装：解压 `addons/orca/` 进项目，Godot 4.7.2 的 Project Settings > Plugins 里启用；可选配套 Blender Asset Studio。GDScript、MIT、60★。
- **与本团队关联**：Godot 4.7.2 版本对口。「未保存工作不被磁盘提案覆盖」「Auto 仅限脚本且需显式授权」两条，正对应我们「不看 diff 不接受修改」「人是第一责任人」的编辑器内版本；本地模型门控（Chat 起步 + 有界检查）说明作者对小模型工具调用能力有清醒预期——我们若试 Ollama 本地模型同样适用。
- **对规约或工作流的影响**：编辑器内 agent 与外挂 MCP 是互斥路线选型：编辑器内适合交互式开发、外挂适合 CI/无头。若引入 Orca，需在本机规约补一条「编辑器内 agent 的 Auto apply 权限默认关」；其安全细节清单（res:// 沙箱、符号链接保护、未保存保护）可抄进 MCP 安全规约作对照项。
- **建议动作**：试（exp 分支装插件）。先只用 Plan 模式 + Chat，验证其对 4.7.2 的兼容性与工具调用稳定性，Work 模式的 Apply/Reject 流程人工评审后再开。

---

## 附录：趋势信号（不计条目）

以下为侦察中捕到但未展开成条目的信号，如实标注抓取程度：

1. **r/godot 社区讨论「What's with all these AI plugins?」**（https://www.reddit.com/r/godot/comments/1s8zz49/whats_with_all_these_ai_plugins ）：社区注意到 Godot 生态近期涌现 12+ 个 GenAI 相关插件。与本次 Lane 1 抓到的密度（单日 14 条工具/框架增量）互为印证。**未及抓取**正文，仅搜索元信息。
2. **Godot Asset Store 取代 Asset Library**（4.7+ 变动）：多个新工具 README 提及按新商店/分发方式适配，skill/plugin/marketplace 正在成为游戏工具分发的默认单元（本 lane 14 条中 ≥5 条用 `claude plugin marketplace add` / `npx skills add` / `~/.claude/skills` 拷贝）。官方公告原文**未及抓取**。
3. **summerengine.com 的 godot-ai-plugin 指南**：搜索命中，看目录是 Godot AI 插件盘点类文章。**未及抓取**全文。
4. **federicolucca/hexfolk**：GitHub 搜索命中，定位为面向 agent 的基准小游戏（benchmark game）。README **未及抓取**，仅元信息。
5. **Preponderous-Software/playtester**：GitHub 搜索命中，用 Xvfb+xdotool 驱动 Godot 实机试玩的 agent 工具——与条目 5/11 的「无头 QA」是同一趋势的另一种实现（有头但虚拟显示）。README **未及抓取**，仅元信息。
6. **xjlx00/ai-sprite-pipeline**：2026-11-25 发布，贴着基线日期（基线截至 11-25），按增量纪律列附录不占条目。README **未及抓取**。
7. **MCP 服务器连接失败注记**：本会话 fetch / godot-ai / rea / ide 四个 MCP 服务器 CONNECT_TIMEOUT/ECONNREFUSED，属本机环境问题（诊断信息，非仓库问题）；本次侦察已用 curl + GitHub API + 网页快照绕行，不影响数据完整性。
