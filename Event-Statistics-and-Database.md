Fully customized events saves event statistics to SQL, configured in `game_config.yml`.

The implementation is intentionally small: it exists to power a fixed set of PlaceholderAPI placeholders inside the server, not to be a full analytics platform.

## Database Options

### SQLite

SQLite is the recommended option for a single event server.

```yaml
database:
  type: SQLITE
  sqlite:
    file: data/statistics.db
```

The plugin includes the SQLite JDBC driver in the final jar, so the jar is larger. Runtime performance is still protected because the plugin writes only when an event finishes.

### MySQL

MySQL is still supported for servers that want an external/shared database.

```yaml
database:
  type: MYSQL
  connect_timeout_ms: 5000
  mysql:
    host: 127.0.0.1
    port: 3306
    database: megaevents
    username: root
    password: ""
    use_ssl: false
```

## Performance Model

The plugin does not write to SQL during every action.

It follows this flow:

1. During the event, counters stay in memory.
2. When the event finishes, the plugin builds one snapshot.
3. A background writer thread saves the snapshot.
4. SQL writes run inside one transaction.
5. Placeholder values are refreshed into memory cache.

This keeps gameplay away from disk/network latency and makes PlaceholderAPI reads cheap.

## Placeholders

You can query any statistics you want from a placeholder. See [here](https://github.com/leogianfagna/fully-customizable-games/wiki/Placeholders-and-Messages).
