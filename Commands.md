# ⌨️ Commands

This page lists all commands available in EpicDuels.

> **Tip:** `/d` works as a shorthand alias for `/duel`.

---

## Player Commands

These commands are available to all players with the appropriate permissions.

| Command | Description | Permission |
|---------|-------------|------------|
| `/duel` or `/duel menu` | Open the main GUI menu | *(none required)* |
| `/duel challenge <player>` | Challenge a player — opens the GUI flow (pick kit, pick map) | `epicduels.duel` |
| `/duel accept [player]` | Accept an incoming duel request | `epicduels.duel` |
| `/duel deny [player]` | Deny an incoming duel request | `epicduels.duel` |
| `/duel cancel` | Cancel your outgoing duel request | `epicduels.duel` |
| `/duel stats [player]` | View your own or another player's duel stats | `epicduels.stats` |
| `/duel queue <kit>` | Join the matchmaking queue for a specific kit | `epicduels.duel` |
| `/duel queue leave` | Leave the matchmaking queue | `epicduels.duel` |

---

## Admin Commands

These commands are only available to players with the `epicduels.admin` permission (OP by default).

### Arena Commands

| Command | Description |
|---------|-------------|
| `/duel arena create <name>` | Create a new arena and enter the setup wizard (teleports to void world in creative mode) |
| `/duel arena setspawn1` | Set spawn point 1 for the arena you are currently in |
| `/duel arena setspawn2` | Set spawn point 2 for the arena you are currently in |
| `/duel arena save` | Save the arena and mark it as ready for duels |
| `/duel arena delete <name>` | Permanently delete an arena and its world |
| `/duel arena list` | List all arenas with their current status |
| `/duel arena tp <name>` | Teleport to an arena's template world |
| `/duel arena seticon <name>` | Set the display icon for an arena (hold the desired item in your hand) |

### Kit Commands

| Command | Description |
|---------|-------------|
| `/duel kit create <name>` | Save your current inventory as a new kit |
| `/duel kit delete <name>` | Delete an existing kit |
| `/duel kit list` | List all available kits |
| `/duel kit edit <name>` | Edit a kit's contents in a chest GUI |
| `/duel kit preview <name>` | Preview a kit's contents (read-only chest GUI) |
| `/duel kit seticon <name>` | Set the display icon for a kit (hold the desired item in your hand) |

### General Admin Commands

| Command | Description |
|---------|-------------|
| `/duel setlobby` | Set the lobby spawn point to your current location |

---

## Command Aliases

`/d` is registered as a shorthand alias for `/duel`. All subcommands work identically:

```
/d                     → /duel
/d challenge Steve     → /duel challenge Steve
/d queue pvp           → /duel queue pvp
```

---

## See Also

- [[Permissions]] — Full permission node reference
- [[Arena-Setup]] — Detailed arena setup guide
- [[Kit-System]] — Kit creation and management
- [[Duel-System]] — How challenges and duels work
- [[Queue-Matchmaking]] — Matchmaking queue details