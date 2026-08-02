Fully customized events can run community chat voting to choose the next event and then the map for that event.

The server that starts the vote is always the owner of that vote and always runs the selected event. A vote can be started by scheduler or by `/fce vote start <schedule>`.

Redis is optional for local voting. It is required only when the vote should appear on other servers through `voting.broadcast_servers`.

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

## Enable Local Voting

For a single server, Redis is not required:

```yaml
voting:
  enabled: true
  broadcast_servers: []

multi_server:
  server_id: events
```

`multi_server.server_id` is the stable id of this server for Redis features.

## Broadcast a Vote to Other Servers

To show the vote on other servers, enable Redis in `game_config.yml` on every involved server and use the same strong `redis.shared_secret`.

On the server that will run the event:

```yaml
voting:
  enabled: true
  broadcast_servers:
    - skyblock
    - survival
    - factions
    - events

multi_server:
  server_id: events
```

The owner server always displays its own vote, even if it is not listed. Listing it is harmless.

Use `broadcast_servers: ["*"]` if every connected Fully customized events server should display the vote.

On each receiving server:

```yaml
voting:
  enabled: false

multi_server:
  server_id: skyblock
  receive_votes: true
  call_to_event:
    enabled: true
    commands:
      - "say Event {game} on {map} starts in {seconds}s."
```

Remote servers do not need the voted events or maps in their local `games/` or `maps/` files. The owner sends the option ids and display names in the signed Redis vote state. Remote players can click the chat options or run `/fce vote <number>`; their votes are sent back to the owner.

## Expected Multi-Server Scenario

Example network:

- `events`
- `skyblock`
- `survival`
- `factions`

Only `events` has the event and map YAML files for the vote.

When `events` starts a vote with `voting.broadcast_servers` targeting the four servers:

1. The event vote appears on `events`, `skyblock`, `survival`, and `factions`.
2. Option names are correct everywhere because `events` sends the names.
3. Players on any targeted server vote with chat clicks or `/fce vote <number>`.
4. The owner, `events`, counts all votes.
5. The map vote also appears everywhere with names supplied by `events`.
6. When voting ends, `events` starts event preparation locally.
7. Only after `events` confirms that event preparation started, targeted servers may run `multi_server.call_to_event.commands`.
8. Each targeted server runs those commands only if `multi_server.receive_votes: true` and `multi_server.call_to_event.enabled: true` are configured locally on that server.

## Schedules

Schedules are defined in `voting.schedules`. Each schedule chooses:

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

## Allowed Maps Per Event

The owner server uses this list to build map options and validates the selected result before starting the event.

```yaml
voting:
  maps_by_event:
    deathmatch:
      - arena_1
      - arena_2
    soccer:
      - soccer_map
      - world_cup
```

If an event has no `maps_by_event` entry, the vote falls back to the map configured in that event's `games/<id>.yml`.

## Timezone

Schedule times use `voting.scheduler_timezone`, not necessarily the machine timezone.

```yaml
voting:
  scheduler_timezone: America/Sao_Paulo
```

If invalid, Fully customized events logs a warning and falls back to `America/Sao_Paulo`.

## Safety Features

- Redis messages for mirrored votes and remote vote casts are signed with `redis.shared_secret`.
- Remote `CALL_TO_EVENT` state includes a signed event-start confirmation and is ignored without it.
- Remote broadcast targets require Redis and a strong shared secret.
- Remote servers ignore votes not targeted to their `multi_server.server_id`.
- The owner ignores stale, malformed, wrongly signed, wrong-phase, wrong-target, and invalid-option vote messages.
- A server does not overwrite an already active different vote with a remote vote.
- Scheduler locks are scoped by owner `multi_server.server_id`, so different event servers can run their own votes independently.

## Multi-Server Rewards and Announcements

Redis can also deliver rewards or winner announcements across servers. These features are configured in `game_config.yml` under `multi_server`.

```yaml
multi_server:
  server_id: survival
  reward_server_id: survival
  bonus_winner_announcement_servers:
    - lobby-1
```

The current server id for these features is `multi_server.server_id`.
