## Installation

1. Download `EpicDuels-0.2.0.jar` from the `release/` folder or build from source
2. Place it in your server's `plugins/` folder
3. Restart the server
4. (Optional) Add to `bukkit.yml` for true void lobby world:
   ```yaml
   worlds:
     world:
       generator: EpicDuels
   ```

## Commands

### Player Commands

| Command | Description | Permission |
|---|---|---|
| `/duel` or `/duel menu` | Open main GUI menu | — |
| `/duel challenge <player>` | Challenge a player (opens GUI flow) | `epicduels.duel` |
| `/duel accept [player]` | Accept a duel request | `epicduels.duel` |
| `/duel deny [player]` | Deny a duel request | `epicduels.duel` |
| `/duel cancel` | Cancel your outgoing request | `epicduels.duel` |
| `/duel stats [player]` | View duel stats | `epicduels.stats` |
| `/duel queue <kit>` | Join matchmaking queue for a kit | `epicduels.duel` |
| `/duel queue leave` | Leave the matchmaking queue | `epicduels.duel` |

### Admin Commands

| Command | Description | Permission |
|---|---|---|
| `/duel arena create <name>` | Create a new arena (void world) | `epicduels.admin` |
| `/duel arena setspawn1` | Set spawn point 1 (stand in arena world) | `epicduels.admin` |
| `/duel arena setspawn2` | Set spawn point 2 (stand in arena world) | `epicduels.admin` |
| `/duel arena save` | Save arena and mark as ready | `epicduels.admin` |
| `/duel arena delete <name>` | Delete an arena | `epicduels.admin` |
| `/duel arena list` | List all arenas with status | `epicduels.admin` |
| `/duel arena tp <name>` | Teleport to arena template world | `epicduels.admin` |
| `/duel arena seticon <name>` | Set arena icon (hold item in hand) | `epicduels.admin` |
| `/duel kit create <name>` | Save current inventory as a kit | `epicduels.admin` |
| `/duel kit delete <name>` | Delete a kit | `epicduels.admin` |
| `/duel kit list` | List all kits | `epicduels.admin` |
| `/duel kit edit <name>` | Edit kit in chest GUI | `epicduels.admin` |
| `/duel kit preview <name>` | Preview kit contents (read-only) | `epicduels.admin` |
| `/duel kit seticon <name>` | Set kit icon (hold item in hand) | `epicduels.admin` |
| `/duel setlobby` | Set lobby spawn point | `epicduels.admin` |

>[!TIP]
>`/d` works as shorthand for `/duel`

## Permissions

| Permission | Description | Default |
|---|---|---|
| `epicduels.admin` | All admin commands (arena, kit, setlobby, seticon) | OP |
| `epicduels.duel` | Challenge players, accept/deny duels, join queue | Everyone |
| `epicduels.stats` | View stats | Everyone |

## Quick Start Guide

1. **Set up lobby:** Stand where you want the lobby spawn and run `/duel setlobby`
2. **Create an arena:** `/duel arena create myarena` — you'll be teleported into a void world in creative mode
3. **Build your arena** and set spawn points: `/duel arena setspawn1` and `/duel arena setspawn2`
4. **Save the arena:** `/duel arena save` — teleports you back to lobby
5. **Create a kit:** Equip the gear you want, then `/duel kit create pvp`
6. **Set icons (optional):** Hold an item and run `/duel arena seticon myarena` or `/duel kit seticon pvp`
7. **Duel!** Open the menu with `/duel` — challenge a player, check your stats, or join the matchmaking queue

## More

[**Build from Source**](https://github.com/nuroso000/EpicDuels/wiki/Build-from-Souce) | [**License & Usage**](https://github.com/nuroso000/EpicDuels/wiki/License-&-Usage)