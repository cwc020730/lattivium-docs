# From an empty inventory to a stone pad

Use a safe test world in Peaceful difficulty. The Bot will walk to a chest, take supplies and build a 3×3 stone pad. Leave its inventory empty.

## Install the server mods

| Download | File in the server’s `mods/` folder |
| --- | --- |
| [Lattivium 1.1.0-alpha.3](https://github.com/cwc020730/Lattivium/releases/tag/v1.1.0-alpha.3) | `lattivium-1.1.0-alpha.3.jar` |
| [Atlas 0.1.23](https://github.com/cwc020730/LattiviumAtlas/releases/tag/v0.1.23) | `lattivium-atlas-0.1.23.jar` |

Both repositories require read access. Remove older copies. Use the runtime JARs, not source archives.

**Upgrading from alpha.2 or earlier?** Stop the server and remove the old main JAR. Keep Atlas 0.1.23. Fabric now loads the mod as `lattivium`. To keep existing settings, rename the old main configuration to `config/lattivium.json` before starting the new version. Otherwise the server creates a new file with default settings.

Use Minecraft 1.21.11, Java 21+ and Fabric Loader 0.19.3 or later. Install Fabric API and Carpet 1.4.194 or later for this game version. The tested combination includes Fabric API 0.141.4+1.21.11, Carpet 1.4.194 and Servux 0.9.9. Install Servux for precise placement of directional states.

Restart the server. Run commands as an authorized operator. Omit the leading slash in the server console.

## 1 · Index a chest

Place an accessible, unprotected chest near flat ground without hoppers. Stock 32 stone, two stacks of apples, an iron pickaxe and an iron shovel. Keep the chunk loaded.

```text
/lattiviumatlas status
```

The database may still be starting. Periodic scanning begins after 6,000 loaded ticks (about five minutes at normal speed). Look for an increasing `scan.completedChunks` and check `scan.failed`. These are scan counts, not a list of chest contents.

## 2 · Spawn and control a Bot

Stand near the chest outside the build site. From the console use `player Worker spawn at 0 -60 0` with safe spawn coordinates instead. Skip the first line for an existing Bot and substitute its name.

```text
/player Worker spawn
/gamemode survival Worker
/ltv Worker inventory
/ltv Worker enqueue DelayTask 200
/ltv Worker pause
/ltv Worker status
/ltv Worker resume
/ltv Worker cancel
```

Pause within ten seconds and look for `PAUSED`. Resume and cancel the wait, then check that the queue is idle. In particular, check survival mode after spawning from the console.

## 3 · Build nine blocks

<a href="/lattivium-docs/pad.litematic" download="pad.litematic">Download pad.litematic</a> to the current world’s `schematics/` folder, for example `world/schematics/pad.litematic`. Do not use the similarly named Servux folder at the server root.

Replace `6 -60 0` with the absolute coordinates of the first stone block. The pad extends three blocks along positive X and Z, including the origin. Check that all nine cells are air over solid ground.

```text
/ltv Worker enqueue BuildSchematicFlow pad.litematic 6 -60 0
/ltv Worker status
```

`Accepted` confirms submission. Query again while the Bot works. During collection, look for `phase=SUPPLY`. On success, expect `last=BuildSchematicFlow:SUCCEEDED`, nine stone blocks and 23 of the original 32 stone remaining in the chest.

**Asked for thousands of rockets?** New installs default to `"fireworkSupplyMode": "AUTO"`. A manually renamed configuration may still specify `FIXED`. For a nearby build, stop the server and select `AUTO` in `config/lattivium.json`.

Next: [Build on a slope and switch supply](../construction/schematic) · [Queue controls](../reference/task-control) · [Troubleshooting](./recovery)
