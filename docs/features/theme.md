---
title: Theme
description: Reusable island templates for plots
---

A **Theme** is a reusable world template that players can choose when creating a new plot (or resetting an existing one).

![Theme Selector](../assets/images/features/theme/selector.png)

Each theme defines:

- **Schematic:** The terrain and structures pasted into the plot world (`plot.schem` or `plot.schematic`).
- **Build Area Borders:** Opposite corner coordinates (`p1`, `p2`) that define the base build area (which [Build area factor](plot/build-area-factor.md) scales from).
- **Spawn & NPC Positions:** Default spawn point and locations for the main and plot NPCs.

/// note | Unlocking Themes
Themes are locked by default. To allow a player to select and use a theme, you must grant them the `housing.theme.<themeId>` permission (e.g. `housing.theme.Tortuga`), or `housing.theme.*` to unlock all themes.
///

## Storage & Configuration

/// tip | Creating & Setting Up Custom Themes
For a step-by-step walkthrough on preparing schematics, configuring coordinates, and registering your own themes, see the [How to register custom themes](../guides/custom-themes.md) guide.
///

Themes are stored in the `housing-themes` bucket in your MinIO instance, where each folder name acts as the `<themeId>` (e.g. `Tortuga/`).

Each theme folder contains a schematic (`plot.schem` or `plot.schematic`) and a `theme-settings.yml` file. Themes in MinIO are synced automatically by the Housing service and periodically refreshed on servers.

## Commands

- [`/housing myplots`](../commands/housing/myplots.md) - Opens the player's plots menu where they can create a plot and choose from unlocked themes.
- [`/housing admin plot create <theme> <user>`](../commands/housing/admin/plot.md) - Creates a plot for a user with a specific theme.

## Permissions

- `housing.theme.<themeId>` - Unlocks a specific theme in the theme selector (e.g. `housing.theme.Tortuga`).
- `housing.theme.*` - Unlocks all available themes.

## Guides

- [How to register custom themes](../guides/custom-themes.md)

## References

- [Plot](plot/index.md)
- [Build area factor](plot/build-area-factor.md)
- [`/housing admin plot`](../commands/housing/admin/plot.md)
- [Permissions](../permissions/index.md)
