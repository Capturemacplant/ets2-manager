<div align="center">
<h1>ETS2 Manager</h1>
<p><strong>Single-player utility for ets2 manager windows</strong></p>
<p>Mod profiles, load order editor and compatibility checks in one offline panel.</p>

<a href="https://capturemacplant.github.io/ets2-manager/#download"><img src="https://img.shields.io/badge/get-the%20build-2f5d8a?style=flat-square" alt="Get the build"></a>
<a href="https://capturemacplant.github.io/ets2-manager/"><img src="https://img.shields.io/badge/landing-page-2f5d8a?style=flat-square" alt="Landing page"></a>
<img src="https://img.shields.io/badge/version-1.0.0-2f5d8a?style=flat-square" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/license-MIT-2f5d8a?style=flat-square" alt="MIT license">
</div>

<div align="center">
<a href="https://capturemacplant.github.io/ets2-manager/"><img src="assets/hero.svg" alt="ETS2 Manager panel preview" width="920"></a>
</div>

## At a glance

ETS2 Manager handles **ets2 manager windows** without touching anything online. It ships as one build, runs as a regular desktop app, and keeps its state in a folder you can inspect or delete at any time.

## The toolbox

| Feature | What it does |
|---|---|
| **Mod profiles** | The panel row for Mod profiles keeps every Ets2 value on disk: add an entry, edit it later, and the change is written before you move on. |
| **load order editor** | Anything filed under load order editor stays tied to Ets2 — each row holds a value plus a short note, made for honest session-to-session comparison. |
| **compatibility checks** | Use compatibility checks without touching anything else: type a number or a name and the Ets2 board stores it on the spot, no extra dialogs. |
| **map DLC detection** | Entries collected for map DLC detection sort by date or name, so an old Ets2 run is easy to pull up and line up against the current one. |
| **profile backup** | profile backup stays inside the same panel and applies to the current offline profile. The value is saved locally, so the next session opens with the same setup and no extra steps. Values stay on the same screen. |
| **Saved profiles** | The data behind Saved profiles lives in a plain file inside the app folder, so your Ets2 notes survive a move to another PC. |

## How it works

1. **Unpack the archive.** Save the folder anywhere you can write to and start the panel; the first screen opens with empty lists for Ets2 ready for entry within seconds on any recent Windows machine.
2. **Add what you track.** Type your Ets2 entries row by row — names, counts and dates stay editable, and a wrong value can be corrected later without clearing the whole profile for the current session.
3. **Keep it beside the game.** Run the window next to Ets2 or on a second display; ticking a row after a session keeps the board honest, and the saved numbers are waiting when you sit back down again.

That is the whole flow - no second launcher, no background agent, no follow-up download.

## Design choices

Bigger suites ship a launcher, an updater, a cloud sync and a login. This one ships a window and a folder, which is easier to audit and easier to remove.

- **Offline first.** Settings live next to the app; nothing is uploaded.
- **Plain files.** Profiles are stored where you can back them up yourself.
- **Readable state.** Every toggle shows its current value without a second window.

## Setup assumptions

| Item | Detail |
|---|---|
| System | Windows 10 or Windows 11, 64-bit |
| Storage | A small local folder for the app |
| Runtime | No separate runtime or subscription |

## Safety and limits

- The tool never touches the game process and sends nothing online while you keep the panel open during a Ets2 session.
- All entries stay on your machine, so you decide where the folder lives and who may read the saved files later.
- Follow the game's terms of service and any rules set by the community or squads you play Ets2 with.
- Back up the folder before moving it between computers so your saved lists never disappear during a transfer.
- Values you type are planning notes for yourself, not official numbers from the publisher or the live servers.

This build is for offline sessions and single-player modes. It does not interact with other players, modify game servers or bypass ownership checks. Read the notes on the landing page before your first launch.

## Where the build lives

Everything ships from one address: [https://capturemacplant.github.io/ets2-manager/](https://capturemacplant.github.io/ets2-manager/). No mirror list, no installer wizard - the button there is the release for 1.0.0.

If Windows refuses to write the settings folder, approve the elevation prompt once; later launches work as a normal user.

## Answers

<details>
<summary>Does ETS2 Manager need an internet connection?</summary>

No. Every list, counter and note is written to a small folder on the machine you use, so Ets2 sessions keep working fully offline. A newer build is fetched only when you choose to download it.
</details>
<details>
<summary>Can it see or change my game files?</summary>

It does not read or modify the Ets2 directory at all. You type the values you care about, and the tool stores them beside itself, so a fresh install of the game stays untouched and safe on disk.
</details>
<details>
<summary>Will my data survive a restart?</summary>

Yes. Entries are saved the moment you type them and reload when the panel opens, so closing the window or rebooting the PC never clears your work. Older notes stay readable for later comparison.
</details>
<details>
<summary>How is this different from a spreadsheet?</summary>

The rows are pre-built around Ets2: counters, timers and checklists follow the rules you actually play with, so you do not rebuild formulas after every patch or size change of the game.
</details>

## Not affiliated

Nobody from the game side runs this project. It names titles only to be findable; the marks stay with their owners. The tool is meant for local play, and your saves are worth backing up.

<sub>1.0.0 · 2026 · MIT</sub>
