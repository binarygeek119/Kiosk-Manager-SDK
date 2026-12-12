# Runtime and lifecycle

Kiosk Manager starts enabled process plugins as child processes. The plugin
must start its HTTP server on the port in `manifest.json` (or the `PORT`
environment variable).

## SDK source

The current SDK source is the standalone file
[`kiosk-manager-go/sdk/plugin.go`](https://github.com/binarygeek119/Kiosk-Manager/blob/main/kiosk-manager-go/sdk/plugin.go).
It uses only the Go standard library. The official example currently vendors a
copy under its own `sdk/` directory.

## Required interface

```go
type Plugin interface {
    OnLoad(ctx Context) error
    OnUnload() error
    API(op string, req Request) (any, error)
    Info() Info
}
```

Recommended responsibilities:

| Method | Responsibility |
| --- | --- |
| `OnLoad` | Validate configuration, create directories, open resources, and run migrations. |
| `OnUnload` | Close resources when your own runner invokes it. Do not rely on the current host invoking it during stop. |
| `API` | Dispatch an operation name and return JSON-compatible data or an error. |
| `Info` | Return a small status object for an operation exposed by the plugin. |

## Context

```go
type Context struct {
    Name            string
    Manifest        map[string]any
    DataDirectory   string
    ConfigDirectory string
}
```

The process manager provides environment variables, not a serialized `Context`.
Your bootstrap code should construct the context:

```go
configDir := sdk.ConfigDirectory()
ctx := sdk.Context{
    Name:            "example-plugin",
    DataDirectory:   configDir,
    ConfigDirectory: configDir,
}
```

Populate `Manifest` yourself if your plugin needs manifest values.

## Environment variables

| Variable | Meaning |
| --- | --- |
| `PORT` | Port selected from the manifest, defaulting to `9890`. |
| `KIOSK_PLUGIN_CONFIG` | Persistent configuration/data directory. |
| `PLUGIN_CONFIG_DIR` | Compatibility alias for the persistent directory. |
| `KIOSK_PLUGIN_ROOT` | Installed plugin code and asset directory. |
| `HOME` | Set to the persistent directory. |
| `XDG_CONFIG_HOME` | Set to the persistent directory. |
| `XDG_DATA_HOME` | Set to the persistent directory. |
| `XDG_CACHE_HOME` | Set to `<persistent directory>/cache`. |

`sdk.ConfigDirectory()` checks `KIOSK_PLUGIN_CONFIG`, then
`PLUGIN_CONFIG_DIR`, then falls back to a relative `config` directory.

## Startup pattern

```go
func main() {
    configDir := sdk.ConfigDirectory()
    ctx := sdk.Context{
        Name:            "example-plugin",
        DataDirectory:   configDir,
        ConfigDirectory: configDir,
    }

    plugin := &examplePlugin{}
    if err := plugin.OnLoad(ctx); err != nil {
        log.Fatal(err)
    }

    handler := sdk.ServeHTTP(plugin, ctx)
    log.Fatal(http.ListenAndServe("127.0.0.1:"+port(), handler))
}
```

Bind to `127.0.0.1`, not `0.0.0.0`, unless the plugin intentionally provides a
separate authenticated network service.

## Stop and update behavior

- Enabled plugins are started when Kiosk Manager starts.
- Starting an already-running plugin kills the previous process first.
- Stop and uninstall also terminate the process.
- The current host does not call `OnUnload` before terminating a process.
- Plugin code is replaced during an update; persistent data should not be
  stored beside the executable.

Use signal-aware cleanup for a standalone development runner, but still design
the plugin to tolerate abrupt termination when managed by the current host.
