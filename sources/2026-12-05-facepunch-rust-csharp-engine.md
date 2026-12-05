# 源文归档｜Rust（游戏）自研引擎弃 Unity：.NET 11 + NativeAOT + 全 GPU-driven（12-03 devblog·12-04 HN 74pts）

## 元信息

- **原始URL**：https://rust.facepunch.com/news/skin-deep#RustEngine
- **抓取日期**：2026-12-05（curl 直取页面后 python3 -I 剥标签；本次只逐字存档正文 Rust Engine 一节，整期 Skin Deep devblog 其余章节在原页）
- **GitHub API 元数据**（仓库类必填）：不适用（厂商 devblog，非仓库）
- **License**：不适用（厂商文章）
- **类型**：文章 / 引擎技术公告（Facepunch 月度 devblog「Skin Deep」之 Rust Engine 章节，作者署名 andre）
- **关联条目**：daily/2026-12-05.md 条目 31；详尽版 daily/details/2026-12-05-game-practices.md
- **窗口口径**：devblog 落款 03 December 2026（早于窗口约 2 小时），以 2026-12-04T18:57Z HN 提交「Rust (game) is being rewritten in C#」（74 pts）为窗口锚点
- **收录边界**：只存 Rust Engine 节；「比最快优化原生 SIMD 还快」为厂商自述，无第三方基准；new-engine 分支仅服务器端公测，客户端未开；团队未复测任何声明
- **存档目的**：防 link rot；大厂「专用引擎换性能」+「.NET/NativeAOT 替代 C++」的量产实证，对本机 .NET/原生性能判断与引擎选型讨论都是稀缺一手数据

## 借鉴要点

1. 事实骨架：Rust 弃 Unity 迁自研引擎；12-03 当天服务器构建上 Steam「new-engine」公开分支，客户端年内跟进；数周前偷偷把部分高人口官服切新引擎、玩家无感知——灰度切换手法本身值得学。
2. 技术栈声明：纯 Vulkan、着色器全部从零重写；渲染全 GPU-driven（meshlets、bindless 纹理、两遍遮挡 GPU culling、crossfade GPU LOD、mesh shader）；首次 GPU-bound；几乎全覆盖 .NET 11 + NativeAOT，自称代码比旧库最快的 SIMD 原生代码还快；输入延迟从底层优先设计。C#+NativeAOT 在 AAA 规模的实战数据点极稀缺，跟踪后续第三方评测。
3. 引擎哲学：非通用引擎、只服务 Rust 一款、从第一性原理质疑既有假设、以测量与公开研究驱动决策——对「要不要自研框架」的标准答案样本：Facepunch 的规模（一款常青多人游戏+专职引擎组）才够格，2D pixel 小团队用 Godot 即可，但「专用化换性能」的思路在工具链内部（构建脚本、导出管线）通用。
4. 网络侧两条干货：自研 RakNet 替代（原版 1000+ 人时延迟爆炸，新版承载约翻倍、多核占用更高待优化）；去掉 1024 人硬上限，理论峰值 32,767（ushort 上限，含 2x 队列缓冲）——大型服务器架构设计参考。
5. 与团队画像关联弱但方向性强：本机 Godot 4.7.2 + C#（.NET）栈的长期可行性侧面佐证；若日后做服务端 headless 压测/网络层选型，此文 RakNet 分析可回查。

## 原文全文存档（逐字）

> 以下为 2026-12-05 抓取的 devblog「Rust Engine」一节逐字文本（curl 直取后剥离导航/样式；只截取该节，整期其余章节在原页），正文未作任何改写。

Rust Engine

 andre

 We’re moving Rust to its own in-house engine. The server build is available today on the “new-engine” branch on Steam. We’re aiming to make the client build available on a similar public branch before the end of the year .

 Over the last couple of weeks, we’ve switched some of our high pop official servers to the new engine without telling anyone. These tests have shown that the new server is quite literally an order of magnitude faster than the old one. We hope to show similarly impressive results on the client when the time comes.

 This engine is something completely new, built here at Facepunch, and is only intended to be used for Rust. It’s not a general-purpose engine that tries to support every use case, and in our opinion that’s where a big part of its strength comes from. We approached its development from first principles, questioning existing assumptions and focusing on solving the specific problems Rust faces. Our decisions have been driven by measurements, experimentation and publicly available research.

 The result: The new rendering is fully GPU driven with meshlets, bindless textures, GPU culling with two-pass occlusion, GPU LOD selection with crossfades, and mesh shaders on supported hardware. For the first time in its existence, Rust is GPU bound, not CPU bound. The only graphics API we support is Vulkan, and all shaders have been completely rewritten from scratch. Practically everything uses .NET 11 and, where it makes sense, NativeAOT. Code runs faster than even the fastest, most optimised native SIMD code in the old code base. Input lag and frame pacing have been prioritised from the foundations to achieve what we believe is one of the lowest input-to-display latencies ever achieved, which you notice the instant you first move your mouse.

 For many of us, this has been a lifelong dream that finally comes true. In some ways, it feels like we’ve been on this road since the day Rust was released. In other ways, we still can’t fully believe that we’re actually at this point now. We can’t wait to see what we can do with this in the new year.

 thumb_up 

 540

 thumb_down 

 9

本文档为研究用途的原文存档，版权归原方。
