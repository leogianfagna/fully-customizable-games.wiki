## PlaceholderAPI Placeholders

If PlaceholderAPI is installed and enabled, Fully customized events registers these placeholders.

| Placeholder | Return |
| --- | --- |
| `%fce_current_players%` | Current event player count. During lobby, this is the queued player count. During a match, this is active/alive participants. Without an event, returns `0`. |
| `%fce_spectators%` | Current `/watch` spectator count. Without a running match, returns `0`. |
| `%fce_top_winner%` | Player with the most wins across all event types. |
| `%fce_top_participant%` | Player with the most participations across all event types. |
| `%fce_top_mvp%` | Player with the most MVPs across all event types. |
| `%fce_top_winner_name%` | Name of the global top winner. |
| `%fce_top_winner_value%` | Win count of the global top winner. |
| `%fce_player_wins%` | Wins of the player being resolved by PlaceholderAPI. |
| `%fce_<event_type>_player_<stat>%` | Value of one stat for the player in a specific event type. |

The global statistic placeholders also support `global_` aliases, such as `%fce_global_top_winner%`, `%fce_global_top_participant%`, and `%fce_global_top_mvp%`.

Top-stat placeholders can be split with `_name` and `_value`. Example:

```text
%fce_elimination_top_killer%
%fce_elimination_top_killer_name%
%fce_elimination_top_killer_value%
```

Generic stat placeholders are also available:

```text
%fce_top_<stat>%
%fce_top_<stat>_name%
%fce_top_<stat>_value%
%fce_player_<stat>%
%fce_<event_type>_top_<stat>%
%fce_<event_type>_top_<stat>_name%
%fce_<event_type>_top_<stat>_value%
%fce_<event_type>_player_<stat>%
```

Useful stat names: `wins`, `participations`, `mvp`, `kills`, `score`, `highest_score`, `blocks_broken`, `finalists`, `survivals`, `tnt_passes`, `tnt_time`, `tnt_thrown`, `traps`, `mob_kills`, `wither_kills`, `goals`.

## Reward Placeholders

Reward commands in `prizes` and `mvp_prize` support:

- `{player}`
- `{points}` where applicable
- `{team}` where applicable

Examples:

```yaml
prizes:
  - "give {player} diamond 5"
  - "eco give {player} 1000"
mvp_prize:
  - "give {player} netherite_ingot 1"
```

## Voting Call Placeholders

`multi_server.call_to_event.commands` supports:

- `{game}`
- `{game_id}`
- `{map}`
- `{map_id}`
- `{seconds}`

Example:

```yaml
multi_server:
  call_to_event:
    enabled: true
    commands:
      - "say Event {game} on {map} starts in {seconds}s."
```

## Game Message Overrides

You can override messages for one game inside that game's YAML file.

```yaml
messages:
  event_description: "&eBow-only event. Keep moving."
  player_killed_broadcast: "&c{killer} ({killer_kills}) eliminated {victim} ({victim_kills})."
  player_eliminated_broadcast: "&c{player} was eliminated."
```

Keys without a dot automatically use the `game.` prefix. These two are equivalent:

```yaml
messages:
  event_description: "&eCustom text"
```

```yaml
messages:
  game.event_description: "&eCustom text"
```

Full message keys also work:

```yaml
messages:
  game.player_killed_broadcast: "&c{killer} ({killer_kills}) eliminated {victim} ({victim_kills})."
```

## Color Codes

Messages use `&` color codes and RGB hex colors in `&#RRGGBB` or `<#RRGGBB>` format.

```yaml
game:
  event_started_broadcast: "&a[FCE] Event {game} started."
  event_description: "&#55FFAAFast event with RGB color."
  joined_event: "<#FFAA00>{player} joined {game}."
```

## BossBar Text

The plugin creates a BossBar for active event context:

- Lobby: time remaining and queued participants.
- Match preparation: time remaining and participants.
- Running match: elapsed time, max time if configured, and active participants.

BossBar text is configured in `messages.yml` under:

- `bossbar.lobby_preparing`
- `bossbar.match_preparing`
- `bossbar.match_running`
- `bossbar.max_time_suffix`
- `bossbar.tnt_tag_round`

Common placeholders include `{game}`, `{game_id}`, `{map}`, `{remaining_time}`, `{remaining_seconds}`, `{elapsed_time}`, `{elapsed_seconds}`, `{max_time}`, `{max_seconds}`, `{max_time_suffix}`, and `{participants}`. TNT Tag also provides `{tagged}` and `{seconds}`.

## Titles

Title text is configured in `messages.yml` under `titles.*`. Miniwalls respawn uses:

- `titles.miniwalls_respawn.title`
- `titles.miniwalls_respawn.subtitle`

Miniwalls respawn placeholders include `{seconds}` and `{remaining_seconds}`.
