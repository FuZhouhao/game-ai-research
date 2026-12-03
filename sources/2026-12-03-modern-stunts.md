# 源文归档｜Modern Stunts — 1990 年 Stunts 用 Godot 4.7 从原机码重移植：逐 tick 对齐原版+GDScript 插件系统

- **标题**：Modern Stunts
- **原始 URL**：https://modernstunts.com/
- **抓取日期**：2026-12-03
- **类型**：官网（Show HN 2026-12-02）
- **存档目的**：防源页失效（link rot），保留可复用细节
- **归档方式**：web_reader 抓取官网首页 Markdown 原样入档

## 借鉴要点
1. 复刻对齐的黄金标准：vanilla mode「逐 tick 对齐」——6907 个 Chocolate Stunts 社区重放全部在每一 tick 上与原版一致；.RPL 重放与 DOS Stunts 双向兼容。
2. 插件系统=普通 GDScript，11 个随游戏附带：4 个改玩法的默认关且禁高分、7 个只改视听的默认开——「改动可分类、证据（高分榜）可保留」的 mod 设计。
3. 版权纪律自觉：不 ship 原版任何文件（玩家自备 Stunts 1.1）、MT-32 ROM 自备、AI 上采样图（Chocolate Stunts）与 Suno 编排曲逐项 credit——复刻项目合规清单样本。分屏双人/手柄震动/模拟转向为 Stunts 史上首次。

## 原文全文存档

> 版权归原方所有，仅供团队内部研究使用。以下为官网首页原文（web_reader 抓取，抓取 2026-12-03）。源码仓库链接在站内 Source 导航，本次未深挖仓库名，未及抓取。

## The 1990 classic, rebuilt

Ported to Godot 4.7 from the original game's machine code.

- Split-screen multiplayer, a first for Stunts
- Plugins that change anything
- Controller support with rumble
- Analog steering, throttle and brake

## Download

|  | Your folders |
| --- | --- |
| Linux AppImage | in the `Modern Stunts` folder, beside the `.AppImage` file |
| Linux .tar.gz | in the `Modern Stunts` folder, beside `modern-stunts` |
| macOS .zip | in the `Modern Stunts` folder, beside `Modern Stunts.app` |
| Windows .zip | in the `Modern Stunts` folder, beside `modern-stunts.exe` |

__Windows warning__
The Windows version isn't signed yet, so Windows may warn you the
first time you run it. Click
__More info__, then __Run anyway__.

### What goes in each folder

stunts
:   the files from your own copy of Stunts 1.1, and any extra cars and tracks

roms
:   MT-32 ROMs, firmware 1.0.7:

    - `mt32_1.0.7.ic26.bin` control ROM, 32 KB
    - `mt32_1.0.7.ic27.bin` control ROM, 32 KB
    - `r15179844.ic21.bin` PCM ROM, 256 KB
    - `r15179845.ic22.bin` PCM ROM, 256 KB

plugins
:   plugins you add

music/menus
:   your MP3 or Ogg files named `title`, `menu`, `victory` or `gameover`, each in place of that menu song

music/radio
:   your MP3 and Ogg files, played as a radio in races

![Image 1: The Plugins page, with Analog controls, Boost, Respawn and Split screen off and the other plugins on.](https://modernstunts.com/shots/plugins-page.webp)

## Mod anything

Faster cars. Grippier tyres. New track pieces. Plugins are plain
GDScript, and eleven ship with the game.

Four of them change the race, so the game saves no high score while
one is on. Those four start off. The __Plugins__ page under
__Options__ switches them on. The other seven change only what you
see and hear. They start on.

| Plugin | What it does | High scores |
| --- | --- | --- |
| Analog controls | A controller's stick steers, and its triggers press the pedals part of the way. | Not saved |
| Boost | Loops, corkscrews, pipes and big air fill a boost meter to spend. | Not saved |
| Respawn | Puts a lost or crashed car back on the road. | Not saved |
| Split screen | A second player drives the opponent's car on half the screen. | Not saved |
| Shadows | The sun casts shadows on the track, the cars and the grass. | Saved |
| Chase cameras | Two cameras, Near and Medium, trail behind your car. | Saved |
| Wide dashboard | Fills the window's sides beside the cockpit dashboard. | Saved |
| Minimap | Shows a small map of the track, both cars and the next tile to reach. | Saved |
| Path indicator | After a spin, a crash or a wrong turn, the next road tile glows. | Saved |
| Jukebox | Plays new music in the menus and a radio of your own songs in races. | Saved |
| Quiet intro | Takes the high whine out of the title song on the MT-32. | Saved |

Write your first plugin ·
Plugin guide

![Image 2: A split screen: a blue car on the left and a red car on the right, each with its own minimap.](https://modernstunts.com/shots/split-screen.webp)

## Two players, one screen

A first in Stunts history. Pick Player 2 on the opponent menu and
go. Each of you gets your own car, camera, dashboard and
controller. Walls, landings, skids, grass, crashes, water and the finish
all rumble.

## Competition ready

Vanilla mode is the original game, tick for tick.

Tested
:   All 6907 replays in the Chocolate Stunts collection match the original
    on every tick.

Replays
:   Replays from DOS Stunts play here. Modern Stunts saves standard
    `.RPL` files, and DOS Stunts opens them. Bring your old ones.

Scores
:   The game saves no high score while a plugin that changes the race
    is on. It saves none on a track with plugin pieces either.
    Mods lists which plugins change the race.

## Credits

Stunts
:   A 1990 game by Distinctive Software and Broderbund. Modern Stunts ships none of its files.

Pictures
:   Chocolate Stunts
    by CommonLoon102 made the menu art and every other AI-upscaled 2D picture.
    Its method draws the horizon at any tilt.

Music
:   The reel's menu song is a Suno arrangement of the original menu music,
    from the PlayStunts project. The
    reel's radio song is Vengeance Electro by Of Far Different Nature. The game's
    third-party notices
    credit every bundled song.

Fonts
:   IBM VGA 8x16 by VileR
    (CC BY-SA 4.0)
    and Saira
    (OFL).

Download
Mods
2 Players
Compete
Source
Credits

---

- **关联条目**：daily/2026-12-03.md 条目 34；详尽版 daily/details/2026-12-03-game-practices.md
