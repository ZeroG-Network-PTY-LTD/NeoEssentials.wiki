# Animation System

NeoEssentials includes a powerful animation system that allows you to create dynamic, time-based text animations for tablist headers, footers, boss bars, and other UI elements.

## Animation Basics

Animations in NeoEssentials consist of frames that change at specified intervals. Each frame can contain formatted text with colors, placeholders, and other formatting options.

## Animation File Formats

Animations can be stored in the following locations, listed in order of priority:

1. `neoessentials/animations.json` (primary JSON file)
2. `neoessentials/animations.yml` (primary YAML file)
3. `config/neoessentials/animations.toml` (legacy format, deprecated)

## JSON Animation Format

```json
{
  "animations": {
    "server_name": {
      "interval": 10,
      "random": false,
      "frames": [
        "&c&lY&6&lO&e&lU&a&lR &b&lS&d&lE&5&lR&c&lV&6&lE&e&lR",
        "&6&lY&e&lO&a&lU&b&lR &d&lS&5&lE&c&lR&6&lV&e&lE&a&lR",
        "&e&lY&a&lO&b&lU&d&lR &5&lS&c&lE&6&lR&e&lV&a&lE&b&lR",
        "&a&lY&b&lO&d&lU&5&lR &c&lS&6&lE&e&lR&a&lV&b&lE&d&lR",
        "&b&lY&d&lO&5&lU&c&lR &6&lS&e&lE&a&lR&b&lV&d&lE&5&lR",
        "&d&lY&5&lO&c&lU&6&lR &e&lS&a&lE&b&lR&d&lV&5&lE&c&lR"
      ]
    },
    "welcome_message": {
      "interval": 20,
      "random": false,
      "frames": [
        "&eWelcome to the server!",
        "&eW&6elcome to the server!",
        "&eWe&6lcome to the server!",
        "&eWel&6come to the server!",
        "&eWelc&6ome to the server!",
        "&eWelco&6me to the server!",
        "&eWelcom&6e to the server!",
        "&eWelcome &6to the server!",
        "&eWelcome t&6o the server!",
        "&eWelcome to &6the server!",
        "&eWelcome to t&6he server!",
        "&eWelcome to th&6e server!",
        "&eWelcome to the &6server!",
        "&eWelcome to the s&6erver!",
        "&eWelcome to the se&6rver!",
        "&eWelcome to the ser&6ver!",
        "&eWelcome to the serv&6er!",
        "&eWelcome to the serve&6r!",
        "&eWelcome to the server&6!"
      ]
    }
  }
}
```

## YAML Animation Format

```yaml
animations:
  server_name:
    interval: 10
    random: false
    frames:
      - "&c&lY&6&lO&e&lU&a&lR &b&lS&d&lE&5&lR&c&lV&6&lE&e&lR"
      - "&6&lY&e&lO&a&lU&b&lR &d&lS&5&lE&c&lR&6&lV&e&lE&a&lR"
      - "&e&lY&a&lO&b&lU&d&lR &5&lS&c&lE&6&lR&e&lV&a&lE&b&lR"
      - "&a&lY&b&lO&d&lU&5&lR &c&lS&6&lE&e&lR&a&lV&b&lE&d&lR"
      - "&b&lY&d&lO&5&lU&c&lR &6&lS&e&lE&a&lR&b&lV&d&lE&5&lR"
      - "&d&lY&5&lO&c&lU&6&lR &e&lS&a&lE&b&lR&d&lV&5&lE&c&lR"
  welcome_message:
    interval: 20
    random: false
    frames:
      - "&eWelcome to the server!"
      - "&eW&6elcome to the server!"
      - "&eWe&6lcome to the server!"
      # ... more frames
```

## Legacy TOML Animation Format (Deprecated)

```toml
[animations]
[animations.server_name]
interval = 10
random = false
frames = [
  "&c&lY&6&lO&e&lU&a&lR &b&lS&d&lE&5&lR&c&lV&6&lE&e&lR",
  "&6&lY&e&lO&a&lU&b&lR &d&lS&5&lE&c&lR&6&lV&e&lE&a&lR",
  "&e&lY&a&lO&b&lU&d&lR &5&lS&c&lE&6&lR&e&lV&a&lE&b&lR",
  "&a&lY&b&lO&d&lU&5&lR &c&lS&6&lE&e&lR&a&lV&b&lE&d&lR",
  "&b&lY&d&lO&5&lU&c&lR &6&lS&e&lE&a&lR&b&lV&d&lE&5&lR",
  "&d&lY&5&lO&c&lU&6&lR &e&lS&a&lE&b&lR&d&lV&5&lE&c&lR"
]
```

## Animation Properties

- **interval**: Time in ticks between frame changes (20 ticks = 1 second)
- **random**: Whether frames should be displayed in random order
- **frames**: List of text frames, each can contain formatting codes and placeholders

## Animation Types

### Linear Animations

The default animation type, frames are displayed in sequence:

```json
{
  "animations": {
    "loading": {
      "interval": 5,
      "frames": [
        "&eLOADING.",
        "&eLOADING..",
        "&eLOADING...",
        "&eLOADING...."
      ]
    }
  }
}
```

### Random Animations

Frames are displayed in random order:

```json
{
  "animations": {
    "tips": {
      "interval": 200,
      "random": true,
      "frames": [
        "&aTip: Use /help to see available commands",
        "&aTip: Join our Discord server for support",
        "&aTip: Check out our website for server rules",
        "&aTip: Use /home to teleport to your home"
      ]
    }
  }
}
```

### Placeholder Support

Animations support placeholders in each frame:

```json
{
  "animations": {
    "player_info": {
      "interval": 60,
      "frames": [
        "&ePlayer: &b{player} &7| &eBalance: &a{balance}",
        "&eServer TPS: &b{tps} &7| &ePlayers: &a{online_players}/{max_players}"
      ]
    }
  }
}
```

## Using Animations

### In Tablist Headers/Footers

Reference animations in your tablist configuration:

```toml
[tablist]
useHeader = true
useFooter = true
headerAnimation = "server_name"
footerAnimation = "player_info"
```

### In Boss Bars

```toml
[bossbar]
enabled = true
useAnimation = true
animation = "loading"
color = "RED"
style = "SOLID"
visible = true
```

### In Commands

Some commands support animations:

```
/broadcast animate:welcome_message
/title @a title animate:server_name
```

### In Templates

You can reference animations within templates:

```json
{
  "templates": {
    "welcome_screen": {
      "lines": [
        "{anim:server_name}",
        "&eWelcome, &b{player}&e!",
        "{anim:welcome_message}"
      ]
    }
  }
}
```

## Advanced Animation Features

### Multi-Line Animations

Each frame can contain multiple lines:

```json
{
  "animations": {
    "banner": {
      "interval": 40,
      "frames": [
        "&6&l=====================\n&e&lWELCOME TO THE SERVER\n&6&l=====================",
        "&e&l=====================\n&6&lWELCOME TO THE SERVER\n&e&l=====================",
        "&6&l=====================\n&e&lWELCOME TO THE SERVER\n&6&l====================="
      ]
    }
  }
}
```

### Sequential Sets

Create multiple animations that play in sequence:

```json
{
  "animationSets": {
    "server_intro": {
      "animations": ["welcome", "server_info", "rules"],
      "repeat": false,
      "interval": 100
    }
  }
}
```

### Dynamic Frame Generation

Some animations can be generated dynamically:

```json
{
  "animations": {
    "progress_bar": {
      "type": "progress",
      "total": 10,
      "filled": "&a█",
      "empty": "&7█",
      "format": "Loading: {bar} {percent}%",
      "interval": 10
    }
  }
}
```

### Color Cycle Animations

Automatically cycle through colors:

```json
{
  "animations": {
    "rainbow_title": {
      "type": "color_cycle",
      "text": "Welcome to the Server",
      "colors": ["&c", "&6", "&e", "&a", "&b", "&d"],
      "interval": 5,
      "bold": true
    }
  }
}
```

## Animation Management Commands

NeoEssentials provides commands for managing animations:

```
/neoessentials:animation list
/neoessentials:animation view <name>
/neoessentials:animation reload
/neoessentials:animation test <name>
```

## Performance Considerations

- Keep animation intervals reasonable (5+ ticks)
- Avoid excessive animations running simultaneously
- Consider disabling animations for players with low-end devices
- Use the performance settings in `config/neoessentials/config.toml`:

```toml
[performance]
maxConcurrentAnimations = 5
disableAnimationsInHighLoad = true
optimizeAnimationUpdates = true
```

## Creating Effective Animations

### Tips for Good Animations

1. **Keep It Simple**: Avoid overly complex animations that might be distracting
2. **Appropriate Timing**: Use appropriate intervals (5-20 ticks for smooth animations, longer for informational text)
3. **Consistent Style**: Maintain consistent colors and formatting styles
4. **Optimize Frame Count**: Use just enough frames to create the desired effect
5. **Test Performance**: Ensure animations don't impact server performance
6. **Consider All Players**: Make animations accessible to all players including those with accessibility needs

### Example Animation Types

#### Typewriter Effect

```json
{
  "animations": {
    "typewriter": {
      "interval": 5,
      "frames": [
        "&eW",
        "&eWe",
        "&eWel",
        "&eWelc",
        "&eWelco",
        "&eWelcom",
        "&eWelcome",
        "&eWelcome!",
        "&eWelcome!"
      ]
    }
  }
}
```

#### Fading Colors

```json
{
  "animations": {
    "fade": {
      "interval": 10,
      "frames": [
        "&8Welcome to the server!",
        "&7Welcome to the server!",
        "&fWelcome to the server!",
        "&eWelcome to the server!",
        "&6Welcome to the server!",
        "&eWelcome to the server!",
        "&fWelcome to the server!",
        "&7Welcome to the server!"
      ]
    }
  }
}
```

#### Loading Bar

```json
{
  "animations": {
    "loading_bar": {
      "interval": 5,
      "frames": [
        "&8[&a▌&7        &8] &f10%",
        "&8[&a▌▌&7       &8] &f20%",
        "&8[&a▌▌▌&7      &8] &f30%",
        "&8[&a▌▌▌▌&7     &8] &f40%",
        "&8[&a▌▌▌▌▌&7    &8] &f50%",
        "&8[&a▌▌▌▌▌▌&7   &8] &f60%",
        "&8[&a▌▌▌▌▌▌▌&7  &8] &f70%",
        "&8[&a▌▌▌▌▌▌▌▌&7 &8] &f80%",
        "&8[&a▌▌▌▌▌▌▌▌▌&7&8] &f90%",
        "&8[&a▌▌▌▌▌▌▌▌▌▌&8] &f100%"
      ]
    }
  }
}
```

## Troubleshooting

### Common Issues

- **Animation Not Displaying**: Verify the animation name and format
- **Slow Performance**: Reduce animation complexity or increase intervals
- **Animation Flickering**: Check for conflicts with other plugins/mods
- **Text Formatting Issues**: Ensure all color and formatting codes are correct

### Debug Commands

For server admins:

```
/neoessentials:debug animations
/neoessentials:performance animations
```

## Additional Resources

- [Text Formatting Guide](Text-Formatting)
- [Placeholders](Placeholders)
- [JSON Templates Guide](JSON-Templates-Guide)
- [Custom Templates](Custom-Templates)
- [NeoEssentials Discord](https://discord.gg/dUGAQF2Mga) for animation support
