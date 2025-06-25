# Color and Formatting Guide

## Overview

NeoEssentials supports rich text formatting in all text elements, including headers, footers, messages, and boss bars. This guide explains how to use color codes, RGB colors, gradients, and special formatting options in your server.

## Color Codes

### Legacy Minecraft Color Codes

NeoEssentials supports the traditional Minecraft color codes using the `&` symbol:

| Code | Color/Format | Example | Description |
|------|-------------|---------|-------------|
| `&0` | Black | <span style="color:#000000">Text</span> | Black text |
| `&1` | Dark Blue | <span style="color:#0000AA">Text</span> | Dark blue text |
| `&2` | Dark Green | <span style="color:#00AA00">Text</span> | Dark green text |
| `&3` | Dark Aqua | <span style="color:#00AAAA">Text</span> | Dark cyan text |
| `&4` | Dark Red | <span style="color:#AA0000">Text</span> | Dark red text |
| `&5` | Dark Purple | <span style="color:#AA00AA">Text</span> | Dark purple text |
| `&6` | Gold | <span style="color:#FFAA00">Text</span> | Gold text |
| `&7` | Gray | <span style="color:#AAAAAA">Text</span> | Gray text |
| `&8` | Dark Gray | <span style="color:#555555">Text</span> | Dark gray text |
| `&9` | Blue | <span style="color:#5555FF">Text</span> | Blue text |
| `&a` | Green | <span style="color:#55FF55">Text</span> | Green text |
| `&b` | Aqua | <span style="color:#55FFFF">Text</span> | Aqua text |
| `&c` | Red | <span style="color:#FF5555">Text</span> | Red text |
| `&d` | Light Purple | <span style="color:#FF55FF">Text</span> | Light purple text |
| `&e` | Yellow | <span style="color:#FFFF55">Text</span> | Yellow text |
| `&f` | White | <span style="color:#FFFFFF">Text</span> | White text |

### Formatting Codes

These codes provide special text formatting:

| Code | Format | Description |
|------|--------|-------------|
| `&l` | **Bold** | Makes text bold |
| `&m` | ~~Strikethrough~~ | Adds strikethrough to text |
| `&n` | <u>Underline</u> | Underlines text |
| `&o` | *Italic* | Makes text italic |
| `&k` | Obfuscated | Makes text appear as random characters |
| `&r` | Reset | Resets all formatting and color |

### RGB Colors (Hex Colors)

NeoEssentials supports full RGB color using hex codes:

```
&#RRGGBB format
```

Examples:
- `&#FF0000` - Bright red
- `&#00FF00` - Bright green
- `&#0000FF` - Bright blue
- `&#FF00FF` - Pink
- `&#FFA500` - Orange

Usage:
```
&#FF0000This is red text
```

## Gradients

NeoEssentials supports gradient colors in text using the following formats:

### Simple Gradient

```
<gradient:#startColor:#endColor>Text</gradient>
```

Example:
```
<gradient:#FF0000:#0000FF>This text transitions from red to blue</gradient>
```

### Multi-Stop Gradient

```
<gradient:#color1:#color2:#color3>Text</gradient>
```

Example:
```
<gradient:#FF0000:#00FF00:#0000FF>This text transitions through red, green, and blue</gradient>
```

### Rainbow Gradient

```
<rainbow>Rainbow Text</rainbow>
```

### Custom Rainbow

```
<rainbow:speed>Rainbow Text</rainbow>
```

Where `speed` is a value between 1-10 (default is 1).

## Animations

NeoEssentials supports various text animations:

### Color Animations

```
<animate:type:duration>Text</animate>
```

Animation types:
- `pulse` - Color pulses from one shade to another
- `flash` - Flashes between two colors
- `fade` - Smoothly fades between colors
- `rainbow` - Cycles through rainbow colors

Examples:
```
<animate:pulse:1000:#FF0000:#0000FF>Pulsing Text</animate>
<animate:rainbow:2000>Rainbow Text</animate>
```

### Text Animations

```
<textanimate:type:speed>Text</textanimate>
```

Animation types:
- `type` - Typing animation
- `scroll` - Scrolling text
- `wave` - Wave effect through text
- `bounce` - Bouncing letters

## Using in JSON Templates

When using these formatting codes in JSON templates, you must properly escape the quotes:

```json
{
  "templates": {
    "headers": [
      "&6&l✦ &b&lNeoEssentials Server &6&l✦ \n&eWelcome, &a%player%&e!",
      "<gradient:#FF0000:#0000FF>Welcome to the server!</gradient>"
    ]
  }
}
```

## Multi-Line Text

You can create multi-line text using the `\n` escape sequence:

```json
{
  "templates": {
    "headers": [
      "&6&l✦ &b&lNeoEssentials Server &6&l✦\n&eWelcome, &a%player%&e!\n&7Online: &f%online%/%max%"
    ]
  }
}
```

## Combining Formats

You can combine different formatting options:

```
&c&lBold Red Text
&#FF00FF&nUnderlined Pink Text
<gradient:#FF0000:#0000FF>&lBold Gradient Text</gradient>
```

## Placeholders

NeoEssentials supports placeholders that are dynamically replaced with values:

```
%player% - Current player name
%online% - Online player count
%max% - Maximum player count
%time% - Current server time
%date% - Current server date
%tps% - Server TPS (ticks per second)
%balance% - Player's economy balance
```

Example with formatting and placeholders:
```
&eWelcome, &a%player%&e! Your balance: &6%balance%
```

## Text Effects

### Hover Effects

In certain contexts, NeoEssentials supports hover effects:

```
<hover:text:Hover tooltip text>Text to hover over</hover>
```

### Click Effects

Click actions can be added to text:

```
<click:command:/help>Click to run command</click>
<click:suggest:/msg %player% >Click to message</click>
<click:url:https://example.com>Visit website</click>
```

## Permissions

Some formatting options can be permission-restricted:

- RGB colors require `neoessentials.formatting.rgb`
- Animations require `neoessentials.formatting.animate`
- Gradients require `neoessentials.formatting.gradient`

## Best Practices

1. **Don't overuse formatting** - Too many colors or effects can make text hard to read
2. **Be consistent** - Use a consistent color scheme across your server
3. **Test your formatting** - Always test how your formatting looks in-game
4. **Consider readability** - Ensure text remains readable with your chosen colors
5. **Use templates for consistency** - Create reusable templates for common elements

## Examples

### Server Header

```json
"headers": [
  "&6&l✦ &b&lNeoEssentials Server &6&l✦\n&eWelcome, &a%player%&e!\n&7Online: &f%online%/%max%"
]
```

### Gradient Footer

```json
"footers": [
  "<gradient:#FF5555:#55FFFF>www.yourserver.com</gradient>\n&7Server time: &f%time%"
]
```

### Animated Boss Bar

```json
"bossbars": {
  "global": [
    {
      "title": "<animate:rainbow:2000>Welcome to the server!</animate>",
      "color": "RED",
      "style": "NOTCHED_10",
      "progress": 1.0
    }
  ]
}
```

### Formatted Kit Description

```json
{
  "name": "starter",
  "displayName": "&a&lStarter Kit",
  "description": "&7Basic items to get you started\n&eContains tools and food",
  "cooldown": 86400
}
```

## Troubleshooting

### Common Issues

1. **Text not showing colors** - Check if the player has permission for that formatting
2. **JSON errors** - Ensure you're properly escaping special characters in JSON
3. **Placeholders not working** - Verify placeholder syntax and availability
4. **Animations not working** - Check if animations are enabled in config

### Example Error Fixes

#### Invalid JSON Escape

Incorrect:
```json
"message": "Welcome to the "best" server!"
```

Correct:
```json
"message": "Welcome to the \"best\" server!"
```

#### Multiple Line Breaks

Incorrect:
```json
"message": "Line 1

Line 2"
```

Correct:
```json
"message": "Line 1\n\nLine 2"
```
