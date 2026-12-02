# 源文归档｜unity-acp：在 Unity 编辑器里直接对话任意 ACP 代理（Agent Client Protocol 进 Unity）（GitHub 仓库）
- **原始 URL**：https://github.com/DotHarness/unity-acp
- **抓取日期**：2026-11-28（原文发布/创建：2026-11-27）
- **类型**：github仓库
- **作者/发布方**：DotHarness
- **关联条目**：daily/2026-11-28.md 条目 8；详尽版 daily/details/2026-11-28-dev-tools-engine.md
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点
（以下要点为本团队提炼，细节以文末「原文全文存档」为准；关键引语保留英文原句。）
- 把 Unity 编辑器变成 ACP（Agent Client Protocol，agentclientprotocol.com）客户端：编辑器内与任意兼容代理对话驱动开发。
- 安装即 Package Manager git URL：github.com/DotHarness/unity-acp.git?path=/Packages/com.dotharness.unity-acp。
- 要求 Unity 2021.3+ 与 Mono；C# 实现，Apache-2.0。
- 2026-11-27 创建、同日首推，README 尚短——信号意义大于成熟度：ACP 此前主阵地是 Zed 等代码编辑器，本周进入 Unity。

## 原文全文存档

> 以下为 2026-11-28 经 curl + GitHub API / raw.githubusercontent.com 抓取 README 的原文正文存档，尽量保留原文结构与措辞；版权仍归原发布方，仅供团队内部研究借鉴，完整原文以上方 URL 为准。

<div align="center">

![Unity ACP](https://github.com/DotHarness/resources/raw/master/unity-acp/banner.png)

Chat with any [ACP](https://agentclientprotocol.com) agent in the Unity Editor.

</div>

## Install

In Unity, open **Window > Package Manager**, choose **+ > Add package from git URL**, and enter:

```
https://github.com/DotHarness/unity-acp.git?path=/Packages/com.dotharness.unity-acp
```

## Requirements

- Unity 2021.3 or later
- Mono

## Connect

Open **Project Settings > DotCraft** and pick an **Agent**:

- **DotCraft** starts DotCraft with **DotCraft Command** (default `dotcraft`). With **DotCraft AppServer** set to **Local via Hub**, Unity starts or reuses DotCraft Hub for the workspace. Set it to **Remote AppServer** to connect to a **Remote URL** (`ws://` or `wss://`) with an optional **Remote Token**.
- **Custom ACP** runs any ACP agent from **Command** and **Arguments**.

**Workspace Path** sets the agent's working directory and defaults to the Unity project root. It must already contain a `.craft` folder, so run `dotcraft` there once first.

Then open **Tools > DotCraft > AI Assistant** and select **Connect**.

To let agents automate the Unity Editor, use [dotcraft-unity](https://github.com/DotHarness/dotcraft-unity).


## 存档说明
本文为团队研究存档：上方「原文全文存档」为抓取时点的正文快照（curl + GitHub API / raw.githubusercontent.com 抓取 README），「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。
