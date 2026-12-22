---
title: Visibility
description: Controls who can visit a plot and whether it appears in the Plot Browser
---

**Plot Visibility** controls who is allowed to join a plot and whether it is listed in the [Plot Browser](../browser.md). New plots default to **`PUBLIC`**.

## Visibility Modes

- **`PUBLIC` (Public):** Anyone (not banned) can visit the plot, and it is visible in public [Plot Browser](../browser.md) listings.
- **`ROLES_ONLY` (Permitted Only):** Only the plot owner and players with a plot role that has the `WHITELIST` permission can join. Hidden from standard browser listings.
- **`PRIVATE` (Private):** Only the plot owner can join. Hidden from standard browser listings.

Plot owners and members with the `PLOT_PANEL` role permission can change visibility at any time from [`/plot menu`](../../commands/plot/menu.md).

## Commands

- [`/plot menu`](../../commands/plot/menu.md) - Opens the plot menu where visibility can be switched in the Plot Panel.

## Placeholders

- `%plot_visibility%` - Formatted display name of the current visibility state.
- `%plot_visibility_name%` - System enum name (`PUBLIC`, `ROLES_ONLY`, `PRIVATE`).
- `%plot_is_public%` - Whether visibility is `PUBLIC` (`true`/`false`).
- `%plot_is_roles_only%` - Whether visibility is `ROLES_ONLY` (`true`/`false`).
- `%plot_is_private%` - Whether visibility is `PRIVATE` (`true`/`false`).

## Permissions

### Plot Permissions

- **`WHITELIST`** - Allows joining a plot when its visibility is set to `ROLES_ONLY`.
- **`PLOT_PANEL`** - Allows opening the Plot Panel to change plot visibility.

### Server Permissions

- `housing.plot.access.bypass` - Allows joining plots regardless of visibility (`PRIVATE` or `ROLES_ONLY`). Does not bypass bans or player limits.
- `housing.admin.browser` - Unlocks visibility bypass filters in the [Plot Browser](../browser.md) to view `PRIVATE` and `ROLES_ONLY` plots.

## References

- [Plot](index.md) - Overview of plots and plot settings.
- [Roles & Permissions](roles-and-permissions.md) - Plot roles and the `WHITELIST` / `PLOT_PANEL` permissions.
- [Plot Browser](../browser.md) - Browser visibility filtering.
- [Placeholders](../../placeholders/index.md) - Full placeholder reference.
- [Permissions](../../permissions/index.md) - Full server permission reference.
