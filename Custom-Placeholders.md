
# NeoEssentials Custom Placeholder System

This guide covers the custom placeholder system in NeoEssentials 1.0.2 which allows you to create dynamic, animated, and conditional placeholders for use in tablist displays, messages, and other text content.

---

## 📋 System Overview

### Key Features
- **Static Placeholders** - Simple text replacement with nested placeholder support
- **Animated Placeholders** - Cycling frames with configurable intervals 
- **Conditional Placeholders** - Dynamic content based on conditions and logic
- **Nested Processing** - Support for placeholders within placeholders
- **Real-time Updates** - Animation system with efficient tick-based updates
- **JSON Configuration** - Easy-to-edit configuration file structure

### Architecture
The custom placeholder system is managed by:
- **PlaceholderManager** - Central processing and registration engine
- **CustomPlaceholderConfig** - JSON configuration structure
- **AnimatedPlaceholder** - Frame-based animation implementation
- **CustomAnimatedPlaceholder** - Nested placeholder support for animations

---

## ⚙️ Configuration File

Custom placeholders are defined in: `config/neoessentials/customPlaceholders.json`

### Basic Structure
```json
{
  "customPlaceholders": {
    "placeholder_name": {
      "type": "static|animated|conditional",
      "value": "static_value",
      "frames": ["frame1", "frame2", "frame3"],
      "condition": "condition_expression", 
      "trueValue": "true_result",
      "falseValue": "false_result",
      "interval": 1.0
    }
  }
}
```

---

## 🎯 Placeholder Types

### Static Placeholders
Simple text replacement with support for nested placeholders:

```json
{
  "welcome_message": {
    "type": "static",
    "value": "&6Welcome to &bNeoEssentials &6Server, ${player_name}!"
  },
  "server_info": {
    "type": "static", 
    "value": "&7Players: &e${server_players}&7/&e${server_max_players} &7| TPS: &a${server_tps}"
  }
}
```

### Animated Placeholders
Cycling through multiple frames with configurable timing:

```json
{
  "server_status_animation": {
    "type": "animated",
    "frames": [
      "&a● &fOnline",
      "&e● &fOnline", 
      "&6● &fOnline",
      "&c● &fOnline"
    ],
    "interval": 1.0
  },
  "loading_dots": {
    "type": "animated",
    "frames": [
      "&7Loading.",
      "&7Loading..",
      "&7Loading...",
      "&7Loading"
    ],
    "interval": 0.5
  }
}
```

### Conditional Placeholders
Dynamic content based on conditions:

```json
{
  "tps_indicator": {
    "type": "conditional",
    "condition": "${server_tps} >= 18.0",
    "trueValue": "&a⚡ &f${server_tps} TPS",
    "falseValue": "&c⚡ &f${server_tps} TPS"
  },
  "ping_colored": {
    "type": "conditional", 
    "condition": "${player_ping} < 100",
    "trueValue": "&a${player_ping}ms",
    "falseValue": "&c${player_ping}ms"
  }
}
```

---

## 📊 Advanced Examples

### Performance Bar Animation
```json
{
  "performance_bar": {
    "type": "animated",
    "frames": [
      "&a▓▓▓▓▓▓▓▓▓▓ &f100%",
      "&a▓▓▓▓▓▓▓▓▓&7▒ &f90%",
      "&e▓▓▓▓▓▓▓▓&7▒▒ &f80%", 
      "&6▓▓▓▓▓▓▓&7▒▒▒ &f70%",
      "&c▓▓▓▓▓&7▒▒▒▒▒ &f50%"
    ],
    "interval": 2.0
  }
}
```

### Complex Conditional Logic
```json
{
  "player_status_complex": {
    "type": "conditional",
    "condition": "${ftb_has_team} == true", 
    "trueValue": "${ftb_rank_prefix}${player_name} &7[${ftb_team_display_name}]",
    "falseValue": "${prefix}${player_name}"
  },
  "health_indicator": {
    "type": "conditional",
    "condition": "${player_health} > 15",
    "trueValue": "&a❤ Healthy (${player_health}/20)",
    "falseValue": "&c❤ Critical (${player_health}/20)"
  }
}
```

### Rainbow Animation
```json
{
  "rainbow_star": {
    "type": "animated", 
    "frames": [
      "&c★",
      "&6★",
      "&e★", 
      "&a★",
      "&b★",
      "&9★",
      "&5★"
    ],
    "interval": 0.3
  }
}
```

---

## 🔄 Usage in Systems

### Tablist Integration
Custom placeholders work seamlessly in tablist configurations:

```json
{
  "header": [
    "&6${server_status_animation}",
    "&7Welcome ${player_name}!",
    "${tps_indicator}"
  ],
  "footer": [
    "${performance_bar}",
    "&7${rainbow_star} &eHave fun! &7${rainbow_star}"
  ]
}
```

### Message Integration
Use custom placeholders in any message or text content:

```
/msg player Welcome! ${server_status_animation} - ${tps_indicator}
```

---

## ⚡ Performance Features

### Animation System
- **Tick-Based Updates** - Animations update on server tick for smooth performance
- **Interval Control** - Configurable timing intervals for each animated placeholder
- **Efficient Processing** - Only active placeholders consume processing time
- **Automatic Refresh** - TabList automatically refreshes when animated placeholders update

### Nested Placeholder Support
- **Deep Processing** - Placeholders within placeholder results are processed
- **Recursive Resolution** - Complex nested structures are fully resolved
- **Context Preservation** - Player and server context maintained through all levels

---

## 🔧 Configuration Commands

### Reload Custom Placeholders
```bash
/config reload          # Reloads all configuration including custom placeholders
/placeholder reload     # Reload custom placeholders specifically  
```

### Test Placeholders
```bash
/placeholder test "Testing: ${custom_placeholder_name}"
/placeholder list       # List all available placeholders including custom ones
```

---

## 📝 Best Practices

### Performance Optimization
1. **Reasonable Intervals** - Use intervals of 0.5s or higher for animations
2. **Limit Complexity** - Avoid deeply nested conditional logic
3. **Frame Count** - Keep animated placeholder frame counts reasonable (2-10 frames)
4. **Condition Efficiency** - Use simple conditions for better performance

### Content Design
1. **Color Consistency** - Use consistent color schemes across related placeholders
2. **Visual Hierarchy** - Design animations that don't distract from important information
3. **Fallback Values** - Always provide meaningful fallback values for conditionals
4. **Context Awareness** - Consider the context where placeholders will be displayed

---

## 🔍 Troubleshooting

### Common Issues

#### Placeholder Not Working
- Verify JSON syntax is valid
- Check placeholder name spelling and casing
- Ensure placeholder type is correctly specified
- Use `/config reload` after making changes

#### Animation Not Updating
- Check that interval value is greater than 0
- Verify frames array contains multiple entries
- Confirm TabList refresh is working properly
- Check server logs for animation errors

#### Conditional Logic Errors
- Validate condition syntax matches supported operators
- Ensure referenced placeholders exist and return valid values
- Test with simple conditions first, then add complexity
- Check falseValue is specified for all conditionals

---

## 📚 Related Documentation

- [Placeholders Guide](Placeholders) - Complete placeholder system documentation
- [Tablist Configuration](Tablist) - Using custom placeholders in tablist
- [Configuration Guide](Configuration) - Overall configuration management
- [API Documentation](API_DOCUMENTATION) - Developer integration

---