# 源文归档｜Imersa《像素艺术抖动入门》：Bayer 档位表、手摆三段带状法与禁抖清单

## 元信息

- **原始URL**：https://imersastudios.com/blog/tutorials/how-to-use-dithering-in-pixel-art
- **抓取日期**：2026-12-03（curl -sL 带浏览器 UA 取页面 HTML，去标签提取全文文本；页面截图/工具嵌入未存档）
- **发布日期与作者**：Imersa Studios；页面标注「Updated December 1, 2026」，原始发布日期不详
- **类型**：工作室技术教程（含浏览器内交互式抖动工具：Bayer 2×2/4×4/8×8、Floyd-Steinberg、Atkinson × 1-bit/GB/CGA/PICO-8/Sweetie 16 等调色板）
- **关联条目**：已存档未收录（有意不立条；见 daily/2026-12-03.md 检索覆盖·已存档未收录候选清单）
- **窗口口径**：页面更新于 2026-12-01，早于本日窗口起点（2026-12-02 晨）约一天，发布日期不详；本日新发现，按「近两周新发现」放宽口径收录并如实注明
- **收录边界**：文末为自家工具（Sprita 等）导流，属营销内容；正文方法与参数本身完整可复用、写作非营销腔，按正文技术内容收录。图片/交互工具本体未存档。
- **存档目的**：防 link rot；保存抖动方法的参数档位（Bayer 级数、三段带状配比、Godot/Unity 导入设置、PSX/1-bit 参数）供 2D 像素管线直接对照使用

## 借鉴要点

1. Bayer 矩阵档位表（可直接抄）：2×2=5 级（微型精灵/GB 风格）、4×4=17 级（天空/背景/PSX 纹理）、8×8=65 级（大渐变/屏幕 shader）；有序抖动图案规则、镜头移动时「不爬行」，适合游戏内实时——误差扩散（Floyd-Steinberg 全部扩散=细节多但颗粒感、Atkinson 部分扩散=高对比+干净平坦区、早期 Mac 观感）只用于静态图/照片转换。
2. 手摆三段带状法（手绘像素最有用）：两色交界从上到下依次铺——色 A 区、25% 带（每隔一行、每 2 像素放 1 个 B 像素）、50% 带（A/B 棋盘，2-4 行高）、75% 带（以 B 为主镜像首带）、色 B 区；只对明度相近的相邻色抖动（黑白互抖=硬噪声），先建好调色板 ramp 再动手。
3. 禁抖清单：≤16×16 精灵（棋盘像素读作脏点，改 2-3 色平涂）；动画角色（图案逐帧漂移=闪烁；必须抖时把图案锁定到屏幕/世界坐标而非精灵自身）；非整数倍缩放（棋盘变摩尔纹）；UI 文本/图标等可读性敏感处保持平涂。
4. 风格复刻参数：PS1 观感=15-bit 色 + 4×4 有序抖动隐藏色带，复刻时先降纹理色数，再在基础分辨率（如 320×240）以纹理内或屏幕空间后期叠 4×4 Bayer；1-bit 双色选非纯黑白（如深海军蓝+暖奶油色），Atkinson 适合人像/场景、Bayer 4×4 适合天空/雾。
5. Godot 4 导入设置（直接可抄）：Project Settings > Rendering > Textures > Canvas Textures > Default Texture Filter 设 Nearest（或节点级 Texture Filter: Nearest）；抖动对压缩与线性过滤比任何风格都敏感——棋盘被 Linear 滤成一片灰、压缩出色块；出货前在 1× 与最终缩放下各检查一遍。（Unity 对照：Sprite (2D and UI) + Filter Point + Compression None + PPU=tile size 16/32。）

## 原文全文存档（逐字）

> 以下为 2026-12-03 curl 直取 HTML 后去标签提取的全文文本（逐字保留，仅截去页头导航与页尾商店推荐区；交互式抖动工具、截图未存档）。

How to use dithering in pixel art: Bayer, Floyd-Steinberg and hand-placed patterns
 By Imersa Studios · Updated December 1, 2026 
 Dithering mixes two colors in a pattern so the eye sees a third tone between them, which gives you smoother gradients with fewer colors. Use ordered (Bayer) dithering for clean, regular patterns that stay still in animation, and error diffusion (Floyd-Steinberg, Atkinson) for converting photos. Skip it on small sprites and moving objects, where it reads as noise.
 On this page
 Dither an image on this page 
 What dithering is 
 Ordered dithering vs error diffusion 
 Checkerboard gradients by hand 
 When not to dither 
 Dithering for PSX and 1-bit looks 
 Import dithered art into Unity and Godot 
 Next step: dither by hand in a full editor 
 Questions 
 1. Dither an image on this page
 Load an image, pick a palette and a method (Bayer 2x2, 4x4, 8x8 or error diffusion) and compare the results side by side. Keep the image small, at the size it will appear in the game, because dithering only makes sense at 1x.
 Choose an image Use a test gradient Dithering Floyd–Steinberg (error diffusion) Atkinson (classic Mac, more contrast) Bayer 2×2 (ordered) Bayer 4×4 (ordered) Bayer 8×8 (ordered) None (flat colour) Palette 1-bit Game Boy Grayscale 4 CGA PICO-8 Sweetie 16 
 Width in pixels 128 Download PNG Everything runs in this browser tab. Your files are never uploaded.
 Choose an image to see the result here.
 Dithering Tool 2. What dithering is
 Old hardware could show only a few colors at once, so artists placed two colors in a fine pattern and let the eye blend them. A 50 percent checkerboard of dark blue and light blue reads as a middle blue from a distance. Change the ratio (25, 50, 75 percent) and you get more steps in a gradient without adding colors to the palette.
 Today you are not forced to dither, so it is a style choice. It adds texture, a retro feel and smooth light falloff. It also adds noise, so use it on purpose, in a few places, not everywhere.
 3. Ordered dithering vs error diffusion
 Ordered dithering compares each pixel to a fixed threshold grid called a Bayer matrix. A 2x2 matrix gives 5 levels, 4x4 gives 17 and 8x8 gives 65. The pattern is regular and repeats, so it looks designed and does not crawl when the camera moves. Error diffusion rounds each pixel to the nearest palette color and pushes the leftover error to the neighbors. Floyd-Steinberg spreads all of it, which keeps detail but looks grainy. Atkinson spreads only part of it, which gives higher contrast and clean flat areas, the look of early Mac software.
 Method Look Use it for 
 Bayer 2x2 Coarse checkerboard, 5 levels Tiny sprites, Game Boy style 
 Bayer 4x4 Cross-hatch pattern, 17 levels Skies, backgrounds, PSX textures 
 Bayer 8x8 Fine pattern, 65 levels Large gradients, screen shaders 
 Floyd-Steinberg Organic grain, most detail Converting photos, still images 
 Atkinson High contrast, clean flats 1-bit art, portraits 
 4. Checkerboard gradients by hand
 For hand-made pixel art, you rarely need an algorithm. Most artists use three patterns between each pair of colors and place them in bands.
 Fill the area with color A on top and color B at the bottom, with a hard line between them.
 Just above the line, add a band of 25 percent: one B pixel every 2 pixels on every other row.
 Across the line, add a band of 50 percent: a full checkerboard of A and B, 2 to 4 rows tall.
 Below, add a 75 percent band: mostly B with a few A pixels, mirroring the first band.
 Only dither between colors that are close in value. Dithering black into white creates harsh noise; dithering two neighbors on a ramp looks smooth.
 Build those ramps before you start, with our game color palette creator , so every dithered pair is a real step in your palette.
 5. When not to dither
 Small sprites (16x16 and below): there is no room for a pattern. A single checkerboard pixel reads as dirt. Use flat shading with 2 or 3 tones instead.
 Animated characters: when the pattern shifts between frames, it shimmers. If a moving part must be dithered, keep the pattern fixed to the screen or world, not to the sprite.
 Upscaled or rotated art: scaling by non-integer amounts turns the checkerboard into moiré bands. See how to upscale pixel art .
 Readability spots: UI text, icons and anything the player must recognize fast should stay flat.
 6. Dithering for PSX and 1-bit looks
 The PlayStation drew in 15-bit color and used a 4x4 ordered dither to hide banding in gradients and lighting. To copy that look in a 3D game, reduce the colors of your textures, then apply a 4x4 Bayer pattern either in the texture or as a screen-space post effect at your base resolution, such as 320x240. Our PSX palette generator and PSX texture converter do both steps for textures, and the PSX horror game guide covers the rest of the look.
 A 1-bit look uses only two colors, so dithering is the only way to show shading. Atkinson works well for portraits and scenes; Bayer 4x4 works well for skies and fog. Pick two colors that are not pure black and white, such as a dark navy and a warm cream, so the image is easier on the eyes.
 Tip. Starting from a photo or a render? Convert it first with the image to pixel art converter , then dither only the areas that need a gradient.
 7. Import dithered art into Unity and Godot
 In Unity, select the PNG and set Texture Type: Sprite (2D and UI), Filter Mode: Point (no filter), Compression: None and Pixels Per Unit to your tile size (16 or 32). In Godot 4, set Project Settings > Rendering > Textures > Canvas Textures > Default Texture Filter to Nearest, or set Texture Filter: Nearest on the node.
 Dithering suffers more than any other style from compression and filtering: a checkerboard blurred by a Linear filter turns into a flat gray, and compression creates color blocks. Check the sprite at 1x and at your final scale before you ship.
 8. Next step: dither by hand in a full editor
 Hand-placed dithering needs a fixed palette and a quick way to compare frames. Sprita has palettes like Game Boy, PICO-8 and NES-style, onion skin to check that a pattern does not shimmer between frames, and a live preview at your FPS. For a set of 32x32 sprites that keeps shading flat and readable, see Office Pixel Art , with a free edition.
 Sprita
 Draw, animate and export game sprites in one small app.
 Draw and animate pixel art on Windows: layers, frames, onion skin, mirror, palettes like PICO-8 and Sweetie 16, and PNG, sprite sheet or GIF export.
 See Sprita Get Sprita on itch.io 
 FREE EDITION 
 Office Pixel Art: 32x32 Top-Down Office Tileset
 Free / Standard / Pro
 Free paid editions from $7.99 
 FREE EDITION 
 Game Dev Guides Bundle: 6 PDF Books for Indie Devs
 PDF field guide · 12 pages
 Free paid editions from $7.99 
 Questions
 Is dithering good in pixel art? 
 It is a tool, not a rule. It works for large gradients, skies and retro looks, and hurts small sprites and animation, where it reads as noise.
 What is the difference between Bayer and Floyd-Steinberg? 
 Bayer uses a fixed repeating grid, so the pattern is regular and stable. Floyd-Steinberg spreads rounding error to neighbors, so it looks organic but changes a lot between frames.
 How do I stop dithering from flickering in animation? 
 Use ordered dithering locked to screen or world coordinates, keep the same pattern in every frame, or remove dithering from moving parts.
 Did the PS1 use dithering? 
 Yes. It used a 4x4 ordered dither on shaded and blended surfaces to hide color banding, which is part of the look modern PSX-style games copy.

---

本文档为研究用途的原文存档，版权归原方。
