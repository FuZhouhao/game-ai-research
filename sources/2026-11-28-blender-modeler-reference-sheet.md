# 源文归档｜blender-modeler：对照三视图逐像素测量、量化评分到绑定导出的 Claude 3D 建模技能（GitHub 仓库）
- **原始 URL**：https://github.com/luanbragas/blender-modeler
- **抓取日期**：2026-11-28（原文发布/创建：2026-11-27）
- **类型**：github仓库
- **作者/发布方**：luanbragas
- **关联条目**：daily/2026-11-28.md 条目 3；详尽版 daily/details/2026-11-28-art-pixel-3d-pipeline.md
- **存档目的**：原文全文存档，防源页失效（link rot）

## 借鉴要点
（以下要点为本团队提炼，细节以文末「原文全文存档」为准；关键引语保留英文原句。）
- 7 阶段闭环：Brief（存 MODELING.md）→ Measure（参考表按视图拆分、逐部件逐像素读尺寸）→ Build（Python 脚本在 headless Blender 生成，"The script *is* the model"）→ Score → Review（从未见构建的第二个代理只做找茬）→ Rig/Animate（骨架 + rigid parts + 动作库）→ Verify（导出文件复测，Unity 场景导入实测）。
- 评分量化输出示例：front IoU 0.933 / side 0.971 / back 0.932，逐行偏差带像素与厘米（"image-left short by 13 px (2.2 cm) [head, screen, earL, earR]"），颜色一致率 "colours agree on 98% of the surface"。
- 替换"看图猜尺寸再瞪渲染"的低效循环：口号 "Measure twice, model once"。
- Claude Code 插件化分发：/plugin marketplace add luanbragas/blender-modeler；examples/ 中机器人、叉车及其骨架与全部动画均为脚本生成（"No mesh was edited by hand"）。MIT。

## 原文全文存档

> 以下为 2026-11-28 经 curl + GitHub API / raw.githubusercontent.com 抓取 README 的原文正文存档，尽量保留原文结构与措辞；版权仍归原发布方，仅供团队内部研究借鉴，完整原文以上方 URL 为准。

<h1 align="center">Blender Modeler</h1>

<p align="center">
  <b>Measure twice, model once.</b><br>
  A skill that lets Claude build game-ready 3D models in Blender:<br>
  measured on a reference sheet, scored against it, rigged, animated and exported.
</p>

<p align="center">
  <img src="docs/images/dragon.gif" alt="A low-poly baby dragon turning round" height="300">
  <img src="docs/images/robot.gif" alt="A low-poly robot walking, waving and jumping" height="300">
  <img src="docs/images/forklift.gif" alt="A low-poly forklift raising its fork and driving" height="300">
</p>

<p align="center">
  <sub>The robot, the forklift, their skeletons and every clip come from the scripts in <a href="skills/blender-modeler/examples">examples/</a>. No mesh was edited by hand.</sub>
</p>

<p align="center"><b>English</b> · <a href="README.pt-BR.md">Português</a></p>

---

```
/plugin marketplace add luanbragas/blender-modeler
/plugin install blender-modeler@blender-modeler
```
Then ask Claude: *"model this character from its sheet and rig it for Unity"*. You need [Blender](https://www.blender.org/download/) 4.2+.

## Same model, same agent: with and without the skill

The same baby dragon, from the same four-view sheet. Left: a fresh Claude with no skill, five build-and-check
rounds on its own. Right: Claude with this skill. The outlines are close; what differs is everything the skill
has learned to look for: belly plates that overlap, fangs that hang from under the lip, legs that stand out of
the body, wing ribs, ringed horns, and a model split into parts ready for a skeleton.

<p align="center"><img src="docs/images/dragon_with_without.png" alt="The same dragon modelled by Claude alone (left) and by Claude with the skill (right)" width="90%"></p>

## Why

Ask an AI agent for a 3D model and it works the way a person would with their eyes half closed: look at the
picture, type some sizes, render, squint, try again. You get the familiar figure made of balls and boxes, and
a long thread of "the boots look small".

This skill replaces the guessing with a loop that has numbers in it.

| | Stage | What happens |
|---|---|---|
| 1 | **Brief** | A few questions that change the geometry (engine, look, scale, budget), asked once per project and saved in `MODELING.md` |
| 2 | **Measure** | The reference sheet is split into its views and every part is read off it pixel by pixel: widths from the front, depths from the side, slanted limbs across their own axis |
| 3 | **Build** | A Python script builds the model in headless Blender from those measurements. The script *is* the model |
| 4 | **Score** | Each round is rendered from the sheet's own angles and compared with it: silhouette overlap, which rows are off and by how much, which parts sit there, whether each colour is where the sheet has it, whether the mesh will survive an engine |
| 5 | **Review** | A second agent that never saw the build gets the pictures and one instruction: list the defects |
| 6 | **Rig and animate** | One skeleton, rigid parts, a library of clips plus your own |
| 7 | **Verify** | The exported file is opened again and measured. For Unity, it is imported into the engine and measured there |

## What a round looks like

Here the robot's head and feet were sized "by eye", the way models usually start. The report says where the
model disagrees with the sheet, by how much, and which parts are responsible:

<p align="center"><img src="docs/images/round_1.png" alt="Reference, model, reference outline over the model, and the difference in red and blue" width="100%"></p>

```
== check ==
front  IoU 0.933
        f 0.12-0.35: image-left short by 13 px (2.2 cm); image-right short by 13 px (2.2 cm)  [head, screen, earL, earR]
        f 0.94-0.99: image-left short by 9 px (1.5 cm); image-right short by 9 px (1.5 cm)  [footL, footR, legL, legR]
        colours agree on 98% of the surface; weakest: white 0.94, gray 0.95, dark 0.97
side   IoU 0.971
        f 0.92-0.93: image-left short by 55 px (9.2 cm); image-right short by 25 px (4.2 cm)  [legL, legR, footL, footR]
back   IoU 0.932
        f 0.12-0.35: image-left short by 13 px (2.2 cm); image-right short by 13 px (2.2 cm)  [head, screen, earL, earR]
mesh   22 parts, 5896 triangles, 0 open edges, lowest point z = +0.000 m
RESULT FIX: silhouette below 0.94 in front, back
```

<sub>Real output, with the smaller bands left out.</sub>

One corrected measurement later, in the same folder:

```
front  IoU 0.979
side   IoU 0.975
back   IoU 0.978
mesh   22 parts, 5822 triangles, 0 open edges, lowest point z = +0.000 m
RESULT PASS
round 2: front 0.933 -> 0.979, side 0.971 -> 0.975, back 0.931 -> 0.978, triangles 5896 -> 5822
```

The numbers do not replace looking. Every round also writes close-ups, and the review stage exists because a
silhouette cannot see a hand facing the wrong way.

## What it makes

- **Characters and creatures**, **props, vehicles and machines**, **modular scenery**.
- **Looks:** faceted low-poly, soft "moulded toy" low-poly, smooth clay or toon with an outline, hard-surface.
- **From:** a model sheet (best), one image, a photo, a description, or a mesh that already exists
  (AI-generated, sculpted, bought) and needs clean colour, an outline or a skeleton.
- **Out:** GLB and FBX with flat-colour materials and no textures, one armature, one clip per animation, plus
  the check images and a report of what is really inside each file.

It is not a tool for photoreal sculpture, and it says so when asked for one.

<p align="center"><img src="docs/images/robot_poses.png" alt="Four moments of every animation clip of the robot" width="100%"></p>
<p align="center"><sub><code>poses.png</code>: four moments of every clip, from the side and from a 3/4 angle. A rig is judged in motion.</sub></p>

## Results

Everything in this table is produced by `python tests/run_tests.py`, on your machine, in a few minutes.

| Test | Result |
|---|---|
| The robot rebuilt from its own sheet, with no size typed in metres | Silhouette overlap 0.979 front, 0.975 side, 0.978 back (1.0 is identical). Colours agree on 98 to 99% of the surface |
| Its export, read back | GLB and FBX hold the same 22 parts and 5,822 triangles, 6 bones and 6 clips, all of them moving |
| The forklift, from sizes in metres | 31 parts, 3,810 triangles, standing on the ground. The fork rises 1.40 m and the wheels turn |

### Tried by an agent that had never seen it

Before release the skill was handed to a fresh agent: Claude Sonnet in a clean context, with only the skill
folder and a task.

| Task | Outcome |
|---|---|
| A character from a four-view sheet (not in this repository), rigged with four clips | 5 build rounds. Silhouette 0.956 / 0.958 / 0.955, colours 85 / 84 / 89%, 11,890 triangles under a budget of 12,000. GLB and FBX read back identical |
| A treasure chest with a lid that opens, from a description | 4 build rounds. 2,388 triangles under a budget of 2,500, the lid turning on its hinge, GLB read back with both clips |

Its notes on what was unclear went back into the guides and its findings into the code. That character passed
the gates of the time with flaps at the elbows and a face made of boxes. The check now rejects it, and says
why: `LUMP: the model sticks out at f 0.45-0.49 (6.1 x 7.2 cm) [sleeveL, foreArmL]`, materials in the wrong
shape, colours under the gate. Hands with fingers (`hand()`) and face shapes traced from the sheet came out of
the same review.

## Install

**Claude Code, as a plugin**

```
/plugin marketplace add luanbragas/blender-modeler
/plugin install blender-modeler@blender-modeler
```

**Claude Code, as a plain skill**

```bash
git clone https://github.com/luanbragas/blender-modeler
cp -r blender-modeler/skills/blender-modeler ~/.claude/skills/
```

On Windows PowerShell: `Copy-Item -Recurse blender-modeler\skills\blender-modeler $HOME\.claude\skills\`

Any other agent that reads skill folders (`SKILL.md` plus scripts) can use the same folder. The agent must be
able to run programs on a machine that has Blender.

**Requirements**

- [Blender](https://www.blender.org/download/) 4.2 or newer. Nothing else: the scripts use only what Blender ships.
- Optional: a Python with numpy and Pillow (the measuring tool then runs without starting Blender), and the
  Unity command line for the in-engine check.

## Use it

Just ask.

> Model this character from `ref/hero_sheet.png`. He is 1.75 m tall, it is for Unity, low-poly with flat
> colours. I need idle, walk, run and a wave.

> Make a low-poly forklift for my three.js game. The fork has to go up and down.

> I generated this mesh with Meshy. Give it clean flat colours, an outline and a walk cycle.

The first time in a project it asks a handful of questions and writes the answers to `MODELING.md`. From then
on every model in that project follows the same engine, scale, look and budget, and corrections of taste
("flat boots, no treads") are remembered for the next model.

Or run the examples yourself:

```bash
# a character: measured on its sheet, scored, then rigged and read back
blender -b -P skills/blender-modeler/examples/robot/build_from_sheet.py -- out/robot
blender -b -P skills/blender-modeler/scripts/rig.py -- out/robot/robot_parts.glb skills/blender-modeler/examples/robot/rig_spec.py out/robot
blender -b -P skills/blender-modeler/scripts/inspect_model.py -- out/robot/robot_rigged.fbx

# a machine with moving parts, from sizes in metres
blender -b -P skills/blender-modeler/examples/forklift/design.py -- out/forklift
blender -b -P skills/blender-modeler/scripts/rig.py -- out/forklift/forklift_parts.glb skills/blender-modeler/examples/forklift/rig_spec.py out/forklift
```

## A build script

Sizes are not typed. Each part names its rows on the sheet (`f`, a fraction of the height), a window in pixels
(`x`) and the colours that bound it, and the kit reads the rest:

```python
from kit import *
import check

front, side, back = sheet('ref/sheet.png')                       # the views, in reading order
setup(1.20, palette={'teal': '#2fb8ac', 'gray': '#9aa3ad', 'dark': '#2b2f3a'})

sheet_loft('head', 'teal', front, side, f=(0.09, 0.39), fc=('teal', 'dark'), sc='teal', k=16, n=5)
sheet_loft('body', 'teal', front, side, f=(0.38, 0.77), fc='teal', sc='teal', k=16, n=4)
mirror(sheet_tube('armL', 'gray', front, (146, 0.43), (236, 0.625), side, fc='gray', sc='gray', extend=(0.01, 0.03)))
mirror(sheet_loft('legL', 'gray', front, side, f=(0.72, 0.96), x=(35, 125), fc='gray', sc='gray', extend=(0.03, 0.02)))

finish()                                                         # soft-facet bevel
check.run('out', closeups=['head', 'foot'])                      # scores, check.png, beauty.png
export_glb('out/parts.glb')
```

A rig is a table of joints and a list of clips:

```python
NAME = 'robot'
JOINTS = {                          # joint: (parent, pivot in metres, parts). Right sides are mirrored
    'body':  (None,   (0, 0, 0.34),    ['body', 'neck', 'panel']),
    'head':  ('body', (0, 0, 0.78),    ['head', 'screen', 'eyeL', 'eyeR', 'antenna']),
    'arm.L': ('body', (0.25, 0, 0.67), ['armL', 'handL']),
    'leg.L': ('body', (0.13, 0, 0.36), ['legL', 'footL']),
}
CLIPS = ['idle', 'walk', 'run', 'jump', 'wave',
         {'name': 'nod', 'frames': 30, 'loop': False,
          'keys': [(0, {}), (8, {'head': (18, 0, 0)}), (16, {'head': (-6, 0, 0)}), (30, {})]}]
```

## What is inside

```
skills/blender-modeler/
├── SKILL.md                 the workflow, start to finish
├── scripts/
│   ├── refsheet.py          split a sheet into views, find its colours, measure it (numpy only)
│   ├── kit.py               primitives, the same primitives measured on the sheet, colour by rule, finish
│   ├── check.py             score against the sheet, photograph, mesh health, round-by-round history
│   ├── rig.py               one armature, rigid parts, clip library and custom clips, GLB and FBX
│   ├── inspect_model.py     read an export back: size, triangles, bones, clips that really move
│   ├── unity_check.py       import into an open Unity project and report what Unity got
│   ├── mesh_paint.py        ready-made mesh: colour by rule, per pixel, with an outline
│   ├── mesh_flat_colors.py  ready-made mesh: texture to one flat colour per triangle
│   └── rig_skin.py          ready-made mesh: skeleton with weights, idle / walk / run
├── references/              ten guides, loaded only when needed: briefing, reference sheets, measuring,
│                            characters, props, rigging, ready meshes, engines, review, known defects
└── examples/
    ├── robot/               a description -> its own sheet -> rebuilt by measurement -> rigged
    └── forklift/            a hard-surface machine with a fork that slides and wheels that turn
tests/run_tests.py           end to end: measure, build, score, rig, export, read back
```

## Honest limits

- **Stylised models only.** Skin pores and cloth folds are a job for sculpting or a generated mesh, which this
  skill can then finish.
- **Models built from parts get a rigid skeleton**, like an action figure. It cannot tear and it is what a
  ragdoll or a vehicle wants, but an elbow is hidden by overlap, not by stretching skin. Soft deformation is
  available for one-piece meshes (`rig_skin.py`), with idle, walk and run.
- **The sheet has to be measurable:** views at the same scale, no perspective, a plain background. The skill
  checks, says when it is not, and gives you a prompt to generate a better one.
- **Passing the gates is not the same as looking good.** That is why the review stage exists. The big shapes come
  first: a model that passes after five rounds still has a plain face until the review rounds reach it.
- **Tested on Windows with Blender 5.3.** The one known difference in Blender 4.2 to 4.5 is handled, but those
  versions, macOS and Linux have not been run yet. Reports are welcome.
- **`unity_check.py` is experimental:** it is written against the Unity command line and has not yet been run
  against a live editor.

## License

[MIT](LICENSE)


## 存档说明
本文为团队研究存档：上方「原文全文存档」为抓取时点的正文快照（curl + GitHub API / raw.githubusercontent.com 抓取 README），「借鉴要点」为本团队提炼；版权归原发布方，仅供团队内部研究借鉴。
