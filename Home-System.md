# Home & Warp System Documentation

## Overview

The NeoEssentials Home & Warp System provides comprehensive teleportation functionality for both players and administrators. The system allows players to set personal home locations and administrators to create server-wide warps for easy navigation across the world.

## Features

- **Multiple Homes**: Players can set multiple home locations with custom names
- **Server Warps**: Administrators can create public teleportation points
- **Teleport Requests**: Player-to-player teleportation with request system
- **Cooldowns & Warmups**: Configurable delays for teleportation
- **Cross-Dimension Support**: Teleport across different dimensions
- **Permission Integration**: Control access with granular permissions
- **Economy Integration**: Optional costs for teleportation

## Configuration Files

The Home & Warp System uses three configuration files:

1. **Homes Config**: `config/neoessentials/homes.toml`
2. **Warps Config**: `config/neoessentials/warps.toml`
3. **Data Storage**: `neoessentials/teleport-data.json` (automatically generated)

## Homes Configuration (homes.toml)

```toml
[homes]
# Whether the home system is enabled
enabled = true

# Maximum number of homes for players without special permissions
defaultMaxHomes = 1

# Whether to charge players for setting homes
costEnabled = false

# Cost to set a home (if enabled)
setCost = 10.0

# Whether to enable cooldowns on home teleportation
cooldownEnabled = true

# Cooldown in seconds before a player can use /home again
cooldownSeconds = 60

# Whether to enable warmups (delay before teleport completes)
warmupEnabled = true

# Warmup time in seconds
warmupSeconds = 3

# Whether movement cancels the warmup
movementCancels = true

# Whether to allow cross-dimension homes
allowCrossDimension = true

[homes.limits]
# Home limits by permission group
# Format: group_name = max_homes
vip = 3
premium = 5
staff = 10
admin = -1  # -1 means unlimited
```

## Warps Configuration (warps.toml)

```toml
[warps]
# Whether the warp system is enabled
enabled = true

# Whether to charge for using warps
costEnabled = true

# Default cost to use a warp
defaultCost = 5.0

# Whether to enable cooldowns on warp usage
cooldownEnabled = true

# Cooldown in seconds before a player can use /warp again
cooldownSeconds = 60

# Whether to enable warmups (delay before teleport completes)
warmupEnabled = true

# Warmup time in seconds
warmupSeconds = 3

# Whether movement cancels the warmup
movementCancels = true

# Whether to allow cross-dimension warps
allowCrossDimension = true

[warps.costs]
# Custom costs for specific warps
# Format: warp_name = cost
spawn = 0.0
mining = 10.0
pvp = 15.0
```

## Commands

### Home Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/home [name]` | Teleport to a home location | neoessentials.command.home |
| `/sethome [name]` | Set a home location | neoessentials.command.sethome |
| `/delhome <name>` | Delete a home location | neoessentials.command.delhome |
| `/homes` | List your homes | neoessentials.command.homes |
| `/movehome <name> <new-name>` | Rename a home | neoessentials.command.movehome |

### Warp Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/warp [name]` | Teleport to a warp location | neoessentials.command.warp |
| `/warps` | List available warps | neoessentials.command.warps |
| `/setwarp <name>` | Create a warp location | neoessentials.command.setwarp |
| `/delwarp <name>` | Delete a warp location | neoessentials.command.delwarp |
| `/warp info <name>` | Get info about a warp | neoessentials.command.warpinfo |

### Teleport Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/tpa <player>` | Request to teleport to player | neoessentials.command.tpa |
| `/tpahere <player>` | Request player teleport to you | neoessentials.command.tpahere |
| `/tpaccept` | Accept teleport request | neoessentials.command.tpaccept |
| `/tpdeny` | Deny teleport request | neoessentials.command.tpdeny |
| `/tpacancel` | Cancel teleport request | neoessentials.command.tpacancel |
| `/back` | Return to previous location | neoessentials.command.back |
| `/spawn` | Teleport to server spawn point | neoessentials.command.spawn |

### Admin Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/tp <player>` | Teleport to a player | neoessentials.command.tp |
| `/tppos <x> <y> <z> [dim]` | Teleport to coordinates | neoessentials.command.tppos |
| `/tphere <player>` | Teleport player to you | neoessentials.command.tphere |
| `/setspawn` | Set the server spawn point | neoessentials.command.setspawn |
| `/warp setcost <name> <cost>` | Set warp usage cost | neoessentials.command.warp.setcost |

## Permission Nodes

### Home Permissions

- `neoessentials.command.home` - Use /home command
- `neoessentials.command.sethome` - Use /sethome command
- `neoessentials.command.delhome` - Use /delhome command
- `neoessentials.command.homes` - Use /homes command
- `neoessentials.command.movehome` - Use /movehome command
- `neoessentials.homes.<number>` - Allow a player to have up to [number] homes
- `neoessentials.homes.unlimited` - Allow unlimited homes
- `neoessentials.homes.bypass.cooldown` - Bypass home teleport cooldowns
- `neoessentials.homes.bypass.warmup` - Bypass home teleport warmups
- `neoessentials.homes.bypass.cost` - Bypass costs for setting homes
- `neoessentials.homes.cross_dimension` - Allow cross-dimension homes

### Warp Permissions

- `neoessentials.command.warp` - Use /warp command
- `neoessentials.command.warps` - Use /warps command
- `neoessentials.command.setwarp` - Use /setwarp command
- `neoessentials.command.delwarp` - Use /delwarp command
- `neoessentials.command.warpinfo` - Use /warp info command
- `neoessentials.warp.<warpname>` - Permission to use specific warp
- `neoessentials.warp.bypass.cooldown` - Bypass warp cooldowns
- `neoessentials.warp.bypass.warmup` - Bypass warp warmups
- `neoessentials.warp.bypass.cost` - Bypass warp usage costs
- `neoessentials.warp.admin` - Manage warps (costs, delete, etc.)

### Teleport Permissions

- `neoessentials.command.tpa` - Use /tpa command
- `neoessentials.command.tpahere` - Use /tpahere command
- `neoessentials.command.tpaccept` - Use /tpaccept command
- `neoessentials.command.tpdeny` - Use /tpdeny command
- `neoessentials.command.tpacancel` - Use /tpacancel command
- `neoessentials.command.back` - Use /back command
- `neoessentials.command.spawn` - Use /spawn command
- `neoessentials.teleport.bypass.cooldown` - Bypass teleport cooldowns
- `neoessentials.teleport.bypass.warmup` - Bypass teleport warmups

## Creating Custom Warps

Creating a warp with custom settings:

1. Stand at the desired location
2. Run `/setwarp <name>` to create the basic warp
3. Set a custom cost: `/warp setcost <name> <amount>`
4. Set a description: `/warp setdesc <name> <description>`
5. Set required permission: `/warp setperm <name> <permission>`

Example:
```
/setwarp mining
/warp setcost mining 15.0
/warp setdesc mining "Rich mining area with diamonds"
/warp setperm mining neoessentials.mining.access
```

## Warp Categories

Warps can be organized into categories for better management:

```
/warp create <name> -category=<category>
```

Example:
```
/warp create farm -category=resources
/warp create mine -category=resources
/warp create pvp -category=activities
```

Then players can list warps by category:
```
/warps resources
```

## Home Management

### Setting Homes

Players can set homes with custom names:
```
/sethome [name]
```

If no name is provided, it defaults to "home". Players are limited by their permissions or the server default.

### Multiple Homes Strategy

For players with multiple homes, it's recommended to use descriptive names:
```
/sethome base
/sethome farm
/sethome mine
/sethome nether
```

### Viewing Home Information

Players can see details about their homes:
```
/homes
```

This shows coordinates, dimension, and creation date for each home.

## Teleport Request System

The teleport request system allows players to request teleportation to each other:

1. Player A sends request: `/tpa PlayerB`
2. Player B gets notification and can accept: `/tpaccept` or deny: `/tpdeny`
3. If accepted, Player A is teleported to Player B
4. Requests expire after a configurable time period

For reverse requests (bring someone to you):
1. Player A sends request: `/tpahere PlayerB`
2. If accepted, Player B is teleported to Player A

## Back Command

The `/back` command allows players to return to their previous location:

- After dying (if enabled in config)
- After teleporting
- After using warps or homes
- After being teleported by an admin

This command can have its own cooldown and cost.

## Integration with Other Systems

### Economy Integration

When enabled, the following costs can be applied:
- Cost to set homes
- Cost to use warps
- Cost to use `/back`
- Cost to send teleport requests

### Permission Integration

Access to homes, warps, and teleport commands can be controlled by permissions.

### Custom Server Rules

Server owners can create custom rules for teleportation:
- Disable teleportation in specific worlds
- Create combat cooldowns
- Set up safe zones for teleportation

## Troubleshooting

### Common Issues

1. **Cannot set more homes**
   - Check if player has reached their home limit
   - Verify they have the appropriate permission node

2. **Cannot use specific warp**
   - Check if player has permission for that warp
   - Verify they have sufficient funds if there's a cost
   - Check if they're on cooldown

3. **Teleport failing**
   - Ensure destination is safe (not in lava, solid blocks, etc.)
   - Check for conflicting mods that might block teleportation
   - Verify cross-dimension teleportation is enabled if relevant

4. **Teleport requests not working**
   - Make sure both players are online
   - Check that request hasn't expired
   - Verify sending player has permission to send requests

For more help, visit our [Discord server](https://discord.gg/yourserver) or check the [Common Issues](Common-Issues) page.
