<div align="center">

# 🛠️ roblox-crew

**A 9-agent Roblox game studio inside [Claude Code](https://claude.com/claude-code).**

Plan it. Build it. Playtest it. Fix it. Judge it. One command: `/crew`.

![Agents](https://img.shields.io/badge/agents-9-blue) ![Roblox](https://img.shields.io/badge/Roblox-Studio%20MCP-red) ![Luau](https://img.shields.io/badge/Luau-ready-00a2ff) ![License](https://img.shields.io/badge/license-MIT-green)

</div>

---

## ✨ Why roblox-crew?

Most AI coding help writes a script and hopes it works. **roblox-crew works like a small studio:**

- 🧭 **A lead plans first.** Atlas breaks the feature into steps and picks the *smallest* team that can do it.
- 🧱 **Specialists build in parallel.** Each one owns its own files, so nobody overwrites anybody.
- 🎮 **It actually plays your game.** With Roblox Studio connected, the crew starts a playtest, walks around, reads the console and takes screenshots.
- 🔁 **It fixes what it finds.** `/crew ship` loops build → playtest → fix until it's clean (max 3 rounds).
- ⚖️ **It tells you the truth.** Every report says what was *Implemented*, *Tested*, *Playtested* or *Unverified*. No fake "it works!".
- 🧠 **It uses current Roblox APIs.** Agents load Roblox's own skills and best-practices before writing code, so they don't use outdated APIs.
- 🔒 **It never goes rogue.** No publishing, no Robux spending, no asset purchases, no deleting your work without your OK.

---

## 🚀 Install

In Claude Code:

```
/plugin marketplace add frcron/roblox-crew
/plugin install roblox-crew@roblox-crew
```

Then type `/crew` to meet the team.

**Recommended:** connect the **Roblox Studio MCP server** (in Roblox Studio's Assistant / MCP settings) so the crew can edit your place and playtest it. Without Studio, the crew still works on project files (for example a Rojo project).

---

## 👥 Meet the crew

### 🧭 Atlas, Lead Developer
*Opus · high effort*

The planner. Atlas reads your project's architecture before touching anything, then turns "add a pet system" into small, ordered milestones. It picks the **smallest team** that can do the job (one specialist beats three), gives each agent its own files, and writes acceptance criteria so "done" means something. When several agents finish, Atlas reviews the combined work for consistency and pushes back on needless complexity.

> **Good for:** big features, new systems, "where do I even start?", refactors you're scared of.

### 🔨 Forge, Gameplay Programmer
*Sonnet · medium effort*

The hands-on builder for everything the player *does*: movement, double jumps, dashes, combat, hitboxes, cooldowns, tools, abilities, physics mechanics, launch pads, rounds and game loops. Forge also builds **enemy AI and NPCs**: state machines, pathfinding, spawning, detection, difficulty scaling and bosses. It fixes bugs at the root and makes mechanics feel responsive *before* anyone adds effects.

> **Good for:** "make a sword", "add a dash", "zombies that chase the player", "why does my jump double-fire?"

### 🔌 Circuit, Systems & Networking Engineer
*Opus · high effort*

The guardian of everything that must be **correct and secure**. Circuit designs client-server architecture, RemoteEvents and server authority, and owns DataStores, saving, session locking and replication. It never trusts the client: money, damage, position, cooldowns and item IDs are all validated on the server, and remotes are rate-limited against spam. It runs on Opus because a bug here means lost player data or an exploited game.

> **Good for:** saving data, shops, trading, anti-exploit, "players lose their coins sometimes".

### 🎨 Pixel, UI/UX Designer
*Sonnet · medium effort*

Builds everything on screen: HUDs, menus, shops, inventories, settings, popups and onboarding. Pixel designs **phones first**: big tap targets, readable text, nothing hidden behind the thumbstick or jump button, checked at phone, tablet and desktop sizes. Its golden rule: *a button a new player can't find is a bug.*

> **Good for:** shop UI, inventory grids, a first-time tutorial, "my UI looks broken on mobile".

### 🏗️ Mason, World & Model Builder
*Sonnet · medium effort*

Builds the world and everything in it. Mason models in **Blender or Studio** (low-poly props, buildings, vehicles) with clean topology, simple collisions and correct scale. It rigs and animates (Motor6D, bones, IKControl, procedural animation), and designs levels: player flow, landmarks, spawn points and procedurally generated maps. Part and triangle counts stay phone-friendly.

> **Good for:** "build a lobby", "a rigged door that swings", "a procedural dungeon", "a low-poly car".

### ✨ Nova, Effects & Audio Artist
*Sonnet · medium effort*

Makes the game **feel good**. Nova adds particles, beams, trails, hit sparks, reward bursts and screen feedback; sets lighting and atmosphere that stay readable; and adds sound effects, ambience and music with Roblox's current audio API and positional 3D sound. Effects are pooled and capped so they don't lag phones.

> **Good for:** "make the coin pickup juicy", "spooky night lighting", "footstep sounds", "a boss entrance".

### 🛡️ Sentinel, QA & Performance Engineer
*Sonnet · medium effort*

Proves things actually work. Sentinel **reproduces bugs before anyone fixes them** (exact steps, expected vs actual), writes and runs tests for ModuleScripts, playtests in Studio and reads the console. It hunts edge cases: players leaving mid-action, rejoining, two players at once, data failing to load. For performance it **measures** script time, memory, part count and network before and after, and never guesses. Every failure names the file and the agent who owns it.

> **Good for:** "it breaks sometimes", "the server lags", final checks before an update.

### 🎮 Player, New-Player Critic *(read-only)*
*Sonnet · medium effort*

An impatient new player who gets bored fast and doesn't agree with the developers by default. With Studio connected, Player **actually plays**: starts a test, moves, clicks, reads the screen and takes screenshots. It judges the first minutes: Is it fun within seconds? Is the goal obvious without reading? Is the first reward quick? Is there pointless waiting? Where did it get stuck, lost or soft-locked? Every complaint comes with a small fix and the agent who should make it. It also says when something is good.

> **Good for:** onboarding checks, "is this fun?", finding where new players quit.

### ⚖️ Verdict, Design Judge *(read-only)*
*Opus · high effort*

The final say on ideas and features. Verdict works in four steps:
1. **Critique:** weak core loop? No clear goal? Nothing new on the second visit? Feature creep before the core is fun?
2. **Question:** Can the game be explained in two sentences? Does the name show the core loop? Why would players come back tomorrow? How will you measure success?
3. **Economy & monetization:** Are rewards paced well? Is it fair to players who don't pay? Cosmetics and convenience over power; paid random items must follow Roblox policy and show odds.
4. **Decide:** **Approve**, **Revise** (with required changes) or **Reject**, with reasons and the cost to build.

> **Good for:** "is this game idea good?", "should I add pets?", gamepass and shop design.

---

## ⌨️ Commands

| Command | What happens |
|---|---|
| `/crew` | Show the roster |
| `/crew help` | List commands with examples |
| `/crew models` | Show each agent's default model |
| `/crew forge make a double jump` | Run one agent on one task |
| `/crew build a coin shop` | Atlas plans → the chosen team builds → Atlas reviews → Sentinel checks |
| `/crew ship a coin shop` | **build**, then Sentinel + Player playtest, failures go back to the agent that owns the file, repeat up to 3 rounds |
| `/crew review a pet-hatching idea` | Player tries it (if playable), Verdict approves, revises or rejects |
| `/crew mason and nova, make a glowing door` | Plain English works: it runs the agents you name, or the best fit |

### 🔄 How `/crew ship` works

```
 ┌─────────┐    ┌──────────────┐    ┌────────────────────┐    ┌──────────┐
 │  Atlas  │ →  │  Team builds │ →  │ Sentinel + Player  │ →  │ All good │ ✅
 │  plans  │    │ (own files)  │    │  playtest in Studio│    └──────────┘
 └─────────┘    └──────────────┘    └─────────┬──────────┘
                       ▲                      │ failures
                       └──────────────────────┘ (max 3 rounds)
```

---

## 🧠 Choosing models

By default **Atlas, Circuit and Verdict run on Opus** (planning, security and judgment), and **the rest on Sonnet** (fast building). Override per command:

```
/crew build a coin shop --model opus              every agent on Opus
/crew ship a coin shop forge=opus player=haiku    only those agents changed
/crew models                                      show the defaults
```

`agent=model` wins over `--model`. To change a default permanently, edit the `model:` line at the top of that agent's file in `plugins/roblox-crew/agents/`.

---

## 📚 Optional: LihFolk Vault

Set the environment variable `ROBLOX_CREW_VAULT` to a **LihFolk Vault**, or any folder of Markdown notes (your own docs, guides, code standards). Agents search it for their topic and read only the TL;DR or the sections they need, never the whole folder.

---

## 🧩 Smallest-team recipes

| You want… | The crew sends |
|---|---|
| A model or map | Mason (+ Nova for effects, + Sentinel if it breaks in-game) |
| A gameplay system | Forge (+ Circuit for data/networking, + Player for feel, + Sentinel to verify) |
| UI | Pixel (+ Forge for new gameplay hooks) |
| A game idea checked | Verdict, then Atlas plans if you build it |

---

## 🔒 Safety & honesty

- ❌ Never publishes your game, spends Robux, buys assets or deletes work without asking.
- ✅ Every report is labeled **Implemented / Tested / Visually inspected / Playtested / Unverified**.
- 🧑‍✈️ Big design decisions stay with **you**. The crew handles the technical details.
- 🎮 Player simulates a new player; it doesn't replace watching real players.

---

## 📁 What's inside

```
roblox-crew/
├── .claude-plugin/marketplace.json     marketplace listing
└── plugins/roblox-crew/
    ├── .claude-plugin/plugin.json      plugin manifest
    ├── agents/                         the 9 crew members
    └── skills/crew/SKILL.md            the /crew command
```

Plain Markdown and JSON only: no scripts, no hooks, nothing that runs on its own or sends data anywhere.

---

## 📄 License

MIT. Use it, fork it, remix it for your own games.
