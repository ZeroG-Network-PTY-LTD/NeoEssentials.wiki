# Performance Optimization

This guide provides optimization tips and techniques to ensure your NeoForge server with NeoEssentials runs smoothly, even with many players online.

## Hardware Recommendations

For optimal performance, we recommend:

- **CPU**: 4+ cores with high single-thread performance (3.5GHz+)
- **RAM**: 8GB minimum (16GB+ recommended for larger servers)
- **Storage**: SSD storage for world data
- **Network**: 100+ Mbps upload/download for 20+ players
- **Operating System**: Linux is recommended for server hosting (Ubuntu/Debian)

## Server Launch Options

### Java Arguments

Add these JVM arguments to your server start script for better performance:

```
java -Xms4G -Xmx4G -XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200 -XX:+UnlockExperimentalVMOptions -XX:+DisableExplicitGC -XX:+AlwaysPreTouch -XX:G1HeapWastePercent=5 -XX:G1MixedGCCountTarget=4 -XX:G1MixedGCLiveThresholdPercent=90 -XX:G1RSetUpdatingPauseTimePercent=5 -XX:SurvivorRatio=32 -XX:+PerfDisableSharedMem -XX:MaxTenuringThreshold=1 -Dusing.aikars.flags=https://mcflags.emc.gs -Daikars.new.flags=true -jar forge-server.jar nogui
```

Adjust the `-Xms` and `-Xmx` values based on your available memory.

## NeoEssentials Configuration Optimization

### General Configuration

Edit `config/neoessentials/config.toml`:

```toml
[performance]
cacheSize = 1024
asyncCommands = true
useOptimizedDataStorage = true
reducedTickOperations = true
```

### Tablist Optimization

For servers with many players, optimize the tablist system:

```toml
[tablist]
updateInterval = 20
animationSyncRate = 40
disableInHighLoad = true
reducedUpdateDistance = 32
```

### Economy System

Optimize economy operations:

```toml
[economy]
asyncTransactions = true
cacheTimeout = 300
batchUpdates = true
```

## World Settings

### server.properties

Optimize these settings in `server.properties`:

```properties
view-distance=8
simulation-distance=6
entity-broadcast-range-percentage=75
max-tick-time=60000
network-compression-threshold=256
```

### Spawn Chunk Management

Keep spawn chunks loaded but limit their scope:

```properties
spawn-protection=16
view-distance=8
```

## Plugin & Mod Ecosystem

### Compatible Optimization Mods

These mods work well with NeoEssentials:

- **Lithium** - General server optimization
- **Starlight** - Alternative light engine
- **FerriteCore** - Memory usage optimization
- **LazyDFU** - Startup optimization

### Minimizing Mod Conflicts

1. Use only necessary mods
2. Update all mods to the latest versions
3. Check for compatibility issues in our [Mod Compatibility](Mod-Compatibility) guide

## Database Optimization

If using external database storage:

1. Use connection pooling
2. Create appropriate indexes
3. Use prepared statements
4. Consider query caching
5. See our [Database Integration](Database-Integration) guide for details

## Storage Engine Optimization

### NeoEssentials Data Storage

Configure optimal data storage in `config/neoessentials/storage.toml`:

```toml
[storage]
engine = "json" # Options: json, yaml, sqlite, mysql
useCompression = true
backupInterval = 60
syncInterval = 5
commitBatchSize = 20
```

## Diagnosing Performance Issues

### Built-in Profiling Tools

NeoEssentials includes performance monitoring tools:

- `/neoessentials:performance` - View performance metrics
- `/neoessentials:diagnostics` - Run diagnostic tests
- `/neoessentials:timings` - View command execution times

### External Tools

- Use tools like **Spark** or **Minecraft Server Dashboard** to monitor performance
- Check server logs for performance warnings

## Scheduled Maintenance

Regular maintenance helps maintain performance:

1. Restart the server daily during low-activity periods
2. Run database optimizations weekly
3. Update mods and plugins regularly
4. Monitor and prune large world files

## Multi-Server Architecture

For larger networks, consider splitting functionality across servers:

1. Use a proxy like Velocity
2. Set up specialized servers (survival, creative, etc.)
3. See our [Multi-Server Configuration](Multi-Server-Configuration) guide

## Advanced Optimization

For advanced users:

1. Use a dedicated server with high-performance hardware
2. Configure pre-generation of chunks
3. Use a profiler to identify performance bottlenecks
4. Implement regular world border cleanup

## Support

If you continue experiencing performance issues:

1. Check our [Troubleshooting](Troubleshooting) guide
2. Visit our [Discord server](https://discord.gg/dUGAQF2Mga) for support
3. Submit detailed performance logs for analysis
