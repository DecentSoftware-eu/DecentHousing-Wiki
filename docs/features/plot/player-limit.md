---
title: Player limit
description: Maximum concurrent player capacity on a plot
---

The **Player Limit** controls how many players can be on a plot at the same time.

It works with two values (both must be at least `1`):

- **Max Player Limit (Cap):** The maximum capacity unlocked for the plot. Defaults to `defaults-config.max-players-limit` in `config.global.yml` and can be raised by administrators.
- **Active Player Limit:** The current visitor limit set by the plot owner (or members with `PLOT_PANEL`) in [`/plot menu`](../../commands/plot/menu.md), adjustable between `1` and the unlocked cap.

/// tip | Monetization & Progression
You can start plots with a lower default limit (e.g. `10`) and use [Packages](../package.md) running `/plot admin player-limit add <amount>` to sell or reward extra visitor slots.
///

## Configuration

The default max player limit for new plots is configured in `config.global.yml` under `defaults-config.max-players-limit` ([Global Configuration](../../installation/configuration.md#changing-global-files)):

```yaml
defaults-config:
  # The default maximum number of players that can be on a plot at the same time.
  max-players-limit: 10
```

## Commands

- [`/plot admin player-limit add <amount>`](../../commands/plot/admin/player-limit.md) - Adds to the plot's max player limit cap (resulting value must be at least `1`).
- [`/plot admin player-limit set <value>`](../../commands/plot/admin/player-limit.md) - Sets the plot's max player limit cap to a specific value (at least `1`).
- [`/plot menu`](../../commands/plot/menu.md) - Adjust the plot's active player limit up to its unlocked cap.

## Placeholders

- `%plot_player_limit%` *(or `%plot_max_players%`)* - Current active player limit configured on the plot.
- `%plot_max_player_limit%` - Maximum unlocked player limit cap for the plot.
- `%plot_online_players%` - Current number of online players on the plot.
- `%plot_is_full%` - Whether the plot has reached its active player limit (`true`/`false`).

## Permissions

- `housing.command.plot.admin.playerlimit` - Allows running `/plot admin player-limit set` and `add`.
- **`PLOT_PANEL`** *(plot permission)* - Allows adjusting the active player limit in the Plot Panel.

## References

- [`/plot admin player-limit`](../../commands/plot/admin/player-limit.md)
- [Plot](index.md)
- [Package](../package.md)
- [Placeholders](../../placeholders/index.md)
