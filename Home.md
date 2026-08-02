# Fully customized events Wiki

Fully customized events is a Paper 1.21.x event plugin for Minecraft servers. It manages the full event lifecycle: lobby, player queue, arena preparation, match rules, simultaneous duels, spectators, rewards, cleanup, optional voting, and optional multi-server Redis integration.

Fully customized events is built to keep events fresh for both staff and players. A single event can be connected to multiple maps through manual starts or the voting system, giving your server unlimited rotation possibilities instead of repeating the same arena every time.

Use this wiki as the administrator and configurator guide. It focuses on installing, configuring, operating, and troubleshooting the plugin, not on development.

## Recommended Reading Order

1. [Getting Started](https://github.com/leogianfagna/fully-customizable-games/wiki/Getting-Started.md)
2. [Configuration Files](https://github.com/leogianfagna/fully-customizable-games/wiki/Configuration-Files.md)
3. [Games](https://github.com/leogianfagna/fully-customizable-games/wiki/Games.md)
4. [Maps and Map Settings](https://github.com/leogianfagna/fully-customizable-games/wiki/Maps-and-Map-Settings.md)
5. [X1 Duels](https://github.com/leogianfagna/fully-customizable-games/wiki/X1-Duels.md)
6. [Commands and Permissions](https://github.com/leogianfagna/fully-customizable-games/wiki/Commands-and-Permissions.md)
7. [Voting and Multi-Server](https://github.com/leogianfagna/fully-customizable-games/wiki/Voting-and-Multi-Server.md)
8. [Visual Anonymity](https://github.com/leogianfagna/fully-customizable-games/wiki/Visual-Anonymity.md)
9. [Event Statistics and Database](https://github.com/leogianfagna/fully-customizable-games/wiki/Event-Statistics-and-Database.md)
10. [Leaderboards](https://github.com/leogianfagna/fully-customizable-games/wiki/Leaderboards.md)
11. [Placeholders and Messages](https://github.com/leogianfagna/fully-customizable-games/wiki/Placeholders-and-Messages.md)
12. [Troubleshooting](https://github.com/leogianfagna/fully-customizable-games/wiki/Troubleshooting.md)

## What Fully customized events Includes

- Thirteen event types!
- Full event lifecycle management: lobby, queue, arena preparation, running match, finish, cleanup, and exit teleport.
- One active event at a time, preventing overlapping lobbies or matches.
- Lobby queues with per-event `min_players` and `max_players`.
- BossBar status for lobby, match preparation, running events, time, and participants.
- Spectator mode, with configurable `max_spec_range`.
- Simultaneous DUELS arenas, allowing multiple bracket matches to happen in parallel inside one event.
- Separate X1 duels with player challenges, dynamic arena plus kit selection, and independent concurrent matches.
- DUELS team sizing, random team generation, and optional manual team selection in lobby.
- Multiple maps per event through manual `/fce start <game> <map>` or voting `maps_by_event`, giving each event an unlimited rotation pool.
- Nested `games/` and `maps/` folders, allowing organized ids such as `pvp/arena_1` or `weekend/splegg`.
- Interactive map editor with per-game tools for required custom map settings, inventory locking, save/cancel controls, and missing-setting validation before writing to disk.
- Per-game kits and rules.
- Customizable shrinking borders.
- Command blocking during lobby, match, and spectator context, with a configurable whitelist in `allowed_commands.yml`.
- Console rewards with placeholders such as `{player}`, `{points}`, and `{team}`.
- MVP rewards for supported modes.
- Optional `--no-rewards` start mode for safe testing.
- Per-game custom message overrides, so each event can have its own description, broadcasts, and flavor text.
- Optional visual anonymity per game, with fake names, fake skins, identity rotation, and watcher visibility controls.
- Optional chat voting for event and map selection.
- Scheduled votes with timezone support and minimum-online-player checks.
- Multi-server event network support, letting you vote on one server, run events on another, choose where rewards are delivered, and announce winners across your network.
- SQL statistics with SQLite or MySQL, cached placeholders, last-winner records, and top-player totals.
- Fixed in-world leaderboards with configurable hologram lines and top-winner statue displays.
- Arena backup and restore support for modes that modify maps, helping arenas recover after destructive minigames or unexpected restarts.
- PlaceholderAPI support for current player and spectator counts.

## Main Concepts

Events are configured in `games/**/*.yml`. Each event chooses one `game_type`, one default `map`, player limits, timers, rewards, and mode-specific settings.

Maps are configured in `maps/**/*.yml`. A map contains spawns, spectator position, center position, and map-specific settings such as Soccer goals, Miniwalls wither positions, Splegg break area, or Block Party platform bounds.

X1 arenas are configured in `arenas/**/*.yml`. Each arena has only two spawn points, `spawn_a` and `spawn_b`, and duels are created dynamically with `/x1 <player> <arena> <kit>`.

Global behavior is configured in root YAML files such as `game_config.yml`, `allowed_commands.yml`, `items.yml`, `messages.yml`, `random_players.yml`, and `voting.yml`.
