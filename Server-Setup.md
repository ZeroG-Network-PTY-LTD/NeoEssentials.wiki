# Server Deployment Guide

## Overview

This guide provides detailed instructions for deploying and managing NeoEssentials on your Minecraft server. It covers installation, configuration, optimization, and maintenance procedures to ensure smooth operation.

## Installation

### Prerequisites

* A Minecraft server running NeoForge 52.1.1+ (for Minecraft 1.21.1+)
* Java 17 or higher
* At least 4GB RAM allocated to your server
* Server admin/operator privileges

### Basic Installation

1. Download the latest NeoEssentials JAR file from [CurseForge](https://www.curseforge.com/minecraft/mc-mods/neoessentials) or [Modrinth](https://modrinth.com/mod/neoessentials)
2. Place the JAR file in your server's `mods` folder
3. Start or restart your server
4. Verify installation by checking server logs for the NeoEssentials initialization message
5. Use `/ne version` to confirm the mod is loaded correctly

### Recommended Dependencies

For the best experience, consider installing these complementary mods:

* A permissions manager (LuckPerms or FTB Ranks)
* A placeholder API mod (if not using a built-in one)

## Configuration Setup

After installation, NeoEssentials will generate default configurations in these directories:

* `config/neoessentials/` - TOML configuration files
* `neoessentials/` - JSON templates and data files

### Basic Configuration Steps

1. First, configure essential settings in `config/neoessentials/general.toml`
2. Review and adjust system-specific settings:
   * `config/neoessentials/tablist.toml` - Tablist system settings
   * `config/neoessentials/economy.toml` - Economy system settings
   * `config/neoessentials/homes.toml` - Home system settings
   * `config/neoessentials/warps.toml` - Warp system settings
   * `config/neoessentials/kits.toml` - Kit system settings

3. Customize templates and animations in JSON files:
   * `neoessentials/templates.json` - Headers, footers, and boss bars
   * `neoessentials/animations.json` - Custom animations

### Permissions Configuration

Set up permissions using your preferred permission manager:

1. Define your permission groups
2. Assign appropriate NeoEssentials permissions
3. Configure group-specific settings in the appropriate config files

See the [Permissions Documentation](PERMISSIONS.md) for a complete list of permission nodes.

## Optimization

### Performance Settings

For optimal server performance:

```toml
# In general.toml
[performance]
# Reduce update frequency for non-critical systems
tablistUpdateInterval = 2000
economyUpdateInterval = 6000
animationTickRate = 5

# Use asynchronous operations where possible
useAsyncSaving = true
useAsyncLoading = true

# Cache settings
cacheTimeout = 300
cacheSize = 1000
```

### Memory Management

NeoEssentials is designed to be memory-efficient, but for large servers:

1. Increase server heap size appropriate to player count and enabled features
2. Enable periodic cache clearing
3. Use SQL storage for large datasets

### Network Optimization

For busy servers or networks with multiple instances:

```toml
# In general.toml
[network]
# Batch tablist updates to reduce packets
batchTablistUpdates = true
batchSize = 10

# Prioritize packets for visible elements
prioritizeVisible = true

# Compression for large data payloads
usePacketCompression = true
compressionThreshold = 1024
```

## Maintenance

### Backup Procedures

Set up regular backups of your NeoEssentials data:

```toml
# In general.toml
[storage]
# Enable automatic backups
enableBackups = true

# Backup every 24 hours
backupInterval = 1440

# Keep 7 days of backups
backupRetention = 7

# Custom backup location
backupDirectory = "neoessentials/backups"
```

### Update Procedures

When updating NeoEssentials:

1. Back up all configuration and data files
2. Stop your server
3. Replace the NeoEssentials JAR with the new version
4. Start your server
5. Check logs for any migration or update messages
6. Verify functionality of all systems

### Troubleshooting

Common issues and solutions:

1. **Config not applying**: Use `/ne reload` to reload configs
2. **Permission errors**: Check permission node syntax and assignments
3. **Economy issues**: Verify economy storage files are not corrupted
4. **Tablist not showing**: Check if the feature is enabled and templates exist

## Multi-Server Deployment

### Shared Configuration

For server networks using multiple instances:

1. Set up a shared configuration repository
2. Create server-specific config overrides
3. Use a deployment script to distribute configurations

### Synchronized Data

To keep player data synchronized across servers:

1. Configure a central database:

```toml
# In general.toml
[storage]
# Use SQL storage
provider = "sql"

[storage.sql]
# Connection settings for shared database
type = "mysql"
host = "database.example.com"
port = 3306
database = "neoessentials"
username = "minecraft"
password = "secure_password"
```

2. Set appropriate synchronization intervals
3. Configure proper locking mechanisms to prevent data corruption

## Security Considerations

### Permission Security

1. Use the principle of least privilege when assigning permissions
2. Regularly audit permission assignments
3. Use permission timeouts for temporary staff members

### Economy Security

1. Enable transaction logging
2. Set sensible limits on transaction amounts
3. Use notifications for large transactions

### Admin Commands

1. Restrict high-level commands to trusted staff only
2. Enable command logging
3. Use temporary permissions for sensitive operations

## Environment-Specific Deployment

### Development Environment

For testing and development:

```toml
# In general.toml
[development]
# Enable development features
devMode = true

# More verbose logging
logLevel = "DEBUG"

# Reload configs on change
autoReload = true

# Skip data validation for quicker testing
skipValidation = true
```

### Production Environment

For live servers:

```toml
# In general.toml
[development]
# Disable development features
devMode = false

# Normal logging level
logLevel = "INFO"

# Strict data validation
skipValidation = false

# Performance optimizations
enableCaching = true
optimizeMemory = true
```

## Monitoring and Logging

### Log Configuration

Set up proper logging:

```toml
# In general.toml
[logging]
# Log level (OFF, ERROR, WARN, INFO, DEBUG, TRACE)
level = "INFO"

# Log files
logFile = "logs/neoessentials.log"
logRotation = true
logRetention = 7

# Log command usage
logCommands = true

# Log economy transactions
logTransactions = true

# Log errors for player actions
logPlayerErrors = true
```

### Performance Monitoring

Monitor server performance:

1. Use `/ne stats` to view performance metrics
2. Set up JMX monitoring for advanced metrics
3. Configure alert thresholds for performance issues

## Conclusion

Following these deployment guidelines will help ensure your NeoEssentials installation runs smoothly and efficiently. For further assistance, refer to the [Wiki](https://github.com/zerog-project/neoessentials/wiki) or join our [Discord](https://discord.gg/zerogproject) server.

## Appendix: Quick Reference

### Essential Commands

```
/ne reload - Reload all configurations
/ne status - Check system status
/ne version - Check mod version
/ne backup - Create a manual backup
/ne repair - Repair data files
```

### Default Port Usage

```
Economy Web Interface: 8080
API Endpoint: 8081
Metrics: 9100
```

### File Locations

```
Configurations: config/neoessentials/
Templates: neoessentials/
Data Files: neoessentials/
Backups: neoessentials/backups/
Logs: logs/neoessentials/
```
