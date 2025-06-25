# Permissions System

## Overview

NeoEssentials uses a flexible permission system that integrates with popular permission mods like LuckPerms and FTB Ranks. All features in NeoEssentials are permission-controlled, allowing precise control over what players can access.

## Permission Structure

Permissions in NeoEssentials follow a hierarchical structure:

```
neoessentials.<category>.<feature>[.<subfeature>]
```

Examples:
- `neoessentials.home.set` - Permission to set a home
- `neoessentials.teleport.warp` - Permission to use warps
- `neoessentials.admin.reload` - Permission to reload the mod configuration

## Default Operator Permissions

Server operators (level 2+) automatically have access to all NeoEssentials commands and features. This can be configured in the general config file.

## Permission Categories

### General

| Permission | Description | Default Level |
|------------|-------------|---------------|
| `neoessentials.use` | Base permission for using the mod | All players |
| `neoessentials.reload` | Reload the mod configuration | Operators |
| `neoessentials.help` | Access to help commands | All players |
| `neoessentials.version` | Check the mod version | All players |

### Tablist

| Permission | Description | Default Level |
|------------|-------------|---------------|
| `neoessentials.tablist.view` | See the custom tablist | All players |
| `neoessentials.tablist.admin` | Manage tablist settings | Operators |
| `neoessentials.tablist.group.<groupname>` | Access to group-specific tablist templates | Varies |
| `neoessentials.tablist.colors` | Use color codes in chat (if enabled) | All players |
| `neoessentials.tablist.rgb` | Use RGB colors in chat (if enabled) | Operators |

### Homes

| Permission | Description | Default Level |
|------------|-------------|---------------|
| `neoessentials.home.set` | Set a home | All players |
| `neoessentials.home.delete` | Delete a home | All players |
| `neoessentials.home.teleport` | Teleport to a home | All players |
| `neoessentials.home.list` | List all homes | All players |
| `neoessentials.home.limit.<number>` | Set the maximum number of homes | None |
| `neoessentials.home.others` | Manage other players' homes | Operators |

### Warps

| Permission | Description | Default Level |
|------------|-------------|---------------|
| `neoessentials.warp.use` | Use existing warps | All players |
| `neoessentials.warp.set` | Create new warps | Operators |
| `neoessentials.warp.delete` | Delete warps | Operators |
| `neoessentials.warp.list` | List all warps | All players |

### Economy

| Permission | Description | Default Level |
|------------|-------------|---------------|
| `neoessentials.economy.balance` | Check own balance | All players |
| `neoessentials.economy.pay` | Pay other players | All players |
| `neoessentials.economy.baltop` | See top balances | All players |
| `neoessentials.economy.admin` | Manage the economy (give/take/set) | Operators |

### Kits

| Permission | Description | Default Level |
|------------|-------------|---------------|
| `neoessentials.kit.use` | Use kits | All players |
| `neoessentials.kit.list` | List available kits | All players |
| `neoessentials.kit.<kitname>` | Permission for a specific kit | Varies |
| `neoessentials.kit.admin` | Manage kits (create/edit/delete) | Operators |
| `neoessentials.kit.bypass` | Bypass kit cooldowns | Operators |

### Teleportation

| Permission | Description | Default Level |
|------------|-------------|---------------|
| `neoessentials.teleport` | Base teleport permission | All players |
| `neoessentials.teleport.request` | Request teleports to/from players | All players |
| `neoessentials.teleport.accept` | Accept teleport requests | All players |
| `neoessentials.teleport.deny` | Deny teleport requests | All players |
| `neoessentials.teleport.toggle` | Toggle teleport requests | All players |
| `neoessentials.teleport.force` | Force teleport without request | Operators |
| `neoessentials.teleport.spawn` | Teleport to spawn | All players |
| `neoessentials.teleport.back` | Teleport to previous location | All players |

### Moderation

| Permission | Description | Default Level |
|------------|-------------|---------------|
| `neoessentials.mod.kick` | Kick players | Moderators |
| `neoessentials.mod.ban` | Ban players | Moderators |
| `neoessentials.mod.mute` | Mute players | Moderators |
| `neoessentials.mod.jail` | Jail players | Moderators |
| `neoessentials.mod.vanish` | Become invisible | Moderators |
| `neoessentials.mod.seen` | Check player information | Moderators |
| `neoessentials.admin.gamemode` | Change game modes | Operators |

### Utility

| Permission | Description | Default Level |
|------------|-------------|---------------|
| `neoessentials.util.afk` | Use AFK functions | All players |
| `neoessentials.util.msg` | Send private messages | All players |
| `neoessentials.util.time` | Change time | Operators |
| `neoessentials.util.weather` | Change weather | Operators |
| `neoessentials.util.fly` | Allow flying | None |
| `neoessentials.util.heal` | Heal yourself | None |
| `neoessentials.util.heal.others` | Heal others | Operators |

## Permission Groups

NeoEssentials supports permission groups for tablist templates, kit access, and other features. These are configured in the respective system configuration files and can integrate with your permission system's groups.

## Implementation Details

Permissions are checked via the `PermissionUtil` class, which provides a unified interface for different permission systems.

## Recommended Permission Setup

For LuckPerms, we recommend creating the following groups:

```
default:
  - neoessentials.use
  - neoessentials.home.*
  - neoessentials.teleport.request
  - neoessentials.teleport.accept
  - neoessentials.teleport.deny
  - neoessentials.kit.use
  - neoessentials.kit.list
  - neoessentials.economy.balance
  - neoessentials.economy.pay
  - neoessentials.util.afk
  - neoessentials.util.msg

vip:
  - (inherit from default)
  - neoessentials.teleport.back
  - neoessentials.home.limit.5
  - neoessentials.tablist.group.vip
  - neoessentials.kit.vip

moderator:
  - (inherit from vip)
  - neoessentials.mod.*
  - neoessentials.teleport.force
  - neoessentials.tablist.group.mod
  - neoessentials.home.others

admin:
  - (inherit from moderator)
  - neoessentials.*
```

These recommended setups can be imported directly into LuckPerms or similar systems.
