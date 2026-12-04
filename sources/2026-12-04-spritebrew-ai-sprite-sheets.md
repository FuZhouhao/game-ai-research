# 源文归档｜spritebrew：AI 像素 sprite sheet 生成 Web 应用（生成→动画→切片→像素编辑→多引擎导出，开源 AGPL-3.0）

## 元信息

- **原始URL**：https://github.com/GAlbanese09/spritebrew
- **README 原文**：https://raw.githubusercontent.com/GAlbanese09/spritebrew/HEAD/README.md
- **抓取日期**：2026-12-04（curl 直取 raw README 逐字；页面框架、图片未存）
- **GitHub API 元数据**（2026-12-04 核查）：创建于 2026-04-03T12:28:01Z，最后 push 2026-12-03T17:47:58Z，stars 88，TypeScript，AGPL-3.0，topics：ai-generated-art / animation / aseprite / cloudflare-pages / game-development / gamemaker / godot / indie-gamedev / nextjs / pixel-art / pixel-art-generator / pixel-editor / react / retro-diffusion / rpg-maker / sprite-generator / sprite-sheet / tailwindcss / typescript / unity
- **License**：AGPL-3.0（注意：README 明言项目名与 logo 不在 AGPL 授予范围内，AGPL §7(e) 保留——fork 不得沿用 SpriteBrew 名称/标识）
- **类型**：开源仓库 / Web 应用（AI sprite sheet 生成 + 像素工具链）
- **关联条目**：daily/2026-12-04.md 条目 38；详尽版 daily/details/2026-12-04-ai-applications.md
- **窗口口径**：长期项目（2026-04 创建），以窗口内 push（2026-12-03T17:47:58Z）为收录锚点，README 为当前版本
- **收录边界**：与今日已归档 sprite32（提示词）/spritefy（MCP）/spritesmear（动画帧）同主题但项目独立、工具链位不同，不重复立项；生成后端（Retro Diffusion 调用）为私有服务不在仓库——自部署只得工具壳无生成能力
- **存档目的**：防 link rot；独立开发者「with Claude as a working partner」交付完整 AI 生成产品闭环的工程样本：多引擎导出（含 Godot SpriteFrames）、token 计价、队列化生成、失败返还——AI 辅助内容生产进入管线的实证案例

## 借鉴要点

1. 产品闭环五步可直接对照：上传/切片（Upload & Slice）→ 预览（Preview）→ 导出（Export）→ 像素编辑（Pixel Editor）→ 像素级缩放（pixel-perfect Resizer）免费无账号；AI 生成（文生 sprite、文生动画、角色动画化）需账号走 token——「确定性工具免费、生成收费」的分层定价样本。
2. 导出 7 格式覆盖团队全部候选引擎：TexturePacker JSON、Aseprite .aseprite+JSON、GameMaker Strip、RPG Maker MV/MZ、**Godot SpriteFrames**、PNG 帧序列、GIF——Godot SpriteFrames 直出意味着生成结果可零转换进 4.7.2 工程；调色板预设含 pico-8 等（Pixel Editor 内）。
3. 生成底座与计价：Retro Diffusion 像素专用模型；token 经济（新号 15，日访问 +3、连续第 7 天 +6；Fast 风格 5/sprite、Plus 16、Pro 40、动画 25/自定义 50；失败自动返还；免费账号 Plus/Pro/动画上限 10、Fast 30）——「按质量档计价 + 失败返还」可借进团队内部 AI 产线的用量核算设计。
4. 工程栈（面向我们做内部工具时参考）：Next.js 16 / React 19 / Tailwind 4 / Zustand / PixiJS 8 / Clerk / Cloudflare Queues+KV+D1+R2+Pages / Stripe / Resend / JSZip / gifenc——队列化生成 + token 账本 + 对象存储的完整参考架构。
5. 采用注意：仓库开源（AGPL-3.0）但生成服务私有，自部署只有切片/预览/编辑/导出壳；名称/logo 不随 AGPL 授予，fork 需改名；与 spritefy（MCP 远程资产）/sprite32（提示词工程）按工具链位区分，三者分别对应「Web 生成平台 / MCP 接入 / 提示词方法」。

## 原文全文存档（逐字）

> 以下为 2026-12-04 curl 直取 raw README 逐字内容；页面框架（徽章、图片渲染）未存档。

# 🧪 SpriteBrew

**Pixel art sprite sheets for game developers.** Make a character from a description, animate it, slice the sheet, fix it in the pixel editor, preview it and export it for your engine.

🌐 **[spritebrew.com](https://spritebrew.com)** is the only official SpriteBrew site.

---

## What it does

SpriteBrew is a web app for indie game developers. It puts AI generation and the everyday sprite sheet tools in one place.

**Free tools, no account needed:**
- Upload & Slice
- Preview
- Export
- the Pixel Editor
- the pixel-perfect Resizer

**AI generation, with a free account:**
- Create Sprite
- Animate from Text
- Animate My Character

Generation uses tokens. A new account starts with 15. Token packs start at $4.99, with no subscription.

---

## Features

### Generate
Three ways to make a sprite:
- **Create Sprite:** a still character, item, tile or icon from a description, in the style you pick.
- **Animate from Text:** describe a character and pick an animation, and you get a moving sprite sheet, with no picture needed.
- **Animate My Character:** bring your own pixel character and pick an action, such as walk, idle, attack or jump. The animation keeps your character's look.

**Styles,** each with its own price in tokens:

| Kind | Styles |
| --- | --- |
| Characters | Character (Pro), Fantasy, Platformer, Sprite Collection, Classic Pixel Art, Low Resolution, Retro Arcade, No Style (Fast) |
| Items | Inventory Items, FPS Weapon, Top-Down Item, Minecraft Item |
| Tiles | Hexagonal Tiles |
| UI | Typography, Skill / Spell Icon |
| Animations | 4-Angle Walking, Walking & Idle, Small Sprites, VFX Effects, Custom Animation |

Each still style's card opens an example of what it makes. Generation runs on [Retro Diffusion](https://retrodiffusion.ai)'s pixel art models.

### Upload & Slice
- Drop a sprite sheet and slice it into frames, by a grid or by detecting each sprite.
- Group frames into animations.
- Clean leftover background in one click, with a preview of what will change and one Undo.

### Preview
Play your animations, walk a character around with the arrow keys, and check each one against a few backgrounds.

### Export
Seven formats:
- TexturePacker JSON
- Aseprite (`.aseprite` + JSON)
- GameMaker Strip
- RPG Maker MV/MZ
- Godot SpriteFrames
- Individual Frames (PNG)
- Animated GIF

The Export page has a quick setup for Unity, Godot and GameMaker.

### Pixel Editor
- **Drawing:** Pencil (with a pixel-perfect option), Eraser, Erase area, Eyedropper, Fill, Line and Rectangle, and Mirror drawing.
- **Selection:** Select by rectangle, free shape or color. Move, flip and turn what you select.
- **Color:** Replace color, and palettes you can save, import and export as HEX.
- **Animation:** a frame timeline, with play, loop, reorder, onion skin and per-frame timing.
- **Clean-up:** tools for leftover background and white outlines.
- **History:** Undo and Redo.
- **Keyboard:** shortcuts, with a list you can open with ?.

### Gallery
Every sprite you generate, with filters for Created and Animated. Download it, send it to the slicer, or delete it.

### Resizer
Shrink or grow pixel art without blurring it, at [spritebrew.com/resize](https://spritebrew.com/resize).

### Tokens
| | Tokens |
| --- | --- |
| New account | 15 |
| Each day you visit, signed in | 3, and 6 on every 7th day in a row |
| Joining the newsletter | 5 |
| Retro Arcade, No Style (Fast) | 5 a sprite |
| Plus styles | 16 |
| Pro styles | 40 |
| Animations | 25; Subtle Motion, custom actions and Custom Animation 50 |

- A generation that fails gives its tokens back.
- Accounts that have never bought tokens can make up to 10 Plus, Pro or animation jobs and 30 Fast jobs in all.

---

## Tech stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 16, React 19 |
| Styling | Tailwind CSS 4 |
| State | Zustand |
| Animation preview | PixiJS 8 |
| Sign-in | Clerk |
| Generation | Retro Diffusion API, through a private queue consumer |
| Queue | Cloudflare Queues |
| Data | Cloudflare KV, D1 and R2 |
| Payments | Stripe |
| Email | Resend |
| Export | JSZip, gifenc |
| Hosting | Cloudflare Pages (next-on-pages) |
| License | AGPL-3.0 |

### How a generation runs
1. The site puts each generation on a queue.
2. A separate private service sends it to Retro Diffusion.
3. The page checks for the result every few seconds.
4. Tokens and their refunds are recorded on the server.

---

## Getting started (development)

```bash
git clone https://github.com/GAlbanese09/spritebrew.git
cd spritebrew
npm install
```

Create `.env.local` with:

```
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
CLERK_WEBHOOK_SECRET=whsec_...
CLERK_JWT_KEY=...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
RETRO_DIFFUSION_API_KEY=rdp_...
RESEND_API_KEY=re_...
RESEND_AUDIENCE_ID=...
APP_ENV=dev
QUEUE_KICKOFF_ENABLED=true
ADMIN_USER_IDS=
```

Optional: `CLERK_JWT_KID`, `ADMIN_TOKEN` and `NEXT_PUBLIC_GENERATION_PAUSED`.

`ADMIN_USER_IDS` is a comma-separated list of Clerk user ids with admin rights. It is read on the server only; unset or empty means no admins.

```bash
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000).

- `npm run dev` suits work on the pages.
- The queue, payments and storage need a Cloudflare preview deployment to run end to end.
- Generations run in a separate private service that is not part of this repository.

---

## The story

SpriteBrew started because a friend was making a pixel art game and needed sprite sheets, and drawing every frame of every animation by hand is slow.

It is built by [George Albanese](https://github.com/GAlbanese09), an endpoint automation engineer by day and solo indie developer by night, with Claude as a working partner.

What has changed lately is on the [What's New](https://spritebrew.com/updates) page.

---

## Acknowledgments

- **[Retro Diffusion](https://retrodiffusion.ai):** the pixel art models behind generation.
- **[Clerk](https://clerk.com):** sign-in.
- **[Stripe](https://stripe.com):** payments.
- **[Cloudflare](https://cloudflare.com):** hosting, queues and storage.
- **[PixiJS](https://pixijs.com):** the animation preview.
- **[Resend](https://resend.com):** email.
- **Claude (Anthropic):** a working partner throughout.
- **[@mohammadsalim](https://github.com/mohammadsalim):** the friend this was made for.

---

## License

[AGPL-3.0](LICENSE): open source with SaaS protection. You can use, modify, and distribute this web app, but if you deploy a modified version as a service, you must release your changes under the same license. The generation service it calls is private and is not covered here.

Name and logo. The SpriteBrew name and logo are not covered by the AGPL-3.0 license. A copy or changed version of this code must use its own name and logo, and must not suggest it is SpriteBrew or comes from us (AGPL-3.0 section 7(e)).

---

## Contributing

- **Before you start:** open an issue to discuss what you would like to work on. A Contributor License Agreement (CLA) is needed before a pull request is merged.
- **Bug reports and ideas:** welcome through [GitHub Issues](https://github.com/GAlbanese09/spritebrew/issues) or [the feedback form](https://tally.so/r/Y5oGp6).

---

[spritebrew.com](https://spritebrew.com)

---

本文档为研究用途的原文存档，版权归原方。
