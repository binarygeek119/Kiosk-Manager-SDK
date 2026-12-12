# Overview and architecture

Kiosk Manager plugins are self-contained packages installed below the Kiosk
Manager plugin directory. A plugin can provide:

- a static UI entry file;
- a local HTTP process with API operations; and
- plugin-owned persistent files such as a SQLite database.

## Request flow

```text
Authenticated browser request
        |
        | GET /plugins/example-plugin
        v
Kiosk Manager serves manifest.ui.entry

Authenticated browser request
        |
        | GET /plugins/example-plugin/proxy/api/info
        v
Kiosk Manager reverse proxy
        |
        | http://127.0.0.1:<port>/plugins/example-plugin/proxy/api/info
        v
Plugin normalizes the proxy prefix
        |
        | /api/info
        v
sdk.ServeHTTP -> Plugin.API("info", Request{Operation: "info"})
```

The host's UI route and the plugin's process route are separate. The host
serves the UI entry file directly from the installed package; the plugin
process handles API requests.

## Host-side package layout

```text
/var/lib/kiosk-manager/plugins/
├── <plugin-name>/                 # replaceable plugin code and assets
│   ├── manifest.json
│   ├── <entry>
│   └── ui/index.html
└── config/                        # persistent plugin configuration root
```

The exact root can be changed with `KIOSK_PLUGIN_DIR`. The current host uses a
shared `config` directory under the plugin root for persistent plugin data;
plugins must namespace their own filenames and tables.

## Supported plugin shape

The current Kiosk Manager SDK is a small Go package containing:

```go
type Context struct {
    Name            string
    Manifest        map[string]any
    DataDirectory   string
    ConfigDirectory string
}

type Request struct {
    Operation string
    Params    map[string]any
}

type Info struct {
    Status string `json:"status"`
}

type Plugin interface {
    OnLoad(ctx Context) error
    OnUnload() error
    API(op string, req Request) (any, error)
    Info() Info
}
```

See the [runtime](../04-runtime/README.md) and [HTTP API](../05-http-api/README.md)
guides for the behavior behind these types.

## Non-goals of this SDK

The current SDK does not provide:

- a dependency manager or published versioned Go module;
- automatic authentication inside the plugin process;
- a database service or migration runner;
- permission enforcement; or
- a UI component framework.

Those concerns remain the plugin maker's responsibility.
