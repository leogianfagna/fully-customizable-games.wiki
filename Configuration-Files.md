Fully customized events loads configuration from the plugin data folder.

## Maps and Games Files

Files in `maps/` and `games/` may be placed in **subfolders**. Their ids use the relative path without `.yml`. Examples:

- `maps/default.yml` becomes map id `default`.
- `maps/pvp/arena.yml` becomes map id `pvp/arena`.
- `games/duels.yml` becomes game id `duels`.
- `games/weekend/splegg.yml` becomes game id `weekend/splegg`.
- `kits/starter.yml` becomes kit id `starter`.
- `arenas/pvp/sumo.yml` becomes X1 arena id `pvp/sumo`.

> [!TIP]
> If a filename is unique, the filename without path may also work as an alias. For example, if only one map is named `arena.yml`, `arena` can resolve to `pvp/arena`.

## `game_config.yml`

The `game_config.yml` file already includes clear inline comments for the most important keys. This section summarizes what you need to know before running events.

### Lobby/Preparation Cancel Actions

`preparation_cancel_actions` controls which actions are cancelled during arena preparation: after the event lobby/queue has closed and players have been moved into the arena, but before the match enters the running state.

Event lobby/queue stages before arena preparation always cancel every action listed below and cannot be customized. X1 pending invitations do not restrict player actions; accepted X1 pre-start lobby also blocks all of these actions because X1 does not have a configurable arena preparation phase. The default is:

```yaml
preparation_cancel_actions: ALL
```

Accepted values are listed in yml file. You may use a single string, comma-separated string, or YAML list:

```yaml
preparation_cancel_actions: PROJECTILES

preparation_cancel_actions: DAMAGE,PROJECTILES,INVENTORY

preparation_cancel_actions:
  - DAMAGE
  - PROJECTILES
  - INVENTORY
```

> [!TIP]
> To allow potions and food while blocking most actions, list every action except `CONSUME`.


### WorldGuard Override

Fully customized events is designed so you do not have to micromanage every external protection setting. If you use WorldGuard and your event arena is inside a protected region, that region may block PvP, building, TNT, or other actions that an event needs.

Because of that, `worldguard.override_enabled` is enabled by default. It lets Fully customized events allow event actions when the game rules say they should be allowed, preventing external protection plugins from breaking normal event flow. You can set it to `false` if you prefer to manage every permission through external plugins.

This behavior is scoped to event participants and event context. You can also disable it per game with `settings.worldguard_override: false`.

### Multi-Server Rewards and Announcements

This is useful when your network has a dedicated event server or multiple connected servers. Fully customized events can mirror voting to other servers, deliver rewards on another server, and send winner announcements to additional servers. You **do not need to install** Fully customized events on the proxy, but the servers involved need Redis configured.

`multi_server.reward_server_id` controls where reward commands should execute. If it matches the current server id, commands run immediately. If it points to another server, Fully customized events stores pending rewards in Redis for delivery when the player joins that server.

`multi_server.bonus_winner_announcement_servers` sends winner announcements to extra servers through Redis.

`multi_server.server_id` is the stable id used by Redis features. `multi_server.receive_votes` allows this server to receive mirrored votes and return remote vote clicks. A receiving-only server does not need `voting.enabled: true`; Redis and the same strong `shared_secret` are enough. `multi_server.call_to_event` controls local commands that run after a voted event starts preparing.

### Redis

Redis is only required when you want multi-server features such as cross-server voting, event dispatch, pending rewards, or winner announcements. Map backup recovery uses local SQLite and does not require Redis.

Use a strong `shared_secret`, at least 24 characters, and keep it identical across all Fully customized events servers in the same cluster.

The `shared_secret` signs Redis messages. If Redis is enabled with a blank, short, or default placeholder secret, voting Redis integration will not start safely. Local voting without remote `voting.broadcast_servers` does not require Redis.

### Database and Statistics

`database` controls SQL statistics. Use `type: SQLITE` for a local `data/statistics.db` file or `type: MYSQL` for a shared external database.

The plugin saves event history and updates leaderboard-ready totals after each completed event. See [Event Statistics and Database](Event-Statistics-and-Database.md).

Map restoration uses its own local SQLite file, `data/map_backups.db`, separate from the statistics database.

### Vote Party

`vote_party` counts external server-list votes received through NuVotifier or VotingPlugin and starts a configured event when the target is reached.

Vote Party is configured in `game_config.yml`, not `voting.yml`. See [Vote Party](Vote-Party.md).

## `allowed_commands.yml`

This is the whitelist of commands players can run while they are inside an event context, including lobby, match, and spectator mode.

Fully customized events native exit commands are always allowed, even when they are not listed here.

`global_blocked_commands` is the opposite rule: while any event is active or preparing, matching commands are blocked for the whole server, even for players who are not inside the event. Entries can include subcommands, so `/marry tp` blocks `/marry tp Player` but does not block `/marry`.

If you use a custom exit or return command from another plugin, add it here so players can still return safely. Example:

```yaml
allowed_commands:
  - "/lobby"
  - "/custom-exit"

global_blocked_commands:
  - "/marry tp"
  - "/marry gift"
```

Fully customized events checks the base command label. A listed `/fce` allows `/fce join`, `/fce vote 1`, and other `/fce` subcommands.

> [!NOTE]
> Players with `fce.commands.bypass` and operators bypass only the event-context whitelist. They do not bypass `global_blocked_commands`.

## `items.yml`

Names for utility items and menus. Color codes use `&`.

## `messages.yml`

Player-facing command messages, gameplay broadcasts, vote messages, and other messages users commonly customize. Administrative command replies and internal log messages use the bundled admin message catalog selected by `admin_messages.language`. Most game-facing messages can be overridden per game using the `messages:` section in a game file. See [Messages](Placeholders-and-Messages.md)

## `random_players.yml`

Global visual anonymity pool. See [Visual Anonymity](Visual-Anonymity.md).

## `voting.yml`

Voting schedules, interval loops, phases, and optional `broadcast_servers` for mirrored voting. Map pools come from each game's `maps` list. Receiver behavior lives in `game_config.yml` under `multi_server`. See [Voting and Multi-Server](Voting-and-Multi-Server.md).

## `leaderboard.yml`

Fixed in-world leaderboards. It stores one hologram line template per event type, the `OVERALL` global leaderboard template, and the saved positions created by `/fce leaderboard set <event_type|overall> [id]`.

See [Leaderboards](Leaderboards.md).

## `webhooks.yml`

Discord webhook integration for event preparation start, scheduled vote reminders, event finish announcements, and Vote Party triggers. Each webhook can use its own URL, username, avatar, embed title/description, fields, author/header, footer, thumbnail, and image. Event finish embeds can use `{skin_url}` to show the winner skin through the configured skin URL template.

## `maps/**/*.yml`

Map files define positions and map-specific settings. See [Maps and Map Settings](Maps-and-Map-Settings.md).

## `games/**/*.yml`

Game files define event behavior and the `maps` list used by manual starts and voting. `DUELS` and `TEAMS_*` can set `players.group_mode: ULTIMATE_CLANS` to use UltimateClans clans as event teams. See [Games](Games.md).

## `kits/**/*.yml`

Shared kit files created by `/fce kit save <id> <display name>`. A game can reference one with `kit_id: <id>` or via `/fce kit assign <game> <kit_id>`. Inline `kit:` inside a game file still works for event-specific hardcoded inventories.

## `arenas/**/*.yml`

X1 duel arenas. Each file needs `spawn_a` and `spawn_b`; optional `settings` can control PvP, block break/place, and WorldGuard override for that arena. See [X1 Duels](X1-Duels.md).
