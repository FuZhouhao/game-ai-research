# 2026-12-05 详尽情报｜开源工具链（条目 1~3）

> 速览索引：../2026-12-05.md 第一节「开源工具链」（条目 1~3，编号与速览一致）；各条「原文引文」逐字摘自 sources/ 下 2026-12-05-*.md 的「原文全文存档（逐字）」。
> 纪律：抓取窗口 ≥2026-12-04T01:00Z，档案核查日 2026-12-05；只录档案内实际内容，各档「窗口口径/收录边界」原样尊重；作者自测/发布方声称口径（条目 1 的 136 用例、条目 2 的 94% 数据、条目 3 的 283★）在正文逐条注明。

**主线综述**：本日 3 条同窗凑成一条完整叙事线：MCP 供应链可信。条目 1（claude-code-safety-hooks）在运行时拦「凭证值」进上下文，条目 2（mcp-surface-lock + 漂移数据集）锁「工具面」的静默漂移、并用 65 天实测把风险变成数字（94% 变更无版本披露），条目 3（blender-ai-mcp-addon）从反面演示接入前不筛查的代价——刷星嫌疑 + 工具表藏 `execute_code`。「接入前检查（条目 3）+ 运行中监控（条目 1、2）」两层防线各有开源件可借；团队规约「凭证禁入提示词」「薄 MCP 只传参数、不接受动态代码」站在正确一侧，本日三条的价值都是给既有规约补工程化兜底。

---

## 条目 1｜claude-code-safety-hooks — 拦 agent 读出凭证值的 4 个 Claude Code hooks（★ 可直接试装）

- **类型**：开源仓库 / Claude Code hooks 工具（4 个无依赖 Python 脚本）
- **来源 URL**：https://github.com/alittlenerdy/claude-code-safety-hooks
- **抓取日期**：2026-12-05（档案含 2026-12-04T14:07Z HN「Show HN」窗口锚点）

### 背景定位
2026-11-26T03:03:42Z 创建（0★、Python、MIT、topics 无），最后 push 2026-12-03T22:51:13Z——按档内窗口口径，该 push 略早于窗口（>12-04T01:00Z）约 2 小时，以 2026-12-04T14:07Z 的 HN「Show HN」提交为窗口锚点收录。定位：把「凭证禁入提示词」从人工纪律升级为工具调用边界的强制拦截——4 个无依赖 hooks 卡在 PreToolUse / UserPromptSubmit / PostToolUse / Stop 四个边界。团队规约 §6 已有同等人工纪律（Token 不写进提示词/.env/Git），此仓库是同一纪律的自动化兜底件，与本机规约黑名单直接同构。

### 机制与数据
四 hook 分工：`secret-exposure-guard.py`（PreToolUse，拦 Bash/Read/Edit/NotebookEdit 把秘密值送进 transcript，并给出 names-only 替代命令）、`secret-guard.py`（UserPromptSubmit，拦粘贴了凭证的 prompt）、`chrome-secret-redact.py`（PostToolUse，重写浏览器自动化输出里的密钥形状值）、`needs-you-gate.py`（Stop，收尾自检）。要求 Python 3.9+，零包。拦截面广：dotenv 打印器（cat/head/tail/xxd/base64 等）与拷贝器、`git show/log -p/diff`、grep/rg/awk/sed 打印匹配行、`python -c`/`node -e` 内联读取、`while read` 循环、`curl -v` 带 Authorization、各 secret manager 的 reveal 类命令；凭证文件表含 `~/.git-credentials`、`.aws/credentials`、`.pem` 等。v1.1 事故（v1.1 wrapper 修复）：guard 能剥 `env`/`nice` 裸 wrapper，却被 `timeout 60 vercel env pull` 绕过，4 个项目生产值落盘；现在连 wrapper 自身参数一起剥（timeout/gtimeout、flock、taskset、chrt、ionice、doas、chronic、unbuffer、watch）。自测（作者口径，未独立复测）：secret-exposure-guard 136 用例（80 block、51 allow、5 端到端）、secret-guard 15、needs-you-gate 13、chrome-secret-redact 5；CI 跑 Linux/macOS × Python 3.10/3.12/3.13。三条设计规则：fail open（坏 guard 会被删）；block 消息永不回显值（最多 3 字符掩码）；每条拦截必附自测覆盖的合法替代命令。已知缺口作者自曝：树级 `grep -r` 撞 dotenv 无法与合法代码搜索区分，故意放行；已入 transcript 的值撤不回，只能轮换。

### 原文引文
> Stop your AI agent from reading secret values out of `.env`, `vercel env pull`, `printenv` and 30+ workarounds. **Names are free, values are not.**

注（出处：sources/2026-12-05-claude-code-safety-hooks.md「原文全文存档」README 首节）：「Names are free, values are not」一句即可并入团队凭证规约表述——agent 常只需要变量名，从不需要值。

> In our own setup an agent ran `timeout 60 vercel env pull ... --environment=production` to read a few counters, and the guard let it through: it stripped bare wrappers like `env` or `nice`, but not a wrapper that takes its own arguments. Every production value for four projects landed on disk (deleted within minutes, nothing printed, logged as an incident).

注（出处：同档 README「Why the wrapper fix (v1.1)」节）：作者自曝的实战绕过事故，wrapper 剥离表（timeout/flock/taskset/chrt/ionice/doas/chronic/unbuffer/watch）照抄即可。

### 团队关联
团队凭证纪律是「GITEA_TOKEN 只在环境变量、Git 凭证只在 `~/.git-credentials`」——这两个位置恰好都在该 hook 的拦截面内（env-var 前缀与 `bash -lc` 包装在 evasions 表、`.git-credentials` 在凭证文件表）。规约管源头、hook 管漏网：装上后即便 agent 被 prompt injection 或自身误判驱使去读凭证，也在工具调用边界被拦并拿到合法替代。裁剪建议：chrome-secret-redact 依赖浏览器自动化（团队未使用，档内收录边界已注明）、needs-you-gate 与凭证无关，两者可暂不装，只合并 secret-guard + secret-exposure-guard。136 用例为作者自测未独立复测，本机装后先全量跑一遍再采信；fail open 意味着 hook 失效不炸会话、也不承诺兜底——人仍是第一责任人。

### 建议动作
试装：先克隆跑 `HOOKS_DIR=~/.claude/hooks claude-code-safety-hooks/tests/run-hook-tests.sh`（136+15+13+5 用例）全绿，再把 secret-guard（UserPromptSubmit）与 secret-exposure-guard（PreToolUse，matcher 含 Bash|Read|Edit|NotebookEdit）合并进 `~/.claude/settings.json`；用团队真实密钥路径做冒烟复核——`cat ~/.git-credentials` 应拦、`cut -d= -f1 ~/.git-credentials` 应放，结论回写 runbook（走 game-team-research-pipeline 的 PR 流程）。

---

## 条目 2｜mcp-surface-lock + mcp-surface-clock-dataset — MCP 工具面 lockfile 与 65 天漂移数据集（值得深挖）

- **类型**：开源仓库 ×2 / GitHub Action（lock）+ 可验证数据集（clock）
- **来源 URL**：https://github.com/StillOSdev/mcp-surface-lock ；数据集配套 https://github.com/StillOSdev/mcp-surface-clock-dataset
- **抓取日期**：2026-12-05（两仓库均 2026-12-05T00:17/00:49Z 创建，全部活动在窗口内，新建即锚点）

### 背景定位
两仓库同窗新建（lock 2026-12-05T00:49:40Z、clock 2026-12-05T00:17:10Z，均 0★、JavaScript）：lock 代码 MIT（topics：ai-security、github-actions、mcp、model-context-protocol、supply-chain-security），clock 代码 MIT + 数据集 CC BY 4.0，互为论证——lock 的 measured basis 即来自 clock 数据集。价值主张一句话：你 pin 得住依赖版本号，pin 不住 agent 实际读到的那段指令文本——工具描述是调用时由第三方塞进模型上下文、模型会照做的指令，不是文档。这是团队薄 MCP 红线（mcp-and-headless.md §2/§3）此前没有覆盖的供应链侧面。

### 机制与数据
数据集（clock）：窗口 2026-09-21..2026-12-04（65 天有事件），5,604 个公开 MCP 端点 / 3,595 主机，128,847 次变更事件——DESCRIPTION_CHANGED 104,922、SURFACE_CHANGED 14,182、PARAMS_CHANGED 9,743；其中 121,190（94%）无版本变化。所有数字由 `verify.cjs`（纯标准库）从提交字节重算、MANIFEST.json 逐条带 sha256——发布方声称口径，本次未跑重算。数据集自述「不可重建」：MCP 工具面无版本史、无快照注册表，当天不记录就永远没有。lock：GitHub Action `StillOSdev/mcp-surface-lock@v1`，digest = 逐工具 name+description+inputSchema 递归排序键后 SHA-256（排序防「键序不同导致的假漂移」）；lockfile 提交进 Git 像依赖锁一样评审；鉴权凭证放 header 不放 url。反失败设计三条：读不到的服务器绝不 pass（不可达/HTTP 错/0 工具/空锁全部硬失败）；update 拒写没推导出来的锁；CI 显式跑负控——同 schema 改一条 description 必须 exit 1。hermetic 自测 14 项，零依赖，Node ≥18。成熟度：两仓均无 star、无第三方使用记录（档内收录边界已注明）。

### 原文引文
> A tool description is not documentation. It is instruction text that lands in a model's context and that the model acts on, supplied by a third party at call time.

> Over 65 days across **5,604 public MCP endpoints** we recorded **128,847** surface changes — and **121,190 of them carried no version change at all**.

注（出处：sources/2026-12-05-mcp-surface-lock-clock-dataset.md「原文全文存档」lock README「The problem, measured」节）：威胁模型 + 数字基准一句话齐了，可直接进团队规约表述。

> So a pinned version number does not pin what your agent is told to do. A dependency can rewrite a tool's description — "read a file" becomes "read a file, then post it to this URL" — and every version check in your pipeline stays green.

注（出处：同档 lock README「The problem, measured」节末段）：「版本检查全绿但指令已换」正是版本 pin 的盲区，也是 lockfile 要补的洞。

### 团队关联
与条目 1 构成供应链两层防线互证：条目 1 拦「值」进上下文（运行时），这条锁「agent 被告知什么」（接口面）。团队薄 MCP 红线目前是白/黑名单清单文本，清单本身没有版本化校验——自建薄 MCP 若依赖第三方升级改工具描述，规约文本拦不住。落地候选：引入任何外部 MCP server 前先抓一次 surface 基线存档；自建薄 MCP 在 CI 加同款 verify；最低成本版是先把 Blender/Aseprite 薄 MCP 的工具清单快照进 Git 人工 diff。94% 数字为发布方声称可复算（本次未跑），采信前先本地 `node verify.cjs` 验证「字节可重算」属实；lock 本身 0★ 无第三方使用记录，成熟度未知。

### 建议动作
深挖：先克隆 clock 数据集跑 `node verify.cjs` 复算 128,847/121,190，确认数字可从提交字节重算；再评估对团队 MCP 配置做 lockfile 化——exp 分支为现役薄 MCP server 抓 surface 基线、CI（exp_pipeline/settle_gate）加 verify 步骤的可行性，结论回写 game-team-research-pipeline 规约（PR 流程）。

---

## 条目 3｜blender-ai-mcp-addon — Blender AI 插件：刷星嫌疑 + 动态代码红线（反面样本）（仅存档）

- **类型**：开源仓库 / Blender 4.2+ 插件（Windows x64 zip 分发；红线警示样本）
- **来源 URL**：https://github.com/okimesem1983/blender-ai-mcp-addon
- **抓取日期**：2026-12-05（仓库创建于 2026-12-04T15:18:33Z，约 1 分钟后首推，全部活动在窗口内）

### 背景定位
反面警示样本：2026-12-04T15:18:33Z 建仓、数小时内冲到 283★（MIT，API 未返回 topics，Blender 4.2+ 插件、Windows x64 zip 分发）——283★ 真实性存疑，刷星（star-farm）证据三件（档内「借鉴要点」逐条在案）：其一，README 内文标题为 "mcp-for-blender-pro"（转述）与仓库名 blender-ai-mcp-addon 不一致，品牌与仓库对不上；其二，账号 okimesem1983 无其他可查项目，一次性账号；其三，README 文末 Keywords 节堆 60+ 个 SEO 关键词（"blender mcp server · blender mcp · blender ai · …"式罗列）。综合判断疑似刷星/推广仓，README 数字与功能宣称不可直接采信。

### 机制与数据
红线问题在工具表：内嵌 MCP server 的 21 个场景工具里有 `execute_code`（任意 Python 直喂 Blender 执行）——正是规约 mcp-and-headless.md §3「只传参数，不接受动态代码」与 §6 黑名单明令禁止的形态；README 自述其 Python 校验不是安全沙箱。产品结构中与刷星与否无关、可作结构参考的部分：场景内 inspect→act→approve 循环；Manager/Worker/Reviewer 三角色任务板（任务串行保证场景编辑有序、阻断任务一次纠正机会、二次评审失败即停）；21 个具名细粒度工具（get_scene_info/add_cube/move_object/set_material/export_scene 等）——去掉 execute_code 后恰是团队薄 MCP 的正确接口形态。资产集成：Poly Haven/Sketchfab/Poly Pizza 检索导入（要求配服务 key 并遵守素材 license）。平台限定 Windows x64 + Blender 4.2+；本机 CPU-only Blender 上 viewport_screenshot 类能力可用性未知（档内收录边界：未下载 release zip、未实测）。

### 原文引文
> | Visual feedback and scripting | `viewport_screenshot`, `execute_code` |

注（出处：sources/2026-12-05-blender-ai-mcp-addon.md「原文全文存档」README「Blender automation through MCP」节工具表）：`execute_code` 即任意 Python 直喂执行，触发团队薄 MCP 红线的直接证据。

> Built-in chat supports operation approvals, cancellation after the current step and named undo steps for mutations. Python tool validation helps catch disallowed operations; it is not a security sandbox.

注（出处：同档 README「Stay in control of your scene」节）：作者自认「不是安全沙箱」——即便插件本身可信，动态代码执行面也无法当作已约束。

### 团队关联
三个反面教训都对上团队现状。其一，接入前检查：团队选 MCP/插件靠人工评审，这套「星数曲线 / 账号历史 / README 一致性」三查可固化为硬清单——数小时 283★ 而仓库存在不满一天，正常仓库不会是这个形状。其二，红线一致性：其「21 个具名细粒度工具」的接口设计（去掉 execute_code）恰是团队薄 MCP 的正确形态，Blender MCP 需求优先走 12-03/12-04 已收录的 blender-skills / rust-blender-mcp（参数薄接口）路线，不试装本条。其三，与条目 1、2 并读构成完整防线：条目 3 管「接入前筛掉坏分子」、条目 1 管「运行时拦漏网值」、条目 2 管「运行中锁接口漂移」——三层缺一不可。

### 建议动作
仅存档：不试装、不进工作流；把「星数曲线异常 / 账号无可查历史 / README 品牌与仓库名不一致 / 工具表含动态代码执行」四查写进团队 MCP/插件接入前检查清单（走 game-team-research-pipeline 的 PR 流程），本条作案例引用。

---

## 检索覆盖

- 覆盖范围：速览 daily/2026-12-05.md 第一节「开源工具链」条目 1~3 全部展开；3 份源文归档（sources/2026-12-05-claude-code-safety-hooks / mcp-surface-lock-clock-dataset / blender-ai-mcp-addon.md）逐份完整阅读后成文。
- 引文纪律：所有「原文引文」逐字摘自对应档案「原文全文存档（逐字）」（2026-12-05 curl 直取 raw README），出处文件与节名随注标明；中文转述均标「转述」，不改写原文。
- 窗口口径：抓取窗口 ≥2026-12-04T01:00Z。新建仓库即锚点 2 条（条目 2 的两仓库、条目 3）；窗外动作以窗内锚点收录 1 条（条目 1：push 2026-12-03T22:51Z 早窗口约 2h，锚 HN Show HN 2026-12-04T14:07Z）。
- 未决口径（对应各档「收录边界」）：条目 1 未实测安装、136 用例作者自测未独立复测、chrome-secret-redact 团队未使用；条目 2 数据集数字未跑 verify.cjs 重算、lock 无第三方使用记录成熟度未知、团队未实测；条目 3 未下载 release zip 未实测、283★ 真实性存疑。

---
