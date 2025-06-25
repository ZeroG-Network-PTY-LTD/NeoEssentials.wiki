# Tablist System

The NeoEssentials tablist system allows you to create custom headers, footers, and boss bars with advanced formatting and animations.

## Overview

The tablist system consists of these components:

1. **Headers & Footers**: Custom text displayed at the top and bottom of the player list
2. **Boss Bars**: Custom boss bars that can display server information
3. **Animations**: Dynamic text effects that can be applied to headers, footers, and boss bars
4. **Templates**: Collections of headers and footers that rotate at configurable intervals
5. **Group-specific Templates**: Custom templates for different player groups/ranks

## Configuration Files

The tablist system uses these configuration files:

| File | Location | Format | Purpose |
|------|----------|--------|---------|
| `tablist.toml` | `config/neoessentials/` | TOML | Basic settings |
| `templates.json`/`yml` | `neoessentials/` | JSON/YAML | Templates and boss bars |
| `animations.json`/`yml` | `neoessentials/` | JSON/YAML | Animation definitions |

## Basic Settings

The `tablist.toml` file contains the basic tablist settings:

```toml
[tablist]
# Enable or disable the tablist features
enabled = true

# How often to update the tablist (in milliseconds)
updateInterval = 2000

# How often to cycle through templates (in milliseconds)
cycleInterval = 5000

# Enable sorting of players in the tablist
enableSorting = true

# Sort type: "name", "rank", or "playtime"
sortType = "rank"

# Enable tablist animations
enableAnimations = true

# Animation speed multiplier (1-10)
animationSpeed = 1

[bossbars]
# Enable the boss bar feature
enabled = true

# Maximum boss bars per player
bossBarLimitPerPlayer = 3
```

## Templates Configuration

Templates can be configured in either JSON or YAML format:

### JSON Format (templates.json)
```json
{
  "templates": {
    "headers": [
      "&6&l✦ &b&lNeoEssentials Server &6&l✦",
      "&eWelcome, &a%player%&e!"
    ],
    "footers": [
      "&eBalance: &a%balance% coins",
      "&eServer TPS: &a%tps%"
    ]
  },
  "groups": {
    "admin": {
      "headers": [
        "&4&l★ &c&lAdmin Panel &4&l★",
        "&cServer TPS: &f%tps%"
      ],
      "footers": [
        "&cAdmin Command Help: &f/neoessentials help"
      ]
    }
  },
  "bossbars": {
    "global": [
      "{color:red}{style:progress}{progress:1.0}Server TPS: %tps%"
    ],
    "groups": {
      "admin": [
        "{color:purple}{style:progress}{progress:1.0}Admin Mode Active"
      ]
    }
  }
}
```

### YAML Format (templates.yml)
```yaml
templates:
  headers:
    - '&6&l✦ &b&lNeoEssentials Server &6&l✦'
    - '&eWelcome, &a%player%&e!'
  footers:
    - '&eBalance: &a%balance% coins'
    - '&eServer TPS: &a%tps%'

groups:
  admin:
    headers:
      - '&4&l★ &c&lAdmin Panel &4&l★'
      - '&cServer TPS: &f%tps%'
    footers:
      - '&cAdmin Command Help: &f/neoessentials help'

bossbars:
  global:
    - '{color:red}{style:progress}{progress:1.0}Server TPS: %tps%'
  groups:
    admin:
      - '{color:purple}{style:progress}{progress:1.0}Admin Mode Active'
```

## Animations Configuration

Animations can be configured in either JSON or YAML format:

### JSON Format (animations.json)
```json
{
  "animations": {
    "rainbow": {
      "change-interval": 30,
      "texts": [
        "&#FF0000R&#FF7F00a&#FFFF00i&#00FF00n&#0000FFb&#4B0082o&#9400D3w",
        "&#FF7F00R&#FFFF00a&#00FF00i&#0000FFn&#4B0082b&#9400D3o&#FF0000w"
      ]
    },
    "welcome": {
      "change-interval": 50,
      "texts": [
        "&eW&fe&el&fc&eo&fm&ee",
        "&fW&ee&fl&ec&fo&em&fe"
      ]
    }
  }
}
```

### YAML Format (animations.yml)
```yaml
animations:
  rainbow:
    change-interval: 30
    texts:
      - '&#FF0000R&#FF7F00a&#FFFF00i&#00FF00n&#0000FFb&#4B0082o&#9400D3w'
      - '&#FF7F00R&#FFFF00a&#00FF00i&#0000FFn&#4B0082b&#9400D3o&#FF0000w'
  welcome:
    change-interval: 50
    texts:
      - '&eW&fe&el&fc&eo&fm&ee'
      - '&fW&ee&fl&ec&fo&em&fe'
```

## Using Animations in Templates

To use animations in your templates:

```
<anim:rainbow>Welcome to the server!
```

This will apply the "rainbow" animation to the text "Welcome to the server!"

## Boss Bar Configuration

Boss bars use a special syntax in templates:

```
{color:COLOR}{style:STYLE}{progress:PROGRESS}Text content here
```

Where:
- `COLOR` can be: `red`, `green`, `blue`, `yellow`, `purple`, `white`
- `STYLE` can be: `solid`, `segmented_6`, `segmented_10`, `segmented_12`, `segmented_20`
- `PROGRESS` is a value between 0.0 and 1.0

## Placeholders

The tablist system supports various placeholders:

### Player Placeholders
- `%player%` - Player name
- `%displayname%` - Player display name
- `%health%` - Player health
- `%max_health%` - Player max health
- `%food%` - Player food level
- `%gamemode%` - Player game mode

### Server Placeholders
- `%online%` - Online players
- `%max%` - Maximum players
- `%tps%` - Server TPS
- `%memory_used%` - Used memory
- `%memory_max%` - Maximum memory
- `%memory_percent%` - Memory usage percentage

### Economy Placeholders
- `%balance%` - Player's balance
- `%currency_symbol%` - Currency symbol

### Permission Placeholders
- `%rank%` - Player's primary rank
- `%prefix%` - Player's prefix
- `%suffix%` - Player's suffix

## Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/tablist reload` | Reloads tablist configuration | neoessentials.command.tablist.reload |
| `/tablist toggle` | Toggles tablist visibility | neoessentials.command.tablist.toggle |
| `/tablist info` | Shows tablist system information | neoessentials.command.tablist.info |

## Permissions

| Permission | Description |
|------------|-------------|
| `neoessentials.tablist.custom` | Allows seeing custom tablist |
| `neoessentials.tablist.group.<group>` | Allows seeing group-specific tablist |
| `neoessentials.tablist.bossbar` | Allows seeing boss bars |
| `neoessentials.tablist.bypass_limit` | Bypasses boss bar limit |

## Troubleshooting

If your tablist isn't working correctly:

1. Check that the tablist feature is enabled in `tablist.toml`
2. Ensure your JSON/YML syntax is correct
3. Verify that templates and animations are properly configured
4. Check that players have the right permissions
5. Make sure group names match exactly with your permission system

## Examples

For more examples and ideas, see our [Tablist Examples](Tablist-Examples) page.

## Advanced Usage

For advanced users:

- [Custom Animations](Custom-Animations)
- [Dynamic Templates](Dynamic-Templates)
- [Placeholder API Integration](Placeholder-API-Support)
