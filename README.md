# MineageCombat

MineageCombat tags both players in a PvP fight. A player who disconnects before their timer expires dies once, with the server's normal inventory and XP rules.

**Version 1.0.0** · **DebuffPvP** · Minecraft 1.8.8 · Java 8

[Download MineageCombat.jar](https://github.com/Spigot-Public/MineageCombat/releases/latest/download/MineageCombat.jar) · [Release notes](https://github.com/Spigot-Public/MineageCombat/releases/latest) · [Default config.yml](config.yml)

## Supports

- Spigot 1.8.8, with gameplay tests on PaperSpigot and WineSpigot 1.8.8.
- No required plugins. The combat API and the optional PlaceholderAPI expansion are included in `MineageCombat.jar`.
- Optional support for WorldGuard, Towny, EssentialsX, EssentialsXSpawn and PlaceholderAPI.

## Features

- **Individual combat timers.** Each qualifying hit starts or refreshes a 30-second timer for each eligible player. A refresh does not repeat the entry message. If a player dies, the surviving player's timer keeps running.
- **PvP detection.** Player melee hits, projectiles, harmful splash potions and fishing rod hooks can start combat. A valid fishing hook counts even when it deals no damage. Cancelled hits, ordinary zero-damage attacks, mob damage, self-hits and beneficial potions do not start combat.
- **Combat logging.** A quit or completed kick during combat triggers one death. Cancelled kicks and orderly server shutdowns do not trigger a penalty. The plugin respects `keepInventory` and spawns no NPC.
- **Movement restrictions.** Combat blocks teleports and portals, including pending spawn teleports. Ender pearl travel has its own setting. Entering a protected area on foot does not clear a tag.
- **Flight protection.** If combat forces a flying player to land, that descent is protected even if the timer expires before landing. Later falls follow normal server rules.
- **Configurable messages.** Customize chat colors, mute individual messages and display a weapon's name and lore in the kill announcement. The plugin remembers the bow used at launch even if the shooter switches items.
- **Operator bypass.** Operators bypass combat tags, restrictions and penalties. Creative and spectator players do not receive new tags. A regular opponent can still be tagged.

## Installation

1. Stop the server. If CombatTagPlus is installed, move its JAR outside `plugins/`. MineageCombat disables itself when CombatTagPlus is active to prevent duplicate logout penalties.
2. Download [MineageCombat.jar](https://github.com/Spigot-Public/MineageCombat/releases/latest/download/MineageCombat.jar) and place it in `plugins/`. This is the only MineageCombat file you need to install.
3. Start the server. On first load the plugin creates `plugins/MineageCombat/config.yml`. Existing files are preserved.
4. To test tagging, use two non-operator players in Survival in a world where PvP is allowed.

When updating the JAR, stop the server, replace the old JAR and start the server again. Use the reload command for config changes.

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
| `Tag-Duration.Delay` | `30` | Combat duration in elapsed seconds. A change applies on the next qualifying hit. |
| `Player-Effect.Enabled` | `true` | Plays flames and an explosion sound once on a penalized logout, with no block damage. |
| `Container-Access.Enabled` | `true` | Allows containers and crafting. Set to `false` to close open containers and block access during combat. |
| `Enderpearl-Use.Enabled` | `true` | Allows players to throw ender pearls and teleport with them during combat. Set to `false` to block both actions. Pearl use never resets the combat timer. |
| `Flying.Enabled` | `true` | **True disables flight during combat.** Set to `false` to leave flight unchanged. |
| `Blacklisted-Worlds` | `Test` | Prevents new tags in the listed worlds. World names are case sensitive. |
| `Blacklisted-commands` | `*` | Blocks all commands while tagged, subject to the whitelist. |
| `Whitelisted-Commands` | 13 commands | Allows listed commands and their registered aliases through the filter. Each command still checks its own permissions. |

### Ender pearl use

```yaml
Enderpearl-Use:
  Enabled: true
```

When disabled, a blocked throw leaves the pearl in the player's inventory and shows `messages.Enderpearls`. If a player throws a pearl before entering combat, the setting also applies when it lands. Other teleport restrictions still apply when pearl use is enabled.

If you are upgrading from the earlier 1.0.0 build, replace the JAR and restart before using the new setting. Existing configs with `Enderpearls.Enabled` still work. Use only one of the two setting names and leave `messages.Enderpearls` unchanged.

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

| Plugin | Behavior |
| --- | --- |
| WorldGuard | Checks PvP at both players' locations using the 6.x region API. Tested with [WorldGuard 1.0.0](https://github.com/Spigot-Public/WorldGuard). |
| Towny | Checks world and claimed plot PvP rules through the classic Towny API. Tested with 0.93.1.0a. |
| EssentialsX and EssentialsXSpawn | Pending spawn teleports respect combat restrictions. The configured respawn provider handles the player's spawn after death. Tested with 2.21.1. |
| PlaceholderAPI | Registers the bundled expansion automatically and preserves it through `/papi reload`. Tested with 2.11.5 and 2.12.3. |

If an installed region provider cannot verify PvP, MineageCombat skips the affected new tags and logs the problem. If the region hook fails to initialize, new tagging pauses until the hook works.

## Developer API

Compile against `MineageCombat.jar` as a provided or compile-only dependency. Declare `depend: [MineageCombat]` for a required integration, or `softdepend: [MineageCombat]` and check availability before loading an optional integration. Obtain `net.mineage.combat.api.CombatApi` through Bukkit's ServicesManager. The server needs no separate API JAR.

| Method | Result |
| --- | --- |
| `isTagged(UUID)` | Whether the player currently has an active combat tag |
| `getRemainingSeconds(UUID)` | Whole seconds remaining, rounded up, or zero outside combat |
