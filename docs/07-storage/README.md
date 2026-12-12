# Persistent storage

Plugin updates replace the code directory. Persistent data belongs in the
directory supplied by `KIOSK_PLUGIN_CONFIG` or `PLUGIN_CONFIG_DIR`.

## Choosing a data path

```go
configDir := sdk.ConfigDirectory()
if err := os.MkdirAll(configDir, 0750); err != nil {
    return err
}

dbPath := filepath.Join(configDir, "example-plugin.db")
```

The current Kiosk Manager host uses one shared config root under the plugin
root. Always use a plugin-specific filename and table prefix. Do not assume
that the directory itself is private to one plugin.

## SQLite example

The following pattern uses `database/sql` and a SQLite driver such as
`modernc.org/sqlite`:

```go
import (
    "database/sql"
    "path/filepath"

    _ "modernc.org/sqlite"
)

func openDatabase(ctx sdk.Context) (*sql.DB, error) {
    dir := ctx.DataDirectory
    if dir == "" {
        dir = ctx.ConfigDirectory
    }
    if dir == "" {
        dir = sdk.ConfigDirectory()
    }

    return sql.Open("sqlite", filepath.Join(dir, "example-plugin.db"))
}
```

Create tables during `OnLoad`:

```go
_, err := db.Exec(`
    CREATE TABLE IF NOT EXISTS example_plugin_state (
        id INTEGER PRIMARY KEY CHECK (id = 1),
        value TEXT NOT NULL
    )
`)
```

Use migrations that can be run repeatedly. Check and handle errors from every
schema change before serving requests.

## Files and assets

| Data | Location |
| --- | --- |
| Executables and packaged assets | `KIOSK_PLUGIN_ROOT` |
| SQLite databases, settings, caches | `KIOSK_PLUGIN_CONFIG` |
| Relative process paths | The host's current working directory is the config directory |

The host also sets `HOME` and the XDG directories to the persistent config
directory. Libraries that honor those variables may create files there.

## Data safety

- Use restrictive permissions such as `0750` for directories and `0600` for
  secrets.
- Do not store API keys in the UI package or source repository.
- Close database handles on normal shutdown.
- Expect abrupt termination when the host stops a process.
- Keep filenames stable across plugin updates.
- Avoid sharing one database with another plugin.

See the [SQLite sample](../../samples/03-sqlite/README.md).
