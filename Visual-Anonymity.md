Fully customized events can visually disguise event participants inside an arena. This is designed to make it harder for players to recognize each other by nickname or skin during an event.

Visual anonymity can change what other event viewers see and keep rotating:

- temporary fake display names
- temporary fake skins

> [!IMPORTANT]
> Visual anonymity does not change anything real, like UUID, permissions, name, etc. So, real account data **will keep safe**.


## Requirements

[ProtocolLib](https://github.com/dmulloy2/ProtocolLib/actions/workflows/build.yml) is required for real client-side disguise. If ProtocolLib is missing, Fully customized events keeps running but visual disguise is disabled and a warning is logged.

[SkinsRestorer](https://www.spigotmc.org/resources/skinsrestorer.2124/) may continue to run on the proxy or server. Fully customized events uses only the preconfigured fake skin values in `random_players.yml`; it does not fetch skins from Mojang during events.

## Enable Per Game

There is no configuration to enable this feature for all events. So, to enable in a specific event, edit in a game file:

```yaml
players:
  anonymous_visuals: true
```

## Configuration: `random_players.yml`

Setup settings like skins, names and randomitazion timers. You should add any skin you like in skins. Each skin entry needs:

- `id`: local identifier for your reference.
- `value`: base64 texture value.
- `signature`: texture signature.

Fully customized events does not contact Mojang APIs during events. Add enough skins before using the feature publicly.

Also, take notes:

- Keep the fake name range larger than your maximum event size.
- Keep enough skin entries to avoid repeated identities.
- Test with ProtocolLib installed before public events.
- Reload with `/fce reload` when no event is active.
- If disguises look stale, have players relog after changing ProtocolLib or skin-related plugins.

> [!TIP]
> You also may setup only one name and skin and all players will be exact the same!