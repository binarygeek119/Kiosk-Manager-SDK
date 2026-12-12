# Manifest reference

Kiosk Manager v2 decodes the package's root `manifest.json` into
`sdk.Manifest` and validates it before starting the process.

## Complete example

```json
{
  "name": "example-plugin",
  "version": "1.0.0",
  "author": "Kiosk Manager Community",
  "description": "Example plugin with an API, settings, and events.",
  "homepage": "https://example.com/example-plugin",
  "license": "MIT",
  "port": 9891,
  "ui": {
    "page": "ui/index.html",
    "icon": "static/assets/icon.svg",
    "sidebar": true
  },
  "api": {
    "base": "/plugins/example-plugin/proxy",
    "routes": [
      {
        "op": "info",
        "method": "GET",
        "desc": "Return plugin information",
        "result": {"type": "object"}
      },
      {
        "op": "message",
        "method": "POST",
        "desc": "Accept a message",
        "args": {"type": "object"},
        "result": {"type": "object"}
      }
    ]
  },
  "events": [
    {
      "name": "message.created",
      "desc": "A message was created",
      "payload": {"type": "object"}
    }
  ],
  "settings": [
    {
      "key": "refresh_seconds",
      "type": "int",
      "label": "Refresh seconds",
      "default": 60,
      "required": true
    },
    {
      "key": "theme",
      "type": "select",
      "label": "Theme",
      "options": ["dark", "light"],
      "default": "dark"
    }
  ],
  "caps": ["net.out"],
  "req_km": "1.5.8",
  "cmds": {
    "entry": "plugin-binary"
  },
  "files": {
    "assets": "public/assets"
  }
}
```

## Field behavior

| Field | Required | Behavior |
| --- | --- | --- |
| `name` | Yes | Letters, numbers, `_`, and `-` only. Must match the store name. |
| `version` | Yes | Must be semver such as `1.0.0` or `v1.0.0-beta.1`. |
| `author`, `description` | No | Store and manifest metadata. |
| `homepage`, `license` | No | Plugin metadata. |
| `port` | Yes | Integer from `1` to `65535`; the host starts the process here. |
| `ui.page` | If `ui` exists | File served at `/plugins/<name>`. |
| `ui.icon` | No | UI metadata; use a mapped static URL for browser assets. |
| `ui.sidebar` | No | Whether the plugin may be shown in the sidebar. |
| `api.base` | No | API metadata; the host resolves requests from each route's `op`. |
| `api.routes` | No | Declares operation names, methods, descriptions, and schemas. |
| `events` | No | Documents event names and payloads emitted over `/events`. |
| `settings` | No | Declares host-managed settings fields and validation. |
| `caps` | No | Capability declarations validated against the host allowlist. |
| `req_km` | No | Minimum Kiosk Manager version requirement. |
| `cmds.entry` | No | Executable/script name; defaults to `plugin-binary`. |
| `files` | No | Maps static URL keys to package directories. |

## Validation rules

The current host rejects manifests with:

- missing or invalid names;
- non-semver versions;
- missing or invalid ports;
- duplicate or empty API operation names;
- unsupported API methods;
- undeclared capabilities;
- a UI object without `ui.page`;
- invalid setting types or missing options for `select` and `multiselect`; or
- a `req_km` newer than the host version.

Supported setting types are `string`, `int`, `float`, `bool`, `select`, and
`multiselect`. Supported API methods are `GET`, `POST`, `PUT`, and `DELETE`.
The host's default capabilities are `sys.exec`, `sys.file`, `docker`, and
`net.out`; `KIOSK_ALLOWED_CAPS` can replace that allowlist with a comma-separated
set.

## v1 fields to remove

The v2 typed manifest does not use `runtime`, `entry`, `ui.entry`,
`ui.title`, `ui.route`, `api.basePath`, `permissions`, or `database.file`.
See the [migration guide](../12-migration-v1-to-v2/README.md).

## Manifest helpers

The vendored SDK also exposes:

```go
sdk.ValidateManifest(manifest, currentVersion, allowedCaps)
sdk.ManifestJSON(manifest)
```

Use `ValidateManifest` when testing a package before release. `ManifestJSON`
produces an indented manifest for diagnostics or generated tooling.
