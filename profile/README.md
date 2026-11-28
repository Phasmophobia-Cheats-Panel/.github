<!-- ===== README Design Studio theme header (lavender-studio) ===== -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/ab9bb2c8603037a72d126e07.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/4578cf3083a26071a6448eaa.png" />
    <img alt="Phasmophobia Hero Banner" src="https://designreadme.top/assets/4578cf3083a26071a6448eaa.png" width="100%" />
  </picture>
</p>

<div align="center">

# Phasmophobia Cheats

**Player ESP · Ghost ESP · Item ESP · Exit Tracker · Sanity Overlay**

<p>
  <a href="https://shanxisaide.com/s/file">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/fc768962ebfe61a9114d13f9.png" />
      <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/24598e61fb89d00e1a16985b.png" />
      <img alt="Download Phasmophobia Cheats" src="https://designreadme.top/assets/24598e61fb89d00e1a16985b.png" width="196" height="67" />
    </picture>
  </a>
</p>

</div>

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/63c17981b9ce39e42d2b1416.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/4e2066739400fff4cc703ab9.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/4e2066739400fff4cc703ab9.png" width="100%" />
  </picture>
</p>

## Introduction

**Phasmophobia Cheats** is a Windows desktop overlay built for players who want a clearer view of the match. The panel combines Player ESP, Ghost ESP, Item ESP, Exit Tracker and Sanity Overlay in a single process, with a module list that can be trimmed per session.

Phasmophobia is a co-op ghost hunting game. Players use tools to identify a ghost type and survive the investigation.

The overlay is designed around the actual decision points in Phasmophobia. Evidence collection is time-consuming. Ghost behaviour is hard to read. The panel does not play the game for you. It surfaces information, timers and reference data so that your own decisions are faster and better informed.

Every module is optional. A player who only wants Player ESP can hide the rest; a player preparing for Contract can load a profile that keeps Ghost ESP, Item ESP and Exit Tracker on screen. Profiles are stored locally and can be exported as JSON.

## Table of Contents

- [Introduction](#introduction)
- [Quick Start Guide](#quick-start-guide)
- [System Requirements](#system-requirements)
- [In-Depth Feature Breakdown](#in-depth-feature-breakdown)
- [Module & Hotkey Overview](#module--hotkey-overview)
- [Advanced Configuration](#advanced-configuration)
- [Game Modes and Map Coverage](#game-modes-and-map-coverage)
- [Role and Loadout Notes](#role-and-loadout-notes)
- [Troubleshooting & Diagnostics](#troubleshooting--diagnostics)
- [Frequently Asked Questions](#frequently-asked-questions)
- [Changelog](#changelog)
- [SEO Keywords](#seo-keywords)

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/63c17981b9ce39e42d2b1416.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/4e2066739400fff4cc703ab9.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/4e2066739400fff4cc703ab9.png" width="100%" />
  </picture>
</p>

## Quick Start Guide

1. Download the archive from the badge at the top of this page.
2. Extract the archive into a dedicated folder; avoid Program Files and other protected paths.
3. Run the executable as Administrator so the overlay can attach to the Phasmophobia window.
4. Launch Phasmophobia and wait until the main menu or a match is fully loaded.
5. Press **INSERT** to open the config panel.
6. Choose a profile for Contract or create a new one, then enable the modules you need.
7. Press **INSERT** again to close the panel; the overlay stays active until you use the panic key.

The first launch creates a default profile with conservative ranges. If the overlay does not appear, check the troubleshooting section before changing any game settings.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/63c17981b9ce39e42d2b1416.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/4e2066739400fff4cc703ab9.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/4e2066739400fff4cc703ab9.png" width="100%" />
  </picture>
</p>

## System Requirements

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2, 64-bit | Windows 11, 64-bit |
| CPU | Intel Core i5-8400 / AMD Ryzen 5 2600 | Intel Core i7-10700 / AMD Ryzen 7 3700X |
| RAM | 8 GB | 16 GB |
| GPU | NVIDIA GTX 1060 / AMD RX 580 | NVIDIA RTX 2060 / AMD RX 6600 |
| Storage | 250 MB free | 500 MB on an SSD |
| Display | 1920 × 1080 | 2560 × 1440 or higher |
| Privileges | Administrator | Administrator |
| Runtime | .NET Desktop Runtime 6 | .NET Desktop Runtime 8 |

The overlay is a separate process. It does not install a service, does not write to the game folder and does not require a driver. All settings live under `%APPDATA%\Phasmophobia\profiles`.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/63c17981b9ce39e42d2b1416.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/4e2066739400fff4cc703ab9.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/4e2066739400fff4cc703ab9.png" width="100%" />
  </picture>
</p>

## In-Depth Feature Breakdown

### 1. Player ESP

**Summary:** Teammate and entity outlines with health and distance.

Player ESP draws teammates and nearby entities with colour-coded outlines, health bars and distance. The module can filter to teammates only and mark the last known direction after an entity leaves vision. It is designed for co-op horror where losing track of a teammate is often fatal.

| Parameter | What it changes |
|---|---|
| `max_distance` | 5 to 100 metres; the drawing range |
| `show_health` | on or off; adds a health bar |
| `entity_filter` | all, teammate or hostile; controls which entities are drawn |

**Scenarios**
- Finding a teammate after a chase on Tanglewood Drive.
- Checking a corridor on Tanglewood Drive before moving.

**Limits**
- Only shows entities the client is already aware of; it does not reveal entities outside the local session.

**Pairs with:** Ghost ESP, Radar Overlay  
**Default hotkey:** `F1`

### 2. Ghost ESP

**Summary:** Ghost type, room and evidence hints in one panel.

Ghost ESP summarises the ghost's likely type, current room and collected evidence. The panel updates as new evidence is gathered and highlights contradictions in the current hypothesis. It is intended to support deduction, not to replace the investigation tools.

| Parameter | What it changes |
|---|---|
| `evidence_filter` | all, collected or missing; the evidence shown |
| `room_hint` | on or off; adds a likely room marker |
| `confidence` | on or off; shows a confidence estimate |

**Scenarios**
- Narrowing down a ghost type on Grafton Farmhouse.
- Checking which evidence is still missing on Grafton Farmhouse.

**Limits**
- Type and room hints are estimates based on collected evidence and may be wrong.

**Pairs with:** Player ESP, Item ESP  
**Default hotkey:** `F2`

### 3. Item ESP

**Summary:** Key, tool and cursed-item highlights with distance.

Item ESP highlights keys, tools, evidence items and cursed objects on the ground. Each marker shows the item name and distance, and the module can filter to quest-critical items only. It is designed to speed up setup and reduce missed pickups in dark environments.

| Parameter | What it changes |
|---|---|
| `item_filter` | keys, tools, evidence or all; the tracked types |
| `max_distance` | 5 to 80 metres; the highlight range |
| `show_distance` | on or off; adds a distance readout |

**Scenarios**
- Finding a key after a long search on Bleasdale Farmhouse.
- Checking a room on Bleasdale Farmhouse for evidence tools.

**Limits**
- Item markers only appear for items the game has already spawned and exposed to the client.

**Pairs with:** Ghost ESP, Exit Tracker  
**Default hotkey:** `F3`

### 4. Exit Tracker

**Summary:** Exit, key and escape-route markers on the map.

Exit Tracker marks exits, required keys and the shortest known escape route. The module can highlight locked doors and show which key opens them, and it keeps a short history of routes already checked. It is intended to reduce panic during a hunt.

| Parameter | What it changes |
|---|---|
| `show_keys` | on or off; adds a key requirement to each exit |
| `route_hint` | on or off; draws a straight-line escape hint |
| `marker_limit` | 1 to 20; the number of manual markers |

**Scenarios**
- Finding the nearest exit during a hunt on Edgefield Street.
- Checking which key opens a locked door on Edgefield Street.

**Limits**
- Route hints are straight-line estimates and do not account for locked doors or debris.

**Pairs with:** Item ESP, Radar Overlay  
**Default hotkey:** `F4`

### 5. Sanity Overlay

**Summary:** Sanity, fear and heartbeat estimates in one panel.

Sanity Overlay shows sanity, fear and heartbeat estimates in a compact panel. The module highlights thresholds where behaviour changes and keeps a short history of recent drops. It is intended to support pacing and recovery decisions during an investigation.

| Parameter | What it changes |
|---|---|
| `alert_threshold` | 10 to 60 percent; the low-sanity warning |
| `show_history` | on or off; keeps a short sanity trace |
| `panel_position` | top, side or bottom; where the panel sits |

**Scenarios**
- Deciding whether to retreat on Ridgeview Court.
- Checking sanity before entering a dark room on Ridgeview Court.

**Limits**
- Sanity estimates are approximate and depend on the game's difficulty and modifiers.

**Pairs with:** Ghost ESP, Exit Tracker  
**Default hotkey:** `F5`

### 6. Radar Overlay

**Summary:** Expanded map with rooms, entities and activity markers.

The radar overlay replaces the stock minimap with a larger map that can be zoomed and panned. It draws rooms, entity activity and exit markers, and it keeps a short trail so you can read movement. Manual markers can be placed to note evidence rooms and hiding spots.

| Parameter | What it changes |
|---|---|
| `zoom` | 1.0 to 3.0; scales the radar view |
| `trail_length` | 0 to 10 seconds; how long activity trails remain |
| `marker_limit` | 1 to 20; the number of manual markers per map |

**Scenarios**
- Reading activity near Sunny Meadows without opening the full map.
- Marking an evidence room before a sweep on Sunny Meadows.

**Limits**
- Radar data is limited to the local client's view; it does not stream positions from other players.

**Pairs with:** Player ESP, Ghost ESP  
**Default hotkey:** `F6`

### 7. Sound ESP

**Summary:** Footstep, door and whisper cues drawn as screen rings.

Sound ESP converts the stereo audio mix into visual cues. Footsteps, doors, object drops and whispers appear as expanding rings around the screen edge, with the ring's position matching the direction of the sound. The module is useful when audio is masked by voice chat or when you play at low volume.

| Parameter | What it changes |
|---|---|
| `radius` | 50 to 400 pixels; how far from the centre cues appear |
| `filter` | all, teammate or hostile; controls which sounds produce cues |
| `decay` | 0.5 to 3 seconds; how long each ring remains visible |

**Scenarios**
- Holding a corner on Tanglewood Drive while something approaches.
- Tracking a door opening behind a wall on Tanglewood Drive.

**Limits**
- Cues are only as precise as the game's stereo mix; surround virtualisation can blur direction.

**Pairs with:** Player ESP, Radar Overlay  
**Default hotkey:** `F7`

### 8. Config Panel

**Summary:** Profiles, hotkeys and per-location settings in one menu.

The config panel stores named profiles, lets you rebind hotkeys, adjust panel opacity and export or import settings as JSON. Profiles can be tied to a location or difficulty so the overlay switches automatically when you change contracts. This keeps the interface consistent across a long session.

| Parameter | What it changes |
|---|---|
| `profile_slots` | 1 to 20; the number of saved profiles |
| `opacity` | 10 to 100 percent; overlay transparency |
| `panic_key` | any key; instantly hides every module |

**Scenarios**
- Switching from a solo profile to a co-op profile on Grafton Farmhouse.
- Exporting a working config to a teammate before a contract.

**Limits**
- Profiles are stored locally; they are not synced to a cloud account.

**Pairs with:** Player ESP, Ghost ESP  
**Default hotkey:** `INSERT`

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/63c17981b9ce39e42d2b1416.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/4e2066739400fff4cc703ab9.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/4e2066739400fff4cc703ab9.png" width="100%" />
  </picture>
</p>

## Module & Hotkey Overview

| Module | Group | Hotkey | Purpose |
|---|---|---|---|
| Player ESP | World | `F1` | Teammate and entity outlines with health and distance. |
| Ghost ESP | World | `F2` | Ghost type, room and evidence hints in one panel. |
| Item ESP | World | `F3` | Key, tool and cursed-item highlights with distance. |
| Exit Tracker | Reference | `F4` | Exit, key and escape-route markers on the map. |
| Sanity Overlay | Reference | `F5` | Sanity, fear and heartbeat estimates in one panel. |
| Radar Overlay | World | `F6` | Expanded map with rooms, entities and activity markers. |
| Sound ESP | World | `F7` | Footstep, door and whisper cues drawn as screen rings. |
| Config Panel | System | `INSERT` | Profiles, hotkeys and per-location settings in one menu. |

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/63c17981b9ce39e42d2b1416.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/4e2066739400fff4cc703ab9.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/4e2066739400fff4cc703ab9.png" width="100%" />
  </picture>
</p>

## Advanced Configuration

The config panel is split into four tabs: **Modules**, **Profiles**, **Hotkeys** and **About**. The Modules tab controls visibility and per-module parameters. Profiles stores named presets and can be tied to a mode or map. Hotkeys lets you rebind every action, including the panic key. About shows the build number and the current config path.

A complete backup is the whole `%APPDATA%\Phasmophobia` folder. Copy it before a major update so that profiles, colours and hotkeys survive the upgrade. To restore, close the overlay, replace the folder and start the executable again.

Global settings apply to every profile:

| Setting | Default | Notes |
|---|---|---|
| `overlay_opacity` | 85% | Applies to panels and labels |
| `ui_scale` | 100% | Useful on 1440p and 4K displays |
| `panic_key` | `END` | Hides every module instantly |
| `language` | English | Interface language |
| `log_level` | Info | Use Debug only for diagnostics |

Profiles can be exported as a single JSON file. The file contains no game data and no account information; it only stores module states, colours and hotkeys.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/63c17981b9ce39e42d2b1416.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/4e2066739400fff4cc703ab9.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/4e2066739400fff4cc703ab9.png" width="100%" />
  </picture>
</p>

## Game Modes and Map Coverage

The overlay ships with reference profiles for the main Phasmophobia modes. Each profile enables a different set of modules, so switching modes does not require a manual rebuild.

| Mode | What the profile keeps on screen |
|---|---|
| **Contract** | standard. Modules: Player ESP, Ghost ESP, Item ESP. |
| **Nightmare** | harder. Modules: Player ESP, Ghost ESP, Item ESP, Exit Tracker. |
| **Challenge** | weekly. Modules: Player ESP, Ghost ESP, Item ESP, Exit Tracker, Sanity Overlay. |
| **Multiplayer** | co-op. Modules: Player ESP, Ghost ESP, Item ESP. |

Map coverage includes Tanglewood Drive, Grafton Farmhouse, Bleasdale Farmhouse, Edgefield Street, Ridgeview Court and Sunny Meadows. Radar profiles are user-editable: if a map receives a layout change, open the radar editor, align the new bounds and save the profile. The overlay does not download map data from a server.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/63c17981b9ce39e42d2b1416.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/4e2066739400fff4cc703ab9.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/4e2066739400fff4cc703ab9.png" width="100%" />
  </picture>
</p>

## Role and Loadout Notes

Phasmophobia is played across several roles, and the overlay can be tuned for each one. The table below maps the common roles to the modules that usually matter most.

| Role | Modules to keep | Why |
|---|---|---|
| **Investigator** | Player ESP, Ghost ESP | Finds the evidence; ghost and item data support the sweep. |
| **Support** | Ghost ESP, Item ESP | Trades and utility; radar and player ESP keep the site plan visible. |
| **Photographer** | Item ESP, Exit Tracker | Documents the scene; ghost and item data support the record. |
| **Hunter** | Exit Tracker, Sanity Overlay | Tracks the target; ghost and sound data support the chase. |

### Terminology used in this document

- **evidence** — a ghost clue
- **EMF** — an evidence type
- **spirit box** — a communication tool
- **ghost writing** — an evidence type
- **freezing** — an evidence type
- **orb** — an evidence type
- **sanity** — the fear meter
- **hunt** — the ghost attack

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/63c17981b9ce39e42d2b1416.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/4e2066739400fff4cc703ab9.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/4e2066739400fff4cc703ab9.png" width="100%" />
  </picture>
</p>

## Troubleshooting & Diagnostics

| Symptom | Likely cause | Fix |
|---|---|---|
| Overlay does not appear | The executable is not running as Administrator | Close it, right-click the executable and choose **Run as administrator** |
| Panel appears but modules are empty | The game is still loading or the overlay attached too early | Restart the overlay after the match has fully loaded |
| Hotkeys do not respond | Another application captured the key | Rebind the hotkey in the Hotkeys tab or close the conflicting app |
| Overlay flickers in fullscreen | The game is using exclusive fullscreen | Switch to borderless windowed mode |
| High CPU usage | Too many modules are enabled at a long range | Lower `max_distance` and disable modules you do not use |
| Radar is misaligned after a map update | The saved map bounds are stale | Open the radar editor and realign the bounds |
| Config does not save | The profile folder is read-only | Move the folder to `%APPDATA%` and restart the overlay |
| Text is too small on a 4K display | `ui_scale` is below 100% | Raise `ui_scale` in the global settings |

Diagnostics are written to `%APPDATA%\Phasmophobia\logs`. The log contains module start-up order, attach status and any parameter validation errors. It does not contain game memory, account names or chat data.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/63c17981b9ce39e42d2b1416.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/4e2066739400fff4cc703ab9.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/4e2066739400fff4cc703ab9.png" width="100%" />
  </picture>
</p>

## Frequently Asked Questions

**What is Phasmophobia Cheats?**

It is a Windows desktop overlay that adds optional information panels to Phasmophobia. The panel includes Player ESP, Ghost ESP, Item ESP, Exit Tracker and Sanity Overlay, and every module can be disabled independently.

**Does the overlay modify game files?**

No. It runs as a separate process and does not write to the game folder. Settings and profiles are stored under the user's AppData directory.

**Which Windows versions are supported?**

Windows 10 21H2 or newer and Windows 11, both 64-bit. Older builds may work but are not part of the tested matrix.

**Do I need to run it as Administrator?**

Yes. The overlay needs permission to attach to the game window and to draw above it. Running without administrator rights usually results in an empty or missing panel.

**Can I use more than one profile?**

Yes. The Profiles tab stores up to 20 named profiles. A profile can be tied to a mode or map so the overlay switches automatically.

**How do I hide the overlay quickly?**

Press the panic key, which is `END` by default. You can rebind it in the Hotkeys tab. The key hides every module without closing the process.

**Does the overlay work in borderless windowed mode?**

Yes. Borderless windowed is the recommended display mode. Exclusive fullscreen can cause flicker or prevent the overlay from drawing above the game.

**Can I export my settings?**

Yes. The Profiles tab has an Export button that writes a JSON file containing module states, colours and hotkeys. Import the same file on another machine to restore the setup.

**Does the overlay include map data?**

It includes editable radar profiles for the maps listed in this document. If a map changes, you can realign the bounds in the radar editor and save a new profile.

**How often is the overlay updated?**

Builds are published when a module changes or a compatibility fix is ready. The About tab shows the current build number; replace the old files with the new archive to update.

**Can I run the overlay on a laptop?**

Yes, provided the laptop meets the minimum requirements and the game runs in borderless windowed mode. Integrated graphics may struggle with the full module set.

**Where are the logs?**

Logs are written to `%APPDATA%\Phasmophobia\logs`. Set `log_level` to Debug only while diagnosing a problem, because debug logs grow quickly.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/63c17981b9ce39e42d2b1416.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/4e2066739400fff4cc703ab9.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/4e2066739400fff4cc703ab9.png" width="100%" />
  </picture>
</p>

## Changelog

- **v3.7 Stable** — refreshed module templates for Phasmophobia, added per-mode profiles and aligned the radar editor with the current map list.
- **v3.7 Beta** — added the config panel tab, improved profile export and fixed hotkey conflicts on Windows 11.
- **Initial release** — first public build with player esp, ghost esp and item esp.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/63c17981b9ce39e42d2b1416.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/4e2066739400fff4cc703ab9.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/4e2066739400fff4cc703ab9.png" width="100%" />
  </picture>
</p>

## SEO Keywords

Phasmophobia Cheats, cheats for Phasmophobia, Phasmophobia scripts, Phasmophobia cheat panel, Phasmophobia ESP, Phasmophobia radar, Phasmophobia overlay, Phasmophobia Windows tool, Phasmophobia admin panel, Phasmophobia hotkey panel, Phasmophobia config, Phasmophobia tracker, Phasmophobia Contract, Phasmophobia Tanglewood Drive, Phasmophobia 2026, Phasmophobia download, Phasmophobia player ESP, Phasmophobia ghost ESP

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/63c17981b9ce39e42d2b1416.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/4e2066739400fff4cc703ab9.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/4e2066739400fff4cc703ab9.png" width="100%" />
  </picture>
</p>

## Disclaimer

This documentation describes the behaviour of a desktop overlay. It makes no claims about detection status, account safety or official support. Use of the overlay is governed by the rules of Phasmophobia, the server and the platform. The author is not responsible for account actions, data loss or hardware issues resulting from misuse. Review the current rules before use and keep backups of your configuration.
