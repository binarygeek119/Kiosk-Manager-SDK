# Runtime and handshake

Kiosk Manager starts each enabled plugin as a separate process and verifies it
before marking it running.

## SDK types

The v2 SDK includes a typed manifest and a server API. The older `Plugin`
interface remains in `plugin.go`, but v2 plugins normally use `Server.Handle`
with `Handshake` directly.

```go
type Context struct {
    Name            string
    Manifest        *Manifest
    DataDirectory   string
    ConfigDirectory string
}

type Handler func(r *http.Request, body any) (any, error)

type Server struct {
    Manifest *Manifest
    Token    string
    Mux      *http.ServeMux
    OnCall   func(op string, payload any) (any, error)
}
```

## Startup pattern

```go
manifest := &sdk.Manifest{}
root := os.Getenv("KIOSK_PLUGIN_ROOT")
data, err := os.ReadFile(filepath.Join(root, "manifest.json"))
if err != nil {
    log.Fatal(err)
}
if err := json.Unmarshal(data, manifest); err != nil {
    log.Fatal(err)
}

port := manifest.Port
if value := os.Getenv("KM_PLUGIN_PORT"); value != "" {
    port, _ = strconv.Atoi(value)
}

token := os.Getenv("KIOSK_PLUGIN_TOKEN")
server := sdk.Handshake(manifest, port, token)
server.Handle("api/info", http.MethodGet, func(_ *http.Request, _ any) (any, error) {
    return map[string]any{"status": "running"}, nil
})

select {}
```

`Handshake` creates a `Server`, registers `/__meta` and `/events`, and starts
the HTTP listener. The host polls `/__meta` for up to ten seconds and requires:

- a successful response;
- a matching `manifest.name`;
- a matching `manifest.version`; and
- the expected `kiosk-token` response header.

## Server API

| API | Purpose |
| --- | --- |
| `sdk.NewServer(manifest, token)` | Creates a server without starting a listener. |
| `sdk.Handshake(manifest, port, token)` | Creates a server and starts its listener. |
| `server.Handle(op, method, handler)` | Registers an authenticated JSON operation. |
| `server.ServeHTTP(w, r)` | Serves the server's mux from a custom HTTP setup. |
| `server.ServeStatic(prefix, dir)` | Adds a process-local static-file route. |
| `server.Emit(name, payload)` | Sends an event to the connected WebSocket client. |
| `server.OnCall` | Handles WebSocket `call` messages from a client. |

For normal Kiosk Manager browser access, declare `manifest.files`; the host's
`/proxy/static/...` route serves those mappings directly. `ServeStatic` is
useful for direct process access or a custom server composition.

## Environment variables

| Variable | Meaning |
| --- | --- |
| `KM_PLUGIN_PORT` | Host-selected port; preferred over `PORT`. |
| `PORT` | Compatibility port variable. |
| `KIOSK_PLUGIN_TOKEN` | Per-process token required by plugin HTTP requests. |
| `KM_BASE_URL` | Kiosk Manager base URL, currently `http://127.0.0.1:8780`. |
| `KIOSK_PLUGIN_NAME` | Installed plugin name; also selects the SDK settings DB. |
| `KIOSK_PLUGIN_ROOT` | Installed plugin code and asset directory. |
| `KIOSK_PLUGIN_CONFIG` | Persistent shared config directory. |
| `PLUGIN_CONFIG_DIR` | Compatibility alias for the config directory. |
| `KIOSK_PLUGIN_DATA` | Host-provided persistent data path; currently the same value as the config directory. |
| `HOME` | Set to the config directory. |
| `XDG_CONFIG_HOME` | Set to the config directory. |
| `XDG_DATA_HOME` | Set to the config directory. |
| `XDG_CACHE_HOME` | Set to `<config>/cache`. |

## Entry point selection

The host uses `cmds.entry` when present. Otherwise it looks for
`plugin-binary`, then a binary named exactly like the plugin. If direct
execution fails, the current host makes a best-effort `node <entry>` fallback.

`cmds.entry` is the current JSON field because `sdk.Manifest.Commands` has the
`json:"cmds,omitempty"` tag. Top-level `entry` and `commands.entry` are not
decoded by the current SDK. A binary named after the plugin remains a supported
fallback.

## Display app lifecycle

For every manifest `apps` entry, Kiosk Manager:

1. verifies the relative executable path;
2. generates a unit named `<plugin>-<app>-screen<screen>.service`;
3. runs it as the detected desktop user;
4. sets `SCREEN`, `ROTATION`, `DISPLAY`, `DB_META`, `DB_STAGE`, and declared
   `env` values;
5. enables and restarts it through systemd; and
6. removes the unit during plugin uninstall.

`wantedby` defaults to `graphical.target`. App units use `Restart=always` and
`RestartSec=3`. The plugin process and its display app processes are separate;
the app path is relative to the installed plugin directory.

## Lifecycle

- Enabled plugins start when Kiosk Manager starts.
- Starting an existing plugin terminates its previous process first.
- The handshake must complete before the plugin is considered running.
- Stop, restart, update, and uninstall terminate the process.
- The host does not call the old `Plugin.OnUnload` method before termination.
- Plugin code is replaceable; persistent data belongs in the config directory.

## SDK source

The current SDK source is split across
[`sdk/`](https://github.com/binarygeek119/Kiosk-Manager/tree/main/kiosk-manager-go/sdk).
It uses `gorilla/websocket` and SQLite in addition to the Go standard library.
Official plugins vendor these files and pin the host commit.
