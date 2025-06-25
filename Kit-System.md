# Kit System Documentation

## Overview

The NeoEssentials Kit System allows server administrators to create customizable packages of items (kits) that players can claim. Kits can include cooldowns, permission requirements, costs, and special effects.

## Features

- **Custom Kits**: Create kits with any items, including enchanted items and custom NBT data
- **Cooldowns**: Set time restrictions between kit claims
- **Permission Control**: Restrict kits to specific player groups
- **Economy Integration**: Optional costs for claiming kits
- **First Join Kits**: Automatically give kits to new players
- **Preview System**: Allow players to preview kits before claiming
- **GUI Interface**: User-friendly interface for claiming kits
- **Command Support**: Full command support for managing kits

## Configuration Files

The Kit System uses two files:

1. **Kit Config**: `config/neoessentials/kits.toml`
2. **Kit Data**: `neoessentials/kits/` (directory containing kit definitions)

## Basic Configuration (kits.toml)

```toml
[kits]
# Whether the kit system is enabled
enabled = true

# Whether to enable kit previews
enablePreviews = true

# Whether to show kit cooldowns in the GUI
showCooldowns = true

# Whether to enable the first join kit
enableFirstJoinKit = true

# Name of the kit to give to players on first join
firstJoinKitName = "starter"

# Whether to enable kit costs
enableCosts = true

# Default kit cooldown in seconds (can be overridden per kit)
defaultCooldown = 86400  # 24 hours

# Whether to create example kits on first run
createExampleKits = true

[kits.gui]
# Title of the kit selection GUI
title = "Available Kits"

# Number of rows in the kit selection GUI (1-6)
rows = 3

# Whether to sort kits by name in the GUI
sortByName = true

# Whether to show locked kits (ones the player doesn't have permission for)
showLockedKits = true

# Item to use for locked kits
lockedKitItem = "minecraft:barrier"
```

## Kit Definition Files

Each kit is defined in a separate JSON file in the `neoessentials/kits/` directory. For example, `neoessentials/kits/starter.json`:

```json
{
  "name": "starter",
  "displayName": "&aStarter Kit",
  "description": [
    "&7Basic items to get you started",
    "&7Includes food and tools"
  ],
  "cooldown": 86400,
  "cost": 0,
  "permission": "neoessentials.kit.starter",
  "oneTime": false,
  "displayItem": "minecraft:wooden_sword",
  "contents": [
    {
      "item": "minecraft:wooden_sword",
      "count": 1,
      "nbt": "{Enchantments:[{id:\"minecraft:sharpness\",lvl:1}]}"
    },
    {
      "item": "minecraft:wooden_pickaxe",
      "count": 1
    },
    {
      "item": "minecraft:wooden_axe",
      "count": 1
    },
    {
      "item": "minecraft:bread",
      "count": 16
    },
    {
      "item": "minecraft:leather_helmet",
      "count": 1
    },
    {
      "item": "minecraft:leather_chestplate",
      "count": 1
    },
    {
      "item": "minecraft:leather_leggings",
      "count": 1
    },
    {
      "item": "minecraft:leather_boots",
      "count": 1
    }
  ],
  "commands": [
    "tell %player% You have claimed the starter kit!",
    "effect give %player% minecraft:regeneration 60 1"
  ]
}
```

## Kit Properties

| Property | Description |
|----------|-------------|
| `name` | Internal name of the kit (lowercase, no spaces) |
| `displayName` | Formatted name shown in GUI and messages |
| `description` | List of description lines shown in GUI |
| `cooldown` | Time in seconds before player can claim again |
| `cost` | Economic cost to claim the kit (if economy enabled) |
| `permission` | Permission node required to claim |
| `oneTime` | Whether kit can only be claimed once per player |
| `displayItem` | Item to show in kit selection GUI |
| `contents` | List of items in the kit |
| `commands` | Commands to run when kit is claimed |

## Commands

### Player Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/kit` | Open the kit selection GUI | neoessentials.command.kit |
| `/kit <name>` | Claim a specific kit | neoessentials.command.kit |
| `/kit preview <name>` | Preview a kit without claiming | neoessentials.command.kit.preview |
| `/kit info <name>` | Show information about a kit | neoessentials.command.kit.info |
| `/kit list` | List available kits | neoessentials.command.kit.list |
| `/kit cooldowns` | Check your kit cooldowns | neoessentials.command.kit.cooldowns |

### Admin Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/kit create <name>` | Create a new kit from inventory | neoessentials.command.kit.create |
| `/kit delete <name>` | Delete an existing kit | neoessentials.command.kit.delete |
| `/kit edit <name>` | Edit an existing kit | neoessentials.command.kit.edit |
| `/kit setcooldown <name> <time>` | Set kit cooldown | neoessentials.command.kit.setcooldown |
| `/kit setcost <name> <cost>` | Set kit cost | neoessentials.command.kit.setcost |
| `/kit resetcooldown <player> <kit>` | Reset a player's kit cooldown | neoessentials.command.kit.resetcooldown |
| `/kit give <player> <kit>` | Give a kit to player (bypass cooldown) | neoessentials.command.kit.give |

## Permission Nodes

### Basic Permissions

- `neoessentials.command.kit` - Access to basic kit command
- `neoessentials.command.kit.preview` - Ability to preview kits
- `neoessentials.command.kit.info` - View kit information
- `neoessentials.command.kit.list` - List available kits
- `neoessentials.command.kit.cooldowns` - Check personal kit cooldowns

### Kit-Specific Permissions

- `neoessentials.kit.<kitname>` - Permission to claim a specific kit
- `neoessentials.kit.<kitname>.bypass.cooldown` - Bypass cooldown for specific kit
- `neoessentials.kit.<kitname>.bypass.cost` - Bypass cost for specific kit
- `neoessentials.kit.<kitname>.bypass.onetime` - Bypass one-time restriction

### Admin Permissions

- `neoessentials.command.kit.create` - Create kits
- `neoessentials.command.kit.delete` - Delete kits
- `neoessentials.command.kit.edit` - Edit kits
- `neoessentials.command.kit.setcooldown` - Set kit cooldowns
- `neoessentials.command.kit.setcost` - Set kit costs
- `neoessentials.command.kit.resetcooldown` - Reset player cooldowns
- `neoessentials.command.kit.give` - Give kits to players
- `neoessentials.kit.bypass.all` - Bypass all kit restrictions

## Creating Kits

### Method 1: In-Game Creation

1. Fill your inventory with the items you want in the kit
2. Run `/kit create <name>`
3. Follow the prompts to set cooldown, cost, and other properties
4. Kit is saved and immediately available

### Method 2: Manual JSON Creation

1. Create a new JSON file in `neoessentials/kits/` named `<kitname>.json`
2. Structure the JSON as shown in the example above
3. Save the file and reload kits with `/kit reload`

## Kit Examples

### Starter Kit
```json
{
  "name": "starter",
  "displayName": "&aStarter Kit",
  "description": ["&7Basic items to get started"],
  "cooldown": 86400,
  "cost": 0,
  "permission": "neoessentials.kit.starter",
  "oneTime": false,
  "displayItem": "minecraft:wooden_sword",
  "contents": [
    {"item": "minecraft:wooden_sword", "count": 1},
    {"item": "minecraft:wooden_pickaxe", "count": 1},
    {"item": "minecraft:bread", "count": 16}
  ],
  "commands": []
}
```

### VIP Kit
```json
{
  "name": "vip",
  "displayName": "&6VIP Kit",
  "description": [
    "&7Premium items for VIP players",
    "&7Available every 24 hours"
  ],
  "cooldown": 86400,
  "cost": 0,
  "permission": "neoessentials.kit.vip",
  "oneTime": false,
  "displayItem": "minecraft:golden_apple",
  "contents": [
    {"item": "minecraft:iron_sword", "count": 1, "nbt": "{Enchantments:[{id:\"minecraft:sharpness\",lvl:3}]}"},
    {"item": "minecraft:iron_pickaxe", "count": 1, "nbt": "{Enchantments:[{id:\"minecraft:efficiency\",lvl:2}]}"},
    {"item": "minecraft:golden_apple", "count": 5},
    {"item": "minecraft:experience_bottle", "count": 16}
  ],
  "commands": [
    "effect give %player% minecraft:regeneration 30 1",
    "tell %player% Thanks for supporting the server!"
  ]
}
```

### One-Time Kit
```json
{
  "name": "voter",
  "displayName": "&bVoter Reward",
  "description": ["&7Special one-time reward for voting"],
  "cooldown": 0,
  "cost": 0,
  "permission": "neoessentials.kit.voter",
  "oneTime": true,
  "displayItem": "minecraft:diamond",
  "contents": [
    {"item": "minecraft:diamond", "count": 3},
    {"item": "minecraft:golden_apple", "count": 2},
    {"item": "minecraft:experience_bottle", "count": 10}
  ],
  "commands": [
    "eco give %player% 500"
  ]
}
```

## Kit GUI Layout

The kit selection GUI displays all available kits in a user-friendly interface:

- Each kit is represented by its `displayItem`
- Hovering shows the kit description, cooldown, and cost
- Available kits are clickable to claim
- Kits on cooldown show the remaining time
- Locked kits (no permission) are shown with a barrier icon

## First Join Kits

When a player joins for the first time, they can automatically receive a kit:

1. Enable the feature in kits.toml: `enableFirstJoinKit = true`
2. Set the kit name: `firstJoinKitName = "starter"`
3. Ensure the kit exists in `neoessentials/kits/`

The player will receive the kit automatically, bypassing permission checks and cooldowns.

## Economy Integration

When the economy system is enabled and kit costs are enabled:

1. Players must have sufficient funds to claim a kit
2. The specified amount is deducted when claiming
3. Players with bypass permission can claim regardless of funds
4. If the economy system is disabled, costs are ignored

## Cooldown System

Cooldowns determine how frequently a player can claim a kit:

- Set in seconds (86400 = 24 hours)
- Stored per-player, per-kit
- Can be bypassed with permission
- Can be reset by admins
- A value of 0 means no cooldown

## Commands in Kits

Kits can run commands when claimed:

- Commands run as the console (with all permissions)
- `%player%` placeholder is replaced with the claiming player's name
- Commands run after items are given
- Useful for giving effects, custom rewards, or messages

## Troubleshooting

### Common Issues

1. **Kit not appearing in GUI**
   - Check if player has the required permission
   - Verify the kit JSON file is properly formatted
   - Try running `/kit reload` to refresh kit data

2. **Cannot claim kit (cooldown)**
   - Check if player is on cooldown
   - Verify cooldown value in kit definition
   - Admin can reset with `/kit resetcooldown <player> <kit>`

3. **Cannot claim kit (permission)**
   - Make sure player has the required permission node
   - Check permission plugin configuration
   - Test with `/perm check <player> neoessentials.kit.<kitname>`

4. **Cannot claim kit (cost)**
   - Ensure player has sufficient funds
   - Check if economy system is properly configured
   - Verify cost value in kit definition

5. **Items not appearing in inventory**
   - Check if player's inventory has enough space
   - Verify item IDs are correct
   - Check for conflicts with other inventory mods

For more help, visit our [Discord server](https://discord.gg/yourserver) or check the [Common Issues](Common-Issues) page.
