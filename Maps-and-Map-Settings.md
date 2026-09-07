Maps are YAML files in `maps/`. A map contains arena positions, spectator position, optional duel arenas and mode-specific `settings`. You can use the same map for **multiple event types** as long as you define all required settings.

The map id is the file path relative to `maps/`, without `.yml`. If a filename is unique, the filename without folders may also work as an alias.

- `maps/default.yml` -> `default`
- `maps/splegg_map.yml` -> `splegg_map`
- `maps/pvp/arena_1.yml` -> `pvp/arena_1`

## Creating and Editing Maps In Game

Create a map:

```text
/fce mapcreate arena_1 "Arena 1"
```

This will create a new map with `center` **positioned in your current location**. Then, set common positions:

```text
/fce map arena_1 center
/fce map arena_1 spectator
/fce map arena_1 solo
/fce map arena_1 teams red|blue|green|yellow|purple|orange|white|black
```

> [!TIP]
> Use `/fce tpmap arena_1` to teleport to a map center.

Required mode-specific `settings` are configured with the [Map Editor](#map-editor).

## Respawns
You can define multiple respawn points (run same command multiple times) for both SOLO and TEAMS (red, blue, etc.). The plugin will randomly assign players to one of the available respawn points.

The more respawn points you configure, the better, as this prevents all players from spawning in the same location.

### Team Respawns

`respawns.teams` is keyed by team name.

| Mode | Required keys |
| --- | --- |
| `TEAMS_DEATHMATCH` | From `red` + `blue` through the game's configured `max_teams` |
| `TEAMS_ELIMINATION` | From `red` + `blue` through the game's configured `max_teams` |
| `TEAMS_POINTS` | From `red` + `blue` through the game's configured `max_teams` |
| `TEAMS_KOTH` | From `red` + `blue` through the game's configured `max_teams` |
| `BOMBLOBBERS` | `red`, `blue` |
| `SOCCER` | `red`, `blue` |
| `MINIWALLS` | `green`, `yellow`, `blue`, `red` |

The team order is `red`, `blue`, `green`, `yellow`, `purple`, `orange`, `white`, `black`. If a game has `players.max_teams: 4`, the map must define `red`, `blue`, `green`, and `yellow`. 

> [!TIP]
> Don't forget to use `/fce fullcheck`; reports any missing team respawn before the event can start.

## DUELS Arenas

`DUELS` uses a different configuration from the other modes to **allow more than one duel to happen at the same time**.

If you define more than one arena, the plugin uses the next configured arenas so duels can run simultaneously without making other players wait to play.

You can create one or more parallel arenas. **Each** arena needs:

- `id`
- at least one `team_a` spawn
- at least one `team_b` spawn

Add spawns in game:

```yaml
# Command pattern
/fce map <map-id> <respawn-id_side>

# Example for first arena
/fce map duels duel_1_a
/fce map duels duel_1_b

# Example for second arena
/fce map duels duel_2_a
/fce map duels duel_2_b
```

If a side has fewer spawn points than players, Fully customized events reuses the side's spawns in rotation. Final configuration expected:

```yaml
duel_arenas:
  - id: a
    team_a:
      - world: world
        x: 600.5
        y: 65.0
        z: 600.5
        yaw: 90.0
        pitch: 0.0
    team_b:
      - world: world
        x: 620.5
        y: 65.0
        z: 600.5
        yaw: -90.0
        pitch: 0.0
```

## Map Editor

The Map Editor configures required mode-specific `settings` for custom maps. Open it with:

```text
/fce mapeditor <map>
```

Workflow:

1. Run `/fce mapeditor <map>`.
2. Click the game type you want to configure.
3. Your hotbar is cleared and replaced with editor tools for that game type.
4. Use the tools to mark positions or areas.
5. Drop the barrier in hotbar slot 9 to save.
6. Drop the fire charge in hotbar slot 8 to cancel and exit.

While editing, inventory interaction, item swapping, dropping regular tools, block breaking, and block placing are blocked. The editor restores the previous hotbar when you save or cancel.

If you try to save while required settings are missing, the editor sends a warning listing the missing `settings.*` keys and keeps the session open. Nothing is written until the save validation passes.

## Safe Border

Safe border is configured per map and can be enabled or disabled per game. It is not a physical wall. Living participants outside the radius take damage each second. **Spectators and eliminated spectators are not damaged**.

Map settings:

```yaml
settings:
  border_shape: CIRCLE
  border_start_radius: 80
  border_end_radius: 20
  border_start_after_seconds: 60
  border_shrink_seconds: 180
  border_damage_per_second: 2.0
  border_warning_distance: 8
```

Game setting:

```yaml
settings:
  border_enabled: true
```

> [!IMPORTANT]
> The game decides whether the border is active. The map only defines how that border behaves.

For map tuning, set `debug_barrier: true` in `game_config.yml`. This draws global particles on the safe border every 40 ticks, draws small player-height markers at the closest border point for participants near or outside the border, and shows an administrative action bar when the calculated radius changes. Keep it disabled in live events because it is intentionally visual and can be expensive on large borders.

| Setting | Type | Description |
| --- | --- | --- |
| `border_shape` | string | Currently supports `CIRCLE`. |
| `border_start_radius` | double | Starting radius from `center`. |
| `border_end_radius` | double | Final radius after shrinking. |
| `border_start_after_seconds` | int | Seconds after game start before shrinking begins. |
| `border_shrink_seconds` | int | Seconds to shrink from start radius to end radius. |
| `border_damage_per_second` | double | Damage applied per second outside the radius. |
| `border_warning_distance` | double | Distance near border where warnings begin. |

## Preparation Cleanup
When a game starts preparing, the plugin removes old dropped items and non-player living mobs from the loaded map area before the preparation countdown. Dropped items are always removed.

Living entities created by the current event run are tagged and kept; untagged or older tagged mobs are treated as residue. This prevents residue from a previous event, such as Mob Hunt animals, Miniwalls withers, Soccer balls, or dropped kit items, from carrying into the next game on the same map.

Optional map settings:

| Setting | Type | Description |
| --- | --- | --- |
| `preparation_cleanup_enabled` | boolean | Enables preparation cleanup. Defaults to `true`. |
| `preparation_cleanup_radius` | double | Horizontal cleanup radius from `center`. Defaults to `max_spec_range`, with a minimum of 16 blocks. |
| `preparation_cleanup_y_radius` | double | Vertical cleanup radius from `center`. Defaults to the world's playable height around the center. |
| `duel_arena_cleanup_radius` | double | Horizontal cleanup radius around each DUELS arena. Defaults to the arena spawn spread plus 24 blocks. |

## Map Backups and Restoration

Fully customized events creates a local SQLite-backed map backup `map_backups.db`. Modes that modify map blocks capture affected regions before the match changes them and restore those regions incrementally.

This also lets the plugin recover pending map backups after crashes or restarts without requiring Redis.

Relevant modes include:

- `BOMBLOBBERS`
- `SPLEGG`
- `BLOCK_PARTY`

> [!CAUTION]
> Keep the plugin data folder and `data/map_backups.db` intact if you depend on pending backup restoration.

## Validation
You do not want bugs happening during your events. So when you finish a configuration, run:

```text
/fce fullcheck
```

This checks all required configuration for every map and game by event type. It also checks dynamic team modes against their configured `players.max_teams`, so missing `respawns.teams.<team>` entries are reported before the event can start.

The command returns a list of all problems found so you can fix them before starting your events.
