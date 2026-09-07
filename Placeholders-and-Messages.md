## PlaceholderAPI Placeholders

If PlaceholderAPI is installed and enabled, Fully customized events registers these placeholders.

| For running events placeholders | Return |
| --- | --- |
| `%fce_current_players%` | Current event player count. During lobby, this is the queued player count. During a match, this is active/alive participants. Without an event, returns `0`. |
| `%fce_spectators%` | Current `/watch` spectator count. Without a running match, returns `0`. |

| For vote party placeholders | Return |
| --- | --- |
| `%fce_vote_party_current%` | Current Vote Party vote count. |
| `%fce_vote_party_required%` | Votes required to fire the Vote Party. |
| `%fce_vote_party_progress%` | Combined Vote Party progress, such as `42/100`. |

| For TOP statistics placeholders | Return |
| --- | --- |
| `%fce_top_<stat>%` | Player and score with the top `stat` across **all event types.** |
| `%fce_top_<stat>_name%` | Player name with the top `stat` across **all event types.** |
| `%fce_top_<stat>_value%` | Player score with the top `stat` across **all event types.** |
| `%fce_<event_type>_top_<stat>%` | Player and score with the top `stat` for `event_type`. |
| `%fce_<event_type>_top_<stat>_name%` | Player name with the top `stat` for `event_type`. |
| `%fce_<event_type>_top_<stat>_value%` | Player score with the top `stat` for `event_type`. |

| For single player statistics placeholders | Return |
| --- | --- |
| `%fce_player_<stat>%` | Value of one stat for the player across **all event types.** |
| `%fce_<event_type>_player_<stat>%` | Value of one stat for the player in a specific event type. |


Useful stat names: `wins`, `participations`, `mvp`, `kills`, `score`, `highest_score`, `blocks_broken`, `finalists`, `survivals`, `tnt_passes`, `tnt_time`, `tnt_thrown`, `traps`, `mob_kills`, `wither_kills`, `goals`.

## YML Placeholders
This sections shows placeholders that you can use inside configuration files. This plugin already defines comments in each file showing all the possibles placeholders to use, eg:

```yml
# Available placeholders: {game}, {game_id}, {map}, {map_id}, {seconds}.
commands:
```

## Reward Placeholders

Reward commands in `prizes.winner` and `prizes.mvp` support:

- `{player}`
- `{points}` where applicable
- `{team}` where applicable

For `TEAMS_*` events using `players.group_mode: ULTIMATE_CLANS`, `{team}` is the clan display name. Internal team games keep using the internal team id for reward commands.

Examples:

```yaml
prizes:
  winner:
    - "give {player} diamond 5"
    - "eco give {player} 1000"
  mvp:
    - "give {player} netherite_ingot 1"
```

## Lifecycle Command Placeholders

All lifecycle commands in a game configuration support the {player} placeholder.

By default, each command runs only once per lifecycle. However, if a command line contains {player}, it is expanded and executed once for each player. Command lines without {player} continue to run only once per lifecycle.

```yml
commands:
  end_lobby: []
  start: []
  end: []
  exit: []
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

Team message placeholders such as `{team}`, `{target}`, `{player1}`, and `{player2}` use clan names when the game uses `players.group_mode: ULTIMATE_CLANS`.

## Color Codes

Messages use `&` color codes and RGB hex colors in `&#RRGGBB` or `<#RRGGBB>` format.

```yaml
game:
  event_started_broadcast: "&a[FCE] Event {game} started."
  event_description: "&#55FFAAFast event with RGB color."
  joined_event: "<#FFAA00>{player} joined {game}."
```
