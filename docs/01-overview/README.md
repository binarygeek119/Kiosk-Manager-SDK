# Overview and architecture

Kiosk Manager v2 plugins are trusted, separate processes with a typed manifest,
an authenticated local HTTP server, and optional host-integrated settings,
events, and static files.

## Request flow

```text
Authenticated browser request
        |
        | GET /plugins/example-plugin/proxy/api/info
        v
Kiosk Manager reads api.routes and checks the method
        |
        | GET http://127.0.0.1:<port>/api/info
        | Header: kiosk-token: <per-process-token>
        v
Plugin sdk.Server.Handle("api/info", "GET", handler)
        |
        v
JSON envelope: {"ok":true,"result":...}
```

The host does not add or remove a prefix. The operation name in the manifest,
browser URL, and plugin process route must agree exactly. Using an `api/`
prefix is a convention, not a special host behavior.

## Host routes

| Browser route | Purpose |
| --- | --- |
| `/plugins/<name>` | Serves the file declared by `ui.page`. |
| `/plugins/<name>/ui` | Alias for the plugin UI page. |
| `/plugins/<name>/manifest` | Returns the installed typed manifest. |
| `/plugins/<name>/settings` | Renders host-managed settings when declared. |
| `/plugins/<name>/proxy/<operation>` | Proxies a declared API operation. |
| `/plugins/<name>/proxy/events` | Bridges the plugin WebSocket event channel. |
| `/plugins/<name>/proxy/settings` | Reads or writes host-managed settings. |
| `/plugins/<name>/proxy/static/<key>/<path>` | Serves a mapped static file. |
| `/plugins/app-action` | Starts, stops, or restarts a generated app unit. |

All browser routes are behind Kiosk Manager authentication.

## Display apps

Plugins can also declare `apps`. Kiosk Manager creates a systemd unit for each
app, runs it as the desktop user, passes screen/display environment variables,
and restarts it when the screen layout changes. See the
[display apps guide](../13-display-apps/README.md).

## Package and data layout

```text
/var/lib/kiosk-manager/plugins/
├── <plugin-name>/                 # replaceable code and packaged assets
│   ├── manifest.json
│   ├── plugin-binary
│   └── ui/index.html
└── config/                        # shared persistent plugin config root
    └── <plugin-name>.db
```

`KIOSK_PLUGIN_DIR` changes the plugin root. The current host uses a shared
`config` directory, while the SDK's `Open()` helper namespaces its settings
database with `KIOSK_PLUGIN_NAME`.

## SDK files

| File | Provides |
| --- | --- |
| `plugin.go` | Typed manifest, lifecycle types, validation, and error envelopes |
| `handshake.go` | `/__meta` handshake and server startup |
| `http.go` | Authenticated API handlers, static serving, and WebSocket events |
| `db.go` | Small SQLite settings helper |

The SDK is currently vendored into official plugins. Pin the Kiosk Manager
commit from which these files were copied.

## Trust model

Plugins run with Kiosk Manager's operating-system privileges. The manifest's
`caps` list is validated against an allowlist, but it is not a process sandbox
and does not automatically grant APIs. Install only trusted plugin archives.
