---
title: Roles limit
description: Maximum number of roles allowed on a plot
---

The **Roles Limit** controls the maximum number of [roles](roles-and-permissions.md) a plot can have at once.

When a plot reaches its roles limit, creating new roles in [`/plot menu`](../../commands/plot/menu.md) is disabled until existing roles are removed or the limit is increased. The limit must be at least `1`.

/// tip | Monetization & Progression
You can start plots with a lower default limit (e.g. `5`) and use [Packages](../package.md) running `/plot admin roles-limit add <amount>` to reward players with extra role slots.
///

## Configuration

The default roles limit for new plots is configured in `config.global.yml` under `defaults-config.role-limit` ([Global Configuration](../../installation/configuration.md#changing-global-files)):

```yaml
defaults-config:
  # The default limit for roles on plots.
  role-limit: 5
```

## Commands

- [`/plot admin roles-limit add <amount>`](../../commands/plot/admin/roles-limit.md) - Adds to the plot's roles limit (resulting value must be at least `1`).
- [`/plot admin roles-limit set <value>`](../../commands/plot/admin/roles-limit.md) - Sets the plot's roles limit to a specific value (at least `1`).
- [`/plot menu`](../../commands/plot/menu.md) - Manage and create roles on the plot.

## Placeholders

- `%plot_roles_limit%` - Maximum allowed roles on the plot.
- `%plot_roles_count%` - Current total number of roles on the plot.

## Permissions

- `housing.command.plot.admin.roleslimit` - Allows running `/plot admin roles-limit set` and `add`.

## References

- [`/plot admin roles-limit`](../../commands/plot/admin/roles-limit.md)
- [Roles & Permissions](roles-and-permissions.md)
- [Plot](index.md)
- [Package](../package.md)
- [Placeholders](../../placeholders/index.md#roles--moderation-counts)
