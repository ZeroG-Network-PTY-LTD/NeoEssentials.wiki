# Tablist System Documentation

## Overview

The NeoEssentials Tablist System provides comprehensive customization for the player tab list (player list) in Minecraft. This includes:

- Custom headers and footers with dynamic text
- Group-specific display content
- Custom boss bars with various styles and colors
- Text animations and RGB color support
- Placeholder integration for dynamic content

## Configuration Files

The Tablist System uses two types of configuration files:

1. **TOML Configuration**: Basic settings in `config/neoessentials/tablist.toml`
2. **JSON Templates**: Custom templates in `neoessentials/templates.json` and animations in `neoessentials/animations.json`

## Basic Configuration (tablist.toml)

The `tablist.toml` file contains basic settings for the tablist system:

```toml
[tablist]
# How often to update the tablist (in milliseconds)
# Lower values = more frequent updates but higher server load
updateInterval = 2000

# Time format for %time% placeholder
# Uses Java DateTimeFormatter syntax
timeFormat = "HH:mm:ss"

# Enable sorting of players in the tablist
enableSorting = true

# Sort type: "name", "rank", or "playtime"
sortType = "name"

# Enable tablist animations
enableAnimations = true

# Animation speed multiplier (1-10)
animationSpeed = 1

# Animation types for headers and footers
# Options: "none", "rotation", "scroll", "fade", "rainbow", "typewriter", "blink", "wave"
headerAnimationType = "rotation"
footerAnimationType = "rotation"

# Number of characters visible in scrolling text
scrollWidth = 20

[bossbars]
# Enable the boss bar feature
enabled = true

# Maximum boss bars per player
bossBarLimitPerPlayer = 3
```

## JSON Templates (templates.json)

The `templates.json` file contains all custom templates for headers, footers, and boss bars:

```json
{
  "templates": {
    "headers": [
      "&6&l✦ &b&lNeoEssentials Server &6&l✦ \n&eWelcome, &a%player%&e!",
      "&eOnline players: &a%online%/%max% \n&eServer time: &a%time%"
    ],
    "footers": [
      "&eBalance: &a%balance% coins",
      "&eWebsite: &awww.example.com",
      "&eThanks for playing!",
      "&eServer TPS: &a%tps% &7| &eMemory: &a%memory_percent%"
    ]
  },
  "groups": {
    "admin": {
      "headers": [
        "&4&l★ &c&lAdmin Panel &4&l★",
        "&cServer TPS: &f%tps% &7| &cMemory: &f%memory_percent%"
      ],
      "footers": [
        "&cAdmin Command Help: &f/neoessentials help",
        "&cServer uptime: &f%uptime%"
      ]
    },
    "vip": {
      "headers": [
        "&6&l⚜ &e&lVIP Perks Active &6&l⚜",
        "&eWelcome back, &6%player%&e!"
      ],
      "footers": [
        "&6VIP Balance: &e%balance% coins",
        "&6Use &e/vip help &6for a list of perks"
      ]
    }
  },
  "bossbars": {
    "global": [
      "{color:red}{style:progress}{progress:1.0}Server TPS: %tps%",
      "{color:green}{style:notched_6}{progress:0.8}Welcome to the server!"
    ],
    "groups": {
      "admin": [
        "{color:purple}{style:progress}{progress:1.0}Admin Mode Active"
      ],
      "vip": [
        "{color:gold}{style:progress}{progress:1.0}VIP Status Active"
      ]
    }
  }
}
```

### Template Structure

- **headers/footers**: Lists of text to display in the header/footer section
- **groups**: Group-specific headers and footers (based on permissions)
- **bossbars**: Boss bar definitions, including global and group-specific bars

## JSON Animations (animations.json)

The `animations.json` file contains custom animation definitions:

```json
{
  "metadata": {
    "version": "1.0.0",
    "description": "NeoEssentials Tablist Animations"
  },
  "animations": {
    "default": {
      "change-interval": 50,
      "texts": [
        "&#54C5EAE&#54DAF4x&#54C5EAa&#54B1DFm&#549CD5p&#5487CBl&#5473C0e",
        "&#54B1DFE&#54C5EAx&#54DAF4a&#54C5EAm&#54B1DFp&#549CD5l&#5487CBe"
      ]
    },
    "rainbow": {
      "change-interval": 30,
      "texts": [
        "&#FF0000R&#FF7F00a&#FFFF00i&#00FF00n&#0000FFb&#4B0082o&#9400D3w",
        "&#FF7F00R&#FFFF00a&#00FF00i&#0000FFn&#4B0082b&#9400D3o&#FF0000w",
        "&#FFFF00R&#00FF00a&#0000FFi&#4B0082n&#9400D3b&#FF0000o&#FF7F00w"
      ]
    }
  },
  "gradients": {
    "evening_sky": {
      "colors": [
        "#1E2A5E",
        "#493267",
        "#FB5858",
        "#D68060"
      ],
      "steps": 15
    }
  }
}
```

### Animation Types

1. **Rotation**: Cycles through a list of texts
2. **Scroll**: Scrolls text horizontally across the screen
3. **Fade**: Fades between different lines
4. **Rainbow**: Applies rainbow colors to text
5. **Typewriter**: Types text character by character
6. **Blink**: Text appears and disappears
7. **Wave**: Creates a wave effect with rising and falling colors
8. **Custom Hex**: Custom animations with hex color codes

## Multi-line Text

Templates support multi-line text using the newline character `\n`:

```json
"headers": [
  "&6&l✦ &b&lNeoEssentials Server &6&l✦ \n&eWelcome, &a%player%&e!"
]
```

This will display as:
```
✦ NeoEssentials Server ✦
Welcome, PlayerName!
```

## Boss Bar Configuration

Boss bars use a special syntax within the templates:

```json
"{color:red}{style:progress}{progress:1.0}Server TPS: %tps%"
```

### Boss Bar Properties

- **color**: pink, blue, red, green, yellow, purple, white
- **style**: progress, notched_6, notched_10, notched_12, notched_20
- **progress**: Value between 0.0 and 1.0 or placeholder

## Placeholders

NeoEssentials includes many built-in placeholders:

| Placeholder | Description |
|-------------|-------------|
| %player% | Player's name |
| %online% | Number of online players |
| %max% | Maximum player slots |
| %time% | Server time (format controlled in tablist.toml) |
| %balance% | Player's economy balance |
| %tps% | Server TPS (Ticks Per Second) |
| %memory_percent% | Memory usage percentage |
| %memory_used% | Used memory in MB |
| %memory_max% | Maximum memory in MB |
| %uptime% | Server uptime |

## Text Formatting

NeoEssentials supports both traditional Minecraft formatting codes and RGB hex colors:

### Traditional Color Codes

```
&4 - Dark Red
&c - Red
&6 - Gold
&e - Yellow
&2 - Dark Green
&a - Green
&b - Aqua
&3 - Dark Aqua
&1 - Dark Blue
&9 - Blue
&d - Light Purple
&5 - Dark Purple
&f - White
&7 - Gray
&8 - Dark Gray
&0 - Black
```

### Formatting Codes

```
&l - Bold
&o - Italic
&n - Underline
&m - Strikethrough
&k - Obfuscated
&r - Reset
```

### RGB Hex Colors

```
&#RRGGBB
```

Example: `&#FF0000` for pure red

## Commands

### Administrative Commands

- `/neoessentials tablist reload` - Reloads the tablist configuration
- `/neoessentials tablist update` - Forces an update of the tablist

### Permission Nodes

- `neoessentials.tablist.admin` - Access to tablist administration commands
- `neoessentials.tablist.header.<group>` - See custom headers for a group
- `neoessentials.tablist.footer.<group>` - See custom footers for a group
- `neoessentials.tablist.bossbar.<group>` - See custom boss bars for a group

## Example Setups

### Basic Server Info Header

```json
"headers": [
  "&6&l✦ &b&lNeoEssentials Server &6&l✦ \n&eWelcome, &a%player%&e!",
  "&eOnline: &a%online%/%max% &7| &eUptime: &a%uptime%"
]
```

### Staff Information Footer

```json
"groups": {
  "staff": {
    "footers": [
      "&cTPS: &f%tps% &7| &cMemory: &f%memory_percent%%",
      "&cStaff online: &f%staff_online% &7| &cTickets: &f%open_tickets%"
    ]
  }
}
```

### Animated Boss Bar

```json
"bossbars": {
  "global": [
    "{color:green}{style:progress}{progress:%tps/20%}{animation:rainbow}Welcome to the server!{/animation}"
  ]
}
```

## Troubleshooting

### Common Issues

1. **Headers/Footers not showing**
   - Ensure `enableAnimations` is set to `true`
   - Check that templates.json is properly formatted

2. **Group-specific content not showing**
   - Verify player has correct permission nodes
   - Check group name spelling in templates.json

3. **Boss bars not appearing**
   - Ensure `enabled` is set to `true` in the bossbars section
   - Check boss bar syntax for errors

4. **Animations not working**
   - Verify animation type is correctly spelled
   - Check that animation speed is not set too slow

For more help, visit our [Discord server](https://discord.gg/yourserver) or check the [Common Issues](Common-Issues) page.
