# 源文归档｜game-agent-lab：Slay the Spire / 魔塔双游戏 Agent 工程实录（桥接/排障/可复算评测）

## 元信息

- **原始URL**：https://github.com/lwt-dev-ai/game-agent-lab
- **README 原文**：https://raw.githubusercontent.com/lwt-dev-ai/game-agent-lab/master/README.md
- **抓取日期**：2026-12-03（GitHub API 元数据 + curl 直取 raw README 逐字）
- **GitHub API 元数据**（2026-12-03 核查）：创建于 2026-12-02T05:05:02Z，最后 push 2026-12-02T05:08:32Z，stars 0，size 153KB，语言 Python，License MIT，topics: agent / automation / game-ai / java / llm / python / slay-the-spire
- **License**：MIT
- **类型**：开源仓库 / agent 工程实录（源码 + 运维评测脚本 + 按日期归档运行记录与排障笔记）
- **关联条目**：已存档未收录（有意不立条；见 daily/2026-12-03.md 检索覆盖·已存档未收录候选清单）
- **窗口口径**：仓库创建 2026-12-02T05:05Z，在本日窗口（12-02 上午 ~ 12-03）内
- **收录边界**：个人单机实践、0 star 新仓库；Slay the Spire 侧只发布 7 文件核心链路快照（后续演进的源码未随仓库发布，只以笔记形态存在）；魔塔章节无源码（在另一台环境的 WSL 侧）；未通关（最后一次冲第二幕 BOSS 未过）；强依赖外部 key，无 key 时自动落 Mock 模式。
- **存档目的**：防 link rot；「状态提取 → 阶段路由 → LLM 决策 → 动作执行」三层架构 + 7 项可复算评测指标 + 闭环防死循环机制的全文存档，供本团队 AI playtesting 门禁与评测口径设计直接参考

## 借鉴要点

1. **不用像素/OCR 的论证与本团队「状态通道优先」流派互证**：作者给出双链路对比表——链路 A 杀戮尖塔走 CommunicationMod 把 `game_state` JSON 逐帧推到 agent stdin、stdout 每行一条命令；链路 B 魔塔走 Chrome DevTools Protocol `Runtime.evaluate` 读 `window.core.status`、直接调引擎 API。理由：斩杀线/护甲阈值/战损公式要求精确整数，OCR 既给不出精确值又会把游戏已算好的结论重算错；桥死锁（发一条该屏不认的命令 → 游戏不再回推）与后台页 `setInterval` 节流是各自链路的主要失败模式。
2. **7 项可复算评测指标（全部只读日志产出）**：非法命令计数（目标 0）、空过回合数（END 时仍有能量且手上有打得起的牌）、每场战斗净掉血（均值/最大+样本数）、用药水次数、挡过头次数（护甲超本回合承伤 1.5 倍还在补甲）、死亡楼层/每局最高层（看分布不看均值）、phase 直方图（UNKNOWN 必须为 0，非 0 说明有屏没注册、agent 在瞎发命令）。这套口径可直接搬进本团队 AI playtesting 验收。
3. **闭环防呆参数齐备**：连续 3 次非法动作强制 `end` 并清零（`MAX_CONSECUTIVE_ERRORS=3`）；连续 3 帧状态哈希相同判卡死、按阶段发安全动作（`STUCK_THRESHOLD=3`）；命令发送前用当前帧 `available_commands` 校验命令头；卡号/目标/药水槽越界在发送前拦截；对局结束自动重开实现无人值守连续跑。
4. **工程卫生细节**：CommunicationMod 把 stdout 每行都当命令解析，所以日志一行不能进 stdout（log 只写文件、LLM 输出走 stderr）；多凭据池轮换（429/401/403/5xx → 换 key，优先级驱动不硬编码）；原始 JSON 与降维 State JSON 各自落盘（`logs/raw_state.json` 供事后回放）；仓库对真实路径占位化 + 密钥指纹抹除但源码不做美化，且如实点名自己快照里的真 bug（`RunMemory.reset()` 只在单测被调用，靠整表替换侥幸自愈）。
5. **失败案例即资产**：`02-mota/bugs/interval-throttle-move-stuck.md` 是源码级根因分析——`control.js` 的 `setHeroMoveInterval` 依赖 `setInterval`，后台标签页被节流导致 `heroMoving` 永远到不了 8、位置永不更新，解法是 Python 侧模拟 interval 推进；归档的 15 篇运行记录 + 4 篇排障案例 + 「没通关」如实声明的写法，正是本团队实验归档想要的诚实度样本。

## 原文全文存档（逐字）

> 以下为 2026-12-03 经 curl 直取 raw.githubusercontent.com README 逐字内容（master 分支，163 行全量）。

# Agent 工程实录：从零搭建游戏 AI 的桥接、排障与评测

两个单机游戏（《杀戮尖塔》Slay the Spire、《魔塔》mota-js）上的 **AI Agent 工程实录**：
全部 agent 源码、运维与评测脚本、按日期归档的运行记录与排障笔记。

## 关于本仓库

本项目为个人 Agent 工程实践。游戏客户端与 mod 环境按需本地搭建（ModTheSpire + BaseMod +
CommunicationMod），本仓库保留 agent 全部源码、评测与监控脚本，以及按日期归档的运行记录与排障笔记。
运行需自备游戏环境与 LLM key（配置见 [`01-slay-the-spire/docs/setup.md`](01-slay-the-spire/docs/setup.md)）。

为了让别人能照着跑，本仓库对真实路径做了占位化（`<GAME_DIR>` / `<MOD_DIR>` / `<AUTH_JSON_PATH>` 等），
并把凭据池文件里的密钥指纹抹掉；除路径参数化外，源码逻辑与归档笔记保持原样，**没有做过格式化美化**。

---

## 1. 一句话定位

> 把单机游戏的状态与命令面（mod 桥 / 引擎状态对象）当成 **API**，
> 用一个 `状态提取 → 阶段路由 → 决策 → 动作执行` 的闭环 agent 去跑，
> 并把"它到底跑得好不好"变成一组**可复算的指标**。

## 2. 两条链路对比：为什么不用像素/OCR

本仓库做了两条不同介质的链路，都刻意**不**走截图识别路线：

| 维度 | 链路 A：mod 桥接（杀戮尖塔） | 链路 B：引擎内存态（魔塔） | 本项目不采用的像素/OCR 方案 |
|---|---|---|---|
| 状态来源 | CommunicationMod 把 `game_state` JSON 逐帧推到 agent 的 stdin | Chrome DevTools Protocol `Runtime.evaluate` 读 `window.core.status` | 截屏 + 模板匹配 / OCR |
| 数值精度 | 精确整数（`energy` / `block` / `move_adjusted_damage` / `move_hits`） | 精确整数（`hp` / `atk` / `def` / 地图块数值） | 只能识别"大概是几"、血条长度 |
| 决策所需字段 | 游戏已算好 `is_playable` / `has_target` / `intent` | 游戏已算好怪物/道具/门属性 | 都要自己推断，错一次就白打一回合 |
| 动作下发 | stdout 每行一条命令（`play` / `end` / `choose` / `click`） | 直接调引擎 API（`setAutomaticRoute` / `_sys_battle` / `getItem`） | 模拟鼠标键盘，坐标漂移即失效 |
| 主要失败模式 | 桥死锁：发了一条该屏不认的命令 → 游戏不再回推状态 | 后台页 `setInterval` 被节流 → 移动卡死 | 识别错误 → 一步错、整局废 |
| 前提 | 游戏有 mod 接口 | H5/JS 引擎，状态挂在 `window` 上 | 纯黑盒 |

不用 OCR 的直接理由：这两个游戏都**已经暴露权威状态结构**，而 agent 的决策（斩杀线、
护甲阈值、战损公式）要求精确数值；OCR 既给不出精确值，又会把游戏已经算好的结论重新算错。

## 3. 三层架构

```
┌──────────────┐   stdin: 每帧一行 JSON        ┌─────────────────────────────────────────┐
│ 游戏本体      │ ────────────────────────────► │ state_extractor.py   协议解析 + 状态降维 │
│ Slay the     │                               │        │                                │
│  Spire       │                               │ phase_router.py      阶段分发 + 状态哈希 │
│  + ModTheSpire│                              │        │              防卡死 / 兜底动作  │
│  + BaseMod   │                               │        ▼                                │
│  + CommunicationMod                          │ llm_brain.py         LLM 决策 + 重试兜底 │
│              │                               │        │              无 key 时 Mock 模式 │
│              │ ◄──────────────────────────── │        ▼                                │
└──────────────┘   stdout: 每行一条指令        │ action_engine.py     指令封装 + 越界拦截 │
                                              └─────────────────────────────────────────┘
```

- **状态提取**（`src/state_extractor.py`）：把数十 KB 的原始 JSON 压成低 token 的 State JSON，
  存活怪过滤、意图归一化、牌堆计数；原始 JSON 与降维结果各自落盘（`logs/raw_state.json` 供事后回放）。
- **阶段路由**（`src/phase_router.py`）：`screen_type` → phase → 该阶段的 payload（战斗指标、
  可选候选）+ prompt 提示；同时算状态哈希做防卡死。
- **决策**（`src/llm_brain.py`）：领域 System Prompt + payload → 强制结构化 JSON（`thought` + `action`）；
  多凭据轮换、JSON 解析兜底、调用失败走本地规则兜底（战斗兜底不 `END` 空过）。
- **动作执行**（`src/action_engine.py`）：高阶动作 → CommunicationMod 标准指令，写 stdout 并 flush；
  `play` 的卡号/目标、`potion` 槽位都在发送前做越界校验。

协议细节（stdin/stdout JSON 样例、命令语义、各屏真实命令集）见
[`01-slay-the-spire/docs/architecture.md`](01-slay-the-spire/docs/architecture.md)。

## 4. 闭环特性（均可在 `src/` 里读到位）

| 机制 | 位置 | 行为 |
|---|---|---|
| 非法动作熔断 | `src/test_agent.py`（`MAX_CONSECUTIVE_ERRORS=3`） | 连续 3 次非法动作 → 强制 `end` 并清零计数，避免死循环刷命令 |
| 越界拦截 | `src/action_engine.py`（`play_card` / `use_potion` 抛 `ValueError`） | 卡号、目标、药水槽越界在**发送前**就拦下，不进桥 |
| 命令可用性守卫 | `src/test_agent.py`（`_execute_action` + `_safe_fallback`） | 用当前帧 `available_commands` 校验命令头，兜底动作也只从该列表里挑 |
| 对局自动重置 | `src/test_agent.py`（`GAME_OVER` / `VICTORY` → `start`） | 死亡/胜利后自动开下一局，无人值守连续跑 |
| 状态哈希防卡死 | `src/phase_router.py`（`STUCK_THRESHOLD=3`） | 连续 3 帧状态哈希相同 → `stuck_detected` → 按阶段发安全动作 |
| stdout 纯净 | `src/test_agent.py`（`log()` 只写文件）、`src/llm_brain.py`（`print(..., file=sys.stderr)`） | CommunicationMod 把 stdout 每行都当命令解析，所以日志一行都不能进 stdout |
| 凭据轮换 | `src/llm_brain.py`（429/401/403/5xx → 换下一个 key） | 多 key 时代理由 `priority` 控制，不硬编码某个 key |
| 整局记忆与同步 | `src/run_memory.py`（`reset()`）/ `src/test_agent.py`（`sync_context`） | 卡组/遗物/金币/楼层跨帧累积；手牌数/怪物数每帧同步给 `ActionEngine` 做越界校验。**注意：快照里 `RunMemory.reset()` 只在单测被调用**，新局靠 `update()` 的整表替换侥幸自愈 —— 归档记录里这是被点名的真 bug |

## 5. 评测指标（7 项）

指标不是"感觉变好了"，而是脚本能复算出来的数字。全部指标由
`01-slay-the-spire/scripts/eval_run.py`、`eval_combat_quality.py`、`watch_run.py`
在**只读日志**的前提下产出（不碰游戏、不碰 agent 进程）：

1. **非法命令计数** —— `test_agent.log` 里 `Invalid command` / `out of bounds` 的条数，目标 **0**
2. **空过回合数** —— `END` 时仍有能量、且手上有"打得起且该打"的牌（判定条件写进脚本注释）
3. **每场战斗净掉血** —— 按 HP 连续下降段累加，回血视为一场结束；取平均/最大 + 样本数
4. **用药水次数** —— `POTION` 动作计数（0 次说明药水逻辑等于没接上）
5. **挡过头次数** —— 当前护甲已超过本回合承伤 1.5 倍还在继续补甲
6. **死亡楼层 / 每局最高层** —— 楼层回退判为新一局，取每局最大值（看分布，不看均值）
7. **phase 直方图** —— 其中 `UNKNOWN` 必须为 **0**（非 0 说明有屏没注册，agent 在瞎发命令）

口径说明见 [`01-slay-the-spire/docs/evaluation.md`](01-slay-the-spire/docs/evaluation.md)；
真实数字只在归档的运行记录里（本仓库不复制、不改写、不估算任何指标数值）。

## 6. 同一套架构的第二次验证（魔塔）

`02-mota/` 把同样的 `状态提取 → 决策 → 动作执行` 三层搬到 H5 引擎上：
状态不是 mod 推 JSON，而是 CDP 读 `window.core.status`；动作不是 stdout 命令，而是直接调引擎 API。
**纪律同样是"环境层不做决策"** —— Python 侧只负责提取状态、执行 LLM 选出的目标，
战损公式/优先级只作为 prompt 里的判断依据存在。

其中一篇是源码级根因分析：
[`02-mota/bugs/interval-throttle-move-stuck.md`](02-mota/bugs/interval-throttle-move-stuck.md)
（`control.js` 的 `setHeroMoveInterval` 依赖 `setInterval`，后台标签页被节流 → `heroMoving`
永远到不了 8 → 位置永不更新；解法是在 Python 侧模拟 interval 推进）。

## 7. 局限与后续

写清楚没做到的：

- **源码是阶段性快照**：`01-slay-the-spire/src/` 是四模块核心链路（7 个文件）的快照；
  归档笔记里记录的后续演进（规则主导战斗、`real_damage` 伤害模型、抓位表 `card_build.py`、
  GRID/商店规则化、紧循环检测）**其源码未随本仓库发布**，只以笔记形态存在。
- **没有 GUI / 可视化**：进度判断靠读日志（静默时长、phase 分布、错误计数），没有面板。
- **没有跑批自动化**：多批对比是人工归档 + 同口径重算，没做一键 A/B；单批样本量不足以分胜负。
- **没通关**：归档记录里最后一次冲第二幕 BOSS 仍未过（见 `docs/run-logs/` 里的批次数据表）。
- **强依赖外部 key**：无有效凭据时 `llm_brain` 自动落 Mock 模式（决策退化为模板动作），
  所以"能跑起来"和"跑得好"要分开看。
- **魔塔章节无源码**：原工程在另一台环境的 WSL 侧，本仓库只保留架构、启动/恢复步骤与根因分析。

后续方向（按当时记录）：整回合出牌规划（现在战斗是单步贪心）、每幕精英数硬上限、
BOSS 战前瞻补甲、mota 侧的地图探索优先级与剧情怪死锁收尾。

## 8. 目录

```
01-slay-the-spire/
  README.md              本章导读（架构图 / 闭环特性 / 指标）
  ALGORITHM.md           决策规则与伤害模型（从归档笔记汇总）
  src/                   7 个源文件（原样，仅路径参数化）
  scripts/               6 个运维与评测脚本（原样，仅路径参数化）
  docs/
    architecture.md      三层架构 + 通信协议（stdin/stdout JSON 样例、命令语义）
    setup.md             环境搭建（ModTheSpire / BaseMod / CommunicationMod / Java 8）
    evaluation.md        评测方法论（7 个指标的口径与陷阱）
    run-logs/            15 篇按日期归档的运行记录（原样，路径/凭据已脱敏）
    bugs/                4 篇抽出成独立案例的排障记录
02-mota/
  README.md              本章导读
  architecture.md        CDP 状态提取 / LLM 决策 / 动作执行
  setup.md               环境起法、403 坑、WSL 重启恢复序列
  bugs/interval-throttle-move-stuck.md   源码级根因（interval 节流导致移动卡死）
```

## 9. 复制到本地跑

```bash
git clone <REPO_URL> game-agent-lab
cd game-agent-lab/01-slay-the-spire
# 1) 按 docs/setup.md 装好游戏 + mod，并把 config.properties 的 command 指向 python + src/test_agent.py
# 2) 自备 LLM 凭据池文件（路径填进 src/llm_brain.py 的 <AUTH_JSON_PATH>）
# 3) 无 key 也能跑通链路（自动落 Mock 模式）：
python src/test_agent.py --mock        # 本地模拟 4 个场景，不碰游戏
# 4) 真机跑完一轮后：
python scripts/eval_run.py logs/llm_decisions.jsonl
```

## License

MIT，见 [LICENSE](LICENSE)。

---

本文档为研究用途的原文存档，版权归原方。
