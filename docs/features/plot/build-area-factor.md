---
title: Build area factor
description: Configurable size of a plot's buildable area relative to its theme size
---

The **Build Area Factor** is a multiplier (`> 0.0`) that scales a plot's buildable area horizontally (**X** and **Z** axes from the center, keeping **Y** unchanged) relative to its [Theme](../theme.md) template size:

![Build Area Factor](../../assets/images/features/plot/build-area-factor/borders.png)

- **`1.0` (100%):** Full template build area.
- **Below `1.0` (e.g. `0.5`):** Smaller starting area that players can expand over time.
- **Above `1.0` (e.g. `1.5`, `2.0`):** Enlarged build area beyond the template size.
- **`unlimited`:** Removes build area borders and allows building across the entire plot world.

/// tip | Monetization & Progression
You can start plots with a smaller default factor (e.g. `0.5`) and use [Packages](../package.md) running `/plot admin build-area-factor add <amount>` or `/plot admin build-area-factor set unlimited` as store items or rewards.
///

## Configuration

Configured in `config.global.yml` under `defaults-config.build-area` ([Global Configuration](../../installation/configuration.md#changing-global-files)):

```yaml
defaults-config:
  build-area:
    # Default build area multiplier for new plots (1.0 = 100%, must be > 0.0).
    factor: 0.5
    display:
      # Enables border visualization globally and shows the toggle in /plot menu.
      enabled: true
      # Default border visibility on plots (automatically hidden when unlimited).
      default-state: true
      # Block material used to display the border.
      material: RED_WOOL
```

## Commands

- [`/plot admin build-area-factor add <amount>`](../../commands/plot/admin/build-area-factor.md) - Adds to the plot's build area factor (result must be `> 0.0`).
- [`/plot admin build-area-factor set <value>`](../../commands/plot/admin/build-area-factor.md) - Sets the factor to a specific number (`> 0.0`) or `unlimited`.
- [`/plot menu`](../../commands/plot/menu.md) - Displays the current build area size and toggles border visibility (when enabled globally).

## Placeholders

- `%plot_build_area_factor%` - Current build area multiplier.
- `%plot_build_area_unlimited%` - Whether build area is unlimited (`true`/`false`).
- `%plot_build_area_borders_visible%` - Whether build area borders are visible (`true`/`false`).
- `%plot_is_in_build_area%` - Whether the player is inside the build area (`true`/`false`).

## Permissions

- `housing.command.plot.admin.factor` - Allows running `/plot admin build-area-factor set` and `add`.

## References

- [`/plot admin build-area-factor`](../../commands/plot/admin/build-area-factor.md)
- [Plot](index.md)
- [Package](../package.md)
- [Theme](../theme.md)
- [Placeholders](../../placeholders/index.md#build-area-regions--world)
