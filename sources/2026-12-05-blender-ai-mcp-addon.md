# 源文归档｜blender-ai-mcp-addon：内嵌 MCP server 的 Blender AI 助手插件（12-04 星数异常样本，红线标记）

## 元信息

- **原始URL**：https://github.com/okimesem1983/blender-ai-mcp-addon
- **抓取日期**：2026-12-05（curl 直取 raw README 逐字；docs/images 与 releases 未抓取）
- **GitHub API 元数据**（仓库类必填，2026-12-05 核查）：创建于 2026-12-04T15:18:33Z，最后 push 2026-12-04T15:19（约 1 分钟后），stars 283（数小时内），MIT，topics：无（API 未返回）
- **License**：MIT（仓库标注；README 另注 OpenCode license 随分发附带）
- **类型**：开源仓库 / Blender 4.2+ 插件（Windows x64 zip 分发）
- **关联条目**：daily/2026-12-05.md 条目 3；详尽版 daily/details/2026-12-05-open-toolchain.md
- **窗口口径**：2026-12-04T15:18 创建，全部活动在窗口内
- **收录边界**：未下载 release zip、未实测；283★ 真实性存疑（见要点 2）；其 execute_code 能力本团队明令不用
- **存档目的**：防 link rot；作为「星数与实质背离」的星群推广（star-farm）样本留证，其三角色任务板与具名工具表对团队自建薄 MCP 有结构参考价值

## 借鉴要点

1. **红线标记**：工具表含 `execute_code`（任意 Python 直喂 Blender 执行）——正是规约 `.claude/rules/mcp-and-headless.md` §3「只传参数，不接受动态代码」与 §6 黑名单明令禁止的形态。即便插件本身可信，接入即违反团队红线；只可作竞品观察，不得进工作流。
2. **星群（astroturf）疑点留证**：2026-12-04T15:18 建仓、15:19 首推，数小时内 283★；README 内文标题为 "mcp-for-blender-pro" 与仓库名不一致；账号无其他可查项目；文末 60+ 个 SEO 关键词堆砌。综合判断疑似刷星/推广仓，README 数字与功能宣称不可直接采信。
3. 产品结构有可抄处（与刷星与否无关）：场景内 inspect→act→approve 循环、Manager/Worker/Reviewer 三角色任务板（任务串行保证场景编辑有序、阻断任务一次纠正机会、二次评审失败即停）、21 个具名场景工具（get_scene_info/add_cube/move_object/set_material/export_scene 等）——这套「细粒度具名工具而非动态代码」的接口设计恰是团队薄 MCP 的正确形态（去掉 execute_code）。
4. 资产集成思路：Poly Haven / Sketchfab / Poly Pizza 检索+导入（要求配置服务 key 并遵守素材 license）——团队若做 Godot 资产库 MCP 可参考同路数。
5. 平台限定 Windows x64 + Blender 4.2+；本机为 CPU-only Blender，其 viewport_screenshot 类能力在无 GPU 环境的可用性未知。结论：仅存档不试装；Blender MCP 需求优先走 12-03/12-04 已收录的 blender-skills / rust-blender-mcp（参数薄接口）路线。

## 原文全文存档（逐字）

> 以下为 2026-12-05 抓取的仓库 README 逐字文本（raw.githubusercontent 直取）；docs/ 图片与 release 包未存档，正文未作任何改写。

﻿# mcp-for-blender-pro

### Your Blender scene. Your AI models. One creative workspace.


**An AI assistant for Blender that can inspect your scene, build objects, edit materials, find assets and carry out multi-step workflows—with a visual chat workspace and a built-in Model Context Protocol (MCP) server.**


![Blender 4.2+](https://img.shields.io/badge/Blender-4.2%2B-E87D0D?logo=blender&logoColor=white)
![Release 1.0.0](https://img.shields.io/badge/release-1.0.0-98D85B)
![Windows x64](https://img.shields.io/badge/download-Windows_x64-357EC7)
![MIT](https://img.shields.io/badge/license-MIT-blue)


[Download](https://github.com/okimesem1983/blender-ai-mcp-addon/releases/latest) · [Getting started](docs/QUICKSTART.md) · [Connections and agents](docs/CONNECTIONS.md)


![AI chat workspace with a live Blender scene preview](docs/images/studio.png)


## Turn a creative brief into scene operations


Start with an idea. Ask the assistant to inspect your scene, create a product-display layout, arrange objects, assign materials or prepare an export. Follow its actions in the conversation and inspect the result in the viewport preview. Keep working in Blender throughout the process.


**mcp-for-blender-pro brings conversation, scene tools, model choice and agent workflows together.** It is designed for artists who want faster iteration, technical artists who automate repetitive work, and developers connecting AI tools to Blender.


## Why choose mcp-for-blender-pro?


| Capability | What it gives you |
|---|---|
| **Blender-aware assistance** | Scene and object inspection gives the assistant context before it acts. |
| **A visual Studio workspace** | Chat, scene objects, viewport snapshots, approvals and a task board in a companion window. |
| **Your choice of AI** | Connect supported cloud providers, local Ollama models or compatible custom endpoints. |
| **Saved connections** | Keep work and personal connections separate, including multiple keys for the same provider. |
| **One assistant or a team** | Use a single model for quick changes, or managers, workers and reviewers for structured tasks. |
| **Built-in MCP server** | Connect OpenCode and other clients supporting authenticated Streamable HTTP MCP. |
| **21 scene tools** | Create, inspect, edit, capture, search assets, consult Blender APIs and export scenes. |
| **Multilingual menus** | Choose English, German, French, Spanish or Chinese for the main interface. |


## From a quick edit to an agent team


Use **Single assistant** for direct, conversational work. For larger tasks, configure a **Team chain** with individual responsibilities, instructions and models.


- **Manager:** breaks the request into assignments and acceptance criteria.
- **Workers:** perform the assigned scene operations.
- **Reviewers:** inspect results and approve work or return specific findings.


Tasks run sequentially so scene edits stay ordered. A blocked task gets one correction attempt; a second failed review stops the workflow. The task board exposes assignments, attempts and review findings as work progresses.


![Agent roles and model configuration](docs/images/studio-team.png)


## Connect the models that fit your work


Supported connections include **OpenAI, Anthropic Claude, Google Gemini, OpenRouter, OpenCode Zen, Ollama and custom APIs**. Load the available model catalog and select a model directly in Blender or Studio.


Custom endpoints support OpenAI Chat Completions, Anthropic Messages and Ollama protocols. Choose models with tool-calling support; image-capable models can also interpret viewport screenshots. OpenCode-only free models are available through the OpenCode client.


![Provider, saved connection and model selection](docs/images/studio-settings.png)


## Install and create


1. Download **`mcp-for-blender-pro.zip`** from [Releases](../../releases/latest).
2. In Blender, open **Edit → Preferences → Get Extensions → menu → Install from Disk**.
3. Select the ZIP, enable **mcp-for-blender-pro**, then open **3D Viewport → N → MCP Pro**.
4. Choose a provider, add your connection details and select a model.
5. Send a message in Blender or click **Open Studio Window**.


The release bundle targets **Windows x64 with Blender 4.2 or later**. Keep Blender open while using Studio or an external client.


### Try these prompts


> Inspect this scene and explain its object structure before making any changes.


> Create a simple product-display scene with a pedestal, a camera and three lights. Give the pedestal a matte blue material.


> Duplicate the selected object into a neatly spaced row of five and show the viewport.


> Find an appropriate Poly Haven asset for this scene and ask before importing it.


## Blender automation through MCP


Launch **OpenCode Portable** from the sidebar to work through OpenCode with the Blender connection configured for you. OpenCode manages its own provider sign-in and model selection. Other compatible MCP clients can connect to the authenticated local endpoint described in the [connection guide](docs/CONNECTIONS.md).


| Tool group | Included tools |
|---|---|
| Scene inspection | `get_scene_info`, `list_objects`, `get_object_info` |
| Object creation | `add_cube`, `add_sphere`, `add_cylinder`, `add_plane`, `add_light`, `add_camera` |
| Editing | `move_object`, `duplicate_object`, `delete_object`, `parent_objects`, `set_material` |
| Visual feedback and scripting | `viewport_screenshot`, `execute_code` |
| Blender API and export | `bpy_api_lookup`, `describe_node_type`, `export_scene` |
| Asset workflows | `search_assets`, `import_asset` |


Asset integrations include **Poly Haven, Sketchfab and Poly Pizza**. Configure service keys where required and follow the licenses of the assets you use.


## Stay in control of your scene


Built-in chat supports operation approvals, cancellation after the current step and named undo steps for mutations. Python tool validation helps catch disallowed operations; it is not a security sandbox. External MCP clients manage their own approval policies.


Connection credentials are stored in your user settings. Chat history lasts for the current session. Studio runs locally and authenticates requests to Blender.


## Keywords


mcp-for-blender · blender mcp server · blender mcp · blender ai · ai for blender · blender ai assistant · blender chatgpt · blender claude · blender openai · blender gemini · blender llm · blender ollama · blender agents · blender multi-agent · blender copilot · ai blender addon · blender extension · blender addon · blender plugin · blender automation · blender scripting · blender python · bpy api · blender api · geometry nodes · 3d modeling · 3d automation · 3d workflow · scene generation · ai modeling · ai materials · ai textures · viewport screenshot · model context protocol · mcp integration · opencode blender · ai tools for blender · blender workflow · chat in blender · ai chat blender


## License


Released under the MIT license. OpenCode's license is included with the distribution. Independent project; not affiliated with or endorsed by the Blender Foundation or the listed AI providers.

本文档为研究用途的原文存档，版权归原方。
