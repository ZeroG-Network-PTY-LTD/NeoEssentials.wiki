# NeoEssentials Documentation

This directory contains documentation for NeoEssentials - a comprehensive server-side essentials mod for NeoForge Minecraft servers.

## User Documentation

### Core Documentation
- [Commands](https://github.com/ZeroG-Network/NeoEssentials/wiki/NeoEssentials-Commands) - Complete command reference with syntax and permissions
- [Permissions](https://github.com/ZeroG-Network/NeoEssentials/wiki/Permissions-System) - Detailed permissions system documentation
- [Storage](https://github.com/ZeroG-Network/NeoEssentials/wiki/Storage-System) - Storage system configuration and information

### Server Information
- [Server Deployment Guide](https://github.com/ZeroG-Network/NeoEssentials/wiki/Server-Deployment-Guide) - Guide for deploying NeoEssentials on a server
- [Server-Side Implementation](https://github.com/ZeroG-Network/NeoEssentials/wiki/Server%E2%80%90Only-Implementation) - Technical details on server-side compatibility
- [Client Compatibility](https://github.com/ZeroG-Network/NeoEssentials/wiki/Client-Compatibility) - Information on client compatibility

## Feature Documentation

### Core Systems
- [Home & Warp System](https://github.com/ZeroG-Network/NeoEssentials/wiki/Home-and-Warp-System) - Information on teleportation systems
- [Kit System](https://github.com/ZeroG-Network/NeoEssentials/wiki/Kit-System) - Information on the kit system

### Configuration
- [Configuration System](https://github.com/ZeroG-Network/NeoEssentials/wiki/Configuration-System) - Details on the configuration system
- [Safe Config Access](SAFE_CONFIG_ACCESS.md) - Information on safely accessing configuration

## Developer Documentation

### Implementation Details
- [Command System Implementation](COMMANDS) - Technical details on command implementation
- [Permission System Implementation](PERMISSIONS_IMPL.md) - Technical details on the permission system
- [Storage System Implementation](STORAGE_IMPL.md) - Technical details on the storage system

### Technical Guides
- [Multi-version Guide](MULTIVERSION_GUIDE.md) - Guide for supporting multiple Minecraft versions
- [Server-Side Test Plan](SERVER_SIDE_TEST_PLAN.md) - Test plan for server-side compatibility

## Release Information

- [Changelog](CHANGELOG.md) - Detailed changelog of all versions
- [Migration Guide](MIGRATION_GUIDE.md) - Guide for migrating from previous versions


### Commands
# NeoEssentials Command Implementation Progress

## Recently Implemented Commands

### Jail Commands
- `/setjail` or `/createjail` - Create a new jail at your current location
- `/deljail` or `/remjail` or `/rmjail` - Remove a jail
- `/jails` - List all available jails
- `/jail` or `/togglejail` - Jail a player at a specific jail with optional time limit
- `/unjail` - Release a player from jail

### PowerTool Commands
- `/powertool` or `/pt` - View powertool information for held item
- `/powertool -c` or `/pt -c` - Clear powertool binding from held item
- `/powertool -a` or `/pt -a` - List all your powertools
- `/powertool -r` or `/pt -r` - Clear all your powertool bindings
- `/powertool -e <true/false>` or `/pt -e <true/false>` - Enable or disable powertools
- `/powertool -t` or `/pt -t` - Toggle powertools on/off
- `/powertool <command>` or `/pt <command>` - Bind a command to the held item

### Mail Commands
- `/mail` - Show mail summary
- `/mail read` - Read all mail messages
- `/mail read <index>` - Read a specific mail message
- `/mail clear` - Delete all mail messages
- `/mail delete <index>` - Delete a specific mail message
- `/mail send <player> <message>` - Send mail to a player

### Utility Commands
- `/jump` or `/j` - Jump to the block you're looking at (with collision detection)

### UI Commands
- `/workbench` or `/wb` or `/craft` - Opens a crafting table UI
- `/anvil` - Opens an anvil UI
- `/cartographytable` or `/carttable` - Opens a cartography table UI
- `/grindstone` - Opens a grindstone UI
- `/loom` - Opens a loom UI
- `/smithingtable` or `/smithtable` - Opens a smithing table UI
- `/stonecutter` - Opens a stonecutter UI

## Previously Implemented Commands

### Player Commands
- `/heal` - Heal yourself or another player
- `/feed` - Feed yourself or another player
- `/fly` - Toggle flight mode for yourself or another player
- `/god` - Toggle god mode for yourself or another player
- `/speed` - Change walking or flying speed
- `/ext` - Extinguish players who are on fire

### Messaging Commands
- `/msg` or `/tell` or `/w` - Send private messages to players
- `/r` or `/reply` - Reply to the last received message
- `/msgtoggle` - Toggle receiving private messages
- `/rtoggle` - Toggle between replying to last sender or last recipient
- `/socialspy` - Toggle seeing other players' private messages
- `/broadcast` or `/bc` - Broadcast a message to the server

### Moderator Commands
- `/ban` - Ban a player
- `/unban` - Unban a player
- `/tempban` - Temporarily ban a player
- `/banip` - Ban an IP address
- `/unbanip` - Unban an IP address
- `/kick` - Kick a player
- `/mute` - Mute a player

### AFK Commands
- `/afk` - Mark yourself as away from keyboard
- `/afkautotoggle` - Toggle automatic AFK detection
- `/afktime` - Set the time after which a player is considered AFK
- `/back` - Return to your previous location

### Vanish Commands
- `/vanish` or `/v` - Hide yourself from other players

## Currently WIP Commands

### Item Commands (WIP)
- `/item` or `/i` - Spawn items - *Waiting on CommandBuildContext issue resolution*
- `/repair` or `/fix` - Repair items - *Waiting on CommandBuildContext issue resolution*

## All Planned Commands Implemented!
All core commands from EssentialsX have been implemented except for those requiring CommandBuildContext.

## Feature Status

- ✅ Home system
- ✅ Warp system
- ✅ Teleportation commands
- ✅ AFK tracking
- ✅ Vanish system
- ✅ UI commands
- ✅ Basic player management
- ✅ Chat and messaging system
- ✅ Basic moderation tools
- ✅ Jail system
- ✅ Mail system
- ✅ PowerTool system
- ⏳ Economy system (basic implementation)
- ⏳ Kit system (basic implementation)

## Next Steps

1. Complete ItemCommands implementation when CommandBuildContext issue is resolved
2. Expand permission checks and integration with LuckPerms/FTB Ranks
3. Improve configuration options
4. Extend documentation



