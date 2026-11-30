# 源文归档｜Making a Fantasy Map Like a 16th-Century Atlas

- 原始 URL: https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas
- 抓取日期: 2026-12-01（web_reader 逐字全文）
- 类型: 开发者博客长文（美术方向制作复盘）
- 作者: Hugo Duprez（Sprite Fusion 博客，@HugoDuprez）
- 发布日期: 2026-11-25（页面元数据 publishedTime: 2026-11-25T00:00:00Z）
- 关联条目: 43
- 归档目的: 防 link rot；留逐字全文供内部检索与风格方法论引用

## 要点（≤3，面向 2D 像素小队）

1. 美术方向的第一步是泡参考资料而非动手生成：1570 年古地图（Carta Marina、Miller Atlas、portolan 海图）、博物馆画廊、Google Images moodboard——先回答"我要什么"，质量标准由作者本人定。原文明确反 AI 生成地形（Batman 拍罗宾梗图）。
2. 排版承载大部分设计权重：为"刚好对"的付费字体 Luminari（Canada Type）直接买单、不将就免费替代（"Never concede terrain on your instinct!"）；印刷质感靠刻意不完美（字母偏离基线、墨色不均、边缘啃噬）。
3. 真实数据替代伪程序化：直接取真实岛屿 Kerguelen 的 NASA 卫星照 + Mapzen Terrain Tiles on AWS 高程数据做地形；上色风格可枚举对比（pale washes / limned / full wash / heightened / limned+heightened）——像素队可把这套分类抄成自己的上色风格对照表。

## 原文全文（逐字）

> 版权归原方，仅供内部研究。

Hugo - November 25, 2026

[![](https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas/hero.webp)](https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas/hero.mp4)

Over the last few weeks, I worked on a map of various game dev techniques for people to refer to and learn from. Like, a real map! With each town being a technique's home, provided with a concise, illustrated example. And here we are. Today we are diving into the making of The Game Dev Atlas.

---

## That's so 1570, bro.

If you want to pull off a cohesive art direction, you need to spend most of your time learning about your reference materials. No C code, no IDE, no sub-agents doing things. Just explore and wander on Google Images (old-school, I know), Wikipedia, and online museum galleries.

![Image 1: A board of references: engraved and hand-coloured maps of the North from 1570, the Miller Atlas, a portolan of the Black Sea, a triton, illuminated letters and pages, astronomical wheels, the Carta Marina](https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas/references.webp)

My moodboard canvas filled with references from real historical sources

Gather things, ideas, and visuals! You should feel the inspiration (literally, as you inspire fresh air) inflating your mind, and the first scraps of decisions starting to flow through your head, like: I want a bit of that, none of that, this thing specifically for that part etc.

That is the whole work: what do you want? It's on you to set the quality bar and how things should be.

If you don't already know, typography conveys most of the design weight. That's just it.

__Example:__ after some research I stumbled on that Luminari font that was a great fit for what I _wanted_ my map to look like. It is a paid font, and there were plenty of free alternatives, but not quite as right as the Luminari font. Instead of saying "that's ok, this free one is the same vibe", I just paid for _the_ font I found just right. Never concede terrain on your instinct!

![Image 2: The quick brown fox jumps over the lazy dog, set in Luminari on the atlas's paper, plain](https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas/font-plain.webp) Plain

![Image 3: What the hand and the ink do to the line, as a negative: dark wherever a letter was set off its line, inked unevenly or bitten at its edges](https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas/font-difference.webp) Mess it up a bit

![Image 4: The final line as the atlas prints it: each letter a hair off its line, unevenly inked and bitten at its edges](https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas/font-inked.webp) Final

Luminari, by Canada Type.

![Image 5: Five illuminated initials spelling ATLAS: each letter in red over a block of ink foliage](https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas/initials.webp)

Illuminated initials

The Game Dev Atlas by Sprite Fusion

Effects · Act I

Procedural VFX

Act I, fig. 14 A frost nova and a plasma orb. Each is one function call.

Instead of drawn sprite sheets for your effects, try building VFX via code! For pixel art it is super powerful and once you nail a workflow, it is also super cheap to produce. You can then tweak color, animation parameters, etc.

A finished technique page, everything together

## A real island.

_Claude, please generate a procedural terr..._ ![Image 6: The Batman slapping Robin meme](https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas/batman-slap.webp)

Just pick an existing, real island. Nowadays we do have precise elevation data for most islands on Earth. If you want a realistic island, well, pick a real one.

![Image 7: Kerguelen seen from space: a brown island cut by fjords, an ice cap in the west, dark blue sea](https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas/kerguelen-photo.webp) ![Image 8: Kerguelen's elevation data drawn in grey, higher ground lighter, lit from the north-west](https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas/kerguelen-elevation.webp)

Kerguelen, from space (NASA Earth Observatory, 28 October 2016) and as elevation data (Terrain Tiles on AWS, Mapzen).

[![](https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas/elevation-to-map.webp)](https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas/elevation-to-map.mp4)

Elevation data

## Engraving in real time.

![Image 9: A detail of an engraving of the Battle of Austerlitz: Napoleon and his generals on horseback among the guns and the fallen, every shade made of fine engraved lines](https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas/engraving.webp)

An engraving of "The Battle of Austerlitz" I own (that's how I spend my money btw) was great inspiration.

The plate, then the colour.

Some styles and colourings I've tried (click on the tabs to compare):

![Image 10: A stretch of the atlas's coast where two lands meet, with towns, trees and rivers, coloured as first proposed: pale washes](https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas/style-1.webp)![Image 11: The same view, limned: colour along the coast and the lands' borders, the sea left bare](https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas/style-2.webp)![Image 12: The same view in full wash, as the atlas is coloured: every land washed whole in its own colour](https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas/style-3.webp)![Image 13: The same view, heightened: the land pale, opaque colour on roofs, tree crowns and water](https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas/style-4.webp)![Image 14: The same view on a fresh sheet: brighter paper, hardly stained](https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas/style-5.webp)![Image 15: The same view, limned and heightened](https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas/style-6.webp)

### Don't be perfect!

Add some imperfections, color blends, etc. Nothing is perfect in real life, and having an eye for imperfections is what makes things look interesting.

## Making towns interesting.

The point of the atlas is to showcase game dev techniques, one per town. So I decided two things:

First, I wanted small visual touches on each town's shape reflecting the technique it's about. For instance, the Procedural Legs town shows a crawling house.

![Image 16: The Procedural Legs town on the map: a hall standing on six wooden legs, a smaller house walking off along the road](https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas/town-procedural-legs.webp)

Second, I wanted organic town buildings, so I built a small procedural building system to add diversity to buildings. Risky move: I'm a big fan of Houdini, so I could have thrown away the whole thing, and this blog post would be titled "I'm making Houdini, but running in the browser".

Anyway, here's what my small system can build:

[![](https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas/reel.webp)](https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas/reel.mp4)

## 60fps on the web.

The map application itself is written in C using the Kaigen engine as a headless C lib. I'm a Rust guy, but I must admit the compile time freaks me out for game dev with Rust. It took me several iterations to reach smooth 60fps in the browser, especially with the night mode (try it!).

But I'm finally happy with how it runs right now, while I'm still tweaking things atm.

[![](https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas/night.webp)](https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas/night.mp4)

The night mode, try it

![Image 17: The same piece of a town of the map three times side by side as a white wireframe on black, a watch tower, houses, a tree and a ship: the ground under them drawn on the full grid, on half of it and on a quarter of it](https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas/lod-levels.webp)

LODs implemented for the terrain mesh

The web app is written in Svelte, because I like Svelte. So the shallow routing and anything UI happen as part of the SvelteKit app.

## Conclusion

It was a very fun project! At the end of the day, I love the creative process of making things, shaping ideas like a material, refining details. I strongly believe that when artists leverage AI, y'all will be cooked; because they alone know how to touch the human soul and create the surprise.

![Image 18: The Game Dev Atlas up close: the Motion and Sprites lands](https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas/cover.webp)

The Game Dev Atlas

Open the map

---

## Acknowledgments and tools used

- Sprite Fusion for the pixel art in the techniques
- Svelte and SvelteKit for the web app
- Luminari by Canada Type for the lettering
- EB Garamond Initials by Georg Duffner (SIL Open Font License) for the illuminated initials
- Kaigen for the engine
- NASA Earth Observatory for the photo of Kerguelen (28 October 2016)
- Terrain Tiles on AWS by Mapzen, and the data sources they name, for Kerguelen's elevation
