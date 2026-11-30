# 源文归档｜EngAixt：Windows 离线单机游戏的十引擎 AI 翻译工具

- **原始 URL**：https://github.com/disuzhuanjiao-debug/engaixt
- **抓取日期**：2026-12-01
- **类型**：GitHub 仓库
- **关联条目**：条目 7（daily/details/2026-12-01-open-toolchain.md）
- **存档目的**：防源页失效（link rot），保留可复用细节
- **归档方式**：GitHub API 抓取 raw README 全文原样入档

## 借鉴要点
1. 十引擎文本提取/回写矩阵（RPG Maker 全系/Ren'Py/KiriKiri/Wolf/Godot/Unity/GameMaker/Unreal/TyranoScript）+ 保留控制符与占位符——游戏本地化管线的工程化样板。
2. 明确的使用范围红线（仅本机离线单机；不碰联网游戏、反作弊、授权绕过、DRM、受保护资源解密）——工具类仓库合规边界段落的写法范本。
3. 静态补丁 / 运行时 Hook / 显示层三种回写路线的取舍表——做自有游戏中文化管线时可直接参考。

## 原文全文存档

> 版权归原方所有，仅供团队内部研究使用。以下为 GitHub API 抓取的 README 原样（https://github.com/disuzhuanjiao-debug/engaixt，抓取 2026-12-01）。

# EngAixt

> **仓库已迁移**：<https://github.com/disuzhuanjiao-debug/engaixt>
> 原仓库 `kbq1790595929-code/engaixt` 仅作存档，不再更新；原 star / issue 无法迁移，反馈请在本仓库提。
> 下载：[官网](https://engaixt.com/) · [最新 Release](https://github.com/disuzhuanjiao-debug/engaixt/releases/latest) · 当前 v1.1.22（Windows x64）

EngAixt 是面向 Windows 本地离线单机游戏的 AI 翻译工具：识别引擎、提取文本、交给在线或本地模型翻译，再通过静态补丁、运行时 Hook 或显示层把译文送回游戏，并尽量保留控制符、占位符与原有格式。

**第一次用？** 看 [KiriKiri 图文教程](docs/tutorial-krkr.md)，其他引擎流程基本相同。

## 支持的引擎

| 引擎 | 主要方式 |
| --- | --- |
| RPG Maker（XP/VX/VX Ace/MV/MZ） | 静态提取与回写 |
| Unity | 运行时注入，部分静态处理 |
| Ren'Py | 静态提取与回写 |
| BGI / Ethornell | 静态提取与回写 |
| KiriKiri | 运行时 Hook，实验性 XP3 回写 |
| Wolf RPG | 静态提取与回写 |
| Godot | 静态处理，部分运行时 |
| GameMaker | 运行时翻译 |
| Unreal Engine | 静态文本资源处理 |
| TyranoScript | 静态提取与回写 |

不同版本与资源格式覆盖有差异；遇到兼容性问题请先生成诊断报告，再附日志反馈。

## 使用方式

Windows 10/11 x64 从 [Releases](https://github.com/disuzhuanjiao-debug/engaixt/releases) 或官网下载，解压运行 `EngAixt.exe`。源码运行需 Python 3.12：

```powershell
python -m pip install -r requirements.txt
python app.py
```

在线翻译需自备模型 API Key；也可安装本地模型组件离线翻译。请求直连你选择的模型服务。

## 项目范围

仅用于本机已安装的离线单机游戏，不用于联网游戏、反作弊、账号或授权绕过、DRM、受保护资源解密，也不分发游戏原始资源。仓库不含游戏资源、提取文本、翻译库、模型权重或游戏密钥。

## 许可证

GPLv3，见 [LICENSE](LICENSE)；第三方许可见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 官网与维护

- 下载页 <https://engaixt.com/>，更新清单 <https://engaixt.com/updates/latest.json>
- 官网为 Cloudflare Pages 静态站，部署：`npx wrangler pages deploy . --project-name=engaixt --branch=main`
- 发版：`tools/release/release.ps1 -Version x.y.z -Deploy`
