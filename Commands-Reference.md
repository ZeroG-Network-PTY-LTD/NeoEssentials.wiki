# Commands Reference

## Overview

NeoEssentials provides a comprehensive set of commands for managing your server and enhancing player experience. This document lists all available commands, their syntax, and permissions required.

## Command Structure

Most NeoEssentials commands follow this basic structure:

```
/ne <system> <action> [arguments...]
```

Examples:
- `/ne home set myhome` - Set a home called "myhome"
- `/ne warp create spawn` - Create a warp called "spawn"
- `/ne eco give player 100` - Give 100 currency to a player

## Global Commands

| Command | Description | Permission | Usage |
|---------|-------------|------------|-------|
| `/ne help [system]` | List all commands or commands for a specific system | `neoessentials.help` | `/ne help economy` |
| `/ne reload` | Reload all configurations | `neoessentials.reload` | `/ne reload` |
| `/ne version` | Display mod version information | `neoessentials.version` | `/ne version` |

## Tablist Commands

| Command | Description | Permission | Usage |
|---------|-------------|------------|-------|
| `/ne tablist reload` | Reload tablist templates and config | `neoessentials.tablist.admin` | `/ne tablist reload` |
| `/ne tablist toggle` | Toggle tablist visibility for yourself | `neoessentials.tablist.view` | `/ne tablist toggle` |
| `/ne tablist animate <speed>` | Change animation speed (1-10) | `neoessentials.tablist.admin` | `/ne tablist animate 2` |
| `/ne tablist sort <type>` | Change sorting method (name, rank, time) | `neoessentials.tablist.admin` | `/ne tablist sort rank` |

## Home Commands

| Command | Description | Permission | Usage |
|---------|-------------|------------|-------|
| `/ne home set <name>` | Set a new home | `neoessentials.home.set` | `/ne home set base` |
| `/ne home <name>` | Teleport to a home | `neoessentials.home.teleport` | `/ne home base` |
| `/ne home delete <name>` | Delete a home | `neoessentials.home.delete` | `/ne home delete base` |
| `/ne home list` | List all your homes | `neoessentials.home.list` | `/ne home list` |
| `/ne home <player> <name>` | Teleport to someone else's home | `neoessentials.home.others` | `/ne home steve base` |

## Warp Commands

| Command | Description | Permission | Usage |
|---------|-------------|------------|-------|
| `/ne warp <name>` | Teleport to a warp | `neoessentials.warp.use` | `/ne warp spawn` |
| `/ne warp create <name>` | Create a new warp | `neoessentials.warp.set` | `/ne warp create mining` |
| `/ne warp delete <name>` | Delete a warp | `neoessentials.warp.delete` | `/ne warp delete mining` |
| `/ne warp list` | List all available warps | `neoessentials.warp.list` | `/ne warp list` |
| `/ne warp info <name>` | Show information about a warp | `neoessentials.warp.list` | `/ne warp info spawn` |

## Economy Commands

| Command | Description | Permission | Usage |
|---------|-------------|------------|-------|
| `/ne eco balance [player]` | Check your or someone's balance | `neoessentials.economy.balance` | `/ne eco balance` |
| `/ne eco pay <player> <amount>` | Pay another player | `neoessentials.economy.pay` | `/ne eco pay steve 100` |
| `/ne eco give <player> <amount>` | Give money to a player | `neoessentials.economy.admin` | `/ne eco give steve 1000` |
| `/ne eco take <player> <amount>` | Take money from a player | `neoessentials.economy.admin` | `/ne eco take steve 500` |
| `/ne eco set <player> <amount>` | Set a player's balance | `neoessentials.economy.admin` | `/ne eco set steve 5000` |
| `/ne eco baltop [page]` | Show top balances | `neoessentials.economy.baltop` | `/ne eco baltop 2` |
| `/ne eco reset <player>` | Reset a player's balance | `neoessentials.economy.admin` | `/ne eco reset steve` |

## Kit Commands

| Command | Description | Permission | Usage |
|---------|-------------|------------|-------|
| `/ne kit <name>` | Receive a kit | `neoessentials.kit.use` and `neoessentials.kit.<name>` | `/ne kit starter` |
| `/ne kit list` | List available kits | `neoessentials.kit.list` | `/ne kit list` |
| `/ne kit create <name>` | Create a kit with inventory items | `neoessentials.kit.admin` | `/ne kit create tools` |
| `/ne kit edit <name>` | Edit an existing kit | `neoessentials.kit.admin` | `/ne kit edit tools` |
| `/ne kit delete <name>` | Delete a kit | `neoessentials.kit.admin` | `/ne kit delete tools` |
| `/ne kit cooldown <name> <time>` | Set kit cooldown (seconds) | `neoessentials.kit.admin` | `/ne kit cooldown tools 3600` |
| `/ne kit give <player> <name>` | Give a kit to a player | `neoessentials.kit.admin` | `/ne kit give steve tools` |

## Teleport Commands

| Command | Description | Permission | Usage |
|---------|-------------|------------|-------|
| `/ne tp <player>` | Request teleport to a player | `neoessentials.teleport.request` | `/ne tp steve` |
| `/ne tpa <player>` | Ask a player to teleport to you | `neoessentials.teleport.request` | `/ne tpa steve` |
| `/ne tpaccept` | Accept a teleport request | `neoessentials.teleport.accept` | `/ne tpaccept` |
| `/ne tpdeny` | Deny a teleport request | `neoessentials.teleport.deny` | `/ne tpdeny` |
| `/ne tptoggle` | Toggle teleport requests | `neoessentials.teleport.toggle` | `/ne tptoggle` |
| `/ne tphere <player>` | Force teleport player to you | `neoessentials.teleport.force` | `/ne tphere steve` |
| `/ne tpall` | Teleport all players to you | `neoessentials.teleport.force` | `/ne tpall` |
| `/ne back` | Teleport to your last location | `neoessentials.teleport.back` | `/ne back` |
| `/ne spawn` | Teleport to spawn | `neoessentials.teleport.spawn` | `/ne spawn` |
| `/ne setspawn` | Set the spawn point | `neoessentials.admin.spawn` | `/ne setspawn` |

## Moderation Commands

| Command | Description | Permission | Usage |
|---------|-------------|------------|-------|
| `/ne kick <player> [reason]` | Kick a player | `neoessentials.mod.kick` | `/ne kick steve Breaking rules` |
| `/ne ban <player> [reason]` | Ban a player | `neoessentials.mod.ban` | `/ne ban steve Hacking` |
| `/ne tempban <player> <time> [reason]` | Temporarily ban a player | `neoessentials.mod.ban` | `/ne tempban steve 1d Spamming` |
| `/ne unban <player>` | Unban a player | `neoessentials.mod.ban` | `/ne unban steve` |
| `/ne mute <player> [time] [reason]` | Mute a player | `neoessentials.mod.mute` | `/ne mute steve 30m Inappropriate language` |
| `/ne unmute <player>` | Unmute a player | `neoessentials.mod.mute` | `/ne unmute steve` |
| `/ne jail <player> [time] [reason]` | Jail a player | `neoessentials.mod.jail` | `/ne jail steve 1h Griefing` |
| `/ne unjail <player>` | Unjail a player | `neoessentials.mod.jail` | `/ne unjail steve` |
| `/ne vanish` | Toggle invisibility | `neoessentials.mod.vanish` | `/ne vanish` |
| `/ne seen <player>` | Check player information | `neoessentials.mod.seen` | `/ne seen steve` |
| `/ne gamemode <mode> [player]` | Change gamemode | `neoessentials.admin.gamemode` | `/ne gamemode creative` |

## Utility Commands

| Command | Description | Permission | Usage |
|---------|-------------|------------|-------|
| `/ne afk` | Toggle AFK status | `neoessentials.util.afk` | `/ne afk` |
| `/ne msg <player> <message>` | Send private message | `neoessentials.util.msg` | `/ne msg steve Hello there!` |
| `/ne reply <message>` | Reply to last message | `neoessentials.util.msg` | `/ne reply Thanks!` |
| `/ne time <day/night/set>` | Change world time | `neoessentials.util.time` | `/ne time day` |
| `/ne weather <clear/rain/thunder>` | Change weather | `neoessentials.util.weather` | `/ne weather clear` |
| `/ne fly [player]` | Toggle flight | `neoessentials.util.fly` | `/ne fly` |
| `/ne heal [player]` | Heal yourself or others | `neoessentials.util.heal` | `/ne heal` |
| `/ne feed [player]` | Fill hunger bar | `neoessentials.util.feed` | `/ne feed` |
| `/ne speed <1-10> [walk/fly]` | Set movement speed | `neoessentials.util.speed` | `/ne speed 2 fly` |

## Aliases and Shortcuts

NeoEssentials offers convenient command aliases for frequently used commands:

| Alias | Full Command | Example |
|-------|-------------|---------|
| `/home` | `/ne home` | `/home base` |
| `/sethome` | `/ne home set` | `/sethome base` |
| `/delhome` | `/ne home delete` | `/delhome base` |
| `/homes` | `/ne home list` | `/homes` |
| `/warp` | `/ne warp` | `/warp spawn` |
| `/setwarp` | `/ne warp create` | `/setwarp mining` |
| `/delwarp` | `/ne warp delete` | `/delwarp mining` |
| `/warps` | `/ne warp list` | `/warps` |
| `/tpa` | `/ne tpa` | `/tpa steve` |
| `/tpaccept` | `/ne tpaccept` | `/tpaccept` |
| `/tpdeny` | `/ne tpdeny` | `/tpdeny` |
| `/back` | `/ne back` | `/back` |
| `/spawn` | `/ne spawn` | `/spawn` |
| `/balance` | `/ne eco balance` | `/balance` |
| `/pay` | `/ne eco pay` | `/pay steve 100` |
| `/baltop` | `/ne eco baltop` | `/baltop` |
| `/kit` | `/ne kit` | `/kit starter` |
| `/msg` | `/ne msg` | `/msg steve Hi` |
| `/r` | `/ne reply` | `/r Thanks` |
| `/afk` | `/ne afk` | `/afk` |

## Advanced Command Features

### Command Cooldowns

Some commands have cooldowns to prevent abuse. These can be configured in the respective system config files or bypassed with proper permissions.

### Command Costs

Commands can have economy costs associated with them, requiring players to pay to use certain features. This is configurable in the economy config.

### Cross-Dimension Commands

Teleport commands work across dimensions by default. This behavior can be configured in the teleport config file.

### Tab Completion

All NeoEssentials commands support tab completion for easier use.

### Custom Help System

The help system is dynamic and only shows commands that the player has permission to use.
