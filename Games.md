Each event is created as a YAML file inside `games/`. You may organize events in subfolders freely.

To start an event, use its id. The filename, or the relative path when the file is inside a subfolder, becomes the game id:

- `plugins/FullyCustomizedEvents/games/deathmatch.yml` -> `deathmatch`
- `plugins/FullyCustomizedEvents/games/pvp/deathmatch.yml` -> `pvp/deathmatch`


## Game Configuration

Every game supports these top-level YAML fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `game_type` | string | Yes | Event logic type. Supported values are listed below. |
| `name` | string | Recommended | Display name used in messages. If missing, the game id is used. |
| `map` | string | Yes | Default event map. It must be a single id, not a list. You can override it at runtime with `/fce start <game> <map>`. |
| `kit_id` | string | No | Shared kit from `kits/<id>.yml`. Use `/fce kit assign <game> <kit_id>` to set it. |
| `kit` | list | No | Inline inventory given to participants. Usually saved with `/fce kit <game>`. Used when `kit_id` is not set. |
| `min_players` | integer | Yes | Minimum queued players required when the lobby countdown ends. |
| `max_players` | integer | Yes | Maximum queued players. It cannot be lower than `min_players`. |
| `team_size` | integer | `DUELS` only | Team size for `DUELS`. Defaults to `1`. |
| `random_teams` | boolean | `DUELS` only | If `false` and `team_size > 1`, players can choose teams in the lobby using the selector item. |
| `time_preparation` | integer | Recommended | Arena countdown before the game actually starts. |
| `max_time` | integer | Recommended | Maximum match time in seconds. Use `0` for no generic time limit. |
| `drop_itens` | boolean | No | If `true`, event deaths may drop items. The current key is intentionally written as `drop_itens`. |
| `border_enabled` | boolean | No | If `false`, this game ignores the safe border even when the map has `settings.border_enabled: true`. |
| `anonymous_visuals` | boolean | No | Enables visual anonymity for this game. |
| `end_lobby_commands` | list | No | Console commands run after the queue closes and before the arena session starts. |
| `start_commands` | list | No | Console commands run when the game enters the running match state. |
| `end_commands` | list | No | Console commands run when the session ends. |
| `messages` | section | No | Message overrides for this game only. |
| `prizes` | list | No | Console commands executed for winners. |
| `mvp_prize` | list | Supported modes only | Console commands executed for the MVP in supported modes. |
| `settings` | section | No | General and game-type-specific settings. |

The `settings` section defines the behavior of that specific event. You can create several events of the same type and change their settings to offer different variations. Each game type has its own settings, so check the mode section before creating a new event.

> [!TIP]
> `worldguard_override` can be used by any game type.

## Kits

Kits can be configured in two ways:

- Shared kit file: stand with the desired inventory and run `/fce kit save <id> <display name>`. This writes `kits/<id>.yml`.
- Inline game kit: run `/fce kit <game>`. This writes the current inventory directly into `games/<game>.yml` under `kit:`.

To make a game use a shared kit, run:

```text
/fce kit assign <game> <kit_id>
```

`kit_id` takes priority over inline `kit:`. `/fce fullcheck` reports missing or invalid kit ids.

## Rewards

Reward commands are executed by the console.

```yaml
prizes:
  - "give {player} diamond 5"

mvp_prize:
  - "give {player} netherite_ingot 1"
```

Common placeholders:

- `{player}`
- `{points}`
- `{team}`

> [!TIP]
> You can start a game without running end rewards by using `/fce start <game> --no-rewards`.

## Lifecycle Commands

You can run commands at specific moments in the event lifecycle. This lets you add extra behavior such as announcements, flags, map recovery, item delivery, or integration with other plugins. These commands are executed by the console and do not accept reward placeholders.

```yaml
end_lobby_commands:
  - "say Lobby closed"

start_commands:
  - "say Event started"

end_commands:
  - "say Event ended"
```

## Supported Game Types

Fully customized events ships with preconfigured games. Use this page to understand which settings each type accepts.

> [!CAUTION]
> Every game requires `spectator_spawn` to be configured in the map.

> [!TIP]
> After configuring a game, run `/fce fullcheck` to verify the files before opening the event to players.

### `ELIMINATION`

The last player alive wins. Eliminated players become spectators. The player with the most kills may receive `mvp_prize`.

```yaml
settings:
  melee_attack: true
  ranged_attack: true
  break_block: false
  place_block: false
```

### `DEATHMATCH`

Players score points through kills. The player with the most points wins when `max_time` ends.

```yaml
settings:
  melee_attack: true
  ranged_attack: true
  break_block: false
  place_block: false
```

### `TEAMS_DEATHMATCH`

RED vs BLUE team deathmatch. Team score decides the winner. Friendly fire is blocked. The winning team's MVP may receive `mvp_prize`.

```yaml
settings:
  melee_attack: true
  ranged_attack: true
  break_block: false
  place_block: false
  protection_level: 0
```

`protection_level` applies Protection enchantment level to the team's leather armor. Use `0` for no enchantment.

### `POINTS`

A timed points event where scoring is controlled externally by command.

Scoring commands:

```text
/fce points give <player> <amount>
/fce points take <player> <amount>
```

```yaml
settings:
  melee_attack: true
  ranged_attack: true
  break_block: false
  place_block: false
```

### `DUELS`

Elimination tournament with parallel duel arenas inside one map. When there is an odd number of players or teams, Fully customized events applies automatic byes.

Game fields:

```yaml
team_size: 1
random_teams: true
```

For solo duels, use `team_size: 1`. For duos or trios, use `team_size: 2` or `3`. If `random_teams: false`, players choose their team in the lobby using the selector item configured in `items.yml`.

```yaml
settings:
  melee_attack: true
  ranged_attack: true
```

Simultaneous arena spawns are configured in the map file under `duel_arenas`. See [Maps and Map Settings](https://github.com/leogianfagna/fully-customizable-games/wiki/Maps-and-Map-Settings) for `/fce map <map> duel_<arena>_a` and `/fce map <map> duel_<arena>_b`.

### `TNT_TAG`

Tagged players carry TNT and pass it to another player by hitting them. Whoever is tagged at the end of the round is eliminated.

```yaml
settings:
  round_seconds: 45
  initial_tagged: 1
  tag_cooldown_seconds: 2
  marker_slot: 8 # min 0, max 35
  tagged_speed_level: 3
  untagged_speed_level: 2
```

### `BOMBLOBBERS`

Two teams on separate islands throw TNT at the enemy island. Allied TNT does not damage or break the team's own island.

```yaml
settings:
  max_tnt_mounted: 4
  tnt_recharge_time: 4
  boost_recharge_time: 8
  starting_tnt: 2
  tnt_slot: 4
  tnt_fuse_ticks: 45
  tnt_velocity: 1.25
  tnt_vertical_velocity: 0.45
  enemy_area_repulsion_strength: 1.25
  boost_strength: 1.2
  boost_y_strength: 0.55
```

### `SPLEGG`

Players shoot eggs with a configured tool to break the platform. The last player alive wins.

```yaml
settings:
  tool_material: DIAMOND_SHOVEL
  tool_slot: 0  # min 0, max 8
  egg_velocity: 1.7
  break_radius: 0
  drop_blocks: false
```

### `QUAKE`

Players use a railgun-like tool to fire fast projectiles. The player with the most points at the end wins.

```yaml
settings:
  tool_material: WOODEN_HOE
  tool_slot: 0  # min 0, max 8
  projectile_velocity: 6.0
  shoot_cooldown_ticks: 15
```

### `MOB_HUNT`

Event-controlled mobs spawn around the map center. Killing mobs gives points. Profiles change which mobs appear and how scoring works.

Settings for the farm animal profile:

```yaml
settings:
  profile: FARM
  weapon: IRON_SWORD
  spawn_interval_seconds: 3
  spawn_batch_size: 3
  max_alive_mobs: 25
  max_alive_ticks: 600
  show_mob_names: true
  allow_negative_points: false
  pig_points: 3
  chicken_points: 1
  cow_points: 5
  pig_weight: 4
  chicken_weight: 5
  cow_weight: 3
  prank_chance: 0.12
  prank_cow_points: -5
```

Settings for the bat profile:

```yaml
settings:
  profile: BATS
  weapon: IRON_SWORD
  spawn_interval_seconds: 2
  spawn_batch_size: 4
  max_alive_mobs: 35
  max_alive_ticks: 600
  show_mob_names: true
  allow_negative_points: false
  bat_low_points: 1
  bat_high_points: 3
  bat_high_chance: 0.25
```

### `MINIWALLS`

Four teams each have a wither/base. Players respawn while their team's wither is alive. A team is eliminated when its wither is dead and its players have been eliminated.

```yaml
settings:
  melee_attack: true
  ranged_attack: true
  respawn_cooldown_seconds: 5
  wither_health: 100.0
  wither_decay_per_second: 1.0
```

### `BLOCK_PARTY`

Players stand on a colored terracotta platform. Each round displays a target color and removes every other color. Anyone who falls below the platform is eliminated.

```yaml
settings:
  starting_colors: 2
  max_colors: 10
  rounds_per_difficulty: 2
  display_seconds: 6
  min_display_seconds: 2
  display_decrease_per_round: 1
  round_delay_seconds: 3
  fall_offset: 4
  color_slot: 4
```

`fall_offset` controls how far below the platform a player must fall before being eliminated.

### `SOCCER`

Two teams push a slime ball into goal areas. The team with the most points wins. If the match is tied at the time limit, golden goal is enabled. Players may also be eliminated for repeated own goals, according to the mode logic.

```yaml
settings:
  ball_health: 1024.0
  ball_kick_strength: 1.35
  ball_kick_y_velocity: 0.18
  hoe_material: WOODEN_HOE
  hoe_slot: 0  # min 0, max 8
```

## Configuring Maps for Games

You can start an event on any map that has the required configuration for that game type. If you do not specify a map, Fully customized events uses the `map` declared as the default in the game file.

To choose a map by command, use:

```text
/fce start <game> <map>
```

Each event type may require its own map configuration, such as spawns, goal areas, withers, breakable regions, or a platform. See [Maps and Map Settings](https://github.com/leogianfagna/fully-customizable-games/wiki/Maps-and-Map-Settings) to configure each map correctly.
