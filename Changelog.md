# NeoEssentials Changelog

This document contains all notable changes to the NeoEssentials mod across different versions.

![Updates Icon](../images/icons/updates.png)

## Version 1.0.1 (Current)

**Release Date:** July 5, 2025

### Major Changes
- Added support for YAML format in tablist templates and animations
- Migrated tablist configuration system from TOML to JSON/YAML
- Added advanced placeholder system with conditional formatting

### Features
- New JSON and YAML configuration system for templates and animations
- Automatic migration from TOML to JSON for existing configurations
- Enhanced placeholder support in tablist headers and footers
- Added 15+ new built-in placeholders for server statistics
- New animation effects for tablist headers and footers
- Support for multi-world configuration in tablist display

### Bug Fixes
- Fixed issue with long player names in tablist display
- Resolved memory leak in animation system
- Fixed compatibility issue with other tablist-modifying mods
- Addressed synchronization issues in multi-server environments
- Fixed placeholder parsing for special characters

### API Changes
- Added TemplateManager API for custom template handling
- Extended AnimationManager for programmatic animation creation
- Deprecated TablistTomlConfig in favor of new JSON/YAML system
- Added JSON/YAML utility classes for extension developers

### Documentation
- Comprehensive migration guide for TOML to JSON/YAML
- Updated all wiki pages to reflect new configuration system
- Added example templates and animations in both JSON and YAML
- New developer documentation for tablist API

## Version 1.0.0 (Initial Release)

**Release Date:** June 1, 2025

### Features
- Core NeoEssentials framework
- Complete tablist customization system
- Economy system with transaction support
- Home system with multiple home support
- Warp system with permission-based access
- Kit system with cooldowns and permissions
- Permission system with LuckPerms integration
- Player and server management commands
- JSON configuration for all systems
- Placeholder support throughout the mod
- NeoForge 1.21.1 compatibility
- Developer API for extensions

### Systems
- **Tablist System**: Custom headers, footers, and boss bars
- **Economy System**: Balance management, transactions, shop support
- **Home System**: Multiple home teleportation with management
- **Warp System**: Public and permission-based teleportation points
- **Kit System**: Customizable item packages with cooldowns
- **Permission System**: Comprehensive permission management
- **Command System**: Essential server and player commands

### Technical
- Efficient data storage system
- Performance-optimized for large servers
- Multi-platform support (singleplayer and dedicated servers)
- Developer API for all major systems
- Extensive documentation and examples

## Pre-release Versions

### Beta 0.9.0

**Release Date:** May 15, 2025

- First public beta release
- Core systems implementation
- Basic documentation
- Limited API functionality
- NeoForge 1.21.1 (snapshot) compatibility

### Alpha 0.5.0

**Release Date:** April 10, 2025

- Internal testing version
- Initial implementation of core systems
- Developer-only release
- Limited feature set
- Experimental API design

---

*This changelog is maintained by the NeoEssentials development team. For more details on any release, check the [GitHub repository](https://github.com/ZeroG-Network/NeoEssentials).*
