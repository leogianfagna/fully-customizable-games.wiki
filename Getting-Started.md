This guide walks through the normal setup path for a server administrator.

> [!TIP]
> You usually do not need to worry about WorldGuard flags or world properties just to protect your event maps. Fully customized events already handles the important safeguards for you: players cannot freely break or place blocks during events unless the game configuration allows it, and destructive modes are designed around controlled map areas and restoration support.

## Requirements

- Paper 1.21.x.
- Java compatible with your Paper version.
- The Fully customized events plugin jar in the server `plugins/` folder.
- Optional: ProtocolLib for visual name/skin disguise.
- Optional: PlaceholderAPI for `%fce_*%` placeholders.
- Optional: Redis for voting across servers, pending rewards, and winner announcements. Persistent map backups use local SQLite automatically.

`ProtocolLib`, `SkinsRestorer`, and `PlaceholderAPI` are not required for the base event system. ProtocolLib is required only for real client-side visual disguise. PlaceholderAPI is required only for external placeholder usage.

## Basic Setup Checklist

1. **Set the lobby location:** Stand where players should wait before the event starts and run:

```text
/fce config setlobby
```

2. **Set the exit location:** Stand where players should return after leaving, cancelling or finishing an event and run:

```text
/fce config setexit
```

3. **Create or edit at least one map:** You should follow [this guide](https://github.com/leogianfagna/fully-customizable-games/wiki/Maps-and-Map-Settings).

4. **Create or edit at least one game** in `games/`: You should follow [this guide](https://github.com/leogianfagna/fully-customizable-games/wiki/Games).

5. **Customize and configure the plugin settings:** Review the global configuration, command whitelist, item names, messages, voting options, and feature toggles in the [Configuration Files](https://github.com/leogianfagna/fully-customizable-games/wiki/Configuration-Files) guide.

6. Validate the setup.

```text
/fce fullcheck
```

Fix any reported errors before running events with players.

7. Start the event.

```text
/fce start elimination
```

Or start with a specific map:

```text
/fce start elimination arena_1
```

For testing without prizes:

```text
/fce start elimination arena_1 --no-rewards
```

8. Players join.

```text
/join
```
