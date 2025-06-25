# Frequently Asked Questions

This page answers the most common questions about NeoEssentials.

## General Questions

### What is NeoEssentials?
NeoEssentials is a comprehensive server management and quality-of-life mod for Minecraft NeoForge servers. It provides essential commands, utilities, and features to enhance the multiplayer experience.

### What Minecraft versions are supported?
NeoEssentials supports Minecraft 1.21.1+ with NeoForge 52.1.1+.

### Is NeoEssentials compatible with Fabric or Forge?
NeoEssentials is specifically designed for NeoForge. There are no plans for Fabric or legacy Forge versions.

### Is NeoEssentials free to use?
Yes, NeoEssentials is completely free and open source under the MIT license.

### Where can I download NeoEssentials?
You can download NeoEssentials from:
- [CurseForge](https://www.curseforge.com/minecraft/mc-mods/neoessentials)
- [Modrinth](https://modrinth.com/mod/neoessentials)
- [GitHub Releases](https://github.com/ZeroG-Network/NeoEssentials/releases)

## Features & Configuration

### What features does NeoEssentials include?
NeoEssentials includes:
- Enhanced Tablist System
- Home & Warp System
- Economy System
- Kit System
- Moderation Tools
- Permission Integration
- And many more utilities

### How do I configure NeoEssentials?
Configuration files are located in:
- `config/neoessentials/` - TOML config files for basic settings
- `neoessentials/` - JSON/YML files for templates and animations

See the [Configuration Guide](Configuration-Guide) for detailed information.

### Does NeoEssentials support custom placeholders?
Yes, NeoEssentials supports custom placeholders through its API. See the [Custom Placeholders](Custom-Placeholders) guide for more information.

### Can I customize the tablist?
Yes, the tablist is highly customizable with JSON or YML templates. You can add custom headers, footers, animations, and boss bars. See the [JSON Templates Guide](JSON-Templates-Guide) for details.

## Commands & Permissions

### What commands are available?
NeoEssentials includes over 50 essential commands for both players and administrators. See the [Commands Reference](Commands-Reference) for a complete list.

### How do permissions work?
NeoEssentials integrates with permission mods like LuckPerms and FTB Ranks. All permissions follow the format `neoessentials.command.commandname`. See the [Permissions Guide](Permissions-Guide) for details.

### Can I disable specific commands?
Yes, any command can be enabled or disabled in the `config/neoessentials/commands.toml` file.

## Economy System

### How does the economy system work?
NeoEssentials includes a complete economy system with player balances, transactions, and shop integration. See the [Economy System](Economy-System) guide for details.

### Can NeoEssentials integrate with other economy mods?
Yes, NeoEssentials can integrate with other economy mods through its API. See the [API Documentation](API-Documentation) for implementation details.

### How are player balances stored?
Player balances can be stored in:
- JSON files (default)
- SQLite database
- MySQL/MariaDB database

Configure storage options in `config/neoessentials/economy.toml`.

## Home & Warp System

### How many homes can players have?
The number of homes is permission-based. Configure limits with permissions like `neoessentials.limit.homes.5` for 5 homes or `neoessentials.limit.homes.unlimited` for unlimited homes.

### Can I set cooldowns for teleportation?
Yes, cooldowns can be configured in `config/neoessentials/teleport.toml` for homes, warps, and other teleportation commands.

### How do I create a warp?
Admins can create warps using `/setwarp <name>` and players can teleport to them with `/warp <name>` if they have permission.

## Technical Questions

### Does NeoEssentials work in singleplayer?
Yes, but it's primarily designed for multiplayer servers. Some features may have limited functionality in singleplayer.

### Will NeoEssentials conflict with other mods?
NeoEssentials is designed to be compatible with most mods. However, conflicts may occur with other server utility mods that provide similar functionality.

### Does NeoEssentials impact server performance?
NeoEssentials is optimized for minimal performance impact. Even on large servers with many players, the performance overhead should be negligible.

### Can I use NeoEssentials in a modpack?
Yes, NeoEssentials can be included in modpacks, subject to the terms of the MIT license.

## Support & Development

### How do I report a bug?
Report bugs on our [GitHub Issues](https://github.com/ZeroG-Network/NeoEssentials/issues) page. Please include detailed information about the issue, steps to reproduce, and relevant logs.

### How can I request a feature?
Feature requests can be submitted on our [GitHub Issues](https://github.com/ZeroG-Network/NeoEssentials/issues) page or discussed on our [Discord server](https://discord.gg/dUGAQF2Mga).

### How can I contribute to NeoEssentials?
Contributions are welcome! See our [Contributing Guide](Contributing-Guide) for more information about how to contribute code, documentation, or translations.

### Where can I get support?
Support is available on our [Discord server](https://discord.gg/dUGAQF2Mga) or through [GitHub Issues](https://github.com/ZeroG-Network/NeoEssentials/issues).

## Migration & Compatibility

### Can I migrate from EssentialsX or other essentials mods?
There's no direct migration tool, but many features are similar. See our [Migration Guide](Migration-Guide) for tips on moving from other essentials mods.

### Is NeoEssentials compatible with permission plugins?
Yes, NeoEssentials works with permission mods that implement the Forge/NeoForge permission API, such as LuckPerms and FTB Ranks.

### Will my configuration break when updating NeoEssentials?
We strive to maintain backward compatibility between versions. If breaking changes are necessary, we provide migration guides and tools to help update your configuration.
