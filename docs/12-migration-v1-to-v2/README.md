# Migrating from Plugin SDK v1 to v2

Kiosk Manager v2 changes both the manifest schema and the process HTTP
contract.

## Manifest changes

| v1 | v2 |
| --- | --- |
| `runtime: "process"` | Remove it; a valid `port` identifies the process plugin. |
| top-level `entry` | Use `cmds.entry`; default executable is `plugin-binary`. |
| `ui.entry` | Use `ui.page`. |
| `ui.title`, `ui.route` | Remove; use the HTML document title and the host-derived route. |
| `api.basePath` | Use `api.routes` with unique `op` and `method` values. |
| `permissions` | Use `caps`; values are validated against the host allowlist. |
| `database.file` | Use `sdk.Open()` for settings or a config-directory database. |
| optional arbitrary version | Use semver and a valid `port`. |
| no route declaration | Declare every operation in `api.routes`. |

Example v2 route declaration:

```json
{
  "port": 9891,
  "api": {
    "routes": [
      {"op": "info", "method": "GET", "desc": "Return status"}
    ]
  },
  "cmds": {"entry": "plugin-binary"}
}
```

## Server changes

Replace the old `ServeHTTP` and `/api/<operation>` adapter with:

```go
manifest := loadManifestFromRoot()
server := sdk.Handshake(
    manifest,
    manifest.Port,
    os.Getenv("KIOSK_PLUGIN_TOKEN"),
)
server.Handle("info", http.MethodGet,
    func(_ *http.Request, _ any) (any, error) {
        return map[string]any{"status": "running"}, nil
    },
)
select {}
```

The host route changes from:

```text
/plugins/<name>/proxy/api/info
```

to:

```text
/plugins/<name>/proxy/info
```

Remove any proxy-prefix normalization code from the plugin.

## Response changes

v1 returned the operation value directly. v2 returns:

```json
{"ok": true, "result": {"status": "running"}}
```

Update UIs to read `payload.result` and handle `payload.error.msg` on failure.

## New v2 features

- `/__meta` handshake verification;
- per-process `kiosk-token` authentication;
- declared API methods and route metadata;
- host-managed settings and `sdk.Open()`;
- WebSocket events through `Emit`;
- mapped static files through `manifest.files`;
- minimum host version through `req_km`; and
- capability declarations through `caps`.

## Migration checklist

- [ ] Replace the manifest with the typed v2 schema.
- [ ] Make `version` semver and add a valid `port`.
- [ ] Rename the executable to `plugin-binary` or set `cmds.entry`.
- [ ] Copy the four current SDK files.
- [ ] Pass the manifest and `KIOSK_PLUGIN_TOKEN` to `Handshake`.
- [ ] Register every route with `Server.Handle`.
- [ ] Update UI URLs to `/plugins/<name>/proxy/<op>`.
- [ ] Update UI response handling for the v2 envelope.
- [ ] Move persistent data to the config directory.
- [ ] Test handshake, settings, events, static files, updates, and uninstall.
