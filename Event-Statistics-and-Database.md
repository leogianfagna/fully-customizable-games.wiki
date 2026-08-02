Fully customized events saves event statistics to SQL, configured in `game_config.yml`.

The implementation is intentionally small: it exists to power a fixed set of PlaceholderAPI placeholders inside the server, not to be a full analytics platform.

## Database Options

### SQLite

SQLite is the recommended option for a single event server.

```yaml
database:
  type: SQLITE
  sqlite:
    file: data/statistics.db
```

The plugin includes the SQLite JDBC driver in the final jar, so the jar is larger. Runtime performance is still protected because the plugin writes only when an event finishes.

### MySQL

MySQL is still supported for servers that want an external/shared database.

```yaml
database:
  type: MYSQL
  connect_timeout_ms: 5000
  mysql:
    host: 127.0.0.1
    port: 3306
    database: megaevents
    username: root
    password: ""
    use_ssl: false
```

## Performance Model

The plugin does not write to SQL during every action.

It follows this flow:

1. During the event, counters stay in memory.
2. When the event finishes, the plugin builds one snapshot.
3. A background writer thread saves the snapshot.
4. SQL writes run inside one transaction.
5. Placeholder values are refreshed into memory cache.

This keeps gameplay away from disk/network latency and makes PlaceholderAPI reads cheap.

## Tables

Only three tables are needed:

- `fce_players`: UUID, latest name, first seen, last seen.
- `fce_stat_event_runs`: one row per completed event, used mainly for last winner.
- `fce_stat_player_totals`: lifetime totals per player and event type.

The totals table uses fixed columns for the final placeholder set:

- `participations`
- `wins`
- `kills`
- `score`
- `highest_score`
- `blocks_broken`
- `finalists`
- `survivals`
- `tnt_passes`
- `tnt_time_seconds`
- `tnt_thrown`
- `traps_triggered`
- `mob_kills`
- `wither_kills`
- `goals`
- `mvp_count`

## Placeholders

Every placeholder returns a ready-to-display value, usually:

```text
PlayerName - value
```

Last-winner placeholders return:

```text
PlayerName - dd/MM/yyyy HH:mm
```

If there is no data yet, the placeholder returns `-`.

Every top-player statistic can also be split into name and value:

```text
%fce_elimination_top_killer%       -> PlayerName - 10
%fce_elimination_top_killer_name%  -> PlayerName
%fce_elimination_top_killer_value% -> 10
```

Player-specific placeholders return the value for the player that PlaceholderAPI is resolving:

```text
%fce_player_wins%
%fce_player_participations%
%fce_player_mvp%
%fce_elimination_player_kills%
%fce_points_player_score%
```

Global player placeholders sum all event types. Event player placeholders read only that event type. For `highest_score`, the global value uses the best score across event types instead of summing records.

### Global

These placeholders sum the player's records across every event type:

- `%fce_top_winner%`
- `%fce_top_winner_name%`
- `%fce_top_winner_value%`
- `%fce_top_participant%`
- `%fce_top_participant_name%`
- `%fce_top_participant_value%`
- `%fce_top_mvp%`
- `%fce_top_mvp_name%`
- `%fce_top_mvp_value%`

Aliases are also available:

- `%fce_global_top_winner%`
- `%fce_global_top_participant%`
- `%fce_global_top_mvp%`

Generic global top placeholders are also supported:

```text
%fce_top_<stat>%
%fce_top_<stat>_name%
%fce_top_<stat>_value%
```

Example:

```text
%fce_top_kills_name%
%fce_top_kills_value%
```

Generic event top placeholders are supported too:

```text
%fce_<event_type>_top_<stat>%
%fce_<event_type>_top_<stat>_name%
%fce_<event_type>_top_<stat>_value%
```

Example:

```text
%fce_deathmatch_top_kills_name%
%fce_deathmatch_top_kills_value%
```

Supported stat names include:

- `wins` or `winner`
- `participations` or `participant`
- `mvp`
- `kills` or `killer`
- `score`
- `highest_score`
- `blocks_broken`
- `finalists`
- `survivals`
- `tnt_passes`
- `tnt_time`
- `tnt_thrown`
- `traps`
- `mob_kills`
- `wither_kills`
- `goals`

### ELIMINATION

- `%fce_elimination_last_winner%`
- `%fce_elimination_top_winner%`
- `%fce_elimination_top_killer%`
- `%fce_elimination_top_participant%`

### DEATHMATCH

- `%fce_deathmatch_last_winner%`
- `%fce_deathmatch_top_winner%`
- `%fce_deathmatch_top_killer%`
- `%fce_deathmatch_highest_score%`

### TEAMS_DEATHMATCH

- `%fce_teams_deathmatch_last_winner%`
- `%fce_teams_deathmatch_top_winner%`
- `%fce_teams_deathmatch_top_killer%`
- `%fce_teams_deathmatch_top_mvp%`

### POINTS

- `%fce_points_last_winner%`
- `%fce_points_top_winner%`
- `%fce_points_highest_score%`
- `%fce_points_top_scorer%`

### DUELS

- `%fce_duels_last_winner%`
- `%fce_duels_top_winner%`
- `%fce_duels_top_participant%`
- `%fce_duels_top_finalist%`

### TNT_TAG

- `%fce_tnt_tag_last_winner%`
- `%fce_tnt_tag_top_winner%`
- `%fce_tnt_tag_top_tnt_passes%`
- `%fce_tnt_tag_top_tnt_time%`

### BOMBLOBBERS

- `%fce_bomblobbers_last_winner%`
- `%fce_bomblobbers_top_winner%`
- `%fce_bomblobbers_top_killer%`
- `%fce_bomblobbers_top_tnt_thrown%`

### SPLEGG

- `%fce_splegg_last_winner%`
- `%fce_splegg_top_winner%`
- `%fce_splegg_top_blocks_broken%`
- `%fce_splegg_top_participant%`

### QUAKE

- `%fce_quake_last_winner%`
- `%fce_quake_top_winner%`
- `%fce_quake_top_killer%`
- `%fce_quake_highest_score%`

### MOB_HUNT

- `%fce_mob_hunt_last_winner%`
- `%fce_mob_hunt_top_winner%`
- `%fce_mob_hunt_top_traps%`
- `%fce_mob_hunt_top_mob_killer%`

### MINIWALLS

- `%fce_miniwalls_last_winner%`
- `%fce_miniwalls_top_winner%`
- `%fce_miniwalls_top_killer%`
- `%fce_miniwalls_top_wither_killer%`

### BLOCK_PARTY

- `%fce_block_party_last_winner%`
- `%fce_block_party_top_winner%`
- `%fce_block_party_top_survivor%`
- `%fce_block_party_top_participant%`

### SOCCER

- `%fce_soccer_last_winner%`
- `%fce_soccer_top_winner%`
- `%fce_soccer_top_scorer%`
- `%fce_soccer_top_participant%`

## Reload Behavior

`/fce reload` reloads the database configuration when no event is active. If the database type or connection settings change, the plugin closes the old statistics service and starts a new one.

If a connection fails, the plugin logs a warning and continues running events normally. Statistics will not be saved until the database configuration is fixed and reloaded.
