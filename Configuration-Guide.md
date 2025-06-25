# Configuration Guide

This guide explains how to configure NeoEssentials to fit your server's needs.

## Configuration Files

NeoEssentials uses a hybrid configuration system:

1. **TOML Configs**: Located in `config/neoessentials/` directory
   - Basic settings and system toggles
   - File-based storage settings

2. **JSON/YML Templates**: Located in `neoessentials/` directory (server root)
   - Complex data structures
   - Template configurations
   - Animation settings

## Main Configuration Files

| File | Location | Purpose |
|------|----------|---------|
| `general.toml` | `config/neoessentials/` | Core settings and feature toggles |
| `economy.toml` | `config/neoessentials/` | Economy system configuration |
| `homes.toml` | `config/neoessentials/` | Home system settings |
| `warps.toml` | `config/neoessentials/` | Warp system settings |
| `kits.toml` | `config/neoessentials/` | Kit system configuration |
| `tablist.toml` | `config/neoessentials/` | Basic tablist settings |
| `templates.json`/`yml` | `neoessentials/` | Tablist templates and boss bars |
| `animations.json`/`yml` | `neoessentials/` | Custom animations |

## Configuration Reload

Many settings can be reloaded without restarting your server:

```
/neoessentials reload
```

To reload a specific system:

```
/neoessentials reload [system]
```

Where `[system]` can be: general, economy, homes, warps, kits, tablist, templates, or animations.

## File Format Support

NeoEssentials supports both JSON and YAML formats for template configuration:

- JSON files: `templates.json`, `animations.json`
- YAML files: `templates.yml`, `animations.yml`

If both formats exist, JSON takes precedence. For more information, see:
- [JSON Templates](JSON-Templates)
- [YML Configuration](YML-Configuration)

## Configuration Backups

NeoEssentials automatically backs up configuration files before making changes:

- Backups are stored in `config/neoessentials/backups/`
- Files are timestamped for easy identification
- Use `/neoessentials config restore [filename]` to restore a backup

## Advanced Configuration

For advanced configuration topics, see:

- [Custom Templates](Custom-Templates)
- [Placeholder Guide](Placeholders)
- [Integration Settings](Mod-Compatibility)
- [Performance Tuning](Performance-Optimization)

## Need Help?

If you need assistance with configuration:

- Visit our [Discord server](https://discord.gg/dUGAQF2Mga)
- Check the [Troubleshooting Guide](Troubleshooting)
- Open an [issue on GitHub](https://github.com/ZeroG-Network/NeoEssentials/issues)
