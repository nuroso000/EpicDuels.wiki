# 📦 Installation

This page covers all steps required to install EpicDuels on your Paper server.

---

## Requirements

Before installing EpicDuels, make sure your server meets the following requirements:

| Requirement | Version |
|-------------|---------|
| Server Software | Paper 1.21.1 or newer |
| Java | Java 21 or newer |

> **Note:** EpicDuels is built for **Paper** only. Spigot and CraftBukkit are not supported and may not work correctly.

---

## Step 1 — Download the Plugin

Download the latest release JAR from the [Releases page](https://github.com/nuroso000/EpicDuels/releases).

The file is named `EpicDuels-*.jar` (e.g. `EpicDuels-0.2.1.jar`).

---

## Step 2 — Install the JAR

Place the downloaded JAR file into your server's `plugins/` directory:

```
your-server/
├── plugins/
│   └── EpicDuels-0.2.1.jar   ← place it here
├── server.jar
└── ...
```

---

## Step 3 — Start / Restart the Server

Start or restart your server. EpicDuels will automatically generate its configuration files on first launch:

```
plugins/
└── EpicDuels/
    ├── config.yml     ← Lobby spawn location
    ├── arenas.yml     ← Arena definitions
    ├── kits.yml       ← Kit inventories
    └── stats.yml      ← Player win/loss records
```

---

## Step 4 — Set the Lobby Spawn

Stand at the location where you want players to be teleported after a duel ends, then run:

```
/duel setlobby
```

This saves the lobby spawn to `config.yml`. Players will be returned here after every match.

---

## Step 5 (Optional) — Void Lobby World

If you want your lobby world itself to be a void world (no terrain), add the following to your `bukkit.yml`:

```yaml
worlds:
  world:
    generator: EpicDuels
```

This tells Bukkit to use EpicDuels' built-in void `ChunkGenerator` for your main world, resulting in a flat, empty world ideal for a lobby.

---

## Updating EpicDuels

To update to a newer version:

1. Stop your server.
2. Delete the old `EpicDuels-*.jar` from `plugins/`.
3. Place the new `EpicDuels-*.jar` into `plugins/`.
4. Start the server.

Your existing `arenas.yml`, `kits.yml`, `config.yml`, and `stats.yml` will be preserved automatically.

---

## Uninstalling

To remove EpicDuels:

1. Stop your server.
2. Delete `EpicDuels-*.jar` from `plugins/`.
3. Optionally delete the `plugins/EpicDuels/` folder (this removes all data).
4. Start the server.

---

## Next Steps

- [[Arena-Setup]] — Create your first arena
- [[Kit-System]] — Set up kits for dueling
- [[Commands]] — Full command reference