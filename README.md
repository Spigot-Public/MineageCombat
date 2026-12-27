# MineageCombat

MineageCombat tags both players in a PvP fight. A player who disconnects during combat dies once and automatically respawns on rejoining. The server’s normal inventory and XP rules still apply.

**Version 1.0.0** · **DebuffPvP** · Minecraft 1.8.8 · Java 8

[Download MineageCombat 1.0.0.jar](https://github.com/Spigot-Public/MineageCombat/releases/download/v1.0.0/MineageCombat.1.0.0.jar) · [Release notes](https://github.com/Spigot-Public/MineageCombat/releases/latest) · [Default config.yml](config.yml)

## Supports

- Spigot 1.8.8, with gameplay tests on PaperSpigot and WineSpigot 1.8.8.
- No required plugins. The combat API and the optional PlaceholderAPI expansion are included in the plugin JAR.
- Optional support for WorldGuard, Factions, FactionsUUID, compatible SaberFactions builds, Towny, EssentialsX, EssentialsXSpawn and PlaceholderAPI.

## Features

- **Individual combat timers.** Each qualifying hit starts or refreshes a separate timer for each eligible player. A refresh does not repeat the entry message. If a player dies, the surviving player's timer keeps running.
- **PvP detection.** Player melee hits, projectiles, harmful splash potions and fishing rod hooks can start combat. A valid fishing hook counts even when it deals no damage. Cancelled hits, ordinary zero-damage attacks, mob damage, self-hits and beneficial potions do not start combat.
- **Combat logging.** A quit or completed kick during combat triggers one death. Cancelled kicks and orderly server shutdowns do not trigger a penalty. The plugin respects `keepInventory` and spawns no NPC.
- **Automatic respawn after combat logout.** A returning player respawns once at the server's configured destination, even across a server restart. No click is needed. Ordinary deaths follow the server's existing respawn rules.
- **Force field.** Tagged players see a wall of cyan wool along nearby no-PvP boundaries. Each player sees their own wall. It disappears when they leave the area or their timer expires.
- **Movement restrictions.** Combat blocks teleports and portals, including pending spawn teleports. Even when pearls are enabled, tagged players cannot pearl into an area where WorldGuard or Factions denies PvP. Entering a protected area on foot does not clear a tag.
- **Flight protection.** If combat forces a flying player to land, that descent is protected even if the timer expires before landing. Later falls follow normal server rules.
- **Configurable messages.** Customize chat colors, mute individual messages and display a weapon's name and lore in the kill announcement. The plugin remembers the bow used at launch even if the shooter switches items.
- **Operator bypass.** Operators bypass combat tags, restrictions and penalties. Creative and spectator players do not receive new tags. A regular opponent can still be tagged.

## Installation

1. Stop the server. If CombatTagPlus is installed, move its JAR outside `plugins/`. MineageCombat disables itself when CombatTagPlus is active to prevent duplicate logout penalties.
2. Download [MineageCombat 1.0.0.jar](https://github.com/Spigot-Public/MineageCombat/releases/download/v1.0.0/MineageCombat.1.0.0.jar) and put it in `plugins/`. GitHub saves it as `MineageCombat.1.0.0.jar`. Keep only one copy of MineageCombat in that folder.
3. Start the server. On first load the plugin creates `plugins/MineageCombat/config.yml`. Existing files are preserved.
4. To test tagging, use two non-operator players in Survival in a world where PvP is allowed.

**Upgrading from an older build** — Stop the server and move the previous JAR, including any copy named `MineageCombat.jar`, out of `plugins/`. Install the new JAR and restart. Keep the `plugins/MineageCombat/` folder. The force field and respawn fixes require no config changes.

### Returning after a combat logout

MineageCombat uses the server's normal respawn process, so EssentialsSpawn can choose the destination, including a spawn in another world. Rejoining does not repeat the death penalty, drop items again or award extra XP. Hardcore servers retain their own death rules.

Each confirmed combat logout death creates an empty `<uuid>.pending` file under `plugins/MineageCombat/pending-respawns/`. It survives a restart and clears when the player returns alive. A player who was already dead on an older build may need to click **Respawn** once because that build saved no pending record.

## Commands and permissions

| Command | Permission | Description |
| --- | --- | --- |
| `/mineagecombat reload` | `mineage.admin` | Validates and reloads settings and messages while preserving active combat timers. |

Operators and the console can always reload. Granting `mineage.admin` to a non-operator gives reload access without a combat bypass. The command filter still applies while that player is tagged.

If a reload fails, the previous settings stay active. Check the console for the affected key or line. A malformed config at startup disables the plugin until the file is corrected and the server is restarted.

## Configuration

Edit [config.yml](config.yml) in the MineageCombat plugin folder. The settings below are the defaults for a fresh installation.

| Setting | Default | Effect |
| --- | --- | --- |
| `Tag-Duration.Delay` | `60` | Combat duration in elapsed seconds. A change applies on the next qualifying hit. |
| `Force-Field.Enabled` | `true` | Shows the wall to tagged players near a no-PvP boundary. |
| `Force-Field.Radius` | `10` | Distance in blocks to check in each horizontal direction. Accepts whole numbers from 1 to 32. |
| `Force-Field.Material` | `CYAN_WOOL` | Block shown over air and supported plants on the protected side of the boundary. |
| `Player-Effect.Enabled` | `true` | Plays flames and an explosion sound once on a penalized logout, with no block damage. |
| `Container-Access.Enabled` | `true` | Allows containers and crafting. Set to `false` to close open containers and block access during combat. |
| `Enderpearl-Use.Enabled` | `true` | Allows pearls during combat subject to the destination check below. Set to `false` to block throws and landings. Pearl use never resets the timer. |
| `Flying.Enabled` | `true` | **True disables flight during combat.** Set to `false` to leave flight unchanged. |
| `Blacklisted-Worlds` | `Test` | Prevents new tags in the listed worlds. World names are case sensitive. |
| `Blacklisted-commands` | `*` | Blocks all commands while tagged, subject to the whitelist. |
| `Whitelisted-Commands` | 13 commands | Allows listed commands and their registered aliases through the filter. Each command still checks its own permissions. |

### Container access

With `Container-Access.Enabled` set to `true` (the default), tagged players can open containers wherever the server allows it. Factions and WorldGuard still enforce their own permissions and messages.

Set it to `false` to block container access throughout combat, even when SafeZone permits it. A blocked attempt sends `messages.Containers` once. Set the message to `""` to keep the denial silent. Starting combat or reloading with access disabled closes any open container.

This includes chests, ender chests, crafting tables, anvils, furnaces, brewing stands, enchanting tables, hoppers, droppers, dispensers, beacons, jukeboxes, storage minecarts, horse inventories, villager trading and Bukkit inventory menus. Players can still organize their own items and retrieve ingredients from their personal crafting grid. Normal access returns when the tag expires.

### Force field

New installations have the force field enabled. If you already have a config without this section, the wall stays off until you add these lines at the top level and run `/mineagecombat reload`.

```yaml
Force-Field:
  Enabled: true
  Radius: 10
  Material: 'CYAN_WOOL'
```

At radius 10, MineageCombat checks 10 blocks in each horizontal direction at the player's feet. The wall extends from 10 blocks below the player to 9 above. It follows the player and checks for changes to region rules every 40 ticks.

The wall covers air, grass, ferns, flowers, dead bushes, all six sapling types, small red and brown mushrooms, and sugar cane. It covers both halves of tall grass, large ferns and tall flowers. Solid blocks, liquids, crops, cacti, vines, lily pads, cobwebs, leaves and flower pots stay visible. Plants in front of the wall also stay visible.

Clicking the wall cannot break a covered plant or place a block against it. When the wall disappears, the player sees the current terrain, including any changes made during combat.

The wall uses client-side blocks. A normal client treats wool as solid. MineageCombat does not teleport players back if they cross the wall. Disabling the display leaves the pearl restrictions in place.

Use a 1.8.8 block name or a colored variant such as `RED_STAINED_GLASS`. Wool, stained glass, stained glass panes, stained clay and carpet accept colors without a separate data value.

### Ender pearl use

```yaml
Enderpearl-Use:
  Enabled: true
```

With pearl use enabled, MineageCombat checks the player's combat tag and the destination when the pearl lands, even if the player threw it before being tagged. If WorldGuard or Factions denies PvP there, the player stays in place and takes no pearl damage. The throw has already used one pearl. A build restriction alone does not trigger this check. Other plugins can still block travel under their own rules.

A blocked landing in a WorldGuard or Factions no-PvP area uses `messages.Safezone`. With pearl use disabled, a blocked throw leaves the pearl in the player's inventory and uses `messages.Enderpearls`. Set either message to `""` to silence it.

If an older config has no `messages.Safezone` entry, protected landings use `messages.Enderpearls`. To customize them separately, add `Safezone` under `messages` as shown in [config.yml](config.yml). The legacy `Enderpearls.Enabled` setting still works if `Enderpearl-Use.Enabled` is absent.

## Placeholders

MineageCombat resolves these placeholders in its own messages. If PlaceholderAPI is installed, the expansion registers automatically and the same placeholders are available to other plugins.

| Placeholder | Meaning during combat | Outside combat |
| --- | --- | --- |
| `%mineagecombat_time%` | Remaining seconds, rounded up | `0` |
| `%mineagecombat_opponent%` | Most recent opponent, whether the player attacked or was hit | Empty |
| `%mineagecombat_attacker%` | Last player who hit this player | Empty |
| `%mineagecombat_victim%` | Player hit in the most recent exchange involving this player | Empty |
| `%mineagecombat_item%` | Name of the weapon used in the last incoming hit, including a custom display name | Empty |

If Alex hits Sam, both players see `Sam` for `%mineagecombat_victim%`. If Sam hits back, both see `Alex`.

### Messages

Use `&` color codes. Set a message to `""` to silence it. The configured prefix appears on reload messages with one space. Combat messages use their own labels. Local substitutions include `%player%` for logout, `%command%` for the blocked command label and `%usage%` for command usage.

The default `messages.Killed` line shows the defeated player and credited killer.

```yaml
  Killed: "&8[&4PvP&8] &c%mineagecombat_victim% was slain by %mineagecombat_attacker%"
```

To show the weapon and let players hover over its name to read the lore, use this line instead.

```yaml
  Killed: "&8[&4PvP&8] &c%mineagecombat_victim% was slain by %mineagecombat_attacker% with %mineagecombat_item%"
```

The hover tooltip is part of MineageCombat's kill message. PlaceholderAPI supplies the item name as text. Combat logouts use `messages.Logged` once, with the disconnecting player's details.

## Optional integrations

WorldGuard and Factions checks activate automatically when installed. If either plugin denies PvP at either participant's location, the hit cannot start or refresh combat. An existing timer continues to run. These checks also determine where a tagged player sees the wall and can land a pearl.

| Plugin | Behavior |
| --- | --- |
| WorldGuard | Checks PvP at both players' locations using the 6.x region API. Tested with [WorldGuard 1.0.0](https://github.com/Spigot-Public/WorldGuard). |
| Factions with MassiveCore | Reads the territory PvP flag. SafeZones with PvP disabled are protected. PvP-enabled claims remain valid destinations regardless of ownership. |
| FactionsUUID and compatible SaberFactions builds | Uses the territory PvP rule, with SafeZone detection on older APIs. Tested on FactionsUUID 1.6.9.5-U0.1.14. SaberFactions has only been checked against source. |
| Towny | Checks world and plot PvP rules for tagging and the wall. Towny does not control the combat pearl check. Tested with 0.93.1.0a. |
| EssentialsX and EssentialsXSpawn | Pending spawn teleports respect combat restrictions. The configured respawn provider handles the player's spawn after death. Tested with 2.21.1 and 2.21.2. |
| PlaceholderAPI | Registers the bundled expansion automatically and preserves it through `/papi reload`. Tested with 2.11.5 and 2.12.3. |

If an installed provider cannot verify PvP, MineageCombat logs the problem and skips the affected tag or refresh. A failed WorldGuard or Factions check also blocks the tagged player’s pearl landing.

## Developer API

Compile against the downloaded MineageCombat JAR as a provided or compile-only dependency. Declare `depend: [MineageCombat]` for a required integration, or `softdepend: [MineageCombat]` and check availability before loading an optional integration. Obtain `net.mineage.combat.api.CombatApi` through Bukkit's ServicesManager. The server needs no separate API JAR.

| Method | Result |
| --- | --- |
| `isTagged(UUID)` | Whether the player currently has an active combat tag |
| `getRemainingSeconds(UUID)` | Whole seconds remaining, rounded up, or zero outside combat |
