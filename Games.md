Each event is created as a YAML file inside `games/`. You may organize events in subfolders freely.

To start an event, use its `id`. The filename, or the relative path when the file is inside a subfolder, becomes the game id:

- `/games/deathmatch.yml` -> `deathmatch`
- `/games/pvp/deathmatch.yml` -> `pvp/deathmatch`


## Game Configuration

Every game supports this layout:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `game_type` | string | Yes | Event logic type. Supported values are listed below. |
| `name` | string | Recommended | Display name used in messages. If missing, the game id is used. |
| `maps` | list | Yes | Maps allowed for this event. The first id is used by `/fce start <game>` when no map is provided. Voting uses this list to fill map options. |
| `players.min_players` | integer | Yes | Minimum queued players required when the lobby countdown ends. |
| `players.max_players` | integer | Yes, for **individual** games. | Maximum queued players for individual events. It cannot be lower than `players.min_players`. Team/clan queue limits are derived from `max_teams * max_players_per_team`. |
| `players.group_mode` | string | No | Group source. Use `INTERNAL` for plugin-managed teams, or `ULTIMATE_CLANS` to group players by UltimateClans clan. Defaults to `INTERNAL`. Supported by `DUELS` and `TEAMS_*`. |
| `players.max_teams` | integer | Yes, for **group mode** games. | Maximum duel teams, dynamic teams, or clans. Internal `TEAMS_*` games are capped to the 8 visual team slots: `red`, `blue`, `green`, `yellow`, `purple`, `orange`, `white`, `black`. |
| `players.max_players_per_team` | integer | Yes, for **group mode** games. | Maximum players per duel team, dynamic team, or external clan. |
| `players.team_distribution` | string | `TEAMS_*` with `INTERNAL` groups | Team activation strategy. `capacity` is the default and only creates extra teams when the current active teams would exceed `max_players_per_team`. `spread` uses as many non-empty teams as possible, up to `max_teams`. |
| `players.random_teams` | boolean | Internal `DUELS` only | If `false` and `max_players_per_team > 1`, players can choose duel teams in the lobby using the selector item. Ignored when `group_mode: ULTIMATE_CLANS` because clans define the teams. |
| `players.anonymous_visuals` | boolean | No | Enables visual anonymity for this game. |
| `timers.time_preparation` | integer | Recommended | Arena countdown before the game actually starts. |
| `timers.max_time` | integer | Recommended | Maximum match time in seconds. Use `0` for no generic time limit. |
| `prizes.winner` | list | No | Console commands executed for winners. |
| `prizes.mvp` | list | Supported modes only | Console commands executed for the MVP in supported modes. |
| `settings.border_enabled` | boolean | No | Enables or disables the safe border for this game. The map only provides the border geometry and damage settings. |
| `settings` | section | No | General and game-type-specific settings. |
| `items.drop_itens_on_death` | boolean | No | If `true`, drop the player's current inventory, armor, and extra slots. If using player items, the player may lose their entire inventory upon death. |
| `items.kit_id` | string | No | Shared kit from `kits/<id>.yml`. |
| `items.kit` | list | No | Inline inventory given to participants. Usually saved with `/fce kit <game>`. Used when `items.kit_id` is not set. |
| `commands.end_lobby` | list | No | Console commands run after the queue closes and before the arena session starts. |
| `commands.start` | list | No | Console commands run when the game enters the running match state. |
| `commands.end` | list | No | Console commands run when the session ends. |
| `commands.exit` | list | No | Console commands run when one player leaves the event queue/lobby or active event individually. |
| `messages` | section | No | Message overrides for this game only. |

The `settings` section defines the behavior of that specific event. You can create several events of the same type and change their settings to offer different variations. Each game type has its own settings, so check the mode section before creating a new event.

> [!TIP]
> `worldguard_override` can be used by any game type.

## Group mode

Some event modes are played in teams. Teams can be managed internally by FCE or by an external plugin. Currently, the following configurations are supported:

- INTERNAL
- ULTIMATE_CLANS

To change the team manager, set the following in the configuration:

```yaml
players:
  group_mode: ULTIMATE_CLANS
```

When the team manager is external, such as `ULTIMATE_CLANS`, every queued player must belong to a clan. A new clan is rejected once `max_teams` is reached, and a clan cannot queue more than `max_players_per_team` members.

Therefore, the maximum number of players is `max_teams * max_players_per_team`.

### Internal group mode

Internal group mode separates teams into up to 8 colors. It is recommended that kits for this game mode do not include armor, because the plugin equips players with leather armor matching their team color. You can freely configure the protection level of this armor:

```yml
settings:
  protection_level: 5
```

The plugin activates teams according to `team_distribution`, up to `max_teams`. `capacity` is the default: it activates only the number of teams needed so no active team exceeds `max_players_per_team`.

`spread` activates as many non-empty teams as possible, so 5 players with `max_teams: 4` use 4 teams.

Players are assigned to teams randomly. This behavior can only be changed in `DUELS`, which creates a menu during the preparation phase that allows players to choose their team:

```yml
players:
  random_teams: false
```

### Group game types
- DUELS
- TEAMS_DEATHMATCH
- TEAMS_ELIMINATION
- TEAMS_POINTS
- TEAMS_KOTH

### Messages

Messages and point targets that normally show `{team}`, `{target}`, `{player1}`, or `{player2}` use the clan display name.

### Spawn

Regardless of the group mode used, all map configurations use team colors for spawn points. For example:

```yml
respawns:

  teams:
    red:
      ...
    blue:
      ...
    green:
      ...
    yellow:
      ...
```

External-group `TEAMS_*` games can have more clans than visual slots; after `black`, clans reuse visual slots from `red` onward for spawn selection, while remaining separate logical teams for friendly fire, scoring, winners, and messages.

If an external-group game can have at least 8 clans, configure all 8 `respawns.teams` entries.

`randomize_spawns_after_start` defaults to `false`. When `true`, respawns after the event starts can use any configured `respawns.teams.<team>` point, including teams that are not active in the current match. Initial team placement still uses each player's own team spawn.

## Player Items

Some games can allow players to use their own inventory instead of receiving a kit. To enable this, set this in the game file:

```yml
items:
  allow_player_items: true
  blacklist: []
  whitelist: []
```

When `allow_player_items` is true, the player **keeps their own inventory when joining and while leaving the event**. The plugin will not clear or replace their items with a kit.

`items.blacklist` blocks specific materials from entering the event:
```yml
items:
  allow_player_items: true
  blacklist:
    - TNT
    - LAVA_BUCKET
  whitelist: []
```

`items.whitelist` allows only the listed materials. If the whitelist is not empty, any item outside it will block the player from joining:

```yml
items:
  allow_player_items: true
  blacklist: []
  whitelist:
    - IRON_SWORD
    - BOW
    - ARROW
```

## Rewards

Reward commands are executed **by the console**.

```yaml
prizes:
  winner:
    - "give {player} diamond 5"
  mvp:
    - "give {player} netherite_ingot 1"
```

Common placeholders:

- `{player}`
- `{points}`
- `{team}`

> [!TIP]
> You can start a game without running end rewards by using `/fce start <game> --no-rewards`.

## Lifecycle Commands

You can run commands at specific moments in the event lifecycle. This lets you add extra behavior such as announcements, flags, map recovery, item delivery, or integration with other plugins. These commands are executed by the console.

```yaml
commands:
  end_lobby:
    - "say Lobby closed"
  start:
    - "effect give {player} saturation"
    - "say Event started"
  end:
    - "cc give p {player} caixa 1"
    - "say Event ended"
  exit:
    - "say {player} left the event"
```

In lifecycle commands, a line containing `{player}` is executed once per target player, replacing `{player}` with that player's name. A line without `{player}` is executed only once.

Large expanded command batches are spread across ticks after the first batch to avoid a single-tick spike.

## Supported Game Types

Fully customized events ships with preconfigured games. Use this page to understand which settings each type accepts.

> [!CAUTION]
> Every game requires `spectator_spawn` to be configured in the map.

> [!TIP]
> After configuring a game, run `/fce fullcheck` to verify the files before opening the event to players.

### `ELIMINATION`

The last player alive wins. The player with the most kills may receive `prizes.mvp`.

```yaml
settings:
  melee_attack: true
  ranged_attack: true
  break_block: false
  place_block: false
  worldguard_override: true
  border_enabled: true
```

### `DEATHMATCH`

Players score points through kills. The player with the most points wins when `timers.max_time` ends.

```yaml
settings:
  melee_attack: true
  ranged_attack: true
  break_block: false
  place_block: false
  worldguard_override: true
  border_enabled: false
```

### `TEAMS_DEATHMATCH`

Dynamic team deathmatch. Team score decides the winner. Friendly fire is blocked. The match MVP may receive `prizes.mvp` and does not need to belong to the winning team.

```yaml
players:
  group_mode: INTERNAL
  max_teams: 4
  max_players_per_team: 4
  team_distribution: capacity

settings:
  melee_attack: true
  ranged_attack: true
  break_block: false
  place_block: false
  border_enabled: false
  randomize_spawns_after_start: false
  protection_level: 0
  worldguard_override: true
```

### `TEAMS_ELIMINATION`

Dynamic team elimination. Friendly fire is blocked. The event ends when only one team still has alive players.

```yaml
players:
  group_mode: INTERNAL
  max_teams: 4
  max_players_per_team: 4
  team_distribution: capacity

settings:
  melee_attack: true
  ranged_attack: true
  worldguard_override: true
  border_enabled: true
  protection_level: 0
```

### `TEAMS_POINTS`

Dynamic team points event where scoring is controlled externally by command. Use the team name as the points target. Players respawn during the match.

```text
/fce points give RED <amount>
/fce points take <CLAN_NAME> <amount>
```

```yaml
players:
  group_mode: INTERNAL
  max_teams: 4
  max_players_per_team: 4
  team_distribution: capacity

settings:
  melee_attack: true
  ranged_attack: true
  worldguard_override: true
  border_enabled: false
  randomize_spawns_after_start: false
  protection_level: 0
```

### `KOTH`

Individual King of the Hill. Players fight over one configured capture area. A player must be **alone** inside the area for `capture_time_seconds` to control it. The controlling player receives points over time only while still inside and nobody else is contesting.

```yaml
settings:
  melee_attack: true
  ranged_attack: true
  worldguard_override: true
  border_enabled: false

  points_to_win: 100
  score_interval_seconds: 1
  points_per_interval: 1
  capture_time_seconds: 5
  lose_capture_progress: true
  respawn_cooldown_seconds: 5
```

KOTH ends immediately when a player reaches `points_to_win`. If `timers.max_time` expires, the player with the highest score wins. If the top score is tied, overtime starts and the first player to actually receive a point wins. Contesting the area does not score and does not transfer control.

KOTH uses `respawns.solo`. Death sends the player to spectator during `respawn_cooldown_seconds`; while waiting for respawn, that player does not count as occupying the point.

### `TEAMS_KOTH`

Dynamic team King of the Hill. Teams or UltimateClans clans fight over one configured capture area. A team must be alone inside the area for `capture_time_seconds` to control it.

The controlling team receives points over time only while at least one valid member is inside and no enemy team is contesting.

```yaml
players:
  group_mode: INTERNAL
  max_teams: 4
  max_players_per_team: 4
  team_distribution: capacity

settings:
  melee_attack: true
  ranged_attack: true
  randomize_spawns_after_start: false
  worldguard_override: true
  border_enabled: false

  protection_level: 0
  points_to_win: 100
  score_interval_seconds: 1
  points_per_interval: 1
  capture_time_seconds: 5
  lose_capture_progress: true
  respawn_cooldown_seconds: 5
```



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
  worldguard_override: true
  border_enabled: false
```

### `DUELS`

Elimination tournament with parallel duel arenas inside one map. When there is an odd number of players or teams, Fully customized events applies automatic byes.

Game fields:

```yaml
players:
  group_mode: INTERNAL
  max_teams: 32
  max_players_per_team: 1
  random_teams: true

settings:
  melee_attack: true
  ranged_attack: true
  worldguard_override: true
```

For solo duels, use `players.max_players_per_team: 1`. For duos or trios, use `players.max_players_per_team: 2` or `3`. `players.max_teams` controls how many duel teams can enter the queue, so the queue limit is `max_teams * max_players_per_team`.

If `players.random_teams: false`, players choose their team in the lobby using the selector item configured in `items.yml`.

For clan duels, use `players.group_mode: ULTIMATE_CLANS` with the same `max_teams` plus `max_players_per_team` fields. Clan duels ignore manual/random internal team selection because the clan owns the grouping.

Simultaneous arena spawns are configured in the map file under `duel_arenas`. See [Maps and Map Settings](https://github.com/leogianfagna/fully-customizable-games/wiki/Maps-and-Map-Settings) for:

```
- /fce map <map> duel_<arena>_a
- /fce map <map> duel_<arena>_b
```

### `TNT_TAG`

Tagged players carry TNT and pass it to another player by hitting them. Whoever is tagged at the end of the round is eliminated.

```yaml
settings:
  worldguard_override: true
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
  worldguard_override: true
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
  worldguard_override: true
  border_enabled: false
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

## General settings explanation

The event ends immediately when a player/team reaches `points_to_win`. If `timers.max_time` expires, the player/team with the highest score wins. If the top score is tied, overtime starts and the first team to actually receive a point wins.

## Configuring Maps for Games

You can start an event on any map that has the required configuration for that game type. If you do not specify a map, Fully customized events uses the first id in the game's `maps` list.

To choose a map by command, use:

```text
/fce start <game> <map>
```

If `<map>` is omitted, the first id in `maps` is used. Each event type may require its own map configuration, such as spawns, goal areas, withers, breakable regions, or a platform. See [Maps and Map Settings](https://github.com/leogianfagna/fully-customizable-games/wiki/Maps-and-Map-Settings) to configure each map correctly.
