This page lists Fully customized events commands, aliases, required permissions and command-blocking behavior.

## Player Commands

| Command | Aliases | Permission | When it works | Description |
| --- | --- | --- | --- | --- |
| `/fce join` | `/join`, `/entrar` | None | During lobby preparation | Joins the current event lobby. |
| `/fce exit` | `/exit`, `/sair` | None | Queue, running event, or spectator mode | Leaves the current event context and teleports to the configured exit. |
| `/fce watch` | `/watch`, `/assistir` | None | Running event only | Enters spectator mode at the map `spectator_spawn`, restricted by `max_spec_range`. |
| `/x1 <player> <arena> <kit>` | `/duel`, `/duelo` | None | Outside event and duel context | Sends a 1v1 duel invite using one arena from `arenas/` and one shared kit from `kits/`. |
| `/x1 accept` | `/duel accept`, `/duelo accept` | None | Pending X1 invite | Accepts the current X1 invite. |
| `/x1 deny` | `/duel deny`, `/duelo deny` | None | Pending X1 invite | Denies the current X1 invite. |
| `/x1 leave` | `/duel leave`, `/duelo leave` | None | Pending, lobby, or running X1 | Cancels a pending invite/lobby or forfeits a running X1. |
| `/maps list` | `/mapas list` | None | Any time | Lists loaded maps. |
| `/games list` | `/jogos list` | None | Any time | Lists loaded games. |
| `/fce vote <number>` | None | None | Active voting phase | Casts or changes the player's vote for the selected option number. |

## Admin Commands

All commands in this table require `fce.admin`.

| Command | Required Permission | When it works | Description | Notes |
| --- | --- | --- | --- | --- |
| `/fce start <game> [map] [--no-rewards]` | `fce.admin` | No event active or preparing | Starts the lobby preparation phase. | `[map]` overrides the game's configured map for this run. `--no-rewards` disables `prizes` and `mvp_prize`. |
| `/fce cancel` | `fce.admin` | Event active or preparing | Cancels the current event and sends players to exit. | Works during lobby preparation and running matches. |
| `/fce winner <player>` | `fce.admin` | Running event | Manually ends the event with the selected player as winner. | Player must be online, participating, alive/eligible, and not spectating. |
| `/fce kit <game>` | `fce.admin` | Any time | Saves the admin's current inventory as the selected game's inline kit. | Writes to the game file and clears `kit_id`. |
| `/fce kit save <id> <name>` | `fce.admin` | Any time | Saves the admin's current inventory as a reusable shared kit. | Writes to `kits/<id>.yml`; `<name>` is the visual display name. |
| `/fce kit assign <game> <kit_id>` | `fce.admin` | Any time | Makes a game use a shared kit. | Writes `kit_id` to the game file. |
| `/fce kit list` | `fce.admin` | Any time | Lists loaded shared kit ids. | Useful before assigning kits. |
| `/fce points <give\|take> <player> <amount>` | `fce.admin` | Running `POINTS` event | Adds or removes points from a participant. | Amount must be a positive integer. |
| `/fce reload` | `fce.admin` | No event active or preparing | Reloads configuration files. | Blocked during active/preparing events. |
| `/fce fullcheck` | `fce.admin` | Any time | Reloads and validates configuration. | Checks locations, maps, games, required settings, and voting references. |
| `/fce config setlobby` | `fce.admin` | Player only | Saves your current location as `global_locations.lobby`. | Writes to `game_config.yml`. |
| `/fce config setexit` | `fce.admin` | Player only | Saves your current location as `global_locations.exit`. | Writes to `game_config.yml`. |
| `/fce mapcreate <id> <name>` | `fce.admin` | Player only | Creates a new map file in `maps/`. | Uses current location as `center`; creates empty respawns and empty `settings`. |
| `/fce map <map> <target>` | `fce.admin` | Player only | Saves common map positions and respawns. | Supports `spectator`, `center`, `solo`, `teams <team>` and `duel_<arena>_<a|b>`. |
| `/fce mapeditor <map>` | `fce.admin` | Player only | Opens the interactive editor for required per-game map settings. | Drop the barrier to save or the fire charge to cancel. |
| `/fce tpmap <map>` | `fce.admin` | Player only | Teleports you to the map `center`. | Useful while configuring arenas. |

## Leaderboard Commands

All commands in this table require `fce.admin`. See [Leaderboards](https://github.com/leogianfagna/fully-customizable-games/wiki/Leaderboards) for the in-world display behavior and `leaderboard.yml` structure.

| Command | Required Permission | When it works | Description | Notes |
| --- | --- | --- | --- | --- |
| `/fce leaderboard set <event_type\|overall> [id]` | `fce.admin` | Player only | Creates a fixed leaderboard at your current position. | Writes to `leaderboard.yml`; `[id]` is optional. Without it, the plugin creates an id based on the event type, such as `elimination`, `elimination_1`, or `overall`. |
| `/fce leaderboard delete <id>` | `fce.admin` | Any time | Deletes a fixed leaderboard. | Removes it from `leaderboard.yml` and from loaded worlds. |
| `/fce leaderboard reload` | `fce.admin` | Any time | Reloads `leaderboard.yml`. | Useful after manual YAML edits. |
| `/fce leaderboard list` | `fce.admin` | Any time | Lists configured leaderboard ids. | Alias root command: `/fce lb`. |
| `/x1 arena create <id> <name>` | `fce.admin` | Player only | Creates a partial X1 arena file in `arenas/`. | Complete it with `seta` and `setb`. |
| `/x1 arena seta <id>` | `fce.admin` | Player only | Saves your current location as `spawn_a`. | Works on partial arena files. |
| `/x1 arena setb <id>` | `fce.admin` | Player only | Saves your current location as `spawn_b`. | The arena becomes usable once both points exist. |
| `/x1 arena list` | `fce.admin` | Any time | Lists X1 arena files. | Includes incomplete setup files. |

## Admin Voting Commands

All commands in this table require `fce.admin`.

| Command | Required Permission | When it works | Description | Notes |
| --- | --- | --- | --- | --- |
| `/fce vote start <schedule>` | `fce.admin` | Voting enabled | Starts a voting schedule manually. | Uses a configured schedule id from `voting.yml`. |
| `/fce vote cancel` | `fce.admin` | Active voting phase | Cancels the current vote. | Does not cancel a running event. |
| `/fce vote status` | `fce.admin` | Any time | Shows voting status. | Includes active phase, schedule, timezone, remaining time, and vote count. |

## No-Reward Start Aliases

| Option | Effect |
| --- | --- |
| `--no-rewards` | Disables reward command execution for this event run. |
| `no-rewards` | Same as `--no-rewards`. |
| `--sem-recompensas` | Same as `--no-rewards`. |
| `sem-recompensas` | Same as `--no-rewards`. |
