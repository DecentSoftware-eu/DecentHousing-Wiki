---
title: Search
description: Search for plots and players across the network
---

The **Search** feature allows players to search for plots and other players across the server network using a text query.

Players can use it via the [`/housing search`](../commands/housing/search.md) command or directly from the [Plot Browser](browser.md).

## How It Works

- **Direct Query:** Running `/housing search <query>` searches immediately for the given text.
- **Interactive Input:** Running `/housing search` without arguments (or opening search from the [Plot Browser](browser.md)) opens an input prompt (up to **16 characters**).

Search matches both:

- **Plots** whose name contains the query — allowing players to join them directly.
- **Players** whose nickname contains the query — allowing players to view their profile or browse their plots.

## Commands

- [`/housing search [query]`](../commands/housing/search.md) - Searches plots and players by query, or opens the search input prompt if omitted.
- [`/housing browse`](../commands/housing/browse.md) - Opens the Plot Browser, which also provides access to search.

## Permissions

| Permission | Description |
|:---|:---|
| `housing.command.search` | Allows using [`/housing search`](../commands/housing/search.md) and opening the search interface. |

## References

- [`/housing search`](../commands/housing/search.md) - Command reference for searching plots and players.
- [Plot Browser](browser.md) - Interactive menu for browsing and filtering plots.
- [Plot](plot/index.md) - Overview of plots and plot management.
- [User](user/index.md) - Overview of user profiles and limits.
- [Features Overview](index.md) - Overview of all DecentHousing features.
