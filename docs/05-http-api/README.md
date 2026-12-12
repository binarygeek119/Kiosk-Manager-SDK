# HTTP API and routes

v2 API operations are declared in `manifest.api.routes` and registered with
`Server.Handle`. The host uses the exact operation path; it does not add or
remove a prefix. The current official examples use `api/...` operations.

## Register an operation

```go
server.Handle("api/info", http.MethodGet,
    func(r *http.Request, body any) (any, error) {
        return map[string]any{
            "query":  r.URL.Query(),
            "status": "running",
        }, nil
    },
)
```

The operation is available inside the plugin process at `GET /api/info` and through
Kiosk Manager at:

```text
GET /plugins/example-plugin/proxy/api/info
```

The host checks that `api/info` is declared and that the request method matches the
manifest before forwarding it.

## Authentication

Kiosk Manager creates a random token for each process. Every host-to-plugin
request includes:

```http
kiosk-token: <KIOSK_PLUGIN_TOKEN>
```

`Server.Handle`, `/__meta`, and `/events` reject requests with a missing or
incorrect token. Successful API responses include the token response header so
the host can verify the plugin.

## Request bodies and responses

For `GET`, the handler receives a nil body. For non-GET operations, the SDK
decodes the JSON request body into `any`:

```go
server.Handle("api/message", http.MethodPost,
    func(r *http.Request, body any) (any, error) {
        return map[string]any{
            "received": body,
        }, nil
    },
)
```

Query parameters, headers, and the method are available through `*http.Request`.

Successful responses are wrapped as:

```json
{
  "ok": true,
  "result": {"status": "running"}
}
```

Handler errors use:

```json
{
  "ok": false,
  "error": {
    "code": "plugin_error",
    "msg": "explanation"
  }
}
```

`detail` is optional and is included when a handler supplies one.

## Reserved host proxy paths

| Path | Behavior |
| --- | --- |
| `/plugins/<name>/proxy/<op>` | Declared API operation. |
| `/plugins/<name>/proxy/events` | WebSocket event bridge. |
| `/plugins/<name>/proxy/settings` | Host-managed settings API. |
| `/plugins/<name>/proxy/static/<key>/<path>` | Static file from `manifest.files`. |

Do not declare API operations named `events`, `settings`, or `static/...`.

## WebSocket events

Connect the browser to `/plugins/<name>/proxy/events`. The SDK's `Emit` method
sends:

```json
{
  "type": "event",
  "name": "info.updated",
  "payload": {"status": "ready"}
}
```

The SDK also accepts `call` messages and invokes `Server.OnCall`:

```json
{
  "type": "call",
  "id": "request-1",
  "op": "refresh",
  "payload": {}
}
```

The response has `type: "res"`, the same `id`, and either `payload` or an
`error` string.
