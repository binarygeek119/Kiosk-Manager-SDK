# HTTP API reference

The SDK's `ServeHTTP` helper exposes a deliberately small operation API.

## Local process endpoints

When a plugin listens on port `9891`:

```text
GET http://127.0.0.1:9891/api/info
```

is dispatched as:

```go
plugin.API("info", sdk.Request{Operation: "info"})
```

The returned value is encoded as JSON.

## Kiosk Manager proxy endpoints

The browser must use the authenticated host route:

```text
GET /plugins/<plugin-name>/proxy/api/<operation>
```

For example:

```text
GET /plugins/example-plugin/proxy/api/info
```

The Kiosk Manager reverse proxy forwards the request to the plugin's local
port. A process using `sdk.ServeHTTP` should normalize the host prefix before
passing the request to the SDK handler:

```go
func normalizeProxy(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        if i := strings.Index(r.URL.Path, "/api/"); i >= 0 {
            forwarded := r.Clone(r.Context())
            forwarded.URL.Path = r.URL.Path[i:]
            next.ServeHTTP(w, forwarded)
            return
        }
        next.ServeHTTP(w, r)
    })
}
```

The [minimal sample](../../samples/01-minimal-process/README.md) includes this
wrapper in a complete program.

## `ServeHTTP` routes

| Plugin-process path | Behavior |
| --- | --- |
| `/api/<operation>` | Calls `Plugin.API` with the operation name. |
| `/ui` | Returns the SDK's small placeholder HTML response. |
| Anything else | Returns the normal `net/http` 404 response. |

The plugin UI normally comes from `manifest.json` and the host route; the
`/ui` SDK route is not a replacement for the host-served `ui.entry` file.

## Request limitations

The current helper creates `Request{Operation: op}` and does not parse:

- query parameters;
- JSON request bodies;
- form values; or
- request headers into `Request.Params`.

`Request.Params` is available for a custom adapter, but `ServeHTTP` leaves it
empty. If an operation needs structured input, write a custom `http.Handler`
that decodes the request and calls your plugin code directly, or extend the
SDK in a pinned copy.

## Errors and methods

- A plugin error is returned as plain text with HTTP status `500`.
- Successful responses use `Content-Type: application/json`.
- The current helper does not restrict HTTP methods. Apply method validation in
  a custom handler when an operation mutates data.
- The old `/api/plugins/<name>/...` path shown in early plugin documentation is
  not the current Kiosk Manager route. Use `/plugins/<name>/proxy/...`.
