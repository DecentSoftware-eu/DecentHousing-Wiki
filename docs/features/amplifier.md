---
title: Amplifier
description: Timed plot boosters that unlock temporary perks
---

An **Amplifier** (also shown as an **Upgrade** in-game) is a temporary boost applied to a plot that unlocks a perk for a limited duration.

![Amplifiers Menu](../assets/images/features/amplifier/menu.png)

Amplifiers are commonly used for store boosters, vote rewards, and lobby crates. When active, eligible players on the plot can use the unlocked perk until the timer expires. Active boosts and remaining time can be viewed in [`/plot menu`](../commands/plot/menu.md) (requires the `PLOT_PANEL` plot permission).

## Available Amplifiers

- **`WORLD_EDIT`:** Temporarily enables WorldEdit / FAWE building tools on the plot.

/// note | WorldEdit Requirements
To use WorldEdit while the amplifier is active, a player must have both the `BUILD` and `WORLD_EDIT` plot role permissions. Staff with `housing.worldedit.bypass` can use WorldEdit without an active amplifier.
///

## Granting Amplifiers

### Via Commands

Extend or inspect an amplifier on the current plot using [`/housing admin amplifier`](../commands/housing/admin/amplifier.md):

```
/housing admin amplifier extend WORLD_EDIT 1d
/housing admin amplifier info WORLD_EDIT
```

The `<span>` argument accepts human-readable durations (e.g. `30min`, `1h`, `12h`, `1d`, `7d`) as well as raw milliseconds. Extending an already active amplifier adds the new duration to its remaining time.

### Via Packages

To sell or reward amplifiers via crates or a web store, wrap the command in a [Package](package.md) in `packages.global.yml`:

```yaml
packages:
  worldedit-booster-24h:
    key: worldedit-booster-24h
    display-name: "<gold><b>WorldEdit Booster</b></gold> <gray>(24 Hours)</gray>"
    item:
      material: WOODEN_AXE
      lore:
        - "<gold><b>WorldEdit Booster</b></gold> <gray>(24 Hours)</gray>"
        - "<gray>Activate 24 hours of WorldEdit access on this plot.</gray>"
    on-apply:
      - type: command
        data:
          sender: console
          command: "housing admin amplifier extend WORLD_EDIT 1d"
```

Award it with `/housing admin package give <player> worldedit-booster-24h` so the player can apply it to any plot they own.

## Configuration

Enabled amplifier types are configured in `config.global.yml` under `amplifiers-config` ([Global Configuration](../installation/configuration.md#changing-global-files)):

```yaml
amplifiers-config:
  # List of amplifier IDs enabled across the network.
  amplifiers:
    - WORLD_EDIT
```

## Commands

- [`/housing admin amplifier extend <type> <span>`](../commands/housing/admin/amplifier.md) - Activates or extends an amplifier on the current plot.
- [`/housing admin amplifier info <type>`](../commands/housing/admin/amplifier.md) - Displays whether an amplifier is active and its remaining duration.
- [`/plot menu`](../commands/plot/menu.md) - View active upgrades and remaining time on the plot.

## Placeholders

- `%plot_amplifier_active_<amplifierId>%` - Localized active status (e.g. `Yes` / `No`).
- `%plot_amplifier_active_raw_<amplifierId>%` - Raw boolean active status (`true` / `false`).
- `%plot_amplifier_remaining_seconds_<amplifierId>%` - Remaining duration in seconds (`0` if inactive).
- `%plot_amplifiers_active_count%` - Number of currently active amplifiers on the plot.

See [Placeholders](../placeholders/index.md#amplifiers) for the full list.

## Permissions

### Admin & Server Permissions

- `housing.command.admin.amplifier.extend` - Allows activating or extending plot amplifiers.
- `housing.command.admin.amplifier.info` - Allows inspecting amplifier status and remaining time.
- `housing.worldedit.bypass` - Allows using WorldEdit on plots without an active `WORLD_EDIT` amplifier.

### Plot Permissions

- **`PLOT_PANEL`** - Allows opening the Upgrades view from the Plot Panel.
- **`WORLD_EDIT`** - Allows using WorldEdit tools while the `WORLD_EDIT` amplifier is active (requires `BUILD`).

## References

- [`/housing admin amplifier`](../commands/housing/admin/amplifier.md)
- [`/plot menu`](../commands/plot/menu.md)
- [Package](package.md)
- [Roles & Permissions](plot/roles-and-permissions.md)
- [Placeholders](../placeholders/index.md#amplifiers)
- [WorldEdit Guide](../guides/worldedit.md)
