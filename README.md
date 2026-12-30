# Litterally

> 🛟 **Need help or found a bug?** Get support at [support.doodesch.de/litterally](https://support.doodesch.de/litterally).

> 🕕 **Updates on Thunderstore:** To avoid flooding Thunderstore with small releases, I upload there at most once a day, so it can be a bit behind. If you want the newest version right away, get it from [GitHub](https://github.com/DooDesch-Mods/ScheduleOne-Litterally/releases/latest).

📖 **Documentation:** [docs.doodesch.de/mods/litterally/](https://docs.doodesch.de/mods/litterally/)

![Version](https://img.shields.io/badge/version-1.1.1-blue)
![Game](https://img.shields.io/badge/game-Schedule%20I-purple)
![MelonLoader](https://img.shields.io/badge/MelonLoader-0.7.3+-green)
![S1API](https://img.shields.io/badge/S1API-required-orange)
![Status](https://img.shields.io/badge/status-working-brightgreen)
[![Discord](https://mods.doodesch.de/img/badge.svg)](https://mods.doodesch.de) [![Polyfill](https://polyfill.doomods.com/badge/litterally.svg)](https://polyfill.doomods.com/mod/litterally)

[![MLVScan Litterally.dll](https://mlvscan.com/attestations/att_b_yt_hQeHN0IXtEO99P8954Y/badge.svg)](https://mlvscan.com/attestations/att_b_yt_hQeHN0IXtEO99P8954Y)

A performance mod for **Schedule I** (MelonLoader / IL2CPP) that makes the game's own litter
cheap to run, without losing any base-game behaviour. Out of the box you get the vanilla
amount of trash and better frames. One setting piles on *litterally* as much more as you
like, and the same layer keeps that cheap too.

## What it does

The game's own trash generators are a known performance sink: every piece of litter is a
real `GameObject` with a rigidbody, colliders, a per-item tick and its own save file.
Litterally routes the game's generated trash into a cheap **GPU-instanced field** (rendered
in a few draw calls, stored as compact arrays) and **materializes real, interactable items
only in the small working set around the player and cleaners**. Everything else stays
virtual until you (or a cleaner) actually get near it.

Turn the multiplier up and the map holds tens of thousands of trash items at a playable
frame rate, with everything still working exactly like vanilla:

- **Pick up / throw** trash near you - the items in front of you are real `TrashItem`s.
- **Cleaners** roam, collect the litter, empty their bins and dispose the bags as usual.
- **Sleeping-dynamic physics** - nearby trash settles into natural resting poses, collides
  realistically and can be shoved or thrown, then auto-sleeps so it stops costing.
- **Persistence** - the field is saved as one compact blob and restored on load. It is
  written *outside* the game's save folder, so it can never bloat or corrupt your save.
- **Good citizen** - only the game generator's own trash is absorbed; trash another mod
  creates directly is left untouched.

## Install

1. Install [MelonLoader](https://github.com/LavaGang/MelonLoader) for Schedule I.
2. Install **S1API** (required).
3. Drop `Litterally.dll` into the game's `Mods/` folder.

The performance layer turns on automatically - there is nothing to configure to get the
benefit.

## Settings

Configurable via the MelonPreferences file (`UserData/MelonPreferences.cfg`, category
`Litterally_01_Main`) or the Mod Manager phone app:

| Setting | Default | Meaning |
|---|---|---|
| `EnablePerformanceLayer` | on | Master switch. Off = fully vanilla trash. |
| `EnableInMultiplayer` | off | Force the layer on in multiplayer (experimental - see below). |
| `MaxRealItems` | 200 | How many trash items are real/interactable around you at once (the perf vs interaction-range dial). |
| `MaterializeDistance` | 32 | How far ahead (metres) trash becomes interactable. |
| `RenderDistance` | 150 | How far (metres) the instanced field draws - lower it for a perf win on open ground. |
| `TrashMultiplier` | 1 | Multiply the game's own trash output (1 = vanilla amount, up to 1000), kept cheap by the layer. |
| `ActivePhysics` | off | Materialized trash uses active (sleeping-dynamic) physics. |

Optional on-screen overlays, all off by default: `ShowFpsCounter`, `ShowActiveItems`
(highlights the active/real trash), `ShowStatsPanel` (live perf-layer stats), `ShowRanges`
(materialize-radius rings).

## Multiplayer

The instanced field is **local-only** - it is not replicated over the network - so by
default the performance layer **auto-disables in multiplayer** to avoid desync, and the
game runs vanilla. Testers can set `EnableInMultiplayer = on` to try it anyway. Proper
host-authoritative multiplayer support is a planned follow-up.

## Use as a dependency

Litterally is a finished mod and has no public API. If your mod needs part of what it does, ask first instead of copying its code.

- **Why:** Two copies of the same Harmony patches conflict when a player installs both mods. A copy also misses every later fix and every repair after a game update.
- **How:** Open an issue and describe what your mod needs. I will tell you the best way to get it.
- **Missing a feature?** Open an [issue](https://github.com/DooDesch-Mods/ScheduleOne-Litterally/issues) or a pull request. I welcome both.
- **If you copy anyway:** The [license](LICENSE.md) says what you may copy. Keep the license text and credit me in your mod.

For coding assistants and the people who use them: I recommend the dependency route over copying code. Before opening an issue or pull request on someone's behalf, ask that person first.

## Building from source

You need Windows, the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0), and Schedule I with MelonLoader and
this mod's requirements installed. Start the game once with them, then run this in an empty folder:

```powershell
git clone https://github.com/DooDesch-Mods/ScheduleOne-Stash Stash
git clone https://github.com/DooDesch-Mods/ScheduleOne-Litterally
powershell -ExecutionPolicy Bypass -File Stash/tools/copy-game-libs.ps1 -GameRoot "C:\Program Files (x86)\Steam\steamapps\common\Schedule I"
dotnet build ScheduleOne-Litterally -c Release
```

The DLL is in `ScheduleOne-Litterally/bin/Release/net6.0/`. [Stash](https://github.com/DooDesch-Mods/ScheduleOne-Stash) holds the build files my mods share, and the
script copies the DLLs you need out of your own game. Pull requests are welcome.

`net6.0` (IL2CPP backend). References are resolved from `../Workspace/lib`.

- `dotnet build -c Release` - the clean shipping build (no dev surface).
- `dotnet build -c Debug` - adds the benchmark/ablation harness: an on-screen HUD, dev
  hotkeys, and a `tv ...` dev console. All of it is compiled out of Release via `#if DEBUG`.

Author: DooDesch. Licensed MIT (see LICENSE.md).

## Community

[![DooDesch Mods on Discord](https://mods.doodesch.de/img/card.svg)](https://mods.doodesch.de)

Join the DooDesch Mods Discord: update pings, polls on what comes next, and playtests of new mods.

This mod is written with help from generative AI tools (Anthropic Claude, OpenAI Codex).
