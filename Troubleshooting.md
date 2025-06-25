# Troubleshooting

This guide will help you diagnose and fix common issues with NeoEssentials.

## Common Issues

### Installation Issues

| Issue | Solution |
|-------|----------|
| **Mod won't load** | Ensure you're using compatible versions of Minecraft and NeoForge (NeoForge 52.1.1+ for Minecraft 1.21.1+). |
| **Missing dependencies** | Check if required libraries are installed. NeoEssentials is standalone but may need permission mods for full functionality. |
| **Class not found errors** | This usually indicates version incompatibility. Verify you're using the correct version for your Minecraft/NeoForge setup. |

### Configuration Issues

| Issue | Solution |
|-------|----------|
| **Config files not generating** | Ensure the server has write permissions to the `config` directory. Try restarting the server. |
| **Changes not applying** | Use `/neoessentials reload` to reload the configuration. Some changes may require a server restart. |
| **JSON parse errors** | Validate your JSON syntax using an online validator like [jsonlint.com](https://jsonlint.com). Common issues include missing commas or extra commas. |
| **YML parse errors** | Validate your YAML syntax using a tool like [yamllint.com](http://www.yamllint.com). Pay attention to indentation and spaces. |

### Permission Issues

| Issue | Solution |
|-------|----------|
| **Commands not working** | Check if the player has the right permissions. Use `/lp user <player> permission info` (LuckPerms) to verify. |
| **Permission mod not detected** | Ensure your permission mod is compatible. NeoEssentials supports LuckPerms, FTB Ranks, and other Forge/NeoForge permission API implementations. |
| **Group-specific templates not showing** | Verify group names in templates.json match exactly with your permission system's group names (case-sensitive). |

### Economy Issues

| Issue | Solution |
|-------|----------|
| **Balances not saving** | Check that the economy storage is properly configured and the server has write permissions to the storage location. |
| **Balance placeholders not working** | Ensure the economy system is enabled in the config and properly initialized. |
| **Transaction failures** | Look for error messages in the server log that might indicate the cause of transaction failures. |

### Tablist Issues

| Issue | Solution |
|-------|----------|
| **Headers/footers not showing** | Verify your templates.json/yml file has valid entries and is in the correct location. |
| **Animations not working** | Check animations.json/yml for correct format. Make sure animations are properly referenced in templates. |
| **Placeholder values not showing** | Some placeholders might be mod-specific. Ensure you have all required dependencies. |
| **Boss bars not appearing** | Check that boss bars are enabled in tablist.toml and correctly configured in templates.json. |

### Home/Warp Issues

| Issue | Solution |
|-------|----------|
| **Homes not saving** | Check storage configuration and file permissions. Try setting a home with `/sethome` again. |
| **Warps not working** | Ensure warp points are properly set up and that players have the correct permissions. |
| **Teleport failures** | Some teleports may fail due to safety checks. Configure teleport safety options in the config. |

## Server Log Analysis

When troubleshooting, always check the server logs in `logs/latest.log` for error messages related to NeoEssentials. Look for lines containing:

- `[NeoEssentials]`
- `ERROR` or `WARN`
- Java exceptions or stack traces

## Diagnostic Commands

Use these commands to diagnose issues:

```
/neoessentials debug info    - Shows system information
/neoessentials debug config  - Displays configuration status
/neoessentials debug perms   - Shows permission information
/neoessentials debug storage - Tests storage systems
```

## Configuration Validation

Run the validation tool to check your configuration files:

```
/neoessentials validate
```

This will scan all configuration files and report any issues.

## Resetting to Defaults

If you're experiencing persistent issues, you can reset to default configurations:

1. Stop the server
2. Rename or delete the affected config files
3. Start the server - new default files will be generated

## Common File Locations

| Issue Type | Files to Check |
|------------|----------------|
| **Basic Settings** | `config/neoessentials/*.toml` |
| **Templates** | `neoessentials/templates.json` or `templates.yml` |
| **Animations** | `neoessentials/animations.json` or `animations.yml` |
| **Player Data** | `data/neoessentials/players/` |
| **Economy Data** | `data/neoessentials/economy/` |
| **Home Data** | `data/neoessentials/homes/` |
| **Warp Data** | `data/neoessentials/warps/` |

## Getting Help

If you're still experiencing issues:

1. **Discord Support**: Join our [Discord server](https://discord.gg/dUGAQF2Mga) for live support.
2. **GitHub Issues**: Create an issue on our [GitHub repository](https://github.com/ZeroG-Network/NeoEssentials/issues) with detailed information about your problem.
3. **Server Logs**: Always include relevant parts of your server logs when seeking help.

## Advanced Troubleshooting

For advanced users:

1. **Debug Mode**: Enable debug logging in `config/neoessentials/general.toml`:
   ```toml
   [logging]
   enableDebugLogging = true
   ```

2. **Profiling**: Enable performance profiling:
   ```toml
   [performance]
   enableProfiling = true
   ```

3. **Test Server**: Set up a separate test server to isolate issues before applying changes to your main server.
