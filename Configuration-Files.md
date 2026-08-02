Fully customized events loads configuration from the plugin data folder, normally `plugins/FullyCustomizedEvents/`.

## Maps and Games Files

Files in `maps/` and `games/` may be placed in subfolders. Their ids use the relative path without `.yml`. Examples:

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

### Global Locations

`global_locations.lobby` is where players wait after joining the queue.

`global_locations.exit` is where players are sent when leaving, after cancellation, after event end, and after reconnect cleanup.

Use these commands instead of editing coordinates manually:

```text
/fce config setlobby
/fce config setexit
```

### Lobby Timers

`lobby_preparation_time` is the queue/lobby countdown before the plugin tries to start the event.

`lobby_preparation_broadcast_interval` repeats the lobby broadcast every N seconds during the countdown. Use `0` to disable repeated reminders.

`/fce start` always runs a focused fullcheck for the selected event and effective map before opening the lobby. If the selected pair is invalid, the command reports the errors and cancels the start.

### Lobby/Preparation Cancel Actions

`preparation_cancel_actions` controls which actions are cancelled while players are in the event lobby/queue or in the pre-match preparation state. The default is:

```yaml
preparation_cancel_actions: ALL
```

Accepted values:

- `ALL`: cancels every action listed below.
- `NONE`: cancels none of these actions.
- `DAMAGE`: damage received or caused.
- `HUNGER`: food level changes.
- `BLOCK_BREAK`: block breaking.
- `BLOCK_PLACE`: block placing.
- `DROP_ITEMS`: item dropping.
- `PICKUP_ITEMS`: item pickup.
- `INTERACT`: world/item interaction clicks.
- `INVENTORY`: inventory clicks.
- `PROJECTILES`: projectile launch, such as arrows.
- `CONSUME`: food, potion, and other consumable item use.

You may use a single string, comma-separated string, or YAML list:

```yaml
preparation_cancel_actions: PROJECTILES

preparation_cancel_actions: DAMAGE,PROJECTILES,INVENTORY

preparation_cancel_actions:
  - DAMAGE
  - PROJECTILES
  - INVENTORY
```

To allow potions and food while blocking most actions, list every action except `CONSUME`.

### WorldGuard Override

Fully customized events is designed so you do not have to micromanage every external protection setting. If you use WorldGuard and your event arena is inside a protected region, that region may block PvP, building, TNT, or other actions that an event needs.

Because of that, `worldguard.override_enabled` is enabled by default. It lets Fully customized events allow event actions when the game rules say they should be allowed, preventing external protection plugins from breaking normal event flow. You can set it to `false` if you prefer to manage every permission through external plugins.

This behavior is scoped to event participants and event context. You can also disable it per game with `settings.worldguard_override: false`.

### Multi-Server Rewards and Announcements

This is useful when your network has a dedicated event server or multiple connected servers. Fully customized events can mirror voting to other servers, deliver rewards on another server, and send winner announcements to additional servers. You do not need to install Fully customized events on the proxy, but the servers involved need Redis configured.

`multi_server.reward_server_id` controls where reward commands should execute. If it matches the current server id, commands run immediately. If it points to another server, Fully customized events stores pending rewards in Redis for delivery when the player joins that server.

`multi_server.bonus_winner_announcement_servers` sends winner announcements to extra servers through Redis.

`multi_server.server_id` is the stable id used by Redis features. `multi_server.receive_votes` allows this server to receive mirrored votes and return remote vote clicks. `multi_server.call_to_event` controls local commands that run after a voted event starts preparing.

### Redis

Redis is only required when you want multi-server features such as cross-server voting, event dispatch, pending rewards, or winner announcements. Map backup recovery uses local SQLite and does not require Redis.

Use a strong `shared_secret`, at least 24 characters, and keep it identical across all Fully customized events servers in the same cluster.

The `shared_secret` signs Redis messages. If Redis is enabled with a blank, short, or default placeholder secret, voting Redis integration will not start safely. Local voting without remote `voting.broadcast_servers` does not require Redis.

### Database and Statistics

`database` controls SQL statistics. Use `type: SQLITE` for a local `data/statistics.db` file or `type: MYSQL` for a shared external database.

The plugin saves event history and updates leaderboard-ready totals after each completed event. See [Event Statistics and Database](https://github.com/leogianfagna/fully-customizable-games/wiki/Event-Statistics-and-Database).

Map restoration uses its own local SQLite file, `data/map_backups.db`, separate from the statistics database.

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

All command, game, vote, and log messages. Most game-facing messages can be overridden per game using the `messages:` section in a game file. See [Messages](https://github.com/leogianfagna/fully-customizable-games/wiki/Placeholders-and-Messages)

## `random_players.yml`

Global visual anonymity pool. See [Visual Anonymity](https://github.com/leogianfagna/fully-customizable-games/wiki/Visual-Anonymity).

## `voting.yml`

Voting schedules, phases, map pools, and optional `broadcast_servers` for mirrored voting. Receiver behavior lives in `game_config.yml` under `multi_server`. See [Voting and Multi-Server](https://github.com/leogianfagna/fully-customizable-games/wiki/Voting-and-Multi-Server).

## `leaderboard.yml`

Fixed in-world leaderboards. It stores one hologram line template per event type, the `OVERALL` global leaderboard template, and the saved positions created by `/fce leaderboard set <event_type|overall> [id]`.

See [Leaderboards](https://github.com/leogianfagna/fully-customizable-games/wiki/Leaderboards).

## `maps/**/*.yml`

Map files define positions and map-specific settings. See [Maps and Map Settings](https://github.com/leogianfagna/fully-customizable-games/wiki/Maps-and-Map-Settings).

## `games/**/*.yml`

Game files define event behavior. See [Games](https://github.com/leogianfagna/fully-customizable-games/wiki/Games).

## `kits/**/*.yml`

Shared kit files created by `/fce kit save <id> <display name>`. A game can reference one with `kit_id: <id>` or via `/fce kit assign <game> <kit_id>`. Inline `kit:` inside a game file still works for event-specific hardcoded inventories.

## `arenas/**/*.yml`

X1 duel arenas. Each file needs `spawn_a` and `spawn_b`; optional `settings` can control PvP, block break/place, and WorldGuard override for that arena. See [X1 Duels](https://github.com/leogianfagna/fully-customizable-games/wiki/X1-Duels).
