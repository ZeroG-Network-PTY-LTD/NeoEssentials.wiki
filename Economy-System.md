# Economy System Documentation

## Overview

The NeoEssentials Economy System provides a comprehensive solution for managing currency, transactions, balances, and economic activity on your server. This system serves as the foundation for shops, rewards, and other economy-based features.

## Features

- **Multiple Currency Support**: Configure multiple currencies with custom names and symbols
- **Player Balances**: Track and manage player balances with precision
- **Transaction History**: Complete log of all economic activities
- **Bank Accounts**: Personal and shared bank accounts for players and groups
- **Shop Integration**: Built-in shop system with buy/sell functionality
- **API Integration**: Hooks for other mods and plugins to use the economy system

## Configuration Files

The Economy System uses two configuration files:

1. **Main Settings**: `config/neoessentials/economy.toml`
2. **Data Storage**: `neoessentials/economy-data.json` (automatically generated)

## Basic Configuration (economy.toml)

```toml
[economy]
# Whether the economy system is enabled
enabled = true

# The default currency name (singular)
currencyName = "Coin"

# The default currency name (plural)
currencyNamePlural = "Coins"

# The currency symbol (optional)
currencySymbol = "$"

# The default starting balance for new players
startingBalance = 100.0

# Whether to show the currency symbol before the amount (true) or after (false)
symbolBefore = true

# Number of decimal places to show for balances
decimalPlaces = 2

# Minimum amount that can be transferred/processed
minimumAmount = 0.01

# Maximum balance a player can have
maximumBalance = 1000000.0

# Whether to log all economy transactions
logTransactions = true

# Whether players can pay each other
allowPlayerPayments = true

# Whether to enable interest on balances
enableInterest = false

# Interest rate (percentage) if enabled
interestRate = 0.5

# Interest interval in minutes (how often interest is calculated)
interestInterval = 60

[banks]
# Whether bank accounts are enabled
enabled = true

# Fee for creating a bank account
creationFee = 50.0

# Maximum number of bank accounts a player can create
maxAccountsPerPlayer = 3

# Interest rate for bank accounts (higher than regular interest)
interestRate = 1.0

[shops]
# Whether the shop system is enabled
enabled = true

# Tax rate for shop transactions (percentage)
taxRate = 5.0

# Minimum price for items in shops
minimumPrice = 0.1

# Maximum price for items in shops
maximumPrice = 100000.0

# Whether to allow selling to admin shops
allowSelling = true

# Whether to allow buying from admin shops
allowBuying = true

# Whether players can create their own shops
allowPlayerShops = true

# Maximum shops a player can create
maxShopsPerPlayer = 5
```

## Commands

### Player Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/balance [player]` | Check your or another player's balance | neoessentials.command.balance |
| `/pay <player> <amount>` | Pay another player | neoessentials.command.pay |
| `/baltop` | View top balances on the server | neoessentials.command.baltop |
| `/bank create <name>` | Create a bank account | neoessentials.command.bank.create |
| `/bank deposit <amount>` | Deposit money into your bank account | neoessentials.command.bank.deposit |
| `/bank withdraw <amount>` | Withdraw money from your bank account | neoessentials.command.bank.withdraw |
| `/shop create` | Create a shop | neoessentials.command.shop.create |
| `/shop list` | List available shops | neoessentials.command.shop.list |

### Admin Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/eco give <player> <amount>` | Give money to a player | neoessentials.command.eco.give |
| `/eco take <player> <amount>` | Take money from a player | neoessentials.command.eco.take |
| `/eco set <player> <amount>` | Set a player's balance | neoessentials.command.eco.set |
| `/eco reset <player>` | Reset a player's balance to default | neoessentials.command.eco.reset |
| `/eco log [player]` | View transaction logs | neoessentials.command.eco.log |
| `/shop admin create` | Create an admin shop | neoessentials.command.shop.admin |

## Permission Nodes

### Basic Permissions

- `neoessentials.economy.use` - Allow using the economy system
- `neoessentials.economy.pay` - Allow paying other players
- `neoessentials.economy.baltop` - Allow viewing top balances
- `neoessentials.economy.viewother` - Allow viewing others' balances

### Bank Permissions

- `neoessentials.economy.bank.create` - Allow creating bank accounts
- `neoessentials.economy.bank.deposit` - Allow bank deposits
- `neoessentials.economy.bank.withdraw` - Allow bank withdrawals
- `neoessentials.economy.bank.interest` - Receive bank interest
- `neoessentials.economy.bank.joint` - Create joint bank accounts

### Shop Permissions

- `neoessentials.economy.shop.create` - Allow creating shops
- `neoessentials.economy.shop.buy` - Allow buying from shops
- `neoessentials.economy.shop.sell` - Allow selling to shops
- `neoessentials.economy.shop.admin` - Admin shop management

### Admin Permissions

- `neoessentials.economy.admin` - All admin economy permissions
- `neoessentials.economy.admin.give` - Give money to players
- `neoessentials.economy.admin.take` - Take money from players
- `neoessentials.economy.admin.set` - Set player balances
- `neoessentials.economy.admin.reset` - Reset player balances
- `neoessentials.economy.admin.log` - View transaction logs

## Player Shop Tutorial

1. Hold the item you want to sell in your main hand
2. Run `/shop create`
3. Follow the prompts to set the buy/sell prices
4. Place a chest to store the shop inventory
5. The shop is now created and will appear in `/shop list`

## Admin Shop Setup

Admin shops have unlimited stock and don't require chest inventory:

1. Hold the item you want to sell in your main hand
2. Run `/shop admin create`
3. Set the buy/sell prices
4. Place a sign at the desired location
5. The shop is now created with unlimited stock

## Currency Formatting

You can customize how currency is displayed:

- **Symbol Position**: Choose whether the symbol appears before or after the amount
- **Decimal Places**: Control the precision of displayed amounts
- **Pluralization**: Automatically handles singular/plural forms

Examples:
- `$100.00` (symbol before, 2 decimal places)
- `100.0 Coins` (symbol after, 1 decimal place, plural)
- `1 Coin` (singular form for exactly 1)

## Economy API for Developers

NeoEssentials provides an API for other mods to integrate with the economy system:

```java
// Example API usage
import com.zerog.neoessentials.api.economy.EconomyAPI;

// Get a player's balance
double balance = EconomyAPI.getBalance(playerUUID);

// Add funds to a player's account
boolean success = EconomyAPI.addFunds(playerUUID, amount, "Reward for quest completion");

// Remove funds from a player's account
boolean success = EconomyAPI.removeFunds(playerUUID, amount, "Shop purchase");

// Check if a player can afford an amount
boolean canAfford = EconomyAPI.hasEnough(playerUUID, amount);

// Transfer between players
boolean success = EconomyAPI.transfer(fromPlayerUUID, toPlayerUUID, amount, "Player payment");
```

For full API documentation, see the [Developer API Guide](Developer-API-Guide).

## Troubleshooting

### Common Issues

1. **Balance not updating**
   - Check if the economy system is enabled
   - Verify database connectivity if using external storage

2. **Transactions failing**
   - Ensure the player has sufficient funds
   - Check maximum/minimum amount restrictions
   - Verify permissions are properly set

3. **Interest not applying**
   - Confirm interest is enabled in config
   - Check if the interest interval has passed
   - Verify player has the required permission

4. **Shops not working**
   - Ensure shop system is enabled
   - Check item meta data matches exactly
   - Verify chest has inventory space (for player shops)

For more help, visit our [Discord server](https://discord.gg/yourserver) or check the [Common Issues](Common-Issues) page.
