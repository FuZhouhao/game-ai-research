# 源文归档｜spritefy-mcp：Spritefy AI 游戏资产生成器的远程托管 MCP 服务目录（精灵/动画/瓦片集/3D PSX/VFX/音乐/语音 → Godot 等引擎导出清单）

## 元信息

- **原始URL**：https://github.com/spritefy-dev/spritefy-mcp
- **README 原文**：https://raw.githubusercontent.com/spritefy-dev/spritefy-mcp/HEAD/README.md
- **服务文档**：https://spritefy.com/mcp ；条款：https://spritefy.com/terms
- **抓取日期**：2026-12-04（curl 直取 raw README 逐字；页面框架、logo/示例图未存）
- **GitHub API 元数据**（2026-12-04 核查）：创建于 2026-12-03T14:25:55Z（北京时间 22:25），最后 push 2026-12-03T14:51:40Z，stars 0，主语言未识别（纯文档仓库），MIT（仅限仓库内配置与文档），topics：3d-models / ai-game-assets / claude-code / codex / game-assets / game-development / gamedev / mcp / mcp-server / model-context-protocol / pixel-art / remote-mcp-server / sprite-generator / sprite-sheet
- **License**：仓库配置与文档 MIT；Spritefy 服务本体受其商业条款约束；名称/logo/示例图不在许可范围内
- **类型**：远程托管 MCP 服务的公开目录仓库（SaaS，无本地代码）/ 美术+音频管线（AI 生成游戏资产）
- **关联条目**：daily/2026-12-04.md 条目 20；详尽版 daily/details/2026-12-04-academic-art-audio.md
- **窗口口径**：仓库创建 2026-12-03T14:25:55Z（UTC），晚于窗口起点 2026-12-03T01:00Z，窗内收录
- **收录边界**：本仓库只是 MCP server 的 listing，不含任何实现代码；服务未做任何实测（未连接、未生成、未查价格）；生成消耗 Spritefy 付费 credits；远程服务意味着 prompt/资产数据出境到第三方云，团队规约要求先过数据边界评估——本条仅作接口形态情报收录，不构成采用建议
- **存档目的**：防 link rot；README 全文逐字存档，供「AI 游戏资产生成 SaaS 的 MCP 接口形态」与「远程 MCP + 引擎导出清单」的模式参考

## 借鉴要点

1. 一条远程 MCP 覆盖美术+音频两条管线：`generate_visual_asset`（精灵/UI/瓦片集/背景/材质/3D，`modelStyle: "psx"` 出 PS1 低模）、`generate_animation_asset`（动画与 VFX）、`generate_audio_asset`（音乐/语音/配音）——资产生成 SaaS 正在向"生成→导出→入引擎"全链路 MCP 化，接口面值得持续观察。
2. 引擎侧交付做得细：`get_asset_export_manifest` 按 Unity/Unreal/**Godot**/GameMaker/纯文件返回导出计划（文件清单 + 导入步骤），`list_asset_exports` 列资产全部可下载物（3D 模型/GIF/spritesheet/视频/音频/材质贴图/元数据）——"manifest 即文档"的交付设计值得团队自己的资产管线（MinIO 产物清单）借鉴。
3. `pixelate_vfx_export` 把 VFX spritesheet 精确切成 16×16 / 32×32 / 64×64 帧——云侧直接给像素精确帧，省掉本地再切一道；与团队 magick 切图脚本可互为校验基准。
4. 远程服务数据边界警示（团队规约红线）：prompt、参考图、生成结果全部经过第三方云；OAuth 或 `x-spritefy-mcp-key` 头鉴权（API key 属凭证，按规约只放运行机环境变量，绝不进仓库文件）；采用前需明确数据边界并过人工评审，团队 MCP 白名单当前不含此类 SaaS 生成服务。
5. MCP prompts（斜杠命令）封装成工作流：`character_with_walk_cycle`（生成+走循环）、`tileset_for_level`、`pixel_vfx`、`psx_model`、`game_music`、`export_for_engine`——把"多工具调用序列"封装成命名工作流的 UX 设计，对团队未来封装薄 MCP 有参考价值。
6. 许可分层清晰可照抄：仓库文档 MIT / 服务商业条款 / 名称与示例图保留——对外公开"服务目录仓库"时的许可写法样板。

## 原文全文存档（逐字）

> 以下为 2026-12-04 curl 直取 raw README 逐字内容；页面框架（logo、示例图片）未存档。

<p>
  <a href="https://spritefy.com"><img src="docs/spritefy-logo.png" width="96" alt="Spritefy"></a>
</p>

# Spritefy MCP server

Make game assets from your AI app: sprites and sprite animations, tilesets, UI, backgrounds, 3D models (including PS1-style low-poly characters and props), VFX, music and voice. Then export them for Unity, Unreal, Godot, GameMaker or as plain files.

[Spritefy](https://spritefy.com) is an AI game asset generator. This repository is the public listing for its MCP server. The server is hosted by Spritefy, so there is nothing to install or host yourself.

<p>
  <img src="docs/examples.png" alt="A pixel-art crossbowman, a painted mage, a pixel-art potion and a pixel-art castle tileset made with Spritefy">
</p>
<p>
  <img src="docs/fire-vfx.webp" width="160" alt="A looping pixel-art fire effect made with Spritefy">
</p>

- **Endpoint:** `https://mcp.spritefy.com/mcp` (Streamable HTTP)
- **Sign-in:** OAuth with your Spritefy account. Clients that cannot sign in send an API key header instead.
- **Official MCP Registry:** `com.spritefy/spritefy`
- **Docs:** https://spritefy.com/mcp

## Connect

### Claude

Open Settings, Connectors, choose **Add custom connector** and paste the endpoint. Then sign in to Spritefy.

### Claude Code

```bash
claude mcp add --transport http spritefy https://mcp.spritefy.com/mcp
```

Then type `/mcp`, choose spritefy and sign in.

### Codex

```bash
codex mcp add spritefy --url https://mcp.spritefy.com/mcp
```

Sign in to Spritefy in the browser window that opens.

### ChatGPT

Open Settings, Apps & Connectors, and turn on developer mode under Advanced. Create a connector, paste the endpoint and sign in to Spritefy.

### Cursor and other clients with an API key

Create an API key under MCP access in the Spritefy app (https://spritefy.com/mcp), then add:

```json
{
  "mcpServers": {
    "spritefy": {
      "url": "https://mcp.spritefy.com/mcp",
      "headers": {
        "x-spritefy-mcp-key": "<your Spritefy MCP API key>"
      }
    }
  }
}
```

Any client that supports a remote HTTP MCP server can connect, as long as it can sign in with OAuth or send a custom header.

## Main tools

- `generate_visual_asset` creates 3D objects, characters, materials, tiles, UI and backgrounds. With `modelStyle: "psx"` it makes PS1-style low-poly models.
- `generate_animation_asset` creates animation clips and VFX.
- `generate_audio_asset` creates music, speech and voice audio.
- `get_generation_result` polls a generation and loads the finished asset.
- `list_asset_exports` lists every downloadable file for an asset: 3D models, GIFs, spritesheets, videos, audio, material maps and metadata.
- `get_asset_export_manifest` returns an export plan for Unity, Unreal, Godot, GameMaker or plain downloads.
- `pixelate_vfx_export` turns a VFX spritesheet into exact 16×16, 32×32 or 64×64 pixel frames.
- `list_asset_library` and `get_asset` read your Spritefy asset library.

The server also has tools for projects, palettes and the asset library. Your client lists all of them after you connect.

## Prompts

Clients that show MCP prompts (for example as slash commands) get these ready-made workflows:

- `character_with_walk_cycle` makes a pixel-art or 2D character and animates it with a walk cycle.
- `tileset_for_level` makes a tileset for a level theme.
- `pixel_vfx` makes a looping VFX and turns it into 16, 32 or 64 pixel frames.
- `psx_model` makes a PS1-style low-poly 3D character or prop.
- `game_music` makes a music track for a scene.
- `export_for_engine` gets the files and import steps for Unity, Unreal, Godot, GameMaker or plain downloads.

## Resources

- `spritefy://guides/workflow` explains how to generate, wait and export, and what each export file role means.
- `spritefy://reference/asset-types` lists asset kinds and output modes.
- `spritefy://reference/animation-presets` lists the ready-made character animations.
- `spritefy://reference/generation-capabilities` lists every generation the server offers.

## Example prompts

```text
Generate a stylized 3D potion bottle prop, then list every export for the generated asset.
```

```text
Generate a looping fireball VFX animation, wait for the result, then return the GIF, spritesheet and manifest.
```

```text
Generate a pixel fireball VFX, wait for the result, then call pixelate_vfx_export with its assetId and pixelSize 32.
```

```text
For this assetId, call get_asset_export_manifest with engine "godot" and summarize the files and import steps.
```

## Credits

Generations use your Spritefy credits, the same as in the app. If there are not enough credits, nothing starts and the assistant gets a link to the plans. Plans: https://spritefy.com/pricing

## Links

- Website: https://spritefy.com
- MCP docs: https://spritefy.com/mcp
- Terms: https://spritefy.com/terms
- Privacy: https://spritefy.com/privacy-policy

## License

The config and docs in this repository are under the [MIT license](LICENSE). The Spritefy service is covered by the [Spritefy terms](https://spritefy.com/terms). The Spritefy name, logo and the example images in `docs/` are not part of the license.

本文档为研究用途的原文存档，版权归原方。
