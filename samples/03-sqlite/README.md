# Sample 03: SQLite persistence

This sample shows how to persist plugin-owned state across plugin updates.

## Dependencies

```go
module history-plugin

go 1.23

require modernc.org/sqlite v1.34.1
```

The exact driver version is a plugin choice; pin it in `go.mod` and build it
for the target Linux architecture.

## Open the database in `OnLoad`

```go
func (p *historyPlugin) OnLoad(ctx sdk.Context) error {
    dir := ctx.DataDirectory
    if dir == "" {
        dir = ctx.ConfigDirectory
    }
    if dir == "" {
        dir = sdk.ConfigDirectory()
    }
    if err := os.MkdirAll(dir, 0750); err != nil {
        return err
    }

    path := filepath.Join(dir, "history-plugin.db")
    db, err := sql.Open("sqlite", path)
    if err != nil {
        return err
    }

    if _, err := db.Exec(`
        CREATE TABLE IF NOT EXISTS history_plugin_events (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            message TEXT NOT NULL,
            created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
        )
    `); err != nil {
        db.Close()
        return err
    }

    p.db = db
    return nil
}
```

The plugin should keep the database handle on its plugin value and close it in
its own normal shutdown path. The current host may terminate the process
without calling `OnUnload`, so writes should be short and recoverable.

## Store data through an API operation

```go
func (p *historyPlugin) API(op string, req sdk.Request) (any, error) {
    switch op {
    case "events":
        rows, err := p.db.Query(
            `SELECT message, created_at
             FROM history_plugin_events
             ORDER BY id DESC LIMIT 20`,
        )
        if err != nil {
            return nil, err
        }
        defer rows.Close()

        type event struct {
            Message   string `json:"message"`
            CreatedAt string `json:"createdAt"`
        }
        result := []event{}
        for rows.Next() {
            var item event
            if err := rows.Scan(&item.Message, &item.CreatedAt); err != nil {
                return nil, err
            }
            result = append(result, item)
        }
        return result, rows.Err()
    default:
        return nil, fmt.Errorf("unknown operation: %s", op)
    }
}
```

Use a unique database filename and table prefix because the current host uses a
shared persistent config root for all plugins.
