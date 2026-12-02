# 源文归档｜Project L2 — 本地优先的 AI 游戏翻译工作室（Godot 4.7 桌面端 + Go TUI + ACP/MCP 双接入）

- **标题**：Project L2 — 本地优先的 AI 游戏翻译工作室（Godot 4.7 桌面端 + Go TUI + ACP/MCP 双接入）
- **原始 URL**：https://github.com/Parrthu/Project-L2-public
- **抓取日期**：2026-12-02
- **类型**：GitHub 仓库（Godot 4.7.2 桌面应用 + Go TUI/CLI，MIT + OFL 字体）
- **存档目的**：防源页失效（link rot），保留可复用细节
- **归档方式**：GitHub API 抓取 raw README 全文原样入档

## 借鉴要点
1. v1.1.0 MultiAgentCoordinator：主 AI 定全局术语 → 1~8 子代理按章分片 + Work-Stealing 抢任务 → 实时上报术语 → 冲突仲裁 + WorkerThreadPool 对齐，CLI 实测 6.09× 翻译提速；64KB×16 分块流式读入。
2. 安全面完整：TextGuard 掩码/还原 %s、{0}、[player]、\c[1]\N[1] 等控制符；SHA256 快照备份 + 一键 100% 恢复；三级写入沙箱 approval_required / workspace_write / full_access；只读引擎扫描覆盖 Unity/Unreal/Godot/Ren'Py/RPG Maker MV-MZ/老 RPG Maker/Kirikiri 并拦截 EasyAntiCheat/BattlEye/Vanguard 游戏；API Key 只存 user://settings.cfg。
3. 接入面完备：l2 acp serve（loopback 127.0.0.1:3426，防 CSRF/DNS rebinding）+ l2 mcp serve（stdio，默认只读，--allow-write 才放开）；零模型绑定（任意 OpenAI 兼容 API 含 Ollama，无 key 可跑 Mock）；测试分层 --tags=unit,integration,contract|e2e|live + pre_release_check.py 12 条规则 + go test -race + 40k 词条基准 P50/P95。

## 原文全文存档

> 版权归原方所有，仅供团队内部研究使用。以下为 GitHub API 抓取的 README 原样（https://github.com/Parrthu/Project-L2-public，抓取 2026-12-02）。

# Project L2

**Project L2** 是一款基于 **Godot 4.7** 构建的 AI 驱动游戏本地化工具（玩家侧 MVP），旨在帮助玩家安全、可控地为单机游戏生成高质量多语言翻译与术语表，并提供 100% 原始文件快照备份与还原能力。

## 核心特性

- **零内置模型绑定**：不预置任何商用模型名称，支持接入任意 OpenAI 兼容 API（如 OpenAI、DeepSeek、本地 Ollama 等）动态拉取模型列表；未配置 Key 时自动进入内置流式演示模式（Mock）。
- **引擎与反作弊智能识别**：只读扫描游戏目录，识别 Unity、Unreal Engine、Godot、Ren'Py、RPG Maker MV/MZ、旧版 RPG Maker、Kirikiri 等引擎；主动拦截带有 EasyAntiCheat、BattlEye、Vanguard 等反作弊组件或联机竞技目录，保障账号安全。
- **控制码与占位符保护**：内置 `TextGuard` 自动遮蔽并还原 `%s`、`{0}`、`[player]`、`\c[1]\N[1]\n` 等格式占位符与引擎控制码，防止翻译损坏游戏脚本。
- **SSE 流式详情与 AI 画布**：Detail 左侧实时查看模型思考、实时流式输出视窗（`LiveStreamPanel`）与动态流光真实条目进度条，底部内置 Codex 风格模型/思考强度、三档写回权限沙盒（`approval_required` / `workspace_write` / `full_access`）与术语统一策略弹窗，支持无缝 Pause/Resume 续批，详见 [docs/detail-canvas.md](docs/detail-canvas.md)。
- **多彩双主题与发布版角色门控（v1.0.0）**：内置 Aurora Indigo（极光靛夜）与 Daylight Iris（晴空鸢尾）双主题及 46 枚统一矢量 SVG 图标；默认面向玩家提供洁净 ChatGPT Work 模式，开发者模式默认置灰锁定，可通过 `--enable-dev-mode` 或 `L2_ENABLE_DEV_MODE=1` 随时解锁完整 ParaTranz / Translator++ 开发者工作室、跨语言社区插件 SDK（`json_file_v1`）、TM 翻译记忆库与 5 维批量 QA 门禁。
- **主 AI + 多线程子代理并发协同加速（v1.1.0）**：内置 `MultiAgentCoordinator` 四阶段协同（主 AI 全局基准术语 → 1~8 路子代理章节分片 + Work-Stealing 动态窃取 → 子代理实时回传新发现术语 → 主 AI 跨分片冲突统一裁决与 `WorkerThreadPool` 多核回溯对齐），配合 64KB×16 chunk 高吞吐流式读取与 GUI 双列 `Worker #1..#8` 实时并行泳道看板，CLI 实测翻译阶段提速 **`6.09×`**。
- **Go 原生交互式 TUI（默认推荐）与按需无头 CLI**：提供基于 Go + Bubble Tea 的单文件终端工作台 `l2`（[tools/l2_tui/](tools/l2_tui/)），内置依赖引导体检（`./tools/install_tui.sh` / `l2 doctor`）与 6 大交互视图（依赖引导、多代理实时翻译、导入选章体检、5 维 QA 校对、跨版本 Diff、断点续传与一键还原）。**在日常与 AI 辅助开发场景推荐始终使用 TUI 模式方便可视化管理；无头 CLI（`l2 --headless ...` / `tools/l2_cli.gd`）仅在用户明确要求无头或 CI 批处理时再启动**，详见 [Go TUI 与依赖安装指南](docs/tui-guide.md)。
- **True Thin-Client ACP v2 与本地 MCP 工具桥接**：通过 `l2 acp serve`（纯原生 `/acp/v1/*` 持久会话守护进程，默认仅绑定 loopback `127.0.0.1:3426`，内置 Host/Origin/Content-Type 本地防 CSRF 与 DNS Rebinding 保护）和 `l2 mcp serve`（面向外部 ACP Agent 的受控只读/写回 MCP 工具桥），可在不引入 OpenAI 代理或不查询订阅额度的前提下安全协同外部 ACP Agent。
- **全量 SHA256 快照备份与还原**：任何磁盘写回前均记录原始文件 SHA256 与新增文件清单，支持任务中随时 Abort 或完成后一键 100% 还原。

## 设计与架构文档

- **架构与工程手册**：[Go TUI 使用与依赖安装指南](docs/tui-guide.md) · [游戏格式兼容表](docs/compatibility-matrix.md) · [维护者冷启动走读手册](docs/maintainer-walkthrough.md) · [网关、内部模型与 CLI / GUI 统一管线架构](docs/gateway-and-pipeline-architecture.md) · [现代 UI 重构（对标 Translator++）](docs/modern-ui-redesign.md) · [AI 画布与一体化工作台](docs/detail-canvas.md) · [开发者工作室、社区插件 SDK 与 ParaTranz 生态](docs/developer-mode-design.md) · [更新日志（CHANGELOG）](CHANGELOG.md)

## 五种本地化模式

1. **自动（`auto`）**：模型自动决策，适用于大多数情况。
2. **REA（`rea`）**：模型对非现代引擎的游戏反编译后翻译，适用于旧游戏（当前 MVP 在非支持平台/阶段以演练计划运行）。
3. **HOOK（`hook`）**：通过内核钩子实时注入式翻译，适用于文字游戏（不推荐，存在反作弊误报及仅限 Windows 风险，MVP 阶段以演练计划运行）。
4. **现代（复杂）（`modern_complex`）**：通过现代游戏引擎的官方接口翻译，适用于 Unity、Unreal Engine（BepInEx/XUnity、repak/retoc/Locres，MVP 阶段提供演练计划与工具契约）。
5. **现代（轻量）（`modern_light`）**：通过现代游戏引擎的官方接口翻译，适用于 Godot、RPG Maker MV/MZ、Ren'Py 等（P1 阶段全平台支持真实端到端提取、写回与校验）。

## 环境要求

- **Godot Engine**：`4.7.2.stable`（驱动提取、控制码守卫、回写与还原；亦可用 `./tools/install_tui.sh` 引导安装）
- **Go**：`1.24+`（仅编译 `tools/l2_tui/` Go TUI 源码时需要；运行已编译 `l2` 单文件二进制零 Go 依赖）
- **Python**：`3.9+`（用于测试夹具生成器 `make_fixtures.py`、发布门禁 `pre_release_check.py` 与标准库 `mock_llm_server.py`，零第三方 pip 依赖）

## 常用命令

```bash
# 0. 一键引导安装依赖并编译 Go TUI（推荐：日常与 AI 辅助开发默认使用 TUI 面板）
./tools/install_tui.sh
l2                                   # 启动交互式 TUI 面板（缺依赖自动进入引导安装页）
l2 doctor                            # 检查 Godot / Go / 网关依赖并输出安装命令
l2 scan --game /path/to/game         # 在 TUI 中体检发行版并交互选章

# 1. 生成测试夹具
python3 tests/fixtures/make_fixtures.py

# 2. 导入 Godot 项目资源与国际化翻译表
Godot --headless --import

# 3. 运行单元测试、集成测试与工具契约测试
Godot --headless --script res://tests/run_tests.gd -- --tags=unit,integration,contract

# 4. 运行 UI 端到端测试
Godot --headless --script res://tests/run_tests.gd -- --tags=e2e

# 5. 运行自动化真网关全链路验证（直连本地 OpenAI 兼容网关，需本机网关在线）
Godot --headless --script res://tests/run_tests.gd -- --tags=live

# 6. CLI 探测任意 OpenAI 兼容网关（如本地 Ollama）与多代理协同运行
Godot --headless --path . --script res://tools/l2_cli.gd -- --list-models --base-url http://127.0.0.1:11434/v1
Godot --headless --path . --script res://tools/l2_cli.gd -- --run --game /path/to/game --base-url http://127.0.0.1:11434/v1 --model <model-id> --workers 4 --multi-agent

# 7. True Thin-Client ACP v2 守护进程 + 本地 MCP 工具桥
l2 acp init                          # 生成用户级默认配置 (~/.config/project-l2/acp_agents.json)
l2 acp list                          # 查看已配置的 ACP Agent 可用性
l2 acp check                         # 校验持久会话握手与动态模型/思考强度探测
l2 acp serve                         # 启动仅监听 loopback 的 /acp/v1/* 薄客户端守护进程（支持 L2_ACP_AUTH_TOKEN）
l2 mcp serve --project-root .        # 按需以 stdio MCP 模式暴露受控游戏扫描/QA/Diff/写回工具（默认只读，写回需显式 --allow-write）

# 8. 运行发布前自动化质量门禁（12 项规则）与 Go 测试
python3 tools/pre_release_check.py
(cd tools/l2_tui && go test -race ./...)

# 9. 运行冷/热启动与 40,000 条级持久化/检索性能基准（11 项 P50/P95 阈值）
Godot --headless --path . --script res://tools/benchmark_perf.gd -- --samples 5

# 10. 解锁开发者工作室（发布版默认置灰锁定；亦可设置环境变量 L2_ENABLE_DEV_MODE=1）
Godot --path . -- --enable-dev-mode

# 11. 运行无头冒烟检查（校验所有界面与弹窗可正常实例化）
Godot --headless --path . -- --smoke

# 12. 运行自动化界面巡检并导出截图到 build/screenshots/
Godot --path . -- --tour

# 13. 导出桌面端构建包
Godot --headless --export-release "macOS" build/macos/ProjectL2.zip
Godot --headless --export-release "Windows Desktop" build/windows/ProjectL2.exe
```

## 架构概览与贡献指南

- **单向分层架构**：
  - `src/core/`：纯核心算法与协议模块（引擎识别、`TextGuard`、术语表、TM、ParaTranz、QA、备份还原、`MacosAppBundler` 等），严格零反向依赖 `adapters`/`autoload`/`ui`；
  - `src/adapters/`：引擎提取与非侵入写回适配器（Ren'Py、RPG Maker MV/MZ、Godot、社区插件 SDK 等）；
  - `src/autoload/`：运行时单例（`Settings`、`Library`、`LLMClient`、`ACPBridge`、`Jobs`、`Tools`、`Router`）；
  - `src/ui/`：Godot 4 桌面界面与双主题组件；
  - `tools/l2_tui/`：Go + Bubble Tea 交互式终端工作台、`l2 acp` 原生薄客户端守护进程与 `l2 mcp` 工具桥。
- **开发与提交门禁**：
  - 请勿提交 `.godot/`、`build/`、`.l2/`、`.l2_work/`、`.env*`、`acp_agents.json`、`tests/fixtures/generated/` 等本地生成物；请保留 Godot 自动生成的 `*.import` 与 `*.gd.uid` 文件以确保导出与 CLI 运行一致。
  - 提交前请确保 `python3 tools/pre_release_check.py`（12/12 PASS）、Godot 全量测试套件与 `go test -race ./...` 全部通过。
- **安全与隐私原则**：
  - 外部开源工具清单位于 `tools/registry.json`，下载前核验官方 Release Tag 与 SHA256，并展示 SPDX 许可证确认。
  - API Key 仅保存在本机 `user://settings.cfg`，不会上传至任何无关服务器；`l2 acp serve` 默认仅绑定 loopback 且拦截浏览器跨站请求与非信任项目配置自动加载。

## 开源许可证（License）

- **项目源码**：本项目采用 **MIT License** 开源，完整条款见根目录 [LICENSE](LICENSE)。
- **内置 CJK 字体资产**：`assets/fonts/` 目录下附带的开源字体保留其原始 **SIL Open Font License 1.1**，详见 [assets/fonts/OFL.txt](assets/fonts/OFL.txt)。
- **按需下载的社区工具**：`tools/registry.json` 所登记的可选第三方解包与引擎辅助工具由用户在运行时按需下载，不随本仓库二进制分发，各自保留其上游仓库声明的开源许可证（下载前于界面展示对应 SPDX 协议）。

---

- **关联条目**：daily/2026-12-02.md 条目 7
