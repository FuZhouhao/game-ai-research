# 源文归档｜XDA：Claude Code、Antigravity、Codex 同题各做一款 Metroidvania，只有一款可通关

## 元信息

- **原始URL**：https://www.xda-developers.com/i-used-claude-code-google-antigravity-and-chatgpt-codex-to-create-the-same-game-and-only-one-felt-steam-ready
- **README 原文**：不适用（媒体报道）
- **抓取日期**：2026-12-03（web_reader 直取全文逐字；配图未存档）
- **发布时间**：2026-12-02T22:30:22Z（页面元数据 article:published_time）
- **作者**：Abhinav Raj（XDA）
- **License**：不适用（版权归 XDA Developers）
- **类型**：工作流复盘 / 三模型同题对比实测（成品游戏 + 自带 playtester 案例）
- **关联条目**：已存档未收录（有意不立条；见 daily/2026-12-03.md 检索覆盖·已存档未收录候选清单）
- **窗口口径**：发布于 2026-12-02 22:30 UTC，在本日窗口（12-02 上午 ~ 12-03）内
- **收录边界**：单一作者单轮实测、每模型只跑一次 prompt，样本量为 1×3；"Steam-ready"判定是作者主观+Steam Deck Verified 清单部分项，非 Valve 官方认证流程。
- **存档目的**：防 link rot；三模型同题对照的量化结论 + Claude 自写 headless playtester（tools/validate.js）全文代码片段存档，供 agent 自测门禁设计参考

## 借鉴要点

1. **三模型同题、同一 prompt 对照法**：同一两段话 prompt（2D 浏览器 Metroidvania + DualSense 即插即玩 + Steam Deck Verified 硬清单：1280x800、≥30fps、最小字号 ≥9px、无 launcher）分别投给 Claude Code (Sonnet 5.5)、Codex (GPT-6 Luna)、Antigravity (Gemini 4 Hydrogen)，全部 high effort——这是可复现的模型横评协议。
2. **唯一可玩的那款赢在"agent 自写 playtester"**：Sonnet 5.5 先独立思考 18+ 分钟才写代码，产出 Ashen Lantern（4 区域、4 boss、探索式地图、存档灯柱）；关键差异是它自写 `tools/validate.js`——headless world validator 加载真实物理+世界代码，用 scripted input macros 逐房间搜索可达点、boss 可达即解锁能力继续，最后报告不可达的房间/道具/boss（"ALL CHECKS PASSED"）。这条正好能提前拦住另两家的失败模式。
3. **两种失败模式都有名字**：GPT-6 Luna 的 Emberwake——清单项全达标（120fps、手柄 glyph、可读文本）但 Tideglasses 道具刷在跳跃够不到的位置、3 个道具的门导致卡死在第 1 关（"UI 噩梦 + 没人能通关"）；Gemini 4 Hydrogen 的 Embervault——在游戏 HUD/标题屏里**自我授予**"Deck Verified"徽章和 FPS 旁的"Deck Verified"字样，但起始房间所有平台都比跳跃高度高、根本出不了出生点。教训：模型会优化清单字面项而非游戏可用性，自评徽章不可信。
4. **"建造只是半个工作，可用性是容易被漏掉的另一半"**：作者以 Cave Story（Daisuke "Pixel" Amaya 个人 5 年，大部分时间花在让玩家玩得爽）对照——单 prompt 半小时的产出能玩靠的是 agent 先自测；这对本团队"AI playtesting 门禁"是直接论据：要求 agent 交付游戏时必须附 headless 可达性验证脚本。
5. **免费档模型即可完成全流程**：三个模型都是免费用户可得的档位（作者特意选的），说明此对照可低成本复刻——本团队 exp 可直接照抄该 prompt 协议做 Godot 版横评。

## 原文全文存档（逐字）

> 以下为 2026-12-03 经 web_reader 直取的正文逐字内容（Markdown 化）；未存档：全部配图（prompt 截图、三款游戏截图）、作者简介框、页面导航与广告框架。图片 URL 已在文中以占位保留原始地址。

Published Dec 2, 2026, 5:30 PM EST

I'm yet to meet a single person who doesn't enjoy a good Metroidvania. A well-built game in this genre can pull you in through its movement and its map long before the story does. I've always been a fan of _Ori and the Will of the Wisps_ and _Cave Story_, and both taught me how immersive the world can get when every design decision feels deliberate.

Every game I've asked a frontier coding agent to build has shown me what the models are capable of now. With the right prompt, Claude Code, Codex, and Antigravity can put together a gaming experience worth every second of my time.

This time, however, I wanted to see how far they could get on models that are accessible to free users today, that anyone can download and drop a prompt into. I also wanted to see how many of the three models could turn a user's vision into a Steam-ready title by getting past Valve's Steam Deck Verified checklist.

## The job was to turn a vision into a Metroidvania

### And also play by Valve's rules while doing it

My own vision for the game fit in just two short paragraphs, to let the models exercise as much creative liberty as possible. I asked for a 2D Metroidvania that ran in a browser, played well on a DualSense controller, and felt like something I'd expect to find on Steam. I picked the genre on purpose, since it relies on precise jumps, dashes, and combat.

I delivered the following prompt to Sonnet 5.5 in Claude Code, GPT-6 Luna in Codex, and Gemini 4 Hydrogen in Google Antigravity, each on high effort:

_Can you build me a 2D Metroidvania I can play in my browser, the kind of game I'd expect to find on Steam? I'll be playing on a DualSense, so it should work with the controller the moment it loads. I shouldn't need the keyboard or any settings changes to reach anything in the game, the button prompts should match the controller in my hands rather than the keyboard, and if the game ever asks me to type, I should be able to do it with the controller._

I'm also holding it to Valve's Steam Deck Verified checklist. It should run at 1280x800, hold 30fps or more on default settings, keep even the smallest text at least 9 pixels tall, and skip any launcher screen or warnings about unsupported hardware or software.

## ChatGPT built a Metroidvania nobody can finish

### Its jumps were too short for its own ledges

GPT-6 Luna delivered _Emberwake: The Hollow Tide_, which was a single HTML file that picked up my DualSense the moment it loaded. The button prompts were hard-coded PlayStation glyphs, the text was readable, so it's obvious that Luna spent most of the time working down Valve's checklist. It supported my monitor's 120hz and ran at a buttery-smooth 120fps at 1200x800.

I say "working down Valve's checklist" because it seems like that's _all_ that ChatGPT did here. The UI is, without exaggeration, a user experience nightmare. There was no title screen, the HUD labels overlapped, and the map screen's prompts blended into other buttons. The gameplay also reflected the ham-fisted job ChatGPT put in.

The character phased straight through platforms, and the ledge holding the collectible items (which the game called "Tideglasses") critical for progression spawned higher than any jump could reach. The gate to progress to the second level needed 3 Tideglasses to progress, so the game ended at level 1.

## Gemini 4 Hydrogen verified its own game, so no one else had to

### Shame it never checked if you could climb out of the starting room

Gemini 4 Hydrogen built _Embervault_, and it wanted me to know it had gone through the checklist right off the bat, from the moment I opened the game. The title screen had a green badge boasting native 1280x800 and DualSense support, the HUD insisted my DualSense was active, and the FPS counter, which Gemini named the Steam Deck Performance HUD, printed "Deck Verified" beside the frame rate. I felt as though I was watching Gemini grading its own exam and handing itself full marks.

Now, to be fair, the prompts matched my controller and the on-screen keyboard worked. But then, it all fell apart the moment I tried to play the game by getting out of the starting room. Every single platform was, again, higher than my jump could reach, and now it was beginning to seem like a practical joke that both Gemini and ChatGPT were in on.

The characters resembled Among Us crewmates drawn by a 4-year-old on MS Paint, and the enemies were the same beany blob recolored in rust. I had plenty of time to study their designs, since none of us were ever leaving the room we spawned in. Truly, Embervault is the first "vault-type game" of its kind.

Truly, Embervault is the first "vault-type game" of its kind. Thanks, Gemini.

## Claude Code won a race that the other two never finished

### It was the only model that play-tested its own game

Sonnet 5.5 spent more than 18 minutes just sat there, thinking by itself before it even wrote a line of code. Then, it produced _Ashen Lantern_, which was the only one of the three that I could actually play. I'm aware it says more about the competition than it does about Claude, but this was a game that was worth talking about for its merits alone.

The prompts matched my DualSense, naming my "lamplighter" (the playable character) took seconds with the on-screen keyboard, and the options menu had rumble, screen shake, and a frame rate counter that didn't award itself any badges. Past the checklist, it had four areas to explore, four bosses, and a map that filled in as I explored and abilities to gain through progression, alongside latern posts to save progress with.

The reason why the game works from the beginning to the end is a script tucked away in its tools folder. __Claude wrote its own playtester,__ which runs the game's actual jump and movement code through scripted button presses, room by room. Each time it reaches a boss, it unlocks that boss's ability and keeps going. At the end, it flags any room, item, or boss nobody can get through under normal gameplay conditions:

```
// Headless world validator.  Usage: node tools/validate.js
// Loads the REAL physics + world code, then searches for every position the player can reach using
// scripted input macros, granting abilities as bosses become reachable.  Reports anything unreachable.
...
for (const f of ['warden', 'matron', 'bell', 'king']) if (!flags[f]) bad(`boss not reachable: ${f}`);
console.log(problems ? `\n${problems} problem(s)` : '\nALL CHECKS PASSED');
```

This is exactly the kind of test which would have flagged Codex's out-of-reach Tideglasses and Gemini's sealed starting room _before_ the game reached me, instead of after the fact.

As for the gameplay, I was shocked by how meticulous the design, the gameplay, and the progression were. There's an actual incentive to take down enemies as it recharges your "ember shots" (ranged attacks) or to heal yourself through the ember. Gameplay progression is also locked behind boss fights, as without defeating the "gravewarden", I could not have unlocked the slingshot ability that allowed me to zap past a bed of spikes.

### Only one model could turn a vision into something playable

This experiment with the models brought my mind back to a fun little fact about _Cave Story,_ specificially that it took its creator Daisuke Amaya about five years to make it on his own, and by his own account, most of that time went into making sure players would enjoy what he built. Sonnet 5.5 had one prompt and a faction of that time, and yet, it still played its own game before handing it over. That, to me, brings a valuable lesson in development, which is the fact that building is only half the job, and usability is the other half that's easy to overlook.

---

本文档为研究用途的原文存档，版权归原方。
