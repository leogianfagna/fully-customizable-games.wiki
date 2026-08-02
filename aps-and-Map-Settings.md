Maps are YAML files in `maps/`. A map contains arena positions, spectator position, optional duel arenas and mode-specific `settings`. You can use the same map for multiple event types as long as you define all required settings.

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
/fce map arena_1 teams blue|red|green|yellow
```

`solo` appends your current position to `respawns.solo`.

`teams <team>` appends your current position to `respawns.teams.<team>`.

> [!TIP]
> Use `/fce tpmap arena_1` to teleport to a map center.

Required mode-specific `settings` are configured with the [Map Editor](#map-editor).

## Team Respawns

`respawns.teams` is keyed by team name. Each team may have multiple spawn points, and Fully customized events rotates through that team's list when placing players. This means you can run `/fce map arena_1 teams blue` multiple times and define multiple spawn points for that team.

| Mode | Required keys |
| --- | --- |
| `TEAMS_DEATHMATCH` | `red`, `blue` |
| `BOMBLOBBERS` | `red`, `blue` |
| `SOCCER` | `red`, `blue` |
| `MINIWALLS` | `green`, `yellow`, `blue`, `red` |

`DUELS` uses `duel_arenas` instead of `respawns.teams`.

## DUELS Arenas

`DUELS` uses a different configuration from the other modes to allow more than one duel to happen at the same time. If you define more than one arena, the plugin uses the next configured arenas so duels can run simultaneously without making other players wait to play.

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

| Game type | Tools | How to use |
| --- | --- | --- |
| `SOCCER` | `TIME BLUE` axe, `TIME RED` axe, slime ball | Left click with a team axe sets goal point 1; right click sets goal point 2. Click with the slime ball to set the ball spawn. |
| `SPLEGG` | Break-area axe | Left click sets one corner of the breakable cuboid; right click sets the opposite corner. |
| `BLOCK_PARTY` | Platform axe | Left click sets one platform corner; right click sets the opposite corner. |
| `BOMBLOBBERS` | RED area axe, BLUE area axe | Left click sets area point 1 for that team; right click sets area point 2. |
| `MINIWALLS` | GREEN, YELLOW, BLUE, and RED wither markers | Click at each wither position while looking in the direction the wither should face. |
| `MOB_HUNT` | Spawn-radius slime ball | Stand on the radius edge and click; the distance from `center` becomes `spawn_radius`. |

The editor currently covers map settings required by `MOB_HUNT`, `BLOCK_PARTY`, `BOMBLOBBERS`, `MINIWALLS`, `SOCCER`, and `SPLEGG`. Common spawns still use `/fce map <map> spectator`, `/fce map <map> center`, `/fce map <map> solo`, `/fce map <map> teams <team>`, and DUELS arena spawn targets.

## Safe Border

Safe border is configured per map and can be enabled or disabled per game. It is not a physical wall. Living participants outside the radius take damage each second. Spectators and eliminated spectators are not damaged.

Map settings:

```yaml
settings:
  border_enabled: true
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
border_enabled: true
```

If the game has `border_enabled: false`, the map border is ignored.

| Setting | Type | Description |
| --- | --- | --- |
| `border_enabled` | boolean | Enables the map safe border. |
| `border_shape` | string | Currently supports `CIRCLE`. |
| `border_start_radius` | double | Starting radius from `center`. |
| `border_end_radius` | double | Final radius after shrinking. |
| `border_start_after_seconds` | int | Seconds after game start before shrinking begins. |
| `border_shrink_seconds` | int | Seconds to shrink from start radius to end radius. |
| `border_damage_per_second` | double | Damage applied per second outside the radius. |
| `border_warning_distance` | double | Distance near border where warnings begin. |

## Per game Map Settings
If a map is used by more than one game mode, you need to define the required settings for it to work correctly. See below what each game mode requires.

### `MOB_HUNT`

| Setting | Type | Description |
| --- | --- | --- |
| `spawn_radius` | double | Horizontal radius from `center` where mobs can spawn. |


### `BLOCK_PARTY`

| Setting | Type | Description |
| --- | --- | --- |
| `world` | string | Platform world. |
| `platform_min_x` | int | Minimum platform X. |
| `platform_max_x` | int | Maximum platform X. |
| `platform_y` | int | Platform Y level. |
| `platform_min_z` | int | Minimum platform Z. |
| `platform_max_z` | int | Maximum platform Z. |


### `BOMBLOBBERS`

| Setting | Type | Description |
| --- | --- | --- |
| `world` | string | World for breakable areas. |
| `red_area_x1` | double | First X corner of RED island area. |
| `red_area_z1` | double | First Z corner of RED island area. |
| `red_area_x2` | double | Second X corner of RED island area. |
| `red_area_z2` | double | Second Z corner of RED island area. |
| `blue_area_x1` | double | First X corner of BLUE island area. |
| `blue_area_z1` | double | First Z corner of BLUE island area. |
| `blue_area_x2` | double | Second X corner of BLUE island area. |
| `blue_area_z2` | double | Second Z corner of BLUE island area. |

The Y range is not configured. Fully customized events treats any height inside the X/Z rectangle as part of that area.

WorldGuard note: BombLobbers TNT bypasses region TNT protection while `worldguard.override_enabled` and the game's `settings.worldguard_override` are enabled. If you disable that bypass, configure the region manually:

```text
/rg flag <region> tnt allow
```

### `MINIWALLS`

| Setting | Type | Description |
| --- | --- | --- |
| `world` | string | World for all withers. |
| `wither_protection_radius` | double | Radius where block break/place is blocked around each wither. |
| `wither_attack_range` | double | Wither attack range. |
| `green_wither_x` | double | GREEN wither X. |
| `green_wither_y` | double | GREEN wither Y. |
| `green_wither_z` | double | GREEN wither Z. |
| `green_wither_yaw` | double | GREEN wither Z. |
| `green_wither_pitch` | double | GREEN wither Z. |
| `yellow_wither_x` | double | YELLOW wither X. |
| `yellow_wither_y` | double | YELLOW wither Y. |
| `yellow_wither_z` | double | YELLOW wither Z. |
| `yellow_wither_yaw` | double | GREEN wither Z. |
| `yellow_wither_pitch` | double | GREEN wither Z. |
| `blue_wither_x` | double | BLUE wither X. |
| `blue_wither_y` | double | BLUE wither Y. |
| `blue_wither_z` | double | BLUE wither Z. |
| `blue_wither_yaw` | double | GREEN wither Z. |
| `blue_wither_pitch` | double | GREEN wither Z. |
| `red_wither_x` | double | RED wither X. |
| `red_wither_y` | double | RED wither Y. |
| `red_wither_z` | double | RED wither Z. |
| `red_wither_yaw` | double | GREEN wither Z. |
| `red_wither_pitch` | double | GREEN wither Z. |

### `SOCCER`

| Setting | Type | Description |
| --- | --- | --- |
| `world` | string | Field world. |
| `ball_x` | double | Initial ball X. |
| `ball_y` | double | Initial ball Y. |
| `ball_z` | double | Initial ball Z. |
| `ball_size` | int | Slime size used as the ball. |
| `red_goal_x1` | double | RED goal first X. |
| `red_goal_y1` | double | RED goal first Y. |
| `red_goal_z1` | double | RED goal first Z. |
| `red_goal_x2` | double | RED goal second X. |
| `red_goal_y2` | double | RED goal second Y. |
| `red_goal_z2` | double | RED goal second Z. |
| `blue_goal_x1` | double | BLUE goal first X. |
| `blue_goal_y1` | double | BLUE goal first Y. |
| `blue_goal_z1` | double | BLUE goal first Z. |
| `blue_goal_x2` | double | BLUE goal second X. |
| `blue_goal_y2` | double | BLUE goal second Y. |
| `blue_goal_z2` | double | BLUE goal second Z. |

### `SPLEGG`

| Setting | Type | Description |
| --- | --- | --- |
| `min_break_x` | int | Minimum breakable X. |
| `max_break_x` | int | Maximum breakable X. |
| `min_break_y` | int | Minimum breakable Y. |
| `max_break_y` | int | Maximum breakable Y. |
| `min_break_z` | int | Minimum breakable Z. |
| `max_break_z` | int | Maximum breakable Z. |

## Map Backups and Restoration

Fully customized events creates a local SQLite-backed map backup store in `data/map_backups.db`. Modes that modify map blocks capture affected regions before the match changes them and restore those regions incrementally. This also lets the plugin recover pending map backups after crashes or restarts without requiring Redis.

Relevant modes include:

- `BOMBLOBBERS`
- `SPLEGG`
- `BLOCK_PARTY`

Keep the plugin data folder and `data/map_backups.db` intact if you depend on pending backup restoration.

## Validation
You do not want bugs happening during your events. So when you finish a configuration, run:

```text
/fce fullcheck
```

This checks all required configuration for every map and game by event type. It helps prevent errors before they happen. The command returns a list of all problems found so you can fix them before starting your events.
