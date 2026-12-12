# Sample 03: SDK settings and SQLite persistence

The v2 SDK includes `sdk.Open()` for plugin settings. It uses the injected
`KIOSK_PLUGIN_NAME` to open a stable database in the persistent config root.

## Manifest settings

```json
{
  "name": "history-plugin",
  "version": "1.0.0",
  "port": 9893,
  "settings": [
    {
      "key": "retention_days",
      "type": "int",
      "label": "Retention days",
      "default": 30,
      "required": true
    }
  ],
  "api": {
    "routes": [
      {"op": "api/history", "method": "GET", "desc": "List recent events"}
    ]
  }
}
```

The host reserves `events`, `settings`, and `static/...` proxy paths. Use a
different operation name for API routes.

## Use the SDK settings store

```go
settings := sdk.Open()

retention := "30"
if value, ok := settings.Get("retention_days"); ok {
    retention = value
}

if err := settings.Set("last_refresh", time.Now().UTC().Format(time.RFC3339)); err != nil {
    return err
}
```

The host settings page stores values in the same `<plugin-name>.db` and
`settings` table.

## Store domain data separately

For application-specific tables, use a separate database in the config root:

```go
root := sdk.ConfigDirectory()
path := filepath.Join(root, "history-plugin-data.db")
db, err := sql.Open("sqlite", path)
if err != nil {
    return err
}

_, err = db.Exec(`
    CREATE TABLE IF NOT EXISTS history_events (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        message TEXT NOT NULL,
        created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
    )
`)
```

Use repeatable migrations and short transactions. The host can terminate a
plugin process without calling the old `OnUnload` method.
