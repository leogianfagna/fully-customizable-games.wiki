Fully customized events is a Paper 1.21.x event plugin for Minecraft servers. It manages the full event lifecycle: lobby, player queue, arena preparation, match rules, simultaneous duels, spectators, rewards, cleanup, optional voting, and optional multi-server Redis integration.

Fully customized events is built to keep events fresh for both staff and players. A single event can be connected to multiple maps through manual starts or the voting system, giving your server unlimited rotation possibilities instead of repeating the same arena every time.

## Recommended Reading Order

1. [Getting Started](https://github.com/leogianfagna/fully-customizable-games/wiki/Getting-Started)
2. [Configuration Files](https://github.com/leogianfagna/fully-customizable-games/wiki/Configuration-Files)
3. [Commands and Permissions](https://github.com/leogianfagna/fully-customizable-games/wiki/Commands-and-Permissions)
4. [Placeholders and Messages](https://github.com/leogianfagna/fully-customizable-games/wiki/Placeholders-and-Messages)
5. [Games](https://github.com/leogianfagna/fully-customizable-games/wiki/Games)
6. [Maps and Map Settings](https://github.com/leogianfagna/fully-customizable-games/wiki/Maps-and-Map-Settings)
7. [Visual Anonymity](https://github.com/leogianfagna/fully-customizable-games/wiki/Visual-Anonymity)
8. [Event Statistics and Database](https://github.com/leogianfagna/fully-customizable-games/wiki/Event-Statistics-and-Database)
9. [Leaderboards](https://github.com/leogianfagna/fully-customizable-games/wiki/Leaderboards)
10. [Voting and Multi-Server](https://github.com/leogianfagna/fully-customizable-games/wiki/Voting-and-Multi-Server)
11. [Vote Party](https://github.com/leogianfagna/fully-customizable-games/wiki/Vote-Party)
12. [X1 Duels](https://github.com/leogianfagna/fully-customizable-games/wiki/X1-Duels)

## What Fully customized events Includes

- Thirteen event types!
- Full event lifecycle management: lobby, queue, arena preparation, running match, finish, cleanup, and exit teleport.
- One active event at a time, preventing overlapping lobbies or matches.
- Lobby queues with per-event `players.min_players` and `players.max_players`.
- BossBar status for lobby, match preparation, running events, time, and participants.
- Spectator mode, with configurable `max_spec_range`.
- Simultaneous DUELS arenas, allowing multiple bracket matches to happen in parallel inside one event.
- Separate X1 duels with player challenges, dynamic arena plus kit selection, and independent concurrent matches.
- DUELS team sizing, random team generation, and optional manual team selection in lobby.
- Multiple maps per event through the `maps` list in `games/<id>.yml`, used by both voting and manual `/fce start <game> <map>` overrides.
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
- Optional Vote Party support for external server-list votes through NuVotifier or VotingPlugin.
- Optional Discord webhooks for lobby event starts, scheduled vote reminders, and event finish announcements.
- Multi-server event network support, letting you vote on one server, run events on another, choose where rewards are delivered, and announce winners across your network.
- SQL statistics with SQLite or MySQL, cached placeholders, last-winner records, and top-player totals.
- Fixed in-world leaderboards with configurable hologram lines and top-winner statue displays.
- Arena backup and restore support for modes that modify maps, helping arenas recover after destructive minigames or unexpected restarts.
- PlaceholderAPI support for current player and spectator counts.

## Main Concepts

Events are configured in `/games/*`. Each event chooses one `game_type`, a `maps` list, player limits, timers, rewards, and mode-specific settings.

Maps are configured in `/maps/*`. A map contains spawns, spectator position, center position, and map-specific settings such as Soccer goals, Miniwalls wither positions, Splegg break area, or Block Party platform bounds.

X1 arenas are configured in `/arenas/*`. Each arena has only two spawn points, `spawn_a` and `spawn_b`, and duels are created dynamically with `/x1 <player> <arena> <kit>`.

Global behavior is configured in root YAML files.
