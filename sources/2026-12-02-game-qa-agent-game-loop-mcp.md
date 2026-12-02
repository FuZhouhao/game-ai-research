# 源文归档｜game-qa-agent + game-loop-mcp — 让 AI 代理全程玩测并实机驱动一款游戏（同作者两条合并归档）

- **标题**：game-qa-agent + game-loop-mcp — 让 AI 代理全程玩测并实机驱动一款游戏（同作者两条合并归档）
- **原始 URL**：https://github.com/wjrosa/game-qa-agent ； https://github.com/wjrosa/game-loop-mcp
- **抓取日期**：2026-12-02
- **类型**：GitHub 仓库 ×2（MCP 服务器：AI 玩测 QA 编排 + 实机运行驱动）
- **存档目的**：防源页失效（link rot），保留可复用细节
- **归档方式**：GitHub API 抓取 raw README 全文原样入档

## 借鉴要点
1. game-qa-agent：MCP 服务器经 GQP（Game QA Protocol，WebSocket）连每游戏约 1 文件的 in-game probe（Unity/Godot/web），主张 "State as text, not only pixels"——hits-to-die、死按钮、文本溢出、敌人滑行、内存泄漏都是量出来的，不是看视频猜的；game.yaml Game Spec 当 oracle；findings 分 verified / leads，PASS/FAIL/INCOMPLETE 门禁 "stays closed until every review item has a verdict"。
2. 自带 demo 自证：uv run gameqa demo 玩内置小游戏 Lantern Keep（故意埋 17 个 bug），输出 "FAIL: 14 verified, 6 leads, 6 items to look at"（idle 姿势滑行、109 MB/min 内存增长、占位符 "{0} coins"、标题页 Options 按钮无响应等），测试套件断言每个埋下的 bug 都被抓到。
3. game-loop-mcp：游戏内几百行单文件监听器跑在游戏主线程（Unity GameLoopRpc.cs / Python stdlib 版 / PROTOCOL.md 可移植 Godot），MCP 侧 7 工具（status/launch/exec/wait/screenshot/log/close）；launch 以 GAME_RPC=1 启动且 "Refuses while an instance already runs"，close "Never force-kills"（在线客户端强杀会挂在服务器）；写命令必须先 arm write 且全部留痕。作者自述从三个 Claude Code 在研游戏里提炼的同一工具泛型。

## 原文全文存档

> 版权归原方所有，仅供团队内部研究使用。以下为 GitHub API 抓取的 README 一：game-qa-agent（https://github.com/wjrosa/game-qa-agent，抓取 2026-12-02）。

# game-qa-agent

**An MCP server that turns an AI agent into a QA team for one game.** It plays the game from the title screen to
the credits, records everything, checks what happened against how the game is meant to work (mechanics, balance,
challenge, UI, UX, text, narrative, visuals, animation, audio, performance, stability), and writes a report of
everything that does not fit, each finding with evidence and a proposed fix.

```
any MCP client (Claude Code, Claude Desktop, ...)  ──MCP──►  gameqa  ──GQP (WebSocket)──►  your game + probe
                                                              │
                                    spec · session · lenses · review queue · report
```

- **The brain is yours.** gameqa provides the eyes, hands, memory and standards; any MCP client (or the headless
  `gameqa run`) does the playing and judging. Better models make it better without a new release.
- **State as text, not only pixels.** A small in-game probe (Unity, Godot, web; ~1 file) gives the agent the game's
  state, real input, events and screenshots over the [Game QA Protocol](docs/PROTOCOL.md). Hits-to-die, dead buttons,
  overflowing text, sliding enemies and memory leaks are measured, not guessed from a video.
- **A Game Spec is the oracle.** `game.yaml` says how *this* game should work: the progression route, mechanics as
  cause → effect, balance targets, glossary, loudness, budgets. Limits that came from defaults are named in the report.
- **Trustworthy reports.** Findings are `verified` (measured, re-seen or reproduced) or `leads`. Coverage says which
  beats were really played, which were cheated through, and what was never looked at or heard. A gate (PASS / FAIL /
  INCOMPLETE) stays closed until every review item has a verdict with a sentence of what was seen.

Read [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the design and why it is shaped this way.

## Try it in one minute

```sh
git clone https://github.com/wjrosa/game-qa-agent && cd game-qa-agent
uv sync
uv run gameqa demo
```

The demo plays *Lantern Keep*, a tiny built-in game with 17 bugs planted on purpose, and writes
`runs/lantern-keep/<id>/REPORT.md` ([a sample](examples/lantern-keep-sample/REPORT.md)). The test suite checks that
every planted bug is caught.

```
FAIL: 14 verified, 6 leads, 6 items to look at
  F007 major: rat moves in its 'idle' pose (sliding)
  F004 major: Player dies in 3 hits in library
  F002 major: Rule broken: Using the library key on the library door opens it
  F010 major: Memory grows 109 MB/min in library
  F001 major: Exception: NullReferenceException: DrawerAnim.Play()
  F018 major: Unfilled placeholder or raw key: "{0} coins"
  F013 major: Button 'Options' on title does nothing
  ...
```

## Connect it to your agent

Claude Code:

```sh
claude mcp add gameqa -- uv --directory /path/to/game-qa-agent run gameqa serve
```

Any MCP client: run `gameqa serve` over stdio. Then ask, for example:

> Use the qa_session prompt. Connect to ws://127.0.0.1:47800/gqp with spec game.yaml and run a full QA session.

The `qa_session` prompt carries the whole method: play like a first-time player, then like a tester; real input
only (cheats for setup, and they mark the beat as `assisted`); notes whenever something feels confusing, unfair or
dull; afterwards, review strips of consecutive frames with describe-first questions (ideally by a fresh subagent that
did not play), verify every lead, propose a fix for every finding, build the report.

## Connect your game

| Engine | Probe | Status |
|---|---|---|
| Web (Construct, Phaser, PixiJS, canvas) | [`probes/web/gqp-probe.js`](probes/web) | tested (full playthrough of the demo in headless Chrome) |
| Unity | [`probes/unity`](probes/unity) (UPM package) | draft: compiles, not yet run in a project |
| Godot 4 | [`probes/godot`](probes/godot) (addon) | draft: not yet run |
| Python games | [`gameqa.probe_server`](src/gameqa/probe_server.py) | tested |
| Anything else | implement [PROTOCOL.md](docs/PROTOCOL.md): 4 required methods | |

Check a probe with `gameqa probe-check ws://127.0.0.1:47800/gqp` (or `reverse://127.0.0.1:47801` for a browser
game). The probe only runs when the game is started with `--gqp` / `GQP=1` / `?gqp`.

## The lenses

| Lens | Measures (code, every run) | Asks (review queue, for eyes) |
|---|---|---|
| stability | exceptions, errors, unclean end | |
| progression | beats not reached, no progress for minutes | |
| mechanics | spec rules (cause → effect), ignored presses | |
| balance / challenge | hits to die, seconds to first hit, deaths per beat, hits from afar, pacing | |
| animation | moving in an idle pose | strips: sliding, popping, jitter |
| performance | fps, p99 frame time, memory growth, load times | |
| UI / accessibility | buttons with no action, text overflow, tiny fonts, off-screen widgets | each screen: readable, aligned, clear |
| UX / SFX | time to gameplay, events with no sound | |
| text / consistency | spelling, placeholders, raw keys, glossary drift, forbidden words | |
| narrative | | the script as played, against the spec's facts and voices |
| visual | black, frozen, magenta, flat-colour frames | strips: hidden player, clipping, placeholders, camera |
| audio | loudness (LUFS), clipping, long silences (ffmpeg) | short clips for a human ear |

The fun, pacing and "does this feel right" judgement comes from the playing agent's notes and the reviewers: there is
no detector for boring, and the report does not pretend there is.

## Command line

```
gameqa serve                         MCP server on stdio
gameqa demo [--runs DIR]             play the built-in game and report
gameqa analyze RUN [--lenses a,b]    (re)run the lenses on a run folder; keeps verdicts already given
gameqa report RUN                    write REPORT.md + report.html
gameqa gate RUN                      exit 0 PASS, 1 FAIL, 2 INCOMPLETE (for CI)
gameqa probe-check TARGET            check a game's probe
gameqa spec-template > game.yaml     start a spec
gameqa run --spec game.yaml --target ws://...   EXPERIMENTAL: unattended session via Claude Code headless
```

## Requirements

Python 3.11+, ffmpeg on PATH for video and audio analysis. MIT licence.

## Status

v0.1, alpha. What is proven: the protocol, the session recorder, every lens above on the built-in game, the web probe
on a browser game, the MCP tool layer. Not yet: the Unity and Godot probes in real projects, `spec_draft` from a
repository, golden-screenshot comparison, a desktop (pixels-only) adapter. See the roadmap in
[ARCHITECTURE.md](docs/ARCHITECTURE.md). The method behind the lenses came from real misses on shipped games; every
bug a human finds in a run gameqa passed should become a new detector or review question.

---

> 版权归原方所有，仅供团队内部研究使用。以下为 GitHub API 抓取的 README 二：game-loop-mcp（https://github.com/wjrosa/game-loop-mcp，抓取 2026-12-02）。

# game-loop-mcp

Let an AI coding agent **run your game and look at it**: launch a development build, ask it questions, drive
it, wait for a state, screenshot it, read its log and close it. The agent can then check its own change in
the real game before handing the work back, instead of editing code and hoping.

```
agent ──MCP──▶ game-loop-mcp (Node, zero dependencies) ──TCP 127.0.0.1──▶ listener inside your game
                launch · exec · wait · screenshot · log · close            runs commands on the main thread
```

It grew out of three games we develop with [Claude Code](https://code.claude.com), two online games and a
Unity game. Each had a hand-written "drive the running client" MCP server, and they turned out to be the
same tool. This is that tool, made generic, with the rules those games taught us built in.

## The two halves

**Inside the game, a listener.** A few hundred lines, one file:

- runs text commands **on the game's own thread**, so handlers can touch game state;
- exists only in **development builds**, and listens only when started with `GAME_RPC=1`;
- answers `help`, `ping` (`pid=`, `scene=`, `fps=`...), `arm`, optionally `shot`, plus **whatever commands
  you register**: `hp`, `inventory`, `teleport 10 0 5`, `load Level2`, `spawn goblin`, `give gold 100`...

Ready-made listeners:

| | file | notes |
|---|---|---|
| Unity | [`listeners/unity/GameLoopRpc.cs`](listeners/unity/GameLoopRpc.cs) | drop into `Assets/`. Compiled only into the Editor and Development Builds. Built in: `scene`, `objects`, `find`, `timescale`, `load`, `quit`, and `shot` (game view with UI, works covered or minimised) |
| Python | [`listeners/python/gameloop_rpc.py`](listeners/python/gameloop_rpc.py) | stdlib only. Call `rpc.pump()` once per frame |
| anything else | [`PROTOCOL.md`](PROTOCOL.md) | one command per line, replies end with a `.` line. Port it to Godot, Unreal, C++, Rust... |

**Outside, the MCP server** [`server/game-loop-mcp.js`](server/game-loop-mcp.js). It's pure Node, configured by
one `game.json`, and gives the agent seven tools, prefixed with your game's name:

| tool | what it does |
|---|---|
| `<prefix>_status` | is the game running, and what does `ping` say |
| `<prefix>_launch` | start the dev build with `GAME_RPC=1`. **Refuses while an instance already runs** (it may be yours, or another agent's) |
| `<prefix>_exec` | run commands, get their output |
| `<prefix>_wait` | poll a command until its output matches a regex (`scene=Level2`, `hp=0`...) |
| `<prefix>_screenshot` | returns the **image** to the agent. Uses the game's `shot` if it has one, else captures the window (Windows) |
| `<prefix>_log` | tail the game's log, optionally filtered |
| `<prefix>_close` | ask the game to close and wait. **Never force-kills**: a killed online client can stay logged in server-side |

Commands that change the game are **write** commands. They answer an error until the agent sends `arm write`,
and every one is logged. Looking around is free; changing things is a deliberate step you can see in the
transcript.

## Set up

1. **Add a listener** to your game (Unity: copy `GameLoopRpc.cs` into `Assets/`) and register a few commands
   worth asking about:

   ```csharp
   #if UNITY_EDITOR || DEVELOPMENT_BUILD
   GameLoopRpc.Register("hp", args => $"{player.hp}/{player.maxHp}", "player hit points");
   GameLoopRpc.Register("teleport", args => { player.Teleport(args); return "ok"; }, "teleport <x> <y> <z>", write: true);
   #endif
   ```

2. **Make a development build.**

3. **Write a `game.json`** next to your project (paths are relative to it; `%VAR%`, `${VAR}` and `~` expand):

   ```json
   {
     "prefix": "mygame",
     "title": "My Game",
     "exe": "Builds/Dev/MyGame.exe",
     "args": ["-screen-fullscreen", "0", "-screen-width", "1280", "-screen-height", "720"],
     "processName": "MyGame",
     "port": 47817,
     "log": "%USERPROFILE%/AppData/LocalLow/MyCompany/MyGame/Player.log"
   }
   ```

   | key | |
   |---|---|
   | `prefix` | tool name prefix (`mygame_launch`...) |
   | `exe`, `args`, `cwd`, `env` | how to start the dev build. `env` is merged in; `GAME_RPC=1` and `GAME_RPC_PORT` are always set |
   | `processName` | optional: launch also refuses while a process of that name runs, even without a listener |
   | `port` | listener port (default 47817). Give each game its own |
   | `log` | file `<prefix>_log` tails |
   | `launchTimeoutSeconds`, `commandTimeoutMs` | defaults 90 s and 15 s |

4. **Register the server** with your MCP client. For Claude Code, in the project's `.mcp.json`:

   ```json
   { "mcpServers": { "mygame": { "command": "node", "args": ["C:/tools/game-loop-mcp/server/game-loop-mcp.js", "C:/work/mygame/game.json"] } } }
   ```

Then ask: *"launch the game, load Level2, teleport to the boss door and show me a screenshot"*.

## Try it in one minute

The repo has a tiny tkinter demo game wired to the Python listener, and an end-to-end test that drives it
through the MCP server exactly as an agent would:

```sh
node test/selftest.js            # needs Node 16+ and Python 3 with tkinter
```

`test/unity-e2e.ps1 -Unity <path to Unity.exe>` does the same for Unity. It creates a throwaway project,
adds the listener and a one-scene demo, makes a Development Build, and runs the self-test against it.

## Lessons baked in

- **Drive the game from inside.** Sending keys or clicks from outside fails in practice: background
  processes can't take focus, games read raw input, and you can't read game state through pixels. The
  listener runs inside the game, and the outside half only carries text.
- **Answer on the main thread or not at all.** A command waits for the next frame. During a load or a
  modal dialog it times out with a clear message instead of hanging the agent.
- **Arm from the environment, never from a file.** A flag file left behind changes the next normal run.
- **One instance, never killed.** Shared accounts, shared save folders, other agents' sessions: refuse
  instead of guessing, and close politely.
- **Return pictures, not paths.** The screenshot comes back as an image the agent can see. Downscaled to
  1280 px by default, which is plenty to judge a scene and cheap on tokens.

## Platforms

The server runs anywhere Node does. Window capture (the fallback when a listener has no `shot`) and the
polite close via `CloseMainWindow` are Windows features. On macOS and Linux, close sends `SIGTERM`, and
screenshots need the listener's `shot` (the Unity one has it).

## License

MIT

---

- **关联条目**：daily/2026-12-02.md 条目 3
