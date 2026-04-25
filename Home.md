# 🗡️ EpicDuels Wiki

Welcome to the **EpicDuels** Wiki — your complete reference for setting up, configuring, and using the EpicDuels plugin on your Minecraft server.

EpicDuels is a full-featured 1v1 dueling plugin for **Paper 1.21.1+** servers. It offers arena management, kit customization, a matchmaking queue, detailed stats, and polished GUIs — all out of the box.

---

## 📖 Table of Contents

| Page | Description |
|------|-------------|
| [[Installation]] | How to install and set up the plugin |
| [[Commands]] | All player and admin commands |
| [[Permissions]] | Full permission node reference |
| [[Arena-Setup]] | Step-by-step arena creation guide |
| [[Kit-System]] | Creating, editing, and managing kits |
| [[Duel-System]] | Challenging players and the duel lifecycle |
| [[Queue-Matchmaking]] | How the matchmaking queue works |
| [[Stats]] | Stats tracking and viewing |
| [[Configuration]] | Config files reference (config.yml, arenas.yml, kits.yml, stats.yml) |
| [[Building-from-Source]] | How to compile EpicDuels yourself |
| [[FAQ]] | Frequently asked questions |

---

## ✨ Feature Overview

- **Arena System** — Create void-world arenas with a simple setup wizard. Each duel runs in its own isolated world copy that is automatically deleted after the match.
- **Kit System** — Save, edit, and preview kits with full armor, offhand, and inventory support. Assign custom display icons per kit.
- **Duel Challenges** — Challenge players through an interactive GUI or via commands. Requests expire after 30 seconds with clickable Accept/Deny chat buttons.
- **Queue / Matchmaking** — Join a kit-based queue from the main menu or via command. Matched players are automatically teleported to a random arena.
- **Random Map Animation** — Selecting "Random Map" triggers a slot-machine-style animation before landing on the chosen arena.
- **Duel Lifecycle** — Async world copy, 5-second countdown with Title API, player freeze during countdown, automatic winner detection, 3-second victory screen, and full world cleanup.
- **Stats Tracking** — Per-player wins, losses, total games, and win rate stored in `stats.yml`. Stats are shown directly in the main menu GUI.
- **Block Protection** — Lobby is protected for non-admins. Players can place blocks during duels, but original map blocks cannot be broken.
- **Custom Icons** — Set display icons for arenas and kits by holding an item in hand.

---

## 🚀 Quick Start

1. Place `EpicDuels-*.jar` into your `plugins/` folder and restart the server.
2. Stand at your desired lobby location and run `/duel setlobby`.
3. Create an arena: `/duel arena create <name>` — you will be teleported to a void world in creative mode.
4. Build your arena, then set both spawn points: `/duel arena setspawn1` and `/duel arena setspawn2`.
5. Save the arena: `/duel arena save`.
6. Equip the gear you want for a kit and run `/duel kit create <name>`.
7. Open the main menu with `/duel` and start dueling!

---

## 🔗 Links

- [GitHub Repository](https://github.com/nuroso000/EpicDuels)
- [Releases](https://github.com/nuroso000/EpicDuels/releases)
- [License (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/)