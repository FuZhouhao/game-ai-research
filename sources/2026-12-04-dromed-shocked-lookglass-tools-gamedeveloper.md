# 源文存档｜Behind DromEd and ShockEd：做出 Thief 与 System Shock 的工具（Marc LeBlanc 访谈）

> lane：④ 非AI优秀游戏实践（经典工具史 / 工具程序员方法论）｜抓取：2026-12-04

## 元信息
- **原始URL**：https://www.gamedeveloper.com/programming/behind-dromed-and-shocked-the-tools-that-made-thief-and-system-shock
- **正文抓取方式**：mcp web_reader 逐字全文（见下节）
- **抓取日期**：2026-12-04
- **类型**：深度访谈（Game Developer，记者 David Lightbown × Marc LeBlanc，Looking Glass 设计师/程序员）
- **发布时间**：2026-12-01T15:08:23Z（文章本体在窗口外）；**窗口口径**：以窗口内 HN 提交（item 50753012，2026-12-03 21:55 UTC = 北京 12-04 05:55）为锚，放宽收录，逐条自注。
- **关联条目**：daily/2026-12-04.md 条目 27；详尽版 daily/details/2026-12-04-game-practices.md
- **收录边界**：历史访谈，无时效性产品信息；收录目的是工具程序员方法论与 ECS 前身设计经验，非引擎复刻素材。
- **存档目的**：这是近年少见的「经典游戏工具」口述史——物理令牌版控、对象系统=ECS 祖师爷、Act/React 刺激系统、以及一条与团队「薄 MCP 只传参数」哲学完全同构的工具建议（"Give people command line interfaces and let them write scripts. Err on the side of giving people power."）。

## 借鉴要点
1. **物理令牌版控是对「不能合并」的土法应对**：SourceSafe 合并不了 DromEd 关卡，团队给每张关卡发一个带名牌的手办（"Bafford's Manor"），对象层级文件的令牌是一个大脑形 Nerf 橄榄球——改库先抢脑。教训直译到现代：二进制关卡/工程文件没有文本合并时，「锁 + 独占持有」仍是现实方案；我们的二进制资产走 MinIO 版本化，同理要明确「谁持有谁可写」。
2. **对象系统是 ECS 的曾祖父**：对象只是一个 ID、无强制属性，属性挂继承树（crate 挂在 barrel 之下、undead 是生物大类）；贴图也有原型层级，金属网格贴图可继承「什么能附着、踩上去什么声音」——2D 团队在 Godot 里用 Resource + 自定义继承结构可以直接套这个模型。
3. **Act/React 刺激-响应系统**：Ken Levine 构想，打击=bash/slash/poke 刺激、水箭=水刺激接触源，刺激有脉冲间隔/强度衰减/触发次数生命周期，响应端叫 receptron；整个战斗系统由刺激传播构成。弱点同样值得记：系统完全不可见、没有渲染表现，调试要另想办法——设计数据驱动的行为系统时，可视化必须同期立项。
4. **工具程序员四条忠告（与团队规约同构）**：①最不要自己写的就是 "undo"，改现成工具或写导出器（Photoshop 当 2D/俯视关卡编辑器、Excel 画格子关卡、Google Sheets 插件）；②做新工具前先看旧工具为什么那样设计；③拥抱行业 UI 范式（dockable windows）；④"Give people command line interfaces and let them write scripts. Err on the side of giving people power."——与薄 MCP「只传参数」、CLI 优先的选型逻辑完全同构。
5. **迭代速度是被工具决定的**：DOS 时代靠敲 `portalize` 重建几何、迭代一圈约 5 分钟、单色显示器专职挂调试器、多通道运行时日志——「构建慢（portalize 是真实的一步）+ 不可见系统 + 无渲染调试」三个痛点合计说明：小团队最该投资的是缩短「改→看结果」回路（对应我们 headless 冒烟与 CI 快反馈）。
6. **一个引擎跑两个游戏**：DromEd 与 ShockEd 本无区别，游戏逻辑在 DLL 里，改 cam.cfg（"game dark" ↔ "game shock"）即切换游戏——数据/配置驱动的多产品复用，比 fork 代码库干净； cam.cfg = camel.cfg、DromEd=dromedary 骆驼的命名梗也提醒：工具命名会永远留存，起名要经得起考古。

## 原文全文存档（逐字）

Behind DromEd and ShockEd: The tools that made Thief and System Shock

Designer and programmer Marc LeBlanc explains the history of Looking Glass Studios' DromEd and ShockEd game engines.

In recent years, retrospectives of classic games have been well received at GDC, but there have been very few stories about classic game tools. This series of articles will attempt to fill that gap, by interviewing key people who were instrumental in the history of game development tools.

The first four articles in this series have featured John Romero (about the TEd Editor), Tim Sweeney (about the Unreal Editor), Chris Norden (on tools for the original Deus Ex), and the team behind the NetImmerse / Gamebryo engine.

This time, I have the great pleasure of speaking with Marc LeBlanc who played a key role in the technology behind both of the classic Looking Glass game series Thief and System Shock, as well as their editors DromEd and ShockEd.

## Early Days and Looking Glass Origins

David: Thanks for taking the time to talk to me, Marc! Let's start with how you got started making games and what led you to Looking Glass.

Related:Epic Games no longer plans to include Blueprints or Actor Gameplay Framework in Unreal Engine 6

Marc: My first chance to make a game as an amateur was around 1980, on a school Apple II in sixth grade. 14 kids in the whole school were allowed to use it. One of my first questions was: "Can we make our own games?" I would stay after school typing BASIC code as fast as I could.

> One of my first questions was: "Can we make our own games?"

In high school I had my own PC and Commodore 64. I was a real admirer of Infocom... those guys were my heroes. I followed them to MIT, where I met the founding core of Looking Glass. I lived down the hall from Doug Church, James Fleming, and John Maira.

Also on our hall was Paul Shawcross. Paul ran a D&D game with some folks from the hall and some from his high school. One of those players had an uncle named Paul Neurath, that's how Paul met Doug Church, which led to the creation of Looking Glass. Paul would later go on to work at the White House in Science and Space Policy and under Obama was the one who officially responded to the petition to build a Death Star.

Doug Church left MIT early to join forces with Paul Neurath and create Blue Sky Productions, founded in 1990. He hired his hall friends, James, John, and Dan Schmidt, and they made Ultima Underworld. In 1992, Blue Sky merged with Lerner Research and was rebranded as Looking Glass.

I had a personal connection to Ultima Underworld: I went in and asked them to give me a compiler because I wanted to fix the auto-map, because it didn't show differences in elevation. My fixes may have shipped in Underworld 2. I joined as programmer and level designer and did the ice caves in Ultima Underworld 2.

Related:Devs can now utilize the high-end ambient occlusion technique seen in EVE: Frontier

I was an engineer at Looking Glass on System Shock. I started part-time on Underworld 2, and I was full-time on System Shock. Then, I took a break to finish my master's thesis. I also worked briefly on Flight Unlimited and Terra Nova. I was probably the only engineer on Thief: The Dark Project for a little while, then I helped carry it through to completion, with brief stints on System Shock 2 and Thief 2. Toward the end I was tech lead on what was going to be Thief 3 and a new toolset, all native Windows, networking from the ground up. In a way, we were building our Unreal... but the company went under before we could do anything with it.

Paul and Doug felt they had been burned by their ambition because Ultima Underworld had a year head start on Wolfenstein, but Wolfenstein had better reception due to being a simpler game. So for the next game they were looking to make something simpler that emphasized the 3D and didn't have as many RPG mechanics like stats and conversations.

## The Beginning of Thief

David: So what led to Thief's concept?

Marc: It started as a pitch called Dark Camelot. It was a reverse Arthur and Round Table. It was a dystopian world where King Arthur is the bad guy, using the excuse of the Quest for the Holy Grail to keep the peasants under his thumb. The Round Table knights were all his lackeys, and they had corporate sponsors... they were like NASCAR drivers. You played as Mordred, fighting your way to the top. When we pitched it to marketing, they rejected it... but, they did keep the swords.

Related:Anthropic orders AI tool Claude to stop remaking video games

![Image 1: The key art for Thief: The Dark Project and System Shock.](https://eu-images.contentstack.com/v3/assets/blt740a130ae3c5d529/blt7ad255ce548b142e/6b0edcef5c01046fa4d55263/thiefsystemshock.jpg?width=1400&auto=webp&quality=80&disable=upscale "The key art for Thief: The Dark Project and System Shock.")

Images via MobyGames

(Author's Note: You can watch the original Dark Camelot trailer here.)

Dark Camelot became Dark Project. They made promo materials titled "the Dark Project is coming" before settling on Thief. In Europe, the game shipped as Dark Project. Many Europeans can't pronounce the English "th" sound, and in translation "Thief" loses its romantic Robin Hood connotations. The German title was "Dark Project: Der Meisterdieb" (Master Thief).

As for the DromEd name, that traces back to how Dark Camelot was truncated to "dark camel," so the editor was named after the dromedary camel. cam.cfg is short for camel.cfg, the main game config file.

![Image 2: A screenshot of DromEd.](https://eu-images.contentstack.com/v3/assets/blt740a130ae3c5d529/blte23a196ac4f94381/6b0edd69c609a513b35f76e5/dromed-01.png?width=1400&auto=webp&quality=80&disable=upscale "A screenshot of DromEd.")

We didn't want to make a big sprawling RPG like Elder Scrolls. We were looking for the "blue corner" of the action RPG ocean, not just a shooter. Paul said "Hey, why don't we make a game where you're a thief?". There was still some sword fighting… but the thief framing stuck.

> Paul said "Hey, why don't we make a game where you're a thief?"

## Dark Engine compared to Quake, and Unreal

The Dark Engine tech is roughly contemporary with Quake. Sean Barrett built the renderer. Quake's renderer was built on a precomputed PVS: convex polyhedral cells each with a list of all other cells that could be seen from it, optimizing culling. Our tool was similar to the CSG constructive solid geometry model in Quake—additive/subtractive—but our approach was unique: It was based on media rather than addition and subtraction.

Unreal had a similar subtractive CSG model. Thief's tool is contemporary with it. Actually, Tim Sweeney and the Unreal guys visited Looking Glass and suggested using Unreal's engine, but Looking Glass declined.

![Image 3: A screenshot from Unreal.](https://eu-images.contentstack.com/v3/assets/blt740a130ae3c5d529/blt346faad18f821f7c/6b0ee045ccf5d804359c3aec/16734818-unreal-macintosh-entering-area-b.png?width=1400&auto=webp&quality=80&disable=upscale "A screenshot from Unreal.")

Image via MobyGames

The game needed really well-defined shadows for stealth gameplay: pre-baking lighting was required because of the era's tech constraints. Sean originally wanted deformable terrain as the engine's defining feature, then shifted to light-and-shadow focus for Thief, requiring pre-baked lighting. Just to put this all into context, remember that the minimum spec for Thief was lower than an iPhone 1.

> Just to put this all into context, remember that the minimum spec for Thief was lower than an iPhone 1.

## Interfacing with DromEd

David: Tell me a bit more about the DromEd interface and how it works.

Marc: The fundamental interface has four views, rendered view, top, right, front. The camera is shown as a small purple icon. The layout could also be changed.

There are four brush types: terrain, area, room, and flow. Area brushes are a grouping/organizational mechanism, you could highlight/toggle them on-off. Room brushes are game-semantic: they marked a volume as a named room, used for AI, auto-mapping, scripting. Flow brushes set areas for water flow direction.

![Image 4: A screenshot of DromEd.](https://eu-images.contentstack.com/v3/assets/blt740a130ae3c5d529/blt8abd8fac8a6a44b4/6b0eddd0f271e55f71141023/dromed-02.png?width=1400&auto=webp&quality=80&disable=upscale "A screenshot of DromEd.")

We transitioned to Windows 95 before finishing the tool. All Windows-specific dialogs were in a DLL so the game build could discard them and run in DOS with a "padded cell."

In the DOS version there were no menus at the top, just a command line where you had to know arcane command sequences like typing "portalize." Typing "help" showed a list of all commands.

![Image 5: dromed-03.png](https://eu-images.contentstack.com/v3/assets/blt740a130ae3c5d529/blt90ca1adfc3e56e99/6b0ede23b521725ae7ede4c7/dromed-03.png?width=1400&auto=webp&quality=80&disable=upscale "dromed-03.png")

Portalize is the thing that rebuilds the actual rendering geometry from the brushes. On a big level it was a real step; designers built brushes, then portalized, then looked around... a much slower iteration loop.

We had 8-bit palettized textures and possibly an 8-bit back buffer and limited ability to do lights. Colored lights didn't come until Thief 2 and System Shock 2.

## The Object System, Grandfather of ECS

David: Tell me about the object system.

Marc: Our object system was the great granddaddy of ECS which is what Unity is moving towards and what games like Overwatch use. I gave a talk on this at Riot; I want to give it externally.

(Author's note: The talk is now on YouTube.)

An object is just an ID with no mandatory properties. There's an inheritance tree from top down; "object" at top, then "physical" etc. Crates were under "barrel" in the hierarchy; the creature hierarchy has "undead" as a major category with properties.

We used SourceSafe but couldn't merge… we had a physical hardware version control system where each level had a physical object, an action figure with a name tag, like "Bafford's Manor." To edit a level you had to find the person who had that physical object.

The object hierarchy file's token was a Nerf football shaped like a brain. Whenever you wanted to change this database of stuff, you had to get the brain.

> The object hierarchy file's token was a Nerf football shaped like a brain. Whenever you wanted to change this database of stuff, you had to get the brain.

Textures had a separate hierarchy: individual texture files had archetypes in the object hierarchy so inheritance could be used to specify gameplay properties of textures, like a metal grid texture: what things can attach to it, what sound it makes.

## The Act/React System: Ken Levine's Vision

David: What about the Act/React system?

Marc: That was a system originally conceived by Ken Levine, you can sort of see later versions of it in his games. Objects could be sources of stimuli like fire stimulus. The entire combat system was done through Act/React where each phenomenon was a stimulus with different propagation models.

> Act/React was a system originally conceived by Ken Levine, you can sort of see later versions of it in his games.

Hitting someone with a weapon produced bash stim, slash stim, or poke stim. A water arrow in Thief was a contact source of water stimulus. Stimuli had life cycles: pulse interval, intensity growth/decay over time, number of firings.

Objects had a list of sources and stimuli called "receptrons". For example: when hit by fire with no minimum/maximum, response was "damage object", damage me, source equals whatever caused the fire stim. You could multiply stimulus intensity, add to it, or you could add meta properties like "stunned".

The weakness of this was that the system didn't contemplate rendering at all. It wasn't like I'd create a stimulus and a particle system would automatically appear to show a radius with a falloff. It was totally invisible when you made it, and you had to find some other way to show it.

![Image 6: DromEd_Properties_Act_React_Recep_Behav.webp](https://eu-images.contentstack.com/v3/assets/blt740a130ae3c5d529/blte0c8b3442dd98f01/6b0ede3b5c01049b4cd55267/DromEd_Properties_Act_React_Recep_Behav.webp?width=1400&auto=webp&quality=80&disable=upscale "DromEd_Properties_Act_React_Recep_Behav.webp")

Doom wouldn't do any of that. You would have to hand-code a barrel that blows up after it was hit by a certain amount of damage.

## DromEd and ShockEd: One and the Same

David: What's the difference between DromEd and ShockEd?

Marc: There originally was no difference between DromEd and ShockEd. Game logic ran in a DLL. On Thief we were constantly compiling the System Shock code and with a config file change we could be playing Shock instead of Thief. We had a multi-game engine that could runtime switch games.

System Shock 2 wanted more native 3D hardware rendering support. We added 16-bit texturing and colored lights, dropping software rendering. The Shock engine was capable of things the Thief engine was never going to be capable of.

> The [System Shock 2] engine was capable of things the Thief engine was never going to be capable of.

ShockEd was basically the version of DromEd that was built to the updated version of the engine, which Thief 2 ended up using. So the Thief 2 DromEd is essentially ShockEd. Changing cam.cfg from "game dark" to "game shock" would give you System Shock.

## Menschenverachtung, Monochrome, Murders

David: Tell me about the German version of System Shock.

Marc: Menschenverachtung, disdain for human life, was a guideline from the German government for System Shock. Instead of making a new version, we wrote a script on level load that deleted all severed limbs and turned red blood to green blood, or deleted blood that couldn't be turned green. But if you went into the config file and changed menchveracht=0 to menchveracht=1 it would turn back to the US version.

David: What was the debugging workflow like?

Marc: To debug, devs ran the game full screen and had the debugger on a monochrome monitor, everyone at Looking Glass working on Thief had a monochrome monitor. The iteration cycle was about 5 minutes. The workflow was: decide code to write, run game, gather data using editor, write code, test. We used aggressive logging with multiple log channels, with the ability to enable/capture specific log channels at runtime.

![Image 7: A photo of a CRT monitor.](https://eu-images.contentstack.com/v3/assets/blt740a130ae3c5d529/bltaa1f8b506904b1b5/6b0edfde3879304d0da066b3/crtmonitor.jpg?width=1400&auto=webp&quality=80&disable=upscale "A photo of a CRT monitor.")

Image by Alx via Adobe Stock.

David: Were there any funny or unexpected AI behaviors?

Marc: There was a murder shout bug: an AI would see its own dead body and shout "There's been a murder! Everybody come!" People were like "why is he saying that instead of his normal death line?" That was what we were into at Looking Glass: making a realistic simulation/toolbox. In our hearts, we always wanted to make as a rich simulation as possible.

> There was a murder shout bug: an AI would see its own dead body and shout "There's been a murder! Everybody come!"

## The Mod Community: Model Train Enthusiasts of Gaming

David: I understand that the mod community for Looking Glass games is really active?

Marc: "Through the Looking Glass" is the Looking Glass fan site. DromEd Discord is accessible via TTLG. Someone reverse-engineered the binary level file format for Thief, wrote a Perl library to generate levels via scripts for procedural generation. Someone else wrote a de-compiler turning binary levels back into Perl, distributed communities used this as version control, decompile, then textual merge.

There is still an active community on Discord. 20 years later, like something out of a Neal Stephenson novel. There are better tools to make games with, but these enthusiasts are the modern equivalent of model train enthusiasts.

## Advice for Tools Programmers

David: What advice do you have for tools programmers?

Marc: Personally, I'm a big fan of using other people's tools. The last thing you want to do is write "undo". Mod existing tools or make exporters. I've used Photoshop as a level editor for 2D/top-down game prototypes. I've used Excel for grid-based levels. I like Google Sheets plugins too.

Look at the old tools and see what has come before. You will improve upon it almost certainly but it's good to understand why people were doing what they were doing. Also, you have to embrace the UI paradigms of today: You're going to need dockable windows… you're going to need to have all of that industry standard stuff.

> Also, you have to embrace the UI paradigms of today: You're going to need dockable windows… you're going to need to have all of that industry standard stuff.

Don't be afraid to let people write code. Give people command line interfaces and let them write scripts. Err on the side of giving people power. Make the thing that makes people stretch a little bit. If you have to rein it in later, that's fine.

David: This has been really great. Thank you so much!

Marc: All right. Thank you!

---

本文档为研究用途的原文存档，版权归原方。
