# Persistent storage

Plugin code is replaced during updates. Store settings and data under the
config directory supplied by Kiosk Manager.

## SDK settings helper

The v2 SDK provides a small SQLite settings helper:

```go
settings := sdk.Open()

if value, ok := settings.Get("refresh_seconds"); ok {
    log.Println("refresh interval:", value)
}

if err := settings.Set("last_status", "ready"); err != nil {
    log.Println("save setting:", err)
}
```

`Open()` creates or opens:

```text
<KIOSK_PLUGIN_CONFIG>/<KIOSK_PLUGIN_NAME>.db
```

It creates a `settings (key, value)` table. If `KIOSK_PLUGIN_NAME` is absent,
the fallback name is `plugin`.

Kiosk Manager's host settings page uses the same plugin-specific database and
settings table. Use the manifest `settings` list for values that should be
editable by the administrator.

## Plugin-owned domain data

For application-specific tables, use a separate, uniquely named database so
the host settings schema remains stable:

```go
root := sdk.ConfigDirectory()
path := filepath.Join(root, "example-plugin-data.db")
db, err := sql.Open("sqlite", path)
```

Use unique table names, repeatable migrations, and short transactions. The
current host may terminate a plugin process abruptly.

## Environment and paths

| Data | Location |
| --- | --- |
| Packaged executable and assets | `KIOSK_PLUGIN_ROOT` |
| Settings and persistent data | `KIOSK_PLUGIN_CONFIG` or `KIOSK_PLUGIN_DATA` |
| Relative process paths | Host config directory, not package root |
| Settings database | `<config>/<plugin-name>.db` |

The current host's config root is shared across plugins, so use the SDK helper
or a plugin-specific filename. Do not write persistent files beside the
executable.

## Data safety

- Use restrictive permissions for secrets and private data.
- Never put credentials in the UI package.
- Make migrations safe to run more than once.
- Expect abrupt process termination; do not rely on `OnUnload`.
- Keep database filenames stable across releases.
