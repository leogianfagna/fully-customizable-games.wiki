Fully customized events can create fixed in-world leaderboards from `leaderboard.yml`. Each leaderboard shows a hologram with event statistics and a player statue for the top winner.

The file is stored in the plugin data folder and has two main sections:

- `event_types`: defines hologram lines for each `GameType`.
- `leaderboards`: stores placed leaderboards, including event type, world, coordinates, yaw, and pitch.

> [!TIP]
> Hologram lines support `&` color codes, RGB colors, and statistics placeholders.

Leaderboard commands are documented in [Commands and Permissions](https://github.com/leogianfagna/fully-customizable-games/wiki/Commands-and-Permissions.md#leaderboard-commands).

## NPCs and Statues

If Citizens is installed on the server, Fully customized events creates a real player NPC. If Citizens is not installed, the plugin uses a lightweight native ArmorStand statue with the winner's player head.

The ArmorStand fallback is static, has no AI, and is protected from damage and item manipulation. It is intended as a low-overhead display for servers that only need a decorative winner statue.

Skins are resolved through player profiles. Premium players can keep their head texture while offline when Paper can resolve or cache their profile. Offline-mode networks can still depend on the server skin cache or skin plugins such as SkinsRestorer.

## Overall Statistics

The `OVERALL` leaderboard uses global statistics, combining all event types:

- top winner
- top participant
- top MVP
