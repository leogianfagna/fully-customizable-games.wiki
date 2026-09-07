X1 is a separate 1v1 duel system that runs alongside the normal event system. It does not use event maps from `maps/` and it does not create one game file per duel. A duel is created dynamically from one X1 arena and one shared kit.

## Player Flow

Use the short command:

```text
/x1 <player> <arena> <kit>
```

The explicit form also works:

```text
/x1 challenge <player> <arena> <kit>
```

The target player receives an invite and can answer with:

```text
/x1 accept
/x1 deny
```

When accepted, both players are moved through the global lobby location from `game_config.yml`. Because the duel already has exactly two players, the lobby countdown is automatically skipped and the match starts as soon as both players are ready online.

Pending duel invitations do not restrict player actions. While an accepted duel is still in its lobby/pre-start state, all preparation actions from `game_config.yml` are blocked; this is not customizable through `preparation_cancel_actions` because X1 starts immediately after both players are ready.

During the fight, the first player eliminated loses and the other player wins. If a player uses `/x1 leave`, `/exit`, `/sair`, or disconnects during a running duel, the other player wins by forfeit or quit.

## Arenas

X1 arenas live in:

```text
plugins/FullyCustomizedEvents/arenas/
```

Nested folders are supported. For example, `arenas/pvp/sumo.yml` has id `pvp/sumo`. If the filename is unique, `sumo` can also be used as an alias.

An X1 arena only needs two spawn points:

```yaml
name: Sumo Arena
spawn_a:
  world: world
  x: -5.5
  y: 80.0
  z: 0.5
  yaw: -90.0
  pitch: 0.0
spawn_b:
  world: world
  x: 5.5
  y: 80.0
  z: 0.5
  yaw: 90.0
  pitch: 0.0
max_time: 300
settings:
  melee_attack: true
  ranged_attack: true
  break_block: false
  place_block: false
  worldguard_override: true
```

Files without both `spawn_a` and `spawn_b` remain available for setup commands, but they are not available for player challenges.

## Arena Setup Commands

All setup commands require `fce.admin`.

```text
/x1 arena create <id> <display name>
/x1 arena seta <id>
/x1 arena setb <id>
/x1 arena list
```

`seta` saves your current location as `spawn_a`; `setb` saves your current location as `spawn_b`.

## Kits

X1 uses the shared kit library in `kits/`. Create kits with the existing command:

```text
/fce kit save <id> <display name>
```

Then use that kit id in the duel command:

```text
/x1 PlayerName pvp/sumo iron_sword
```

The same kit can be reused across any number of arenas.

## Inventory Handling

X1 follows `game_config.yml` inventory behavior:

- `deny_items`: players must empty inventory, armor, and off hand before entering.
- `remove_items`: inventory is cleared when the duel starts and is not restored.
- `store_items`: inventory is saved under `playerdata/inventories/` and restored after the duel, after leaving, or after reconnect cleanup.

The duel kit is equipped only after both players are accepted and moved out of the lobby into the arena.

## Safety Rules

The duel service blocks overlapping states:

- A player cannot send a challenge while they already have a pending invite, lobby, or running duel.
- A player cannot receive a challenge while they already have a pending invite, lobby, or running duel.
- Two different duels can run at the same time if they use different players and different arenas.
- If two pending invites target the same arena, the first accepted invite reserves it; later accepts for that arena are rejected.
- Players currently inside an event queue, event match, or event spectator context cannot start or accept X1.
- Commands are restricted during active X1 context, using the same bypass permission `fce.commands.bypass`. Native X1 and exit commands remain allowed.
