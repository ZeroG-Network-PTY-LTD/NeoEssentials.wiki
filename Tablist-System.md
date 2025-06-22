# NeoEssentials Tablist System

The NeoEssentials tablist feature provides an animated, customizable tablist with support for headers, footers, player sorting, ranks, and placeholders similar to popular plugins like BungeeTablistPlus and StatsScoreBoard.

## Overview

The enhanced tablist system in NeoEssentials v1.0.1 brings multiple animation types, improved placeholder support, better player grouping, and a more configurable experience. This document explains how to configure and use the tablist system to its full potential.

## Features

- **Multiple Animation Types**: Choose from rotation, scrolling, fade, rainbow, typewriter, and blinking animations
- **Customizable Headers and Footers**: Display server information, player stats, and custom messages
- **Dynamic Placeholder System**: Insert real-time data like player stats, server info, and time
- **Player Sorting and Grouping**: Organize players by name, rank, or playtime
- **LuckPerms Integration**: Display player ranks, prefixes, and suffixes
- **Economy Integration**: Show player balances in the tablist
- **Per-Group Templates**: Different headers/footers based on player permissions
- **Color and Formatting Support**: Full support for Minecraft color and formatting codes

## Configuration

The tablist system is configured through the `tablist.toml` file located in your server's `config/neoessentials/` directory.

### Basic Settings

```toml
[tablist]
updateInterval = 2000        # Update frequency in milliseconds (2000 = 2 seconds)
timeFormat = "HH:mm:ss"      # Time format for %time% placeholder
enableSorting = true         # Enable player sorting
sortType = "name"            # Sorting method: "name", "rank", or "playtime"
```

### Animation Settings

```toml
[tablist]
enableAnimations = true      # Enable animated headers/footers
animationSpeed = 1           # Animation speed (1-10)
headerAnimationType = "rotation"  # Header animation style
footerAnimationType = "rotation"  # Footer animation style
scrollWidth = 20             # Text width for scroll animation
```

## Animation Types

The enhanced tablist system now supports several animation types:

1. **None**: Static display (first line only)
2. **Rotation**: Cycles through each line in sequence
3. **Scroll**: Scrolls text horizontally (great for longer messages)
4. **Fade**: Smooth transition between different lines
5. **Rainbow**: Applies rainbow color effect to text
6. **Typewriter**: Types out text character by character
7. **Blink**: Text appears and disappears

## Header and Footer Templates

Headers and footers are defined as lists of strings in the configuration file:

```toml
[templates]
headers = [
    "&6&l✦ &b&lNeoEssentials Server &6&l✦",
    "&eWelcome, &a%player%&e!",
    "&eOnline players: &a%online%/%max%",
    "&eServer time: &a%time%"
]

footers = [
    "&eBalance: &a%balance% coins",
    "&eWebsite: &awww.example.com",
    "&eThanks for playing!",
    "&eServer TPS: &a%tps% &7| &eMemory: &a%memory_percent%"
]
```

## Color and Formatting Codes

The tablist system supports standard Minecraft color and formatting codes using the ampersand (`&`) symbol:

| Code | Effect           | Example              |
|------|------------------|--------------------- |
| `&0` | Black            | `&0Black text`       |
| `&1` | Dark Blue        | `&1Dark blue text`   |
| `&2` | Dark Green       | `&2Dark green text`  |
| `&3` | Dark Aqua        | `&3Dark aqua text`   |
| `&4` | Dark Red         | `&4Dark red text`    |
| `&5` | Dark Purple      | `&5Dark purple text` |
| `&6` | Gold             | `&6Gold text`        |
| `&7` | Gray             | `&7Gray text`        |
| `&8` | Dark Gray        | `&8Dark gray text`   |
| `&9` | Blue             | `&9Blue text`        |
| `&a` | Green            | `&aGreen text`       |
| `&b` | Aqua             | `&bAqua text`        |
| `&c` | Red              | `&cRed text`         |
| `&d` | Light Purple     | `&dLight purple text`|
| `&e` | Yellow           | `&eYellow text`      |
| `&f` | White            | `&fWhite text`       |
| `&k` | Obfuscated       | `&kObfuscated`       |
| `&l` | **Bold**         | `&lBold text`        |
| `&m` | ~~Strikethrough~~| `&mStrikethrough`    |
| `&n` | <u>Underline</u> | `&nUnderline`        |
| `&o` | *Italic*         | `&oItalic text`      |
| `&r` | Reset            | `&rReset formatting` |

## Available Placeholders

The tablist system supports various placeholders that are replaced with dynamic content:

### Server Information
- `%server%` or `%server_name%` - Server name
- `%online%` - Online player count
- `%max%` - Maximum player slots
- `%tps%` or `%server_tps%` - Server TPS (ticks per second)

### Time and Date
- `%time%` - Current time (format set by timeFormat)
- `%date%` - Current date (YYYY-MM-DD)
- `%day%` - Current day of week

### Player Information
- `%player%` - Player name
- `%displayname%` - Player display name (with prefixes if supported)
- `%ping%` - Player's ping/latency in ms
- `%health%` - Player's current health
- `%max_health%` - Player's maximum health
- `%balance%` - Player's economy balance (requires economy mod)

### World Information
- `%world%` - Current world name
- `%biome%` - Current biome name

### Server Performance
- `%memory_used%` - Server memory usage (MB)
- `%memory_max%` - Server maximum memory (MB)
- `%memory_percent%` - Server memory usage percentage

## Player Sorting

The tablist system can sort players in different ways:

- **Name**: Alphabetical sorting by player name
- **Rank**: Sorting by permission group/rank
- **Playtime**: Sorting by total playtime on the server

Configure sorting with:

```toml
[tablist]
enableSorting = true     # Enable player sorting
sortType = "name"        # "name", "rank", or "playtime"
```

## Group-Specific Templates

You can define custom headers and footers for specific player groups using permissions:

```toml
[groups]
[groups.admin]
    headers = [
        "&4&l★ &c&lAdmin Panel &4&l★",
        "&cServer TPS: &f%tps% &7| &cMemory: &f%memory_percent%",
        "&cOnline players: &f%online%/%max%"
    ]
    
[groups.vip]
    headers = [
        "&6&l⚜ &e&lVIP Perks Active &6&l⚜",
        "&eWelcome back, &6%player%&e!",
        "&eThank you for supporting our server!"
    ]
```

Players need the permission `neoessentials.tablist.header.<groupname>` or `neoessentials.tablist.footer.<groupname>` to see group-specific templates.

## Example Configurations

### Simple Server Info Display

```toml
[tablist]
updateInterval = 2000
headerAnimationType = "none"
footerAnimationType = "none"
enableAnimations = true

[templates]
headers = ["&6&l✦ &b&lServer Name &6&l✦"]
footers = ["&eOnline: &f%online%&e/&f%max% &7| &eTPS: &f%tps%"]
```

### Animated Welcome Message

```toml
[tablist]
updateInterval = 1000
headerAnimationType = "typewriter"
footerAnimationType = "scroll"
enableAnimations = true
animationSpeed = 2
scrollWidth = 30

[templates]
headers = ["&a&lWelcome to the server, &e&l%player%&a&l!"]
footers = ["&f&lJoin our Discord at discord.example.com for news, updates and events!"]
```

### Informational Rotation

```toml
[tablist]
updateInterval = 3000
headerAnimationType = "rotation"
footerAnimationType = "rotation"
enableAnimations = true

[templates]
headers = [
    "&6&l✦ &b&lServer Name &6&l✦",
    "&eOnline players: &a%online%/%max%",
    "&eServer time: &a%time%",
    "&eTPS: &a%tps%"
]
footers = [
    "&eBalance: &a%balance% coins",
    "&eWebsite: &awww.example.com",
    "&eThanks for playing!",
    "&eMemory: &a%memory_percent%"
]
```

## Permissions

- `neoessentials.tablist.header.<groupname>` - See group-specific header
- `neoessentials.tablist.footer.<groupname>` - See group-specific footer
- `neoessentials.tablist.reload` - Permission to reload the tablist configuration
- `neoessentials.group.<groupname>` - Assign player to specific group for sorting

## Commands

- `/neoessentials tablist reload` - Reloads the tablist configuration
- `/neoessentials tablist info` - Displays information about the current tablist settings
- `/neoessentials tablist toggle` - Toggles the tablist display on/off for the command sender

## Troubleshooting

**No tablist header/footer appears**
- Check if the tablist feature is enabled in the main NeoEssentials configuration
- Ensure the `tablist.toml` file exists in the right location
- Check server logs for any errors related to the tablist system

**Placeholders not working**
- Verify placeholder syntax (should be `%placeholder%`)
- Some placeholders might require specific mods (like economy)
- Check if the placeholder is supported by NeoEssentials

**Animations not working**
- Verify `enableAnimations` is set to `true`
- Make sure you've selected a valid animation type
- Check the update interval isn't too long

**Custom group headers/footers not showing**
- Verify the player has the correct permission
- Check the group configuration in `tablist.toml`
- Reload the tablist configuration with the command

## Best Practices

1. **Server Performance**: Too frequent updates (low `updateInterval`) can affect server performance. For most servers, 1-2 seconds (1000-2000ms) is a good balance.

2. **Template Length**: Keep header and footer templates reasonably short to avoid cluttering the player's screen.

3. **Animation Selection**: Different animations work better for different content. For example:
   - Use `rotation` for showing different server announcements
   - Use `scroll` for longer messages that don't fit in the width
   - Use `rainbow` or `blink` sparingly to highlight important information

4. **Placeholder Usage**: Combine static text with placeholders for the most useful display. Prioritize information players want to see frequently.

5. **Group-specific Settings**: Use group-specific headers and footers to provide rank-appropriate information.
