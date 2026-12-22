---
title: Economy
description: Shared cross-plot economy, plot bank, and in-game trading
---

The **Economy** module provides network-wide currencies, player trading, and per-plot **Plot Banks** synchronized across your entire server network.

## Key Features

- **Multiple Currencies:** Create custom currencies (e.g. Coins, Tokens) with custom formatting, reward rates, and a default currency.
- **Shared Balances:** Player balances sync globally across all lobby and plot servers in real time.
- **Buying & Selling on Plots:** Supports plot shops, custom items, and paid plot interactions.
- **Plot Bank:** Dedicated bank account per plot for visitor revenue, passive income, and owner deposits/withdrawals.
- **Actions & Conditions:** Connects currency payouts and bank checks directly to interactive plot mechanics.

## How It Works

### The Housing Economy Principle

DecentHousing uses a **closed-loop economy**—plot owners cannot spawn money out of thin air. Every payout on a plot must be backed by real funds in its **Plot Bank**:

1. **Earning into the Plot Bank:** Plots earn currency via passive income (`--bankRewardBase`), visitor purchases in shops/features, or direct deposits from the owner.
2. **Reinvesting or Withdrawing:** Owners (or members with `PLOT_BANK`) can withdraw earnings to their personal balance to spend across the network, or reinvest them into visitor rewards and minigames.
3. **Network-Wide Value:** Because currency is conserved and synced across all servers, money earned on one plot holds value everywhere.

### Actions & Conditions

Integrates directly with plot [Actions & Conditions](actions-and-conditions.md) for player-funded minigames, parkour prizes, and NPCs:

- **Economy Action:** Transfers currency **from the Plot Bank to the player** who triggers the action (fails safely if the bank lacks funds).
- **Bank Balance Condition:** Checks that the **Plot Bank** holds at least a required amount before allowing an action to run.

### Buying & Selling with Features

Works together with [Features (Addons)](feature.md) (such as player shops and marketplace perks):

- **Custom Prices:** Set prices on items, blocks, and perks using the [Price Convention](../other/config-conventions/price.md).
- **Visitor Revenue:** Money spent by visitors on a plot goes directly into its Plot Bank.

### The Plot Bank

Every plot includes its own shared **Plot Bank**:

- **Visitor Revenue & Passive Income:** Automatically collects visitor spending and periodic bank rewards (`--bankRewardBase`).
- **Managing Funds:** Owners and members with `PLOT_BANK` can view balances, deposit funds to finance rewards, or withdraw earnings in [`/plot menu`](../commands/plot/menu.md).

## Configuration

### Creating & Managing Currencies

Currencies are created and edited dynamically via [`/housing admin economy`](../commands/housing/admin/economy.md) without server restarts:

```
/housing admin economy create coins Coins --format "{{value}} {{name}}" --bankRewardBase 1.0 --isDefault true
```

Available options (`create` / `update`):

- `--name <name>` — Display name *(positional in `create`)*.
- `--format <format>` — Balance format using `{{value}}` and `{{name}}` (e.g. `{{value}} {{name}}`, `${{value}}`).
- `--hidden <true|false>` — Hide currency from standard displays.
- `--bankRewardBase <base>` — Base passive income rate for active plots' Plot Banks.
- `--timeRewardRange <range>` — Playtime reward range.
- `--voteRewardRange <range>` — Vote reward range.
- `--isDefault <true|false>` — Set as the default network currency.
- `--provider <provider>` — External economy provider.

### Global & Vault Settings

Configured in `config.global.yml` ([Global Configuration](../installation/configuration.md#changing-global-files)):

```yaml
economy-config:
  # Register the default Housing currency as the server's Vault provider.
  register-default-in-vault: false
```

Enabling Vault integration lets external plugins hook into Housing currencies via [Vault](https://www.spigotmc.org/resources/vault.34315/).

## Commands

### Player Commands

- [`/housing balance [user]`](../commands/housing/balance.md) - Check your own or another player's balance.
- [`/housing pay <user> <amount>`](../commands/housing/pay.md) - Send money to another player.
- [`/plot menu`](../commands/plot/menu.md) - Open the Plot Bank from the Plot Panel.

### Admin Commands

- [`/housing admin economy list`](../commands/housing/admin/economy.md) - List all currencies.
- [`/housing admin economy info <economy>`](../commands/housing/admin/economy.md) - View currency settings.
- [`/housing admin economy create <id> <name> [options]`](../commands/housing/admin/economy.md) - Create a currency.
- [`/housing admin economy update <economy> [options]`](../commands/housing/admin/economy.md) - Update a currency.
- [`/housing admin economy give <user> <amount> [economy]`](../commands/housing/admin/economy.md) - Give currency to a player.
- [`/housing admin economy take <user> <amount> [economy]`](../commands/housing/admin/economy.md) - Take currency from a player.

## Placeholders

- **Player Balances:** `%housing_default_currency_balance%` (`_formatted`, `_raw`), `%housing_balance_<economyId>%` (`_formatted_`, `_raw_`).
- **Plot Bank:** `%plot_bank_balance_<economyId>%` (`_raw_`), `%plot_bank_addition_<economyId>%` (`_raw_`), `%plot_bank_has_funds_<economyId>%`, `%plot_bank_economies_count%`, `%plot_bank_total_withdrawn_<economyId>%`.

See [Placeholders](../placeholders/index.md#economy--bank) for full details and example outputs.

## Permissions

- **Player:** `housing.command.balance`, `housing.command.pay`
- **Plot Role:** `PLOT_BANK` *(access and manage the Plot Bank in `/plot menu`)*
- **Admin:** `housing.command.admin.economy.list`, `info`, `create`, `update`, `give`, `take`

## References

- [Actions & Conditions](actions-and-conditions.md)
- [`/housing admin economy`](../commands/housing/admin/economy.md)
- [`/housing balance`](../commands/housing/balance.md) / [`/housing pay`](../commands/housing/pay.md)
- [`/plot menu`](../commands/plot/menu.md)
- [Features (Addons)](feature.md)
- [Price Convention](../other/config-conventions/price.md)
- [Roles & Permissions](plot/roles-and-permissions.md)
- [Placeholders](../placeholders/index.md#economy--bank)
