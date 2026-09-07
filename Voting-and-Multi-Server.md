Fully customized events can run community chat voting to choose the next event and then the map for that event. You can define schedulers to start votes automatically.

These votes can be displayed across multiple servers if you want to support a proxy setup. This allows you to create a dedicated event server and share its events with multiple other servers.

The community first votes on which event to play, then chooses the map. This creates great variety and keeps the experience fresh. All voting options can be fully configured by you.

## Voting Flow

```mermaid
flowchart TD
    start([Vote trigger])
    schedule[Scheduled time]
    admin[Admin command]
    owner[Owner server]
    eventVote[Event vote opens on owner]
    remoteVote[Optional mirrored vote opens on broadcast servers]
    remoteCast[Remote players vote with /fce vote or chat click]
    eventWinner{Winning event selected}
    mapVote[Map vote opens]
    mapWinner{Winning map selected}
    localStart[Owner server starts event preparation]
    callToEvent[Configured servers run call_to_event commands]

    start --> schedule
    start --> admin
    schedule --> owner
    admin --> owner
    owner --> eventVote
    eventVote --> remoteVote
    remoteVote --> remoteCast
    remoteCast --> owner
    eventVote --> eventWinner
    eventWinner --> mapVote
    mapVote --> mapWinner
    mapWinner --> localStart
    localStart --> callToEvent
```

## Single server configuration

For a single server (local voting), Redis is not required. Keep this in `voting.yml`:

```yaml
voting:
  enabled: true
  broadcast_servers: []
```

## Multi server configuration

For this to work, we need one server that will host the event, while votes, broadcasts, and rewards are distributed to the other servers. To enable this setup, configure Redis in `game_config.yml` on **every involved server** and use the SAME strong `redis.shared_secret`.

### Server hosting the event

This is the server that will run the event. It can be any server or a dedicated event server. First, enable voting in `voting.yml`:

```yaml
voting:
  enabled: true
```

Now, to send the vote to other servers, add all desired servers to the list:

```yaml
voting:
  enabled: true
  broadcast_servers:
    - survival
    - factions
    - skyblock
```

This means that these 3 servers will receive the vote started on the event server. Next, we need to define:

- Which servers should receive broadcasts announcing the winners. Example: `survival`, `factions`, `skyblock`, and `lobby`.
- Which server should deliver the reward to the winner. Example: `survival`.

These settings are configured in `game_config.yml`:

```yml
multi_server:
  server_id: events
  receive_votes: false
  reward_server_id: survival
  bonus_winner_announcement_servers:
    - survival
    - factions
    - skyblock
    - lobby
```

### Server/servers receiving the vote

These servers only need to configure the `multi_server` section in `game_config.yml`, setting their server id and enabling vote reception. This id must match the one specified by the other server.

```yml
multi_server:
  server_id: survival
  receive_votes: true
```

In addition, there is `call_to_event`. This is an optional command feature that runs on this server at the exact moment the event preparation starts on the other server. A useful setup is to add commands that play a sound, broadcast a message to players, and display a title.

```yml
multi_server:
  call_to_event:
    enabled: true
    commands:
      - "playsound minecraft:block.note_block.pling master @a ~ ~ ~ 1 1"
      - "broadcast &6An event is starting! &e{game} &6on &e{map}&6!"
      - "title @a title {\"text\":\"Event starting!\",\"color\":\"gold\"}"
```

> [!IMPORTANT]
> The `call_to_event` commands may run multiple times. The frequency is controlled by the server hosting the vote through `reminder_seconds` and `call_to_event_seconds`.

## Schedules

Fixed schedules are defined in `voting.schedules`. Each schedule chooses:

- Weekdays and times.
- The event ids that may appear.
- How many event options are shown.
- Optional minimum online players for scheduler starts.

```yaml
voting:
  schedules:
    example:
      enabled: true
      days: [MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY]
      times:
        - "19:00"
        - "21:00"
      event_options: 4
      online_players_required: 0
      event_pool:
        - deathmatch
        - teams_deathmatch
        - splegg
        - quake
```

Loops are defined in `voting.loops`. The recommended mode is cron-like: set `hour` to a clock expression and `minute` to clock minutes from `0` to `59`. `hour` and `minute` accept `*`, lists, ranges, and steps, such as `"*"`, `"13-17"`, `"9,12,18"`, `"*/2"`, or `"0,30"`.

For example, this runs every full hour. If the server restarts at 14:10, the next run is 15:00.

```yaml
voting:
  loops:
    every_hour:
      enabled: true
      hour: "*"
      minute: 0
      event_options: 4
      online_players_required: 0
      event_pool:
        - deathmatch
        - teams_deathmatch
        - splegg
        - quake

    afternoon_every_30_minutes:
      enabled: true
      hour: "13-17"
      minute: "0,30"
      event_options: 4
      online_players_required: 0
      event_pool:
        - deathmatch
        - teams_deathmatch
        - splegg
        - quake
```

For a vote every 15 minutes, use steps in the minute field:

```yaml
voting:
  loops:
    every_15_minutes:
      enabled: true
      hour: "*"
      minute: "*/15"
      event_options: 3
      online_players_required: 0
      event_pool:
        - teams_deathmatch
        - splegg
        - quake
```

If multiple schedules or loops match the same minute, only one vote is opened. Priority follows the YAML order from top to bottom: `voting.schedules` entries are checked first, then `voting.loops`. Inside each section, the entry listed higher wins. In the example above, `every_15_minutes` wins over `every_3_hours` at 12:00, 15:00, 18:00, and so on.

## Map Options Per Event

Map options come from each event's `games/<id>.yml` file. Configure every allowed map in the game's `maps` list:

```yaml
game_type: DEATHMATCH
name: Deathmatch
maps:
  - arena_1
  - arena_2
```

The owner server builds the map vote from that list. If the list has more entries than `voting.map_options`, the visible options are chosen randomly for that vote.

## Timezone

Schedule times use `voting.scheduler_timezone`, not necessarily the machine timezone.

```yaml
voting:
  scheduler_timezone: America/Sao_Paulo
```

If invalid, Fully customized events logs a warning and falls back to `America/Sao_Paulo`.
