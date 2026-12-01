---
title: Placeholders
description: Overview of available PlaceholderAPI placeholders in DecentHousing
---

## Plot Placeholders

Plot placeholders evaluate dynamically based on the plot the player is currently visiting.

### Plot Metadata & Capacity

| Placeholder | Description | Example Output |
|:---|:---|:---|
| `%plot_id%` | Unique ID of the currently loaded plot. | `9b1deb4d-3b2a-44c1-8419-8a8b1b111111` |
| `%plot_short_id%` | Shortened ID of the currently loaded plot. | `9b1deb4d-3b2a` |
| `%plot_owner%` | Username of the owner of the current plot. | `Notch` |
| `%plot_name%` | Custom title/name of the current plot. | `Awesome Survival` |
| `%plot_player_limit%` <br> *(or `%plot_max_players%`)* | Current player capacity configured on the plot. | `20` |
| `%plot_max_player_limit%` | Maximum unlocked player limit cap for the plot. | `50` |
| `%plot_online_players%` | Number of players currently online on this plot. | `5` |
| `%plot_online_visitors%` | Number of online players on this plot excluding the owner. | `4` |
| `%plot_online_staff%` | Number of online players on this plot with a non-default role. | `2` |
| `%plot_online_fill_percent%` | Percentage of plot capacity currently occupied (`0`–`100`). | `25` |
| `%plot_is_full%` | Whether the plot has reached its current player limit (`true`/`false`). | `false` |
| `%plot_visibility%` | Formatted display state of plot visibility. | `Public`, `Unlisted`, `Private` |
| `%plot_visibility_name%` | System enum name of plot visibility. | `PUBLIC`, `ROLES_ONLY`, `PRIVATE` |
| `%plot_is_public%` | Whether plot visibility is `PUBLIC` (`true`/`false`). | `true` |
| `%plot_is_private%` | Whether plot visibility is `PRIVATE` (`true`/`false`). | `false` |
| `%plot_is_roles_only%` | Whether plot visibility is `ROLES_ONLY` (`true`/`false`). | `false` |
| `%plot_created_at%` | Creation unix timestamp in milliseconds. | `1767225600000` |
| `%plot_created_date%` | Formatted creation date of the plot. | `1/1 2026` |
| `%plot_age_days%` | Age of the plot in whole days since creation. | `42` |
| `%plot_uptime_minutes%` | Continuous uptime of the currently loaded plot session in minutes. | `35` |
| `%plot_is_premium%` | Whether plot premium is active (`true`/`false`). | `true` |
| `%plot_premium_remaining_seconds%` | Remaining plot premium time in seconds (`0` if inactive). | `86400` |
| `%plot_has_custom_icon%` | Whether the plot uses a custom icon (`true`/`false`). | `true` |
| `%plot_has_custom_spawn%` | Whether a custom spawn location is configured (`true`/`false`). | `true` |

### Player Context, Roles & Permissions

| Placeholder | Description | Example Output |
|:---|:---|:---|
| `%plot_is_owner%` | Whether the player is the owner of the current plot (`true`/`false`). | `true` |
| `%plot_role%` | Display name of the active player's role on the current plot. | `Owner`, `Co-Owner`, `Visitor` |
| `%plot_role_tag%` | Prefix / MiniMessage chat tag of the active player's role. | `<red>[Owner]</red>` |
| `%plot_role_tag_plain%` | Plain role tag without color formatting. | `[Owner]` |
| `%plot_role_gamemode%` | Default game mode of the player's role. | `CREATIVE` |
| `%plot_role_permissions_count%` | Number of permissions assigned to the player's role. | `12` |
| `%plot_is_default_role%` | Whether the player has the plot's default role (`true`/`false`). | `false` |
| `%plot_is_custom_role%` | Whether the player has a custom non-owner, non-default role (`true`/`false`). | `true` |
| `%plot_is_in_role_<roleName>%` | Whether the player belongs to a specific role (`true`/`false`). | `true` |
| `%plot_has_permission_<permKey>%` | Whether the player has a plot permission (`true`/`false`). | `true` |
| `%plot_has_permission_here_<permKey>%` | Whether the player has a plot permission at their current location (`true`/`false`). | `true` |
| `%plot_is_in_build_area%` | Whether the player is standing inside the build area (`true`/`false`). | `true` |
| `%plot_can_build_here%` | Whether the player has build permission at their current location (`true`/`false`). | `true` |
| `%plot_can_worldedit%` | Whether the player can use WorldEdit on this plot (`true`/`false`). | `false` |
| `%plot_can_worldedit_here%` | Whether the player can use WorldEdit at their current location (`true`/`false`). | `false` |
| `%plot_is_muted%` | Whether the player is muted on this plot (`true`/`false`). | `false` |

### Roles & Moderation Counts

| Placeholder | Description | Example Output |
|:---|:---|:---|
| `%plot_roles_count%` | Total number of roles defined on the plot. | `5` |
| `%plot_custom_roles_count%` | Number of custom roles (excluding owner and default roles). | `3` |
| `%plot_roles_limit%` | Maximum allowed roles configured on the plot. | `10` |
| `%plot_members_count%` | Number of users assigned to a non-default role on the plot. | `8` |
| `%plot_role_members_count_<roleName>%` | Number of users assigned to a specific role. | `3` |
| `%plot_banned_count%` | Number of banned players on the plot. | `2` |
| `%plot_muted_count%` | Number of muted players on the plot. | `1` |
| `%plot_chat_muted%` | Whether plot chat is muted (`true`/`false`). | `false` |

### Voting & Rankings

| Placeholder | Description | Example Output |
|:---|:---|:---|
| `%plot_votes%` | Total lifetime votes received by the current plot. | `85` |
| `%plot_votes_weekly%` | Applicable/current-period votes received by the plot. | `24` |
| `%plot_votes_self%` | Number of votes the current player has awarded to this plot. | `1` |
| `%plot_has_voted_self%` | Whether the current player has voted for this plot (`true`/`false`). | `true` |
| `%plot_trending_rank%` <br> *(or `%plot_weekly_rank%`)* | Position of the current plot on the trending leaderboard (`-` if unranked). | `1` |
| `%plot_trending_rank_raw%` | Numeric position on the trending leaderboard (`0` if unranked). | `1` |
| `%plot_is_trending%` | Whether the plot is ranked on the trending leaderboard (`true`/`false`). | `true` |
| `%plot_is_top_<N>%` | Whether the plot is in the top `N` of the trending leaderboard (`true`/`false`). | `true` |

### Milestones

| Placeholder | Description | Example Output |
|:---|:---|:---|
| `%plot_milestone_reached_<milestoneId>%` | Localized whether the plot has reached a voting milestone. | `Yes` |
| `%plot_milestone_reached_raw_<milestoneId>%` | Raw boolean whether the plot has reached a voting milestone (`true`/`false`). | `true` |
| `%plot_milestone_claimed_<milestoneId>%` | Whether a milestone reward has been claimed (`true`/`false`). | `true` |
| `%plot_milestone_can_claim_<milestoneId>%` | Whether a milestone is currently claimable (`true`/`false`). | `false` |
| `%plot_milestones_reached_count%` | Number of voting milestones reached by the plot. | `4` |
| `%plot_milestones_claimed_count%` | Number of voting milestones claimed by the plot. | `3` |
| `%plot_milestones_total_count%` | Total number of configured voting milestones. | `10` |
| `%plot_milestones_all_reached%` | Whether all configured milestones have been reached (`true`/`false`). | `false` |
| `%plot_milestones_all_claimed%` | Whether all configured milestones have been claimed (`true`/`false`). | `false` |
| `%plot_milestone_next_id%` | ID of the next unreached voting milestone. | `votes_100` |
| `%plot_milestone_next_votes_required%` | Required total vote count to reach the next voting milestone. | `100` |
| `%plot_milestone_next_votes_remaining%` | Remaining votes needed to unlock the next voting milestone. | `15` |
| `%plot_milestone_next_progress_percent%` | Progress toward the next unclaimed milestone (`0`–`100`). | `85` |
| `%plot_milestone_next_progress_bar%` | Formatted progress bar toward the next unclaimed milestone. | `████░` |

### Economy & Bank

| Placeholder | Description | Example Output |
|:---|:---|:---|
| `%plot_bank_balance_<economyId>%` | Formatted balance stored in the plot bank for an economy. | `$5,250.00` |
| `%plot_bank_balance_raw_<economyId>%` | Raw numeric balance stored in the plot bank for an economy. | `5250.0` |
| `%plot_bank_addition_<economyId>%` | Formatted income generated into the plot bank per tick. | `$0.50` |
| `%plot_bank_addition_raw_<economyId>%` | Raw numeric income generated into the plot bank per tick. | `0.5` |
| `%plot_bank_has_funds_<economyId>%` | Whether the plot bank has a positive balance in an economy (`true`/`false`). | `true` |
| `%plot_bank_economies_count%` | Number of economies with a positive balance in the plot bank. | `2` |
| `%plot_bank_total_withdrawn_<economyId>%` | Total lifetime amount withdrawn from the plot bank for an economy. | `12500.0` |

### Amplifiers

| Placeholder | Description | Example Output |
|:---|:---|:---|
| `%plot_amplifier_active_<amplifierId>%` | Localized whether a plot amplifier is active. | `Yes` |
| `%plot_amplifier_active_raw_<amplifierId>%` | Raw boolean whether a plot amplifier is active (`true`/`false`). | `true` |
| `%plot_amplifier_remaining_seconds_<amplifierId>%` | Remaining duration of an amplifier in seconds (`0` if inactive). | `3600` |
| `%plot_amplifiers_active_count%` | Number of currently active amplifiers on the plot. | `1` |
| `%plot_worldedit_allowed%` | Whether WorldEdit is enabled on the plot (`true`/`false`). | `true` |

### Build Area, Regions & World

| Placeholder | Description | Example Output |
|:---|:---|:---|
| `%plot_build_area_factor%` | Current build area size multiplier. | `1.5` |
| `%plot_build_area_unlimited%` | Whether build area is unlimited/extended (`true`/`false`). | `false` |
| `%plot_build_area_borders_visible%` | Whether build area borders are displayed (`true`/`false`). | `true` |
| `%plot_borders_width%` | Width of the plot borders. | `64` |
| `%plot_borders_height%` | Height of the plot borders. | `64` |
| `%plot_borders_dimensions%` | Formatted plot dimensions (`WxH`). | `64x64` |
| `%plot_regions_count%` | Total number of regions on the plot (including managed regions). | `5` |
| `%plot_custom_regions_count%` | Number of custom regions created on the plot. | `3` |
| `%plot_custom_regions_with_actions_count%` | Number of custom regions that have at least one reward/action configured. | `2` |
| `%plot_current_region_id%` | ID of the most specific region at the player's location. | `custom:arena` |
| `%plot_current_region_name%` | Display name of the most specific region at the player's location. | `arena (custom)` |
| `%plot_in_custom_region%` | Whether the player is inside any custom region (`true`/`false`). | `true` |
| `%plot_in_region_<regionName>%` | Whether the player is inside a specific region (`true`/`false`). | `true` |
| `%plot_pvp_enabled%` | Whether PvP is enabled at the player's location (`true`/`false`). | `false` |
| `%plot_keep_inventory%` | Whether keep-inventory is enabled at the player's location (`true`/`false`). | `true` |
| `%plot_fire_spread%` | Whether fire spread is enabled at the player's location (`true`/`false`). | `false` |
| `%plot_fluid_flow%` | Whether fluid flow is enabled at the player's location (`true`/`false`). | `true` |
| `%plot_allowed_mobs_count%` | Number of allowed mob types in the player's current region. | `4` |
| `%plot_enabled_damage_causes_count%` | Number of enabled damage causes in the player's current region. | `2` |
| `%plot_time%` | Current plot world time (`0`–`24000`). | `6000` |
| `%plot_is_day%` | Whether the plot world time is daytime (`true`/`false`). | `true` |
| `%plot_time_locked%` | Whether daylight cycle is locked (`true`/`false`). | `true` |
| `%plot_tick_speed_disabled%` | Whether random tick speed is disabled (`true`/`false`). | `false` |
| `%plot_has_storm%` | Whether the plot world currently has rain/storm (`true`/`false`). | `false` |
| `%plot_default_gamemode%` | Plot default game mode attribute. | `ADVENTURE` |
| `%plot_entities_count%` | Number of non-player entities in the plot world. | `18` |
| `%plot_living_entities_count%` | Number of non-player living entities in the plot world. | `6` |

### Tags, Content, Features & Attributes

| Placeholder | Description | Example Output |
|:---|:---|:---|
| `%plot_tags_count%` | Number of tags assigned to the plot. | `3` |
| `%plot_tags_list%` | Comma-separated list of assigned tag IDs. | `parkour, pvp` |
| `%plot_has_tag_<tagId>%` | Whether the plot has a specific tag (`true`/`false`). | `true` |
| `%plot_npcs_count%` | Total number of NPCs on the plot. | `5` |
| `%plot_holograms_count%` | Total number of holograms on the plot. | `4` |
| `%plot_unlocked_items_count%` | Number of unlocked lockable items on the plot. | `7` |
| `%plot_total_lockable_items_count%` | Total number of registered lockable items. | `20` |
| `%plot_item_unlocked_<itemId>%` | Whether a specific lockable item is unlocked (`true`/`false`). | `true` |
| `%plot_item_tag_unlocked_<tag>%` | Whether a lockable item tag is unlocked (`true`/`false`). | `true` |
| `%plot_features_owned_count%` | Number of non-default features owned by the plot. | `4` |
| `%plot_features_activated_count%` | Number of currently activated features on the plot. | `5` |
| `%plot_features_disabled_count%` | Number of owned features currently disabled on the plot. | `1` |
| `%plot_features_total_count%` | Total number of registered features. | `10` |
| `%plot_feature_owned_<featureKey>%` | Whether the plot owns a specific feature (`true`/`false`). | `true` |
| `%plot_feature_active_<featureKey>%` | Whether a specific feature is active on the plot (`true`/`false`). | `true` |
| `%plot_feature_disabled_<featureKey>%` | Whether a specific feature is disabled on the plot (`true`/`false`). | `false` |
| `%plot_attribute_<key>%` | Raw string value of a plot attribute. | `value` |

### Tracked Plot Statistics

| Placeholder | Description | Example Output |
|:---|:---|:---|
| `%plot_peak_online_players%` | All-time peak concurrent online players on the plot. | `18` |
| `%plot_total_visits%` | Total non-owner visits recorded on the plot. | `420` |
| `%plot_unique_visitors_count%` | Total unique non-owner players who have visited the plot. | `135` |
| `%plot_resets_count%` | Number of times the plot build area has been reset. | `2` |
| `%plot_blocks_placed%` | Total blocks placed in the plot world. | `15420` |
| `%plot_blocks_broken%` | Total blocks broken in the plot world. | `4810` |
| `%plot_total_playtime_hours%` | Cumulative playtime spent by all players on the plot in whole hours. | `124` |

---

## Global Placeholders

Global and player-scoped placeholders query player stats, economies, leaderboards, global metrics, features, and packages.

### Player & Economy

| Placeholder | Description | Example Output |
|:---|:---|:---|
| `%housing_default_currency_balance%` | Formatted player balance in the default currency. | `1,500.0` |
| `%housing_default_currency_balance_formatted%` | Display-formatted player balance in the default currency. | `$1,500.00` |
| `%housing_default_currency_balance_raw%` | Raw numeric player balance in the default currency. | `1500.0` |
| `%housing_balance_<economyId>%` | Formatted player balance in a specific economy. | `250` |
| `%housing_balance_formatted_<economyId>%` | Display-formatted player balance in a specific economy. | `250 Tokens` |
| `%housing_balance_raw_<economyId>%` | Raw numeric player balance in a specific economy. | `250.0` |
| `%housing_votes_gained_self%` | Total votes received globally by the player's plots. | `42` |
| `%housing_votes_given_total_self%` | Total votes cast by the player for other plots. | `19` |
| `%housing_display_name_self%` | Player's display name. | `ZorTik` |
| `%housing_attribute_<key>%` | Value of a specific player attribute. | `Value` |
| `%housing_has_attribute_<key>%` | Whether the player has a specific attribute (`true`/`false`). | `true` |
| `%housing_plots_count_self%` | Current number of plots owned by the player. | `3` |
| `%housing_plots_count_limit_self%` | Maximum plot limit the player is allowed to own. | `5` |
| `%housing_plots_remaining_slots_self%` | Remaining plot slots available to the player. | `2` |
| `%housing_plots_limit_increment_self%` | Additional plot slots purchased/earned above the base limit. | `2` |
| `%housing_has_plot_self%` | Whether the player owns at least one plot (`true`/`false`). | `true` |
| `%housing_allow_jumpto_self%` | Whether other players are allowed to `/jumpto` the player (`true`/`false`). | `true` |
| `%housing_plots_visited_count_self%` | Number of distinct plots the player has visited. | `27` |
| `%housing_playtime_on_plots_hours_self%` | Cumulative time the player has spent on plots in whole hours. | `16` |
| `%housing_is_on_plot%` | Whether the player is currently on a plot server (`true`/`false`). | `true` |

### Leaderboards & Rankings

| Placeholder | Description | Example Output |
|:---|:---|:---|
| `%housing_leaderboard_record_<key>_<position>_name%` | Username/name at the specified position for a leaderboard key. | `ZorTik` |
| `%housing_leaderboard_record_<key>_<position>_value%` | Formatted score/value at the specified position for a leaderboard key. | `150` |
| `%housing_leaderboard_record_<key>_<params>_<position>_name%` | Username at the specified position for a parameterized leaderboard view. | `Alex` |
| `%housing_leaderboard_record_<key>_<params>_<position>_value%` | Formatted value at the specified position for a parameterized leaderboard view. | `50000` |
| `%housing_leaderboard_position_<key>_self%` | Current player's 1-based position on the leaderboard (`0` if unranked). | `7` |
| `%housing_leaderboard_position_<key>_<params>_self%` | Current player's 1-based position on a parameterized leaderboard (`0` if unranked). | `12` |

### Metrics & System

| Placeholder | Description | Example Output |
|:---|:---|:---|
| `%housing_metrics_online_players%` | Total count of online players across all active plots. | `120` |
| `%housing_metrics_total_plots%` | Total number of created plots across the entire server. | `450` |
| `%housing_changelog_last_update%` | Date of the last registered update in the changelog. | `1/9 2026` |

### Features & Packages

| Placeholder | Description | Example Output / Notes |
|:---|:---|:---|
| `%housing_feature_name_<featureKey>%` | Displays the name of a feature (e.g. `parkour`). | `Parkour Module` |
| `%housing_feature_description_<featureKey>%` | Displays the description of a feature. | `Challenge your visitors with custom parkour courses.` |
| `%housing_package_name_<packageKey>%` | Returns the display name of a package. Supports dynamic parameters (e.g. `_increment=5`). | `Slot Increase (+5)` |
| `%housing_package_description_<packageKey>%` | Returns the description/lore of a package. Supports dynamic parameters (e.g. `_span=7d`). | `Increases plot size for 7 days.` |
