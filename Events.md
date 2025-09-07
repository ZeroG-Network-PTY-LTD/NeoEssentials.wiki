# Events System

NeoEssentials provides a comprehensive custom event system built on NeoForge's event bus, offering integration points for other mods and advanced server functionality. The system includes custom event classes, shop transaction events, economy events, teleportation events, and moderation events.

## 🎯 Event Architecture

### Core Event Classes
NeoEssentials implements a sophisticated event hierarchy:

#### Base Event Classes
- **`NeoEssentialsEvent`** - Base class for all custom events, provides player context
- **`CancellableNeoEssentialsEvent`** - Base class for cancellable events with ICancellableEvent interface
- **Event Categories**: Economy, Teleportation, Moderation, Player, Placeholder, Kit, and Shop events

#### Event Handlers
- **`NeoEssentialsEventHandler`** - Main event handler with custom event definitions
- **`ShopEventHandler`** - Specialized handler for shop creation and transactions
- **`UIEventHandler`** - UI and player interaction events
- **Multiple @EventBusSubscriber classes** - Distributed event handling throughout the codebase

### Event Integration
Events integrate with:
- **NeoForge Event Bus** - Native Minecraft/NeoForge event system
- **Custom Event Broadcasting** - Internal event system for mod integration
- **Discord Integration** - Events can trigger Discord notifications
- **Permission System** - Events respect permission-based access control
- **Economy System** - Transaction events with economy integration

---

## 💰 Economy Events

### Balance Events
| Event Class | Description | Cancellable |
|-------------|-------------|-------------|
| `EconomyBalanceChangeEvent` | Fired when a player's balance changes | ❌ |
| `EconomyTransactionEvent` | Fired before a transaction occurs | ✅ |

#### EconomyBalanceChangeEvent
```java
public class EconomyBalanceChangeEvent extends NeoEssentialsEvent {
    // Fields: oldBalance, newBalance, reason, transactionType
    public BigDecimal getOldBalance();
    public BigDecimal getNewBalance(); 
    public BigDecimal getChange();
    public String getReason();
    public TransactionType getType();
}
```

**Transaction Types:**
- `DEPOSIT` - Money added to account
- `WITHDRAW` - Money removed from account
- `SET` - Balance set to specific amount
- `TRANSFER_SEND` - Money sent to another player
- `TRANSFER_RECEIVE` - Money received from another player

#### EconomyTransactionEvent
```java
public class EconomyTransactionEvent extends CancellableNeoEssentialsEvent {
    // Fields: amount, reason, type, otherPlayer (for transfers)
    public BigDecimal getAmount();
    public String getReason();
    public TransactionType getType();
    public ServerPlayer getOtherPlayer(); // For transfers
}
```

### Usage Example
```java
@SubscribeEvent
public void onBalanceChange(EconomyBalanceChangeEvent event) {
    ServerPlayer player = event.getPlayer();
    BigDecimal change = event.getChange();
    // Handle balance change logic
}

@SubscribeEvent  
public void onTransaction(EconomyTransactionEvent event) {
    if (event.getAmount().compareTo(BigDecimal.valueOf(1000)) > 0) {
        event.setCanceled(true); // Cancel large transactions
    }
}
```

---

## 🚀 Teleportation Events

### Core Teleportation Events
| Event Class | Description | Cancellable |
|-------------|-------------|-------------|
| `TeleportRequestEvent` | Fired when a teleport request is sent | ✅ |
| `PlayerTeleportEvent` | Fired when player teleports | ✅ |
| `HomeSetEvent` | Fired when a home is set | ✅ |
| `WarpCreateEvent` | Fired when a warp is created | ✅ |

#### TeleportRequestEvent
```java
public class TeleportRequestEvent extends CancellableNeoEssentialsEvent {
    public ServerPlayer getRequester();
    public ServerPlayer getTarget();
    public RequestType getType();
    
    public enum RequestType {
        TPA,      // Teleport to target
        TPAHERE   // Target teleports to requester  
    }
}
```

#### PlayerTeleportEvent
```java
public class PlayerTeleportEvent extends CancellableNeoEssentialsEvent {
    public Vec3 getFromPosition();
    public Vec3 getToPosition();
    public Level getFromLevel();
    public Level getToLevel(); 
    public TeleportCause getCause();
    
    public enum TeleportCause {
        COMMAND, TPA, HOME, WARP, SPAWN, BACK, ADMIN
    }
}
```

### Usage Example
```java
@SubscribeEvent
public void onTeleportRequest(TeleportRequestEvent event) {
    ServerPlayer requester = event.getRequester();
    ServerPlayer target = event.getTarget();
    
    // Custom logic - e.g., check if players are in same team
    if (!sameTeam(requester, target)) {
        event.setCanceled(true);
    }
}
```

---

## 🛡️ Moderation Events

### Player Moderation Events
| Event Class | Description | Cancellable |
|-------------|-------------|-------------|
| `PlayerBanEvent` | Fired when a player is banned | ✅ |
| `PlayerUnbanEvent` | Fired when a player is unbanned | ✅ |
| `PlayerMuteEvent` | Fired when a player is muted | ✅ |
| `PlayerUnmuteEvent` | Fired when a player is unmuted | ❌ |
| `PlayerKickEvent` | Fired when a player is kicked | ✅ |

#### PlayerBanEvent
```java
public class PlayerBanEvent extends CancellableNeoEssentialsEvent {
    public ServerPlayer getModerator();
    public String getReason();
    public long getDuration(); // -1 for permanent
    public void setReason(String reason);
    public void setDuration(long duration);
}
```

#### PlayerMuteEvent  
```java
public class PlayerMuteEvent extends CancellableNeoEssentialsEvent {
    public ServerPlayer getModerator();
    public String getReason();
    public long getDuration();
    public void setReason(String reason);
    public void setDuration(long duration);
}
```

### Usage Example
```java
@SubscribeEvent
public void onPlayerBan(PlayerBanEvent event) {
    // Log to external system
    logModerationAction(event.getPlayer(), "BAN", event.getReason());
    
    // Send Discord notification
    discordBot.sendModerationAlert(event.getPlayer(), event.getModerator(), "banned");
}
```

---

## 👤 Player Events

### Player Status Events
| Event Class | Description | Cancellable |
|-------------|-------------|-------------|
| `PlayerAFKEvent` | Fired when AFK status changes | ❌ |
| `PlayerNicknameChangeEvent` | Fired when nickname changes | ✅ |
| `PlayerJailEvent` | Fired when player is jailed | ✅ |
| `PlayerUnjailEvent` | Fired when player is unjailed | ❌ |

#### PlayerAFKEvent
```java
public class PlayerAFKEvent extends NeoEssentialsEvent {
    public boolean isAFK();
    public long getTimestamp();
    public String getReason(); // Optional AFK reason
}
```

#### PlayerNicknameChangeEvent
```java
public class PlayerNicknameChangeEvent extends CancellableNeoEssentialsEvent {
    public String getOldNickname();
    public String getNewNickname();
    public void setNewNickname(String nickname);
}
```

### Usage Example
```java
@SubscribeEvent
public void onAFKChange(PlayerAFKEvent event) {
    ServerPlayer player = event.getPlayer();
    if (event.isAFK()) {
        // Player went AFK - update tablist, notify others
        tablistManager.updateAFKStatus(player, true);
    } else {
        // Player returned from AFK
        tablistManager.updateAFKStatus(player, false);
    }
}
```

---

## 📦 Kit Events

### Kit System Events
| Event Class | Description | Cancellable |
|-------------|-------------|-------------|
| `KitGiveEvent` | Fired when a player receives a kit | ✅ |

#### KitGiveEvent
```java
public class KitGiveEvent extends CancellableNeoEssentialsEvent {
    public String getKitName();
    public boolean hasCooldown();
    public long getCooldownTime();
    public List<ItemStack> getKitItems();
}
```

### Usage Example
```java
@SubscribeEvent
public void onKitGive(KitGiveEvent event) {
    // Custom kit restrictions
    if (event.getKitName().equals("admin") && !isAdmin(event.getPlayer())) {
        event.setCanceled(true);
    }
    
    // Log kit usage
    logKitUsage(event.getPlayer(), event.getKitName());
}
```

---

## 🏪 Shop Events

### Shop Transaction Events
The shop system includes comprehensive event handling:

#### Shop Creation Events
- **Sign Placement** - `BlockEvent.EntityPlaceEvent` handling for shop signs
- **Sign Text Updates** - Automatic shop creation from sign text
- **Chest Linking** - Automatic chest detection and linking

#### Shop Transaction Events  
- **Purchase Events** - Player buying from shops
- **Sale Events** - Player selling to shops  
- **Stock Events** - Inventory changes in shop chests
- **Economy Integration** - Balance changes from transactions

### ShopEventHandler Integration
```java
@SubscribeEvent
public void onRightClickSign(PlayerInteractEvent.RightClickBlock event) {
    // Handle shop sign interaction
    Level level = (Level) event.getLevel();
    BlockPos pos = event.getPos();
    
    ShopRegistry.getBySign(pos).ifPresent(shop -> {
        event.setCanceled(true);
        transact((ServerPlayer) event.getEntity(), level, shop);
    });
}
```

### Shop Transaction Flow
1. **Player Interaction** - Right-click on shop sign
2. **Shop Validation** - Verify shop exists and is valid
3. **Economy Check** - Verify player has sufficient funds
4. **Inventory Check** - Verify shop has stock (for purchases)
5. **Transaction Execution** - Transfer items and money
6. **Tax Handling** - Apply configurable transaction tax
7. **Event Broadcasting** - Fire relevant economy events

---

## 🎯 Placeholder Events

### Placeholder System Events
| Event Class | Description | Cancellable |
|-------------|-------------|-------------|
| `PlaceholderRegisterEvent` | Fired when custom placeholders are registered | ❌ |
| `PlaceholderResolveEvent` | Fired when placeholders are resolved | ✅ |

#### PlaceholderResolveEvent
```java
public class PlaceholderResolveEvent extends CancellableNeoEssentialsEvent {
    public String getPlaceholder();
    public String getValue();
    public void setValue(String value);
    public PlaceholderContext getContext();
}
```

### Usage Example
```java
@SubscribeEvent
public void onPlaceholderResolve(PlaceholderResolveEvent event) {
    if (event.getPlaceholder().equals("custom_placeholder")) {
        event.setValue("Custom Value");
    }
}
```

---

## 🔧 Event Configuration

### Event System Configuration
Events can be configured through the main configuration system:

#### Event Filtering
```json
{
  "events": {
    "enabled": true,
    "logEvents": false,
    "discordIntegration": true,
    "enabledCategories": [
      "ECONOMY",
      "MODERATION", 
      "TELEPORTATION",
      "PLAYER"
    ]
  }
}
```

#### Discord Integration
```json
{
  "discord": {
    "economyEvents": true,
    "moderationEvents": true,
    "teleportationEvents": false,
    "playerEvents": true,
    "minimumTransactionAmount": 1000
  }
}
```

---

## 🛠️ Developer Integration

### Listening to Events
```java
@EventBusSubscriber(modid = "your_mod_id")
public class YourEventHandler {
    
    @SubscribeEvent
    public static void onEconomyTransaction(EconomyTransactionEvent event) {
        // Your custom logic here
    }
    
    @SubscribeEvent 
    public static void onPlayerTeleport(PlayerTeleportEvent event) {
        // Custom teleportation handling
    }
}
```

### Firing Custom Events
```java
// Fire an event
EconomyBalanceChangeEvent event = new EconomyBalanceChangeEvent(
    player, oldBalance, newBalance, "Custom transaction", TransactionType.DEPOSIT
);
NeoForge.EVENT_BUS.post(event);

// Fire a cancellable event
EconomyTransactionEvent transactionEvent = new EconomyTransactionEvent(
    player, amount, reason, TransactionType.WITHDRAW
);
if (!NeoForge.EVENT_BUS.post(transactionEvent)) {
    // Event was not cancelled, proceed with transaction
    processTransaction(player, amount);
}
```

### Event Priority
```java
@SubscribeEvent(priority = EventPriority.HIGH)
public void onHighPriorityEvent(PlayerBanEvent event) {
    // Runs before normal priority handlers
}

@SubscribeEvent(priority = EventPriority.LOW) 
public void onLowPriorityEvent(PlayerBanEvent event) {
    // Runs after normal priority handlers
}
```

---

## 🔍 Event Debugging

### Event Monitoring
Monitor events through commands:

```bash
/neoessentials debug events on     # Enable event logging
/neoessentials debug events off    # Disable event logging  
/neoessentials debug events list   # List recent events
```

### Event Statistics
```bash
/neoessentials events stats        # Show event statistics
/neoessentials events handlers     # List registered handlers
/neoessentials events categories   # Show event categories
```

### Log Output
Events are logged with detailed information:
```
[INFO] NeoEssentials Event: EconomyBalanceChangeEvent - Player: Steve, Change: +100.0, Reason: Kit reward
[INFO] NeoEssentials Event: PlayerTeleportEvent - Player: Alex, From: world (100,64,200) To: world (0,64,0), Cause: HOME
[WARN] NeoEssentials Event: EconomyTransactionEvent CANCELLED - Player: Griefer, Amount: 10000.0, Reason: Fraud prevention
```

---

## 📚 Related Documentation

- **[Configuration](Configuration.md)** - System configuration
- **[Commands](Commands.md)** - Command reference
- **[Notifications](Notifications.md)** - Notification system details
- **[API Documentation](API_DOCUMENTATION.md)** - API documentation

*Last Updated: September 7, 2025 - NeoEssentials 2.1.0*

## 🔧 Event Triggers

### Automatic Event Triggers
Events are automatically triggered by the event listeners:

#### Player Events
- **Player Join**: Triggered by `NotificationEventListener.onPlayerJoin()`
- **Player Leave**: Triggered by `NotificationEventListener.onPlayerLeave()`

#### Server Events  
- **Server Stop**: Triggered by `NotificationEventListener.onServerStop()`
- **Performance Alerts**: Triggered by `NotificationManager.notifyPerformanceAlert()`

#### Administrative Events
- **Command Execution**: Triggered by `NotificationManager.notifyCommandExecution()`
- **Security Alerts**: Triggered by `NotificationManager.notifySecurityAlert()`

### Manual Notification Testing
Test notifications through commands:

```bash
/notifications test                  # Send test to all channels
/notifications test log              # Send test to log channel only
/notifications send PLAYER_JOIN "Test message"  # Send custom notification
```

## 🎬 Event Actions

### Notification Actions
When events are triggered, they create NotificationEvent objects that are sent through configured channels:

#### Notification Channels
- **Log Channel** - Server log output
- **Console Channel** - Server console output
- **Custom Channels** - Extensible through NotificationChannel interface

#### Notification Data
Each notification contains:
- **Type** - Event classification (PLAYER_JOIN, COMMAND_EXECUTION, etc.)
- **Title** - Brief event description
- **Message** - Detailed event information
- **Player Name** - Associated player (if applicable)
- **Timestamp** - Event occurrence time
- **Severity** - Event importance (INFO, WARNING, CRITICAL)
- **Metadata** - Additional event data

## 📊 Event Monitoring

### Command-Based Monitoring
Monitor the notification system through commands:

```bash
/notifications status    # Show system status and enabled events
/notifications channels  # List available notification channels
```

### Event Logging
Events are automatically logged through the configured notification channels. The log channel writes events to the server log files.

## 🔌 Integration Features

### Notification Channel Integration
The system supports custom notification channels through the NotificationChannel interface:

```java
public interface NotificationChannel {
    void sendNotification(NotificationEvent event) throws Exception;
    boolean isEnabled();
    boolean supportsEventType(NotificationEvent.Type eventType);
    String getChannelName();
}
```

### API Integration
External systems can integrate with the notification system:

```java
// Get notification manager instance
NotificationManager manager = NotificationManager.getInstance();

// Send custom notifications
NotificationEvent event = NotificationEvent.builder()
    .type(NotificationEvent.Type.CUSTOM)
    .title("Custom Event")
    .message("Your custom message")
    .severity(NotificationEvent.Severity.INFO)
    .build();
    
manager.sendNotification(event);
```

## 🎮 Event-Driven Features

### Player Tracking
The system automatically tracks:
- Player join/leave events for connection monitoring
- Permission changes through PermissionEventListener
- Command execution for auditing purposes

### Server Monitoring
Automatic monitoring includes:
- Server startup and shutdown events
- Performance alerts when thresholds are exceeded
- Security alerts for violations

### Administrative Features
- Command execution logging
- Security violation tracking
- System performance monitoring

## 🔧 Advanced Event Features

### Notification Event Builder
Create custom notifications using the builder pattern:

```java
NotificationEvent event = NotificationEvent.builder()
    .type(NotificationEvent.Type.SECURITY_ALERT)
    .title("Security Alert")
    .message("Unauthorized access attempt")
    .playerName(playerName)
    .timestamp(System.currentTimeMillis())
    .severity(NotificationEvent.Severity.CRITICAL)
    .metadata("ip", ipAddress)
    .metadata("action", "login_attempt")
    .build();
```

### Channel Management
Manage notification channels programmatically:

```java
// Get all channels
Map<String, NotificationChannel> channels = manager.getChannels();

// Check channel status
boolean enabled = channel.isEnabled();
boolean supports = channel.supportsEventType(NotificationEvent.Type.PLAYER_JOIN);
```

## 🛠️ Debugging Events

### Command-Based Debugging
Debug the notification system:

```bash
/notifications status        # Check system status
/notifications test         # Test all channels
/notifications test log     # Test specific channel
```

### Log-Based Debugging
Event processing is logged through the server logging system. Check server logs for:
- Event listener registration messages
- Notification delivery status
- Channel availability issues
- Event processing errors

## 🔒 Event Security

### Permission Requirements
The `/notifications` command requires appropriate permissions:
- `neoessentials.notifications.admin` - Full notification management
- `neoessentials.notifications.test` - Testing capabilities
- `neoessentials.notifications.send` - Send custom notifications

### Security Considerations
- **Input Validation** - All notification data is validated
- **Permission Checks** - Commands require proper permissions
- **Rate Limiting** - Built into notification channels
- **Audit Logging** - All events are logged for security tracking

---

## 📚 Related Documentation

- **[Configuration](Configuration.md)** - System configuration
- **[Commands](Commands.md)** - Command reference
- **[Notifications](Notifications.md)** - Notification system details
- **[API Reference](API_DOCUMENTATION.md)** - API documentation

*Last Updated: December 18, 2024*
