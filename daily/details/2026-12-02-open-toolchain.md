# 2026-12-02 详尽情报｜开源工具链（条目 1~12）

> 速览索引：../2026-12-02.md；本文是侦察完整报告的归档展开；源文原文归档见 sources/ 下 2026-12-02-*.md。
> 纪律：每条附原始 URL + 抓取日期（2026-12-02）；只录侦察时实际抓到的内容，缺失处明确写「未及抓取」，禁止编造补齐。

---

## 条目 1｜SpriteTerrain — Living HD-2D 47-Tile Blob & Open-World Forge

- **类型**：GitHub 仓库（Node CLI + 浏览器工具 + MCP 服务器，MIT）
- **来源 URL**：https://github.com/waterdolphinkiller/sprite-terrain
- **抓取日期**：2026-12-02

- **事件与时间线**：仓库 2026-11-26 创建、12-01 最近推送（侦察时 GitHub API 实测），0 star 全新项目；本期雷达窗口内出现；README 完整（引擎导出、CLI、MCP、测试徽章齐全），Glama MCP 目录已收录其评分卡；主标语直指痛点 "Stop spending 2–3 days hand-drawing 47-tile autotile transitions"。
- **数据与证据**：10 张手绘基块 → 自动合成 47-tile blob autotile 全集（象限装配：每个象限只依赖两条邻边 + 角）；同一套贴图同时产出倒角（chamfered）物理碰撞体、法线贴图图集、8 帧流水动画、Shore SDF 深度图（驱动水体 shader）、4 组抗重复室内变体、5 种像素树；Top-Down / 2:1 Isometric / Side-View 三视角，最高 256×256；5 地形笔刷、40 步撤销、60 FPS；Godot 4.3+ 导出：TileSet .tres（CanvasTexture diffuse+normal + 47-tile chamfered physics_layer_0 碰撞）+ 可运行 .tscn（预填 binary tile_map_data）+ godot4_living_water.gdshader 绑定 world_shore_sdf.png；另有 Tiled .tsx WangSet/.tmj、LDtk IntGrid/autoLayerTiles、Unity 2D 47-rule RuleTile JSON、RPG Maker MZ/MV 标准 A2 图；AI-Agent Native：零依赖 Node CLI + 3 工具 JSON-RPC 2.0 MCP 服务器（Cursor/Claude Code/Gemini CLI 对口）；浏览器模板本地运行、"Nothing is uploaded"；MIT、零依赖、tests-passing 徽章。
- **各方反应与争议点**：0 star 新仓库，无第三方使用反馈（issue/社区讨论未及抓取）；「AI-Agent Native」是营销口径还是真实可用需实测；47-tile 方案输出上限取决于输入基块质量，README 未附基块绘制规范细节（未及抓取）。
- **与本团队关联**：正面命中 2D 像素地形管线——Tiled .tmj/WangSet 与 Godot .tres 双出口正好贴我们 Tiled + Godot 4.7.2 工具链；Shore SDF → 水体 shader 是现成的「SDF 深度图驱动水面」参考；纯 2D 贴图合成、无 GPU 渲染依赖，CPU-only 无影响；10→47 的合成直接省掉每套地形 2~3 天手绘过渡。
- **对规约/工作流的影响**：验证可用即可开 exp/* 工单「基块 → 自动 autotile → Godot TileSet」；其 3 工具薄 MCP 形态（只传参数）与 mcp-and-headless 规约同款；产物为脚本 + 小贴图，大资产照旧走 MinIO，不动现规约。
- **建议动作**：可直接试装（CLI 先跑通 10 基块 → 47 tile → Godot .tres 导入冒烟，再验 .tscn 与水体 shader）。

---

## 条目 2｜justanimate — 本地、免费、agent 可驱动的像素游戏素材生产线

- **类型**：GitHub 仓库（Rust CLI + Rune 桌面界面 + MCP 服务器，前接 ComfyUI）
- **来源 URL**：https://github.com/justdoswift/justanimate
- **抓取日期**：2026-12-02

- **事件与时间线**：2026-11-30 创建、12-01 推送，0 star；README 中文，作者定位「本地、免费、agent 可驱动的像素游戏素材生产线。一条描述进，一张能直接放进 Godot 的 sprite 出」。
- **数据与证据**：管线：描述 → ComfyUI（SDXL base 1.0 + pixel-art-xl LoRA）→ 抠图（macOS 系统 Vision）→ 裁切 → 面积平均缩放（非最近邻，防缩到 32px 糊成一团）→ 色板量化 → 32/64/128px png → Godot atlas.png + .import + AtlasTexture；痛点自述「最后 200 米最烦：背景抠不干净、缩到 32px 糊成一团、色板花掉、导进引擎还要手摆图集」；三入口同一后端：ja-pixel CLI / Rune 界面（素材库 + 多行批量）/ justanimate-mcp（generate_sprite 出 N 候选带分数、generate_batch 每主题自动取最优存库、save_sprite、list_sprites、export_godot）；批量质量门「最高分低于 0.6 说明这批全废，不存，会提示重跑」；尺寸写进文件名后缀（a_rusty_water_can_64.png），同物件多尺寸共存；接入示例 `amp mcp add justanimate --env JUSTANIMATE_SPRITES=$PWD/output/sprites -- $PWD/target/debug/justanimate-mcp`；前置 macOS（抠图用系统 Vision）+ ComfyUI + SDXL + pixel-art-xl LoRA + Rust + uv。
- **各方反应与争议点**：0 star 全新项目无外部反馈（未及抓取）；硬依赖 macOS Vision 抠图——我们的 coder-host 是 Linux，该环节必须替换（如 rembg）才能跑；候选评分器的实现细节 README 未展开（未及抓取源码）。
- **与本团队关联**：与我们 Aseprite/像素管线互补——它补的正是「AI 出图 → 像素可用 → 引擎图集」这段我们没自动化的空档；「面积平均缩放而非最近邻」是被反复验证的像素化正确做法；「候选打分 + 不过线不落盘」的 gate 思路可直接抄进任何出图工作流。
- **对规约/工作流的影响**：可开 exp 工单验证「ComfyUI →（Linux 化后端）→ Godot 图集」替代手工流程；若跑通可沉淀为出图流水线组件；LoRA 权重与模型属大资产，按规约走 MinIO 不进 Git。
- **建议动作**：仅存档（macOS Vision 硬依赖与 Linux 环境不匹配；但 0.6 分数门与面积平均缩放两条做法可先写进美术验收清单）。

---

## 条目 3｜game-qa-agent + game-loop-mcp — 让 AI 代理全程玩测并实机驱动一款游戏（同作者两条合并）

- **类型**：GitHub 仓库 ×2（MCP 服务器：AI 玩测 QA 编排 + 实机运行驱动）
- **来源 URL**：https://github.com/wjrosa/game-qa-agent ； https://github.com/wjrosa/game-loop-mcp
- **抓取日期**：2026-12-02

- **事件与时间线**：同作者 wjrosa 两仓，均在 12-01~12-02 窗口创建/推送，0 star；README 自述 game-loop-mcp "grew out of three games we develop with Claude Code"——从真实在研项目提炼后开源；本日与条目 4、5 同属「给游戏接 agent」密集上线。
- **数据与证据**：game-qa-agent：MCP client ──MCP──► gameqa ──GQP（Game QA Protocol，WebSocket）──► 游戏 + probe；probe 每游戏约 1 文件（Unity/Godot/web 适配），主张 "State as text, not only pixels"；"Hits-to-die, dead buttons, overflowing text, sliding enemies and memory leaks are measured, not guessed from a video"；game.yaml Game Spec 当 oracle（cause→effect 机制、平衡目标、预算）；findings 两级 verified（实测过/复现过）与 leads；门禁 PASS/FAIL/INCOMPLETE 且 "stays closed until every review item has a verdict"；demo 自证：`uv sync && uv run gameqa demo` 玩内置 Lantern Keep（故意埋 17 个 bug）输出 "FAIL: 14 verified, 6 leads, 6 items to look at"，样例 findings 含 F010「Memory grows 109 MB/min in library」、F018 占位符 "{0} coins"、F001 NullReferenceException（DrawerAnim.Play()）；测试套件断言每个埋下的 bug 都被抓到。game-loop-mcp：Node 零依赖；监听器几百行单文件跑在游戏主线程（Unity GameLoopRpc.cs / Python stdlib gameloop_rpc.py 每帧 rpc.pump() / PROTOCOL.md 声明可移植）；MCP 侧 7 工具 status/launch/exec/wait/screenshot/log/close；launch 以 GAME_RPC=1 启动且 "Refuses while an instance already runs"（可能是别的 agent 的实例）；close "Never force-kills"——在线客户端强杀会服务器端挂在线；写命令必须先 arm write 且全部留痕；wait 工具按正则轮询。
- **各方反应与争议点**：0 star 无第三方反馈（HN/Reddit 讨论未及抓取）；probe 需要在游戏代码里加约 1 个文件，「不改源码测成品」场景不适用；verified/leads 由 agent 自报，仍需人工抽检；两仓绑定设计，单用其一价值打折。
- **与本团队关联**：正面命中「AI playtest 基础设施」优先项——把 QA 从看视频猜变成量出来；状态文本化比截图方案省 token 且可断言，适配我们 CPU-only 无 GPU 的实机验证；game-loop-mcp 的 PROTOCOL.md 可移植性意味着给 Godot 工程加一个探针文件即可接入；「launch 拒绝重复实例」「close 永不强杀」「arm write 全留痕」三个安全细节与我们多会话共用 coder-host 的现实完全对口。
- **对规约/工作流的影响**：可开 exp 工单验证「Godot Demo 包 + probe + game-qa-agent 自动回归」替代部分人工试玩；PASS/FAIL/INCOMPLETE 门禁形态可借鉴进 qa-report 流程与 settle_gate 验收段；若落地可在 scripts/audit/ 加 AI 玩测回归报告校验。
- **建议动作**：★值得深挖（先跑 demo 验证 GQP 协议与门禁行为，再评估给 exp-template 写 Godot probe）。

---

## 条目 4｜Probably Stolen MCP Bridge（ps_mcp_bridge）— 直接内嵌进发售游戏 0.46D 的 MCP 服务器

- **类型**：GitHub 仓库（Unity 游戏 mod：C# DLL，Streamable HTTP MCP）
- **来源 URL**：https://github.com/Geopanret/probably-stolen-mcp-bridge
- **抓取日期**：2026-12-02

- **事件与时间线**：《Probably Stolen》0.46D 游戏内嵌 mod，仓库 12-01~12-02 窗口创建/推送，0 star；README 双语（英文/中文）；按游戏 ModScanner 合规审查口径准备的能力申报说明齐备。
- **数据与证据**：单一托管 DLL、零依赖；在 Unity 主线程 Update() 里用非阻塞 Socket.Poll 跑 MCP Streamable HTTP（JSON-RPC 2.0，http://127.0.0.1:17325/mcp）；0 后台线程、0 反射（统一走官方 ModReflect）、0 P/Invoke、0 HardFlags；ModScanner 只申报 network capability 且严格绑定 127.0.0.1；默认 AllowControl=false 只读、AllowInspectReflection=false；可选 Bearer Token；玩家按 ESC 随时紧急中断并回滚；McpToolRegistry.RegisterTool(...) 扩展口让第三方 mod 注册工具并自动套同一护栏；同时读 UGUI（Canvas/Selectable/TMP_Text）与游戏原生 PixelWindow（TreeNodeRender/SelectableElement 等）两套运行时活树；用途：AI 辅助 Mod QA、UI/配方窗口检查、Unity 日志流读取、带护栏虚拟输入；安装 3 步 + /health 验活；Claude Code/Cursor 原生 url-config 直连，stdio-only 客户端走 mcp-remote。
- **各方反应与争议点**：0 star 新仓库；「内嵌发售游戏的 MCP」在 mod 社区的接受度与账号风险讨论未及抓取；默认只读 + ESC 中断是作者自律设计，无外部安全审计；对本 mod 生态之外的 Unity 游戏无可移植性（架构可借鉴、二进制不可装）。
- **与本团队关联**：我们不做 Unity mod 生态，但它是「进程内嵌 MCP 服务器」三个样本（对照条目 3 游戏内监听器、条目 8 Godot autoload）中合规设计最完整的一个；零线程主线程轮询架构对我们未来给自研 Godot 游戏内嵌 agent/调试通道是直接参考；「能力面只申报 network 且绑 loopback」的声明思路可借鉴。
- **对规约/工作流的影响**：若未来给自研游戏加 agent 通道，建议固化三条铁律：默认只读、显式 arm 后才可写、玩家一键紧急中断回滚——本仓库是最成文的先例；实验工单可引用其 /health 验活模式做接通性检查。
- **建议动作**：存档（架构与合规设计参考；无直接安装价值）。

---

## 条目 5｜factorio-agent-bridge + GrayBridge — 两条「进程内接 agent」通道：RCON 与 BepInEx HTTP（合并归档）

- **类型**：GitHub 仓库 ×2（Factorio Lua mod + Python stdlib 客户端；Poly Bridge 3 BepInEx 5 插件 + Python 客户端）
- **来源 URL**：https://github.com/imagius/factorio-agent-bridge ； https://github.com/Komeiji-Shiki/GrayBridge
- **抓取日期**：2026-12-02

- **事件与时间线**：factorio-agent-bridge 12-01~12-02 窗口创建/推送；GrayBridge 11-30 创建；两仓均 0 star；与条目 3、4 同期密集出现，同属「给没有 agent 接口的现有游戏接 agent」流派。
- **数据与证据**：factorio-agent-bridge：不走截屏与模拟点击，走 Factorio 官方 RCON（:25575）暴露约 30 个游戏形状函数，json 进出，零依赖 Python 客户端（stdlib）；明示 "no reflection hooks, no memory reading, no input injection"；scan 返回每 tile 一字符的 ASCII 地图；"The agent still pays"——放置/合成消耗 agent 自己背包、crafting 走配方树；唯一例外 give(item,count) 是 README 明文标注的开发动词（"you are puppeteering a save file"）；安装要求 mods/ 下目录名与 info.json 的 name_version 完全一致。GrayBridge：BepInEx 5.4.23.x + PB3 v1.3.4（Unity 2022.3 Mono）；每次放置过游戏自身 AllowPlacement / TryFormEdgeBetweenJoints 校验，建造区、预算、灰置材料、最大边长与玩家一致，"No cheat functions are used"，"the agent has to solve the level under the real rules"；record-guard：API 驾驶期间存档槽/自动存档/战役与周挑战进度/Steam 排行榜上传/成就全部冻结，人首次真实按键或 60 秒无 API 命令后释放，API 启动的模拟保持受保护直到结束；pb.py status 查 protectArmed；游戏更新后先查 BepInEx 日志 "protect: missing ..." 再信 guard；loopback-only + 拒绝带 Origin 头或外来 Host（DNS rebinding）请求，纯 GET 只读；作者晒 5 个 agent 实桥全部 0 断（CR-10 预算 $19,431/$24,000 内；RTA-03 让 200 质量铁砧坠落楔进路基成为路面一部分，峰值应力 97.5%）；读私有字段用反射。
- **各方反应与争议点**：两仓均 0 star 无第三方反馈（未及抓取）；GrayBridge 依赖读私有字段反射，游戏一更新就可能失效——作者自己写了「升级后先查 protect: missing 再信」的免责；record-guard 的 60 秒静默释放阈值是否够严可议；factorio 侧 give() 虽明文标注仍属可越权动词，用于正式评测时必须禁用。
- **与本团队关联**：这是「怎么给一个没有 agent 接口的现有游戏接 agent」的两种正解——优先找官方 sanctioned channel（RCON/服务器 API），其次进程内 mod；比截屏 + 模拟点击稳定一个量级；「The agent still pays / 谁在操作谁拥有结果」的记账边界，对我们日后做 AI 玩测排行榜或自动化验收防「agent 刷成绩」直接可用；全是逻辑通道不靠视觉，与 GPU-less 环境无冲突。
- **对规约/工作流的影响**：值得把「接现有游戏优先官方通道（RCON/HTTP API），不碰内存读取/输入注入」写进 AI 玩测实验的约束模板；record-guard（API 驾驶期间冻结成绩类写入）可进 qa-report 类实验的设计清单。
- **建议动作**：存档（两款游戏均非我们目标引擎，但模式是范本；日后做「AI 玩现成游戏」实验时 factorio-agent-bridge 是首选样本）。

---

## 条目 6｜GameSwarm — 模型无关的多工种并行游戏研发 Harness · 活的项目 Wiki · 跨引擎连接器工作台

- **类型**：GitHub 仓库（Node.js ≥20 工作台 + CLI + 6 工具 MCP 服务器，MIT，零第三方依赖）
- **来源 URL**：https://github.com/Ratevoid/gameswarm
- **抓取日期**：2026-12-02

- **事件与时间线**：12-01~12-02 窗口创建/推送，0 star；README 完整含安装、六连接器、知识库清单与本地模型附录（ModelScope app.py + DGX Spark vLLM http://127.0.0.1:8000/v1）。
- **数据与证据**：痛点三连：单线程串行改码一轮 5~12 分钟等待、长会话失忆致架构漂移、通用 agent 缺跨引擎落地；3 工种 @world-art / @gameplay / @audio-config 经 Promise.all 按文件所有权切片并行落盘，实测 2.3x–2.8x 墙钟加速；Living Project Wiki（.gameswarm/wiki/*.md）：6 页双向链接知识库，每轮强注入锁定约束与决策史，改动自动演进版本号；Fail-Closed 双门禁（node --check / Godot 4 静态校验 + 跨文件 export 契约保护）+ 失败 1-Shot 自愈；零 Token 实时滑块 20ms 热重载 + 视觉画布时光机（改前改后截图自动留存、一键原子回滚）；12 大实战知识库按工种路由注入（PBR 光影、打击感、零穿模、像素堆叠、Godot 4、Unity URP 等）；6 连接器：Unity EditorWindow / Blender GLB / Godot 4 EditorPlugin / Tripo3D / UE5 Python / MCP Server（gameswarm_create_project / parallel_edit / rollback / inspect / wiki / knowledge）；CLI `node bin/gameswarm.mjs --dir <repo> "需求"`；port 5200；兼容任意 OpenAI 接口含 Ollama 与本地 vLLM。
- **各方反应与争议点**：0 star 全新仓库；2.3x–2.8x 与「12 大知识库」均为作者自报数字，未及第三方复测；知识库注入质量决定产出上限，README 未给评测集；Unity/UE5 连接器在 CPU-only Linux 机上无法全验。
- **与本团队关联**：正面命中「多 agent 并行研发」优先项——文件所有权切片正是多会话并发改 Godot 工程想要的隔离模型，且带 Godot 4 静态校验门禁的现成实现；Living Project Wiki 与我们 docs/research 沉淀思路同构，可借鉴「每轮强注入 + 版本演进」；Godot 4 连接器 + 知识库按工种路由对 2D 团队即插即用；Node ≥20 本机已备（与 free-tex-packer-cli 同栈）。
- **对规约/工作流的影响**：可开 exp 工单试装：拿 exp-template 跑 3 工种并发小样，验证 .tscn/.tres 并发写是否被其门禁兜住；其 fail-closed 门禁（node --check + Godot 静态校验 + export 契约）可对照补强 settle_gate 的 lint 段；若有效，Wiki 目录结构可写进 exp-template。
- **建议动作**：可直接试装（优先验证 Godot 4 路径；Unity/UE5 连接器跳过）。

---

## 条目 7｜Project L2 — 本地优先的 AI 游戏翻译工作室（Godot 4.7 桌面端 + Go TUI + ACP/MCP 双接入）

- **类型**：GitHub 仓库（Godot 4.7.2 桌面应用 + Go TUI/CLI，MIT + OFL 字体）
- **来源 URL**：https://github.com/Parrthu/Project-L2-public
- **抓取日期**：2026-12-02

- **事件与时间线**：11-29~11-30 窗口创建，0 star；当前 v1.1.0（MultiAgentCoordinator 已并入）；README 工程化程度高（测试分层、发布前检查脚本、性能基准齐全）。
- **数据与证据**：v1.1.0 MultiAgentCoordinator：主 AI 定全局术语 → 1~8 子代理按章分片 + Work-Stealing 抢任务 → 实时上报术语 → 冲突仲裁 + WorkerThreadPool 对齐，CLI 实测 6.09× 翻译提速；64KB×16 分块流式读入；TextGuard 掩码/还原 %s、{0}、[player]、\c[1]\N[1] 等控制符；SHA256 快照备份 + 一键 100% 恢复；三级写入沙箱 approval_required / workspace_write / full_access；只读引擎扫描覆盖 Unity/Unreal/Godot/Ren'Py/RPG Maker MV-MZ/老 RPG Maker/Kirikiri，并拦截 EasyAntiCheat/BattlEye/Vanguard 游戏；API Key 只存 user://settings.cfg；接入面：l2 acp serve（loopback 127.0.0.1:3426，防 CSRF/DNS rebinding）+ l2 mcp serve（stdio，默认只读，--allow-write 才放开）；零模型绑定（任意 OpenAI 兼容 API 含 Ollama，无 key 可跑 Mock）；测试 --tags=unit,integration,contract|e2e|live + pre_release_check.py 12 条规则 + go test -race + 40k 词条基准 P50/P95。
- **各方反应与争议点**：0 star 无外部反馈（未及抓取）；6.09× 为作者自报基准（有 40k 词条 P50/P95 支撑，但无第三方复现）；对带反作弊的网游只做只读扫描并主动拦截，边界自觉清晰；多代理翻译的术语一致性依赖主 AI 仲裁质量。
- **与本团队关联**：与条目 6 同款「分片 + work-stealing + 仲裁」编排但落地在翻译域——本地化正是小团队常后置的环节；本地优先 + 任意 OpenAI 兼容接口（含 Ollama）意味着可挂本地模型零 API 成本试；TextGuard 的占位符/富文本标签保护是所有「AI 改游戏文本」场景的通用组件；Godot 4.7.2 桌面应用与我们主引擎同版本，可直接读源码学其桌面工程结构。
- **对规约/工作流的影响**：团队日后做中文化/多语言时可从 exp 起步验证 l2 CLI + 本地模型路径；其「三级写入沙箱 + 默认只读 MCP」与 mcp-and-headless 的权限分级思路一致，可作对齐样本；API Key 只进运行机配置不进仓库——与凭证规约同款，无需改规约。
- **建议动作**：存档偏试（暂无本地化需求则存档；有需求时 l2 CLI 直接试，Mock 模式零 key 可先跑通流程）。

---

## 条目 8｜SDFX Music Maker — Godot 4.7 + C++ GDExtension 的桌面 DAW，内置 MCP 服务器

- **类型**：GitHub 仓库（Godot 4.7 GDScript UI + C++ GDExtension 音频引擎，代码 MIT、素材 CC0/BSD）
- **来源 URL**：https://github.com/shogo-yanuma/sdfx-music-maker
- **抓取日期**：2026-12-02

- **事件与时间线**：11-29~11-30 窗口创建，0 star；README 日文；自述源自节奏游戏 SoundFreaX 的 DAW 分支，现成为通用桌面编曲工具。
- **数据与证据**：FL Studio 式 pattern→playlist 工作流；音频引擎为 C++ GDExtension（godot-cpp 子模块 + libogg/libvorbis 导出 OGG）；工程 .sfxproj 是 JSON、可版本化；MCP 服务器即 autoload/mcp_server.gd，监听 127.0.0.1:47820/mcp（Streamable HTTP + Origin 校验），接入一行：`claude mcp add --transport http --scope user sdfx-music-maker http://127.0.0.1:47820/mcp`；工具覆盖 song/parts/tempo/channels/synth 音色/pattern/notes（音名 + 16 分单位）/playlist 片段与轨道/mixer + 效果器/automation/play-stop/undo-redo/保存/OGG·WAV 导出/MIDI 导入；AI 做的操作可 Ctrl+Z 撤销，状态栏显示 AI 调用记录；非破坏采样切片（onset/equal/beat 三模式，chop 后按 C4 起映射键盘）；MIDI 导入把相同小节去重成共享 pattern；管弦音色 VSCO 2 CE（CC0，约 3.1GB，fetch_vsco2.sh 拉取，round-robin + 力度切换 SFZ）。
- **各方反应与争议点**：0 star 无反馈（未及抓取）；日文 README 对团队有阅读摩擦（工具链本身无语言障碍）；Godot 做 DAW 的音频延迟与稳定性未经验证；3.1GB 音色库属大资产——作者用脚本拉取而非进 Git，做法正确。
- **与本团队关联**：音乐/音频是我们 AI 全流程版图（代码/美术/音频/测试）的空缺环节——这是首个「游戏引擎做的 DAW + MCP 全曲编辑」样本，Claude 可直接下指令编曲、调混音、导 OGG，产物直接进 Godot 项目；.sfxproj JSON 可版本化 + AI 操作可撤销，契合「Git 管 JSON、大音频走 MinIO」分工；非破坏切片与 MIDI 去重对 2D 游戏音效/loops 制作实用。
- **对规约/工作流的影响**：可开 exp 工单验证「Claude → MCP → 编一段 BGM → 导 OGG → 进 Godot」音频产线；跑通后音频资产按现规约入库（大音频走 MinIO、工程 JSON 进 Git）；其 MCP autoload 写法是「Godot 游戏内嵌 MCP」的最简参考实现（对照条目 4 的 Unity 版）。
- **建议动作**：存档（音频需求未排期；需要 BGM 原型时优先试装）。

---

## 条目 9｜godot-kanban-console — Godot 4 多代理看板 + 零绑定监督者控制台（全中文文档）

- **类型**：GitHub 仓库（看板 Web 控制台 + Python CLI 监督者；fork multidimensionalcats/kanban-mcp 并集成 GodotPrompter，MIT）
- **来源 URL**：https://github.com/lumeng-Agt/godot-kanban-console
- **抓取日期**：2026-12-02

- **事件与时间线**：12-01~12-02 窗口创建/推送，0 star；全中文 README；来源声明清晰：fork kanban-mcp + 集成 GodotPrompter 的组合。
- **数据与证据**：角色绑定看板列：GodotPrompter 9 个专家角色 / 59 个 Godot 4 技能 symlink 到 <project>/.agents/skills/godot-prompter（并生成 AGENTS.md / GEMINI.md），角色只能取自己列的任务；Godot MCP 写权限全团队最多 1 个角色持有，从源头避免并发写场景；零绑定监督者：不依赖任何 MCP，任何 agent 宿主（Antigravity/Codex/Claude Code/DeepSeek dsh/Cursor/OpenCode）都能跑 todo→in_progress→review→done 静默流转 + 不合格自动打回重做；CLI kanban-supervisor status|dispatch "需求" --title ... --wait 免 MCP 调度；.tscn/.tres/.uid 文件冲突锁（lock_files / unlock_files / list_locked_files，30 分钟自动释放）；可选窗口唤醒（Win32/AppleScript/xdotool，优雅降级）；Python 3.10+，控制台 http://127.0.0.1:5001，KANBAN_BACKEND=sqlite。
- **各方反应与争议点**：0 star 无反馈（未及抓取）；.uid 冲突锁直击 Godot 多 agent 并发真痛点，但锁粒度与 30 分钟自动释放的竞态边界未经大流量检验；其 9 角色/59 技能与本机已装的 godot-prompter 生态版本一致性未核对。
- **与本团队关联**：直接是「多 agent 并发改 Godot 工程」的管控层——文件所有权切片（条目 6）+ 写权限单角色 + .tscn/.tres/.uid 冲突锁三层防护，正对我们多会话共用一个 Godot 工程的现实；零绑定监督者让现有 Claude Code 会话无需新增 MCP 即可接入看板流；全中文文档降低上手成本；Python 3.10+ 本机满足。
- **对规约/工作流的影响**：试装后可把「并发改 Godot 工程前先 lock_files、改完 unlock」写进多代理实验操作模板；「写权限最多 1 角色持有」可直接抄进多代理工单的角色表；看板流转记录（sqlite）可作过程证据留存。
- **建议动作**：可直接试装（与条目 6 二选一先试：kanban-console 更轻、不绑定工作台）。

---

## 条目 10｜Pixel Craft — Rust 像素编辑器：像素骨骼 IK + MCP AI 控制 + Godot 4 SpriteFrames 导出

- **类型**：GitHub 仓库（Rust/egui 桌面像素编辑器；注意：仓库无 LICENSE 文件）
- **来源 URL**：https://github.com/migueltico/pixel-craft
- **抓取日期**：2026-12-02

- **事件与时间线**：12-01~12-02 窗口创建/推送，0 star；README 西班牙语；发布页提供 Windows x64 预编译 zip 与示例工程（gabinete-solar.pixelcraft）下载；docs/control-ia.md 为 MCP 契约文档。
- **数据与证据**：全功能像素编辑器：库/精灵/动画管理、魔法选择器（套索/椭圆/色彩容差 + 累积采样）、径向 2/4/8 + 镜像 + 9 拷贝 mosaic（笔迹可跨缝）、可调 dithering 渐变、洋葱皮、逐帧时长、图层 HSB + 5 混合模式；Huesos(K) 骨骼系统：编辑骨架/摆姿两模式，FK 旋转 + IK 目标拖拽；像素绑定三路线——套索精确选区（Vincular selección）、骨骼区域 profile（圆/直/方/椭圆 + 影响 px 半径）、一次选整条链按最近骨骼自动分配，绑定后仍可手修；导出 sprites.png 图集 + animaciones.json（区域/毫秒/标签）+ animaciones.tres Godot 4 SpriteFrames（拷进项目挂 AnimatedSprite2D 即用）；IA 按钮一键复制 MCP 配置，agent 能读帧为图像、在图层作画、编辑时间线、导出，与编辑器共享撤销历史；同一二进制 `--mcp --headless` 后台独立草稿；`cargo run --release --locked` 构建。
- **各方反应与争议点**：0 star；仓库无 LICENSE 文件——默认版权保留，正式使用前必须向作者确认授权（本条最大红旗）；像素骨骼 IK 的形变质量未经验证（示例为 4 帧 125ms/帧 步行小样）；西语文档对团队有阅读摩擦。
- **与本团队关联**：功能面对口我们 Aseprite 工作流（图层/调色板/洋葱皮/图集导出），亮点是「骨骼 IK + 像素绑定」——若可用，2D 角色可只调骨骼产出便宜的多帧变体；Godot .tres SpriteFrames 直出贴我们管线；MCP 共享撤销历史 + --headless 草稿与「薄 MCP 只传参数」规约契合。
- **对规约/工作流的影响**：许可未明 → 不入正式管线、不进 CI、不做二次分发；列观察项跟踪其 LICENSE 动向；若授权明朗且 IK 质量达标，可作 Aseprite 之外的第二像素工具实验（源文件体系仍归 Aseprite）。
- **建议动作**：仅存档（无许可证红旗 + 西语文档；跟踪 LICENSE，暂不试装）。

---

## 条目 11｜Claude Game Dev Skills — 游戏开发 Claude Code 技能套件的参考文档站

- **类型**：GitHub 仓库（纯文档，CC BY 4.0；文档所述技能本体不在本仓库分发）
- **来源 URL**：https://github.com/ThiinkMG/claude-gamedev-skills
- **抓取日期**：2026-12-02

- **事件与时间线**：12-01~12-02 窗口创建/推送，0 star；README 明确自述这是个人技能套件的参考文档（"The skills it documents are personal tooling and are not distributed here"），上游模板指针 Donchitos/Claude-Code-Game-Studios。
- **数据与证据**：三层入口设计：/start-game-dev 前门（"Asks one question, routes to the right skill. No work of its own"）→ /49-game-dev 工作区（创建/列出/恢复/改名/移动游戏项目）→ /ai-gamedev-workflow 八问 intake + 从 27 个分析过的教程视频取答案；另有 7 个通用 agent（会话记录/安全审计/机密/视频剪辑/叙事/法务/深调研）与 78 技能项目模板综述；文档纪律：每页固定 13 节同序模板；引用政策 "Links are never constructed or guessed"——URL 确认不了只署频道 + 标题，绝不拼造；创作者观点冲突两面并陈不站队；MCP Servers 页圈定游戏工作最要紧的三个；Related：JrLordMoose/Advanced-Claude-Sub-Agent-Directory。
- **各方反应与争议点**：0 star；「文档在、技能不在」是明确自我声明，切勿误装；方法论依据是 27 个教程视频而非工程实测，观点冲突靠并陈不靠裁决；CC BY 4.0 允许署名改编，抄结构无许可障碍。
- **与本团队关联**：可当「怎么给游戏团队设计 Claude Code 技能包」的免费蓝图——前门路由/工作区/intake 三层分工、13 节固定模板、引用纪律都能直接借来写我们自己的 gamedev 技能集（与本机已装 godot-prompter 59 技能做增量而非重复）；「49-game-dev 工作区」概念对我们多 exp 分支并行的项目组织有参考。
- **对规约/工作流的影响**：若沉淀团队技能包，建议采纳两条纪律：技能页固定模板（可审可 diff）、引用不拼造 URL（与雷达「禁止编造」同源）；上游 CCGS 78 技能模板值得另开一次侦察。
- **建议动作**：试（读）——通读 docs/index.md + mcp-servers.md + augment-and-tailor.md 摘可抄结构；不安装。

---

## 条目 12｜ai-pixel-art — AI 原画 → 游戏像素立绘/表情/CG 的 Claude Code 技能（README 韩文）

- **类型**：GitHub 仓库（Claude Code skill + Python 工具链，MIT）
- **来源 URL**：https://github.com/Backhacandy/ai-pixel-art-skill
- **抓取日期**：2026-12-02

- **事件与时间线**：12-02 创建/推送（窗口内最新）；README 韩文 + 文末英文摘要；自带虚拟示例人物 example_hero 的完整 prompt/spec 样例，可直接照抄起自己的项目。
- **数据与证据**：整线闭环：gen_codex.py / cg_gen.py / bg_gen.py 出高分辨率原画（codex CLI 生成，可选——自带或别处生成的原画同样能跑后续）→ pixelize.py 一次性缩量 + 量化（人物调色板固定、无抖动、sel-out、眼/线/外轮廓修正）→ 160px 立绘（表情/眨眼/说话帧）、640×360 CG、视差背景层；检查闸门工具族：face_ref（原画对位 160²）/ face_zoom（原画|像素并排放大）/ face_check / face_verify / face_gap（眉间距）/ face_ratio（脸比例）/ face_nose（救回被抹掉的鼻子）/ cg_gates_summary；FAIL 时 --publish 无反映以 rc 2 退出属正常 → 按 check_{key}.json 与 sheet_{key}.png 修 specs 的 exprs.grow 再跑；用户在评审页批准后才 --publish --allow-assets 写入游戏目录与 manifest；config.json 管路径（art_src 建议放 Git 外/preview_dir/portraits_dir/cg_dir/manifest）；红线成文：生成 prompt 不写真实画师/工作室/作品名、儿童角色 non-sexualized（Modest, childlike, non-sexualized）、pixelize 吃内存一次跑一张；Python 3.10+，依赖 numpy/Pillow/opencv-python/scipy/scikit-image/scikit-learn；安装即拷 ~/.claude/skills/ai-pixel-art/。
- **各方反应与争议点**：0 star 全新；codex CLI 生成环节绑定 OpenAI 生态（可绕开：自带原画只跑像素化与检查）；韩文文档有阅读摩擦（英文摘要可用）；「一次一张」的内存约束作者自己写明——与我们高内存守则同款自觉。
- **与本团队关联**：与条目 2 互补且更完整：条目 2 管「像素化 + 引擎落盘」，本条管「原画 → 像素立绘 → 检查 → 审批发布」全程，且把质控做成了工具族——正是我们「AI 出图没人审」缺的一层；160px 立绘 + 表情/眨眼/说话帧规格可直接用作我们 NPC 立绘实验的规格基线；「FAIL 即 rc 2 不落盘 + 人工审批后才进游戏目录」与我们「人是第一责任人」完全同构。
- **对规约/工作流的影响**：可开 exp 工单：AI 原画 → pixelize → face_check 门 → 人工审批 → 进 exp 游戏目录；其检查项（眉间距/脸比例/鼻子回归）可反哺我们对 AI 生成像素图的验收清单；MIT 许可无障碍，大原图走 MinIO（作者同样建议 art_src 放 Git 外，与我们「大资产不进 Git」同款判断）。
- **建议动作**：★值得深挖（先把 pixelize.py + face_* 工具族单独拉出来接现有出图小样；codex 生成环节可后补）。

---

## 附录：趋势信号（不计条目）

侦察中抓到头部、只读到 README/标题级、未全文归档的弱信号：

- Saladin2020/easyinterior + easyaction：泰国作者「Easy 系列」游戏机制组件库——平台跳跃物理（coyote time/jump buffer/单向平台）+ 实时动作战斗；TS 核心与 GDScript 移植输出确定性一致（同 digest）；导 Godot 4.3+ / PixiJS v8，MIT、Node ≥20、带 CI。「组件化机制库 + 确定性跨语言移植」值得跟踪。
- lukevaladie/MonheganAI：自托管协作浏览器游戏工坊 + 街机，Node 单进程单游戏，Colyseus 权威房间；文档覆盖接入两个编码 agent、提案评审、发布与安全检查。
- mifsopo1/MifBridge-Field-Manual：CC BY-NC-ND 4.0 免费书，覆盖 UE 4.27/5.3-5.8、UEFN、Blender 3.6-5.2、Unity 的「用 AI agent 做游戏、每个结果都检查」field manual（MifBridge 1.4.0）。
- Eternal128/cubicle：npm 包 @eternal128/cubicle，「会自检的 AI 开发团队」——人批计划，builder 各自分支写码，tester/auditor/reviewer 打回直到合格，人只 merge。
- tahircan2/NumerForge：Unity 6 + Photon Fusion 2 RTS，自然语言指挥 AI 指挥官（MCP 接入）。
- RoudlerLOL/hpr-modding-skill：Claude Code 插件，把「往 NFS Hot Pursuit Remastered 里 mod 车」的整条已跑通管线（DGIorio Blender 3.6 插件、调好的材质值、脚本）固化成技能——「成品 mod 线 → skill」范式。
- ehwan/roundtable-agents：Codex/Claude Code/Antigravity 本地圆桌技能，一个 agent 实现、另一个评审，跨 Linux/macOS/WSL/Windows 原生。
- jrep41/mcp-code-mode（西语）：把几百工具的 MCP 服务器折叠成 search/get_schema/execute 三个工具，宣称省 97% token、懒加载毫秒启动（Python 3.13+/FastMCP，MIT）——对我们 godot-ai 大工具面 MCP 的 token 消耗是直接候选方案。
- ummo93/Godot-project-skeleton：Godot 4.7 + GECS + GUT + Godot MCP Toolkit 起步模板，AGENTS.md 写架构规则——与仓库 exp-template 同构，可对照借鉴。
- genlogin/genstream-game-localization：桌面 AI 翻译 + AI 配音（TTS）+ 补丁安装器，Ren'Py/RPG Maker MV-MZ/Unity/UE，EN+VI，个人非商业免费——条目 7 的「他人游戏」变体。
- 非仓库信号：HN 讨论「Fewer」宣称砍 86% token；@rive-app/webgl2 npm 包（agent-native 2D 引擎）；summer-engine npm 包；kmaksuut/godot-antigravity-mcp。
