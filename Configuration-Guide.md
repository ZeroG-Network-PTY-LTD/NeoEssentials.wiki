# Configuration System

## Overview

NeoEssentials uses a flexible and comprehensive configuration system that allows server administrators to customize all aspects of the mod. The configuration system is split between TOML files for basic settings and JSON files for more complex templates and structures.

## Configuration Files Structure

The configuration files are organized in two main directories:

### `config/neoessentials/`

This directory contains all TOML configuration files for basic settings:

- `general.toml` - Core mod settings and global configurations
- `tablist.toml` - Basic tablist settings
- `economy.toml` - Economy system settings
- `teleport.toml` - Teleportation system settings
- `homes.toml` - Home system settings
- `warps.toml` - Warp system settings
- `kits.toml` - Kit system settings
- `chat.toml` - Chat system settings
- `permissions.toml` - Permission system settings

### `neoessentials/`

This directory contains JSON templates and more complex configurations:

- `templates.json` - Tablist templates and boss bar settings
- `animations.json` - Animation configurations for tablist
- `economy-data.json` - Economy data and transaction history
- `homes/` - Directory for player homes data
- `warps/` - Directory for server warps data
- `kits/` - Directory for kit definitions

## Configuration Format

### TOML Configuration

TOML (Tom's Obvious, Minimal Language) is used for basic settings. It has a simple, readable format:

```toml
# This is a comment
[section]
setting = "value"
number = 100
boolean = true

[section.subsection]
nested_setting = "value"
```

### JSON Configuration

JSON (JavaScript Object Notation) is used for more complex settings, templates, and data storage:

```json
{
  "templates": {
    "headers": [
      "Header template 1",
      "Header template 2"
    ],
    "footers": [
      "Footer template 1",
      "Footer template 2"
    ]
  },
  "settings": {
    "option1": "value1",
    "option2": 100,
    "option3": true
  }
}
```

## Configuration Files

### general.toml

This file contains core settings for the mod:

```toml
[general]
# Whether to show the mod loaded message at startup
showLoadMessage = true

# Debug mode (provides more detailed logging)
debug = false

# Whether to check for updates
checkForUpdates = true

# Default language (en_us, de_de, etc.)
language = "en_us"

# Prefix for all mod messages
messagePrefix = "&8[&bNeoEssentials&8] "

# Whether to integrate with other permission systems
useExternalPermissions = true

# Whether to allow operators to bypass permission checks
operatorsOverridePermissions = true

[logging]
# Logging level (OFF, ERROR, WARN, INFO, DEBUG, TRACE)
level = "INFO"

# Whether to log commands to a file
logCommands = true

# Whether to log economy transactions to a file
logTransactions = true

# Directory for logs
logDirectory = "logs/neoessentials"
```

### JSON Templates

The JSON template files provide more complex configurations:

```json
{
  "templates": {
    "headers": [
      "&6&l✦ &b&lNeoEssentials Server &6&l✦ \n&eWelcome, &a%player%&e!",
      "&eOnline players: &a%online%/%max% \n&eServer time: &a%time%"
    ],
    "footers": [
      "&eBalance: &a%balance% coins",
      "&eWebsite: &awww.example.com"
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
    }
  }
}
```

## Configuration Management

NeoEssentials provides several ways to manage configurations:

### In-Game Configuration

Many settings can be configured in-game using administrative commands:

- `/ne config reload` - Reload all configurations
- `/ne config edit <file>` - Edit a configuration file
- `/ne config list` - List all configuration files
- `/ne config get <file> <path>` - Get a specific configuration value
- `/ne config set <file> <path> <value>` - Set a specific configuration value

### Automatic Reloading

Some configuration files support automatic reloading when changes are detected:

```toml
[config]
# Whether to automatically reload when the file changes
autoReload = true

# How often to check for changes (in seconds)
autoReloadInterval = 30
```

### Configuration Validation

NeoEssentials validates all configuration files when loading them and provides detailed error messages if there are issues. This helps prevent configuration errors from causing server problems.

### Default Configurations

Default configurations are generated when the mod is first installed or when a configuration file is missing. These defaults provide a good starting point and are well-commented to explain all options.

## Migration from TOML to JSON

For complex configurations like tablist templates, NeoEssentials has migrated from TOML to JSON format. This migration happens automatically, but you can also manually migrate:

1. Copy the templates from your existing TOML files
2. Create the appropriate JSON file in the `neoessentials/` directory
3. Paste and format the templates as JSON
4. Reload the configuration with `/ne config reload`

## Example Configuration Scenarios

### Basic Server Setup

For a simple server, focus on these configuration files:

- `general.toml` - Core settings
- `tablist.toml` - Basic tablist settings
- `templates.json` - Customize headers and footers
- `economy.toml` - Set up basic economy
- `homes.toml` - Configure home limits
- `warps.toml` - Set up warps

### Large Server Network

For a large server network:

- Use shared configuration files for consistent settings
- Customize templates per server while keeping core settings consistent
- Set up group-specific templates for different player ranks
- Configure integration with other permission and economy systems
- Use more advanced features like custom animations and placeholders

## Best Practices

1. **Make backups**: Always back up configuration files before making significant changes
2. **Use version control**: Consider keeping configurations in a Git repository
3. **Comment your changes**: Add comments in TOML files to document changes
4. **Start small**: Begin with the default configuration and make incremental changes
5. **Test changes**: Test configuration changes on a development server first
6. **Use the reload command**: Always reload configurations after manual changes

## Troubleshooting

Common configuration issues:

1. **Invalid syntax**: Ensure TOML and JSON files follow correct syntax rules
2. **Permission issues**: Check file permissions if the mod can't write to configuration files
3. **Reload failures**: If reload fails, check console for detailed error messages
4. **Missing placeholders**: Verify placeholder syntax (usually `%placeholder%`)
5. **Color code issues**: Ensure color codes are properly formatted (e.g., `&a` or `#RRGGBB`)
