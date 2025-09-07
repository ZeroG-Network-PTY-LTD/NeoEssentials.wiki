# Performance

NeoEssentials includes basic performance monitoring and optimization systems to help track your server's performance. The performance system provides command execution tracking, memory usage monitoring, and caching functionality.

## 📊 Performance Monitoring

### Available Performance Commands
Monitor server performance with these commands:

```bash
/performance stats             # Show comprehensive performance statistics
/performance memory           # Show detailed memory usage information
/performance cache clear      # Clear performance cache
/performance cache stats      # Show cache statistics
/performance monitoring <true/false>  # Enable or disable performance monitoring
/performance gc               # Trigger garbage collection
```

**Permission Required:** `neoessentials.performance.admin` or OP level 3

### Performance Monitoring Features
The PerformanceManager system tracks:

**Key Metrics:**
- **Command Performance** - Execution times, average response times, slowest commands, and most used commands
- **Memory Usage** - JVM heap and non-heap memory monitoring with usage percentages
- **Cache Statistics** - Performance cache size, usage efficiency, and cleanup status
- **System Metrics** - Memory statistics, garbage collection data, and performance indicators

**Advanced Analytics:**
- **Command Statistics** - Total commands executed, average execution time per command
- **Memory Health** - Heap usage, free memory, maximum memory allocation
- **Performance Status** - Automatic health assessment (healthy/moderate/high usage warnings)
- **Cache Management** - Automatic cache cleanup when approaching capacity limits

### Performance Statistics
View comprehensive performance statistics:

```bash
/performance stats
```

**Example Output:**
```
=== Performance Statistics ===

Command Performance:
Total Commands: 1,247
Average Command Time: 2.45ms

Memory Statistics:  
Heap Used: 512 MB / 1024 MB
Memory Usage: 65.2%

Cache Statistics:
Cache Entries: 128 / 500
Cache Usage: 25.6%

Slowest Commands:
- /warp: 15.2ms avg
- /home list: 8.7ms avg
- /tpa accept: 5.1ms avg

Most Used Commands:
- /spawn: 156 uses
- /home: 89 uses  
- /tpa: 72 uses
```

## ⚡ Performance Optimization

### Caching System
NeoEssentials includes a sophisticated caching system for frequently accessed data:

**Cache Management:**
```bash
/performance cache clear       # Clear all cached data
/performance cache stats       # Show detailed cache statistics
```

**Cache Features:**
- **Automatic Cleanup** - Removes expired entries and manages memory usage
- **Usage Monitoring** - Tracks cache efficiency and hit rates  
- **Capacity Management** - Prevents cache overflow with intelligent cleanup
- **Performance Optimization** - Stores frequently accessed player data, configurations, and system information

**Cache Status Indicators:**
- **✅ Optimal** - Cache usage below 70% (healthy performance)
- **⚠️ Moderate** - Cache usage 70-90% (acceptable with monitoring)
- **❌ High** - Cache usage above 90% (automatic cleanup triggered)

### Memory Management
Monitor and manage memory usage with comprehensive memory analytics:

```bash
/performance memory           # Show detailed memory information
/performance gc              # Trigger garbage collection (admin only)
```

**Detailed Memory Information:**
- **Heap Memory** - Used, free, max allocation, and usage percentage
- **Memory Status Assessment** - Health indicators (healthy/moderate/high usage)
- **Garbage Collection** - GC statistics and total collection time
- **Memory Recommendations** - Automatic suggestions based on usage patterns

**Memory Status Indicators:**
- **🟢 Healthy** - Memory usage below 70%
- **🟡 Moderate** - Memory usage 70-85% (monitoring recommended)  
- **🔴 High** - Memory usage above 85% (action recommended)

## 📈 Performance Analysis

### Command Performance Tracking
The PerformanceManager automatically tracks comprehensive command execution metrics:

- **Execution Time Tracking** - Monitors individual command execution times with microsecond precision
- **Command Analytics** - Tracks total commands executed, average execution times, and performance trends
- **Slowest Commands Identification** - Automatically identifies and reports commands with highest execution times
- **Usage Statistics** - Monitors command frequency and usage patterns for optimization insights
- **Performance Alerts** - Logs commands exceeding performance thresholds for admin review

### Advanced Performance Metrics  
The system provides detailed performance analytics:

- **Command Statistics** - Total commands, average times, and performance distribution
- **Memory Analytics** - Heap usage, GC performance, and memory efficiency metrics
- **Cache Performance** - Hit rates, miss rates, and cache efficiency analysis
- **System Health** - Overall performance status and recommendations

### Performance Reports
Generate comprehensive performance reports with detailed analytics:

```bash
/performance stats             # View comprehensive performance statistics  
/performance memory           # View detailed memory analysis
/performance cache stats      # View cache performance metrics
```

**Comprehensive Performance Report Includes:**
- **Command Analytics** - Average execution time, total commands, slowest and most used commands
- **Memory Statistics** - Heap usage, memory efficiency, and GC performance
- **Cache Metrics** - Cache size, usage percentage, and efficiency indicators  
- **System Health** - Overall performance assessment with actionable recommendations

## 🔧 Performance Configuration

### Performance Configuration
Performance monitoring is managed through the PerformanceManager with the following capabilities:

**Configuration Options:**
```bash
/performance monitoring <true/false>  # Enable/disable performance tracking
```

**Performance Settings:**
- **Monitoring Toggle** - Enable or disable real-time performance tracking
- **Automatic Cache Management** - Intelligent cache cleanup and optimization
- **Memory Threshold Monitoring** - Automatic health assessment and recommendations  
- **Command Performance Analysis** - Continuous monitoring of command execution efficiency

**Built-in Optimizations:**
- **Smart Caching** - Automatic cache size management and cleanup
- **Memory Efficiency** - Optimized memory usage patterns and GC timing
- **Performance Alerting** - Proactive identification of performance bottlenecks

## 📋 Best Practices

### Performance Optimization Tips
To optimize NeoEssentials performance:

1. **Regular Monitoring** - Use `/performance stats` to monitor command performance trends
2. **Memory Management** - Use `/performance memory` to track memory usage and health
3. **Cache Optimization** - Monitor `/performance cache stats` and clear cache when approaching limits
4. **Proactive Maintenance** - Use `/performance gc` during low-activity periods for memory cleanup
5. **Performance Analysis** - Review slowest commands and most used commands for optimization opportunities

### Troubleshooting Performance Issues

**High Memory Usage:**
1. **Check Status** - Run `/performance memory` to assess current memory health  
2. **Review Indicators** - Look for memory status (healthy/moderate/high usage)
3. **Clear Cache** - Use `/performance cache clear` to free up cached memory
4. **Garbage Collection** - Use `/performance gc` to manually trigger cleanup
5. **Monitor Trends** - Regular monitoring to identify memory usage patterns

**Slow Command Execution:**
1. **Analyze Performance** - Use `/performance stats` to identify slowest commands
2. **Review Usage Patterns** - Check most used commands for optimization opportunities
3. **Check System Resources** - Ensure adequate server resources for current load
4. **Monitor Cache** - Verify cache performance with `/performance cache stats`

**Cache Performance Issues:**  
1. **Monitor Usage** - Check cache statistics with `/performance cache stats`
2. **Review Efficiency** - Look for high usage indicators (>90% triggers automatic cleanup)
3. **Manual Cleanup** - Use `/performance cache clear` for immediate cache reset
4. **Performance Impact** - Monitor command performance after cache operations

### Permission Requirements
All performance commands require:
- **Permission Node:** `neoessentials.performance.admin`
- **Alternative:** Server operator (OP) level 3 or higher
3. Monitor cache hit/miss ratios in performance statistics

---

*For additional support with performance issues, consult the server logs or contact the NeoEssentials development team.*
