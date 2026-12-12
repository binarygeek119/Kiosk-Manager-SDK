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
    "base": "/api",
    "routes": [
      {
        "op": "api/info",
        "method": "GET",
        "desc": "Return plugin information",
        "result": {"type": "object"}
      },
      {
        "op": "api/message",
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
  },
  "apps": [
    {
      "name": "display-app",
      "screen": 1,
      "path": "display-app",
      "env": {"MODE": "kiosk"},
      "wantedby": "graphical.target"
    }
  ]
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
| `api.base` | No | API metadata; the host uses each route's exact `op` path. |
| `api.routes` | No | Declares operation names, methods, descriptions, and schemas. |
| `events` | No | Documents event names and payloads emitted over `/events`. |
| `settings` | No | Declares host-managed settings fields and validation. |
| `caps` | No | Capability declarations validated against the host allowlist. |
| `req_km` | No | Minimum Kiosk Manager version requirement. |
| `cmds.entry` | No | Executable/script name; defaults to `plugin-binary`. |
| `files` | No | Maps static URL keys to package directories. |
| `apps` | No | Declares display applications that become systemd services. |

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
- invalid display app names, paths, or screen values; or
- a `req_km` newer than the host version.

Supported setting types are `string`, `int`, `float`, `bool`, `select`, and
`multiselect`. Supported API methods are `GET`, `POST`, `PUT`, and `DELETE`.
The host's default capabilities are `sys.exec`, `sys.file`, `docker`, and
`net.out`; `KIOSK_ALLOWED_CAPS` can replace that allowlist with a comma-separated
set.

## Display app schema

Each app has this shape:

```json
{
  "name": "display-app",
  "screen": 1,
  "path": "display-app",
  "env": {"MODE": "kiosk"},
  "wantedby": "graphical.target"
}
```

`name` and `path` are required. `path` must be relative to the installed
plugin directory and must not escape it. `screen` must not be negative. The
optional `unit` field is accepted by the typed SDK for compatibility, but the
host derives the unit name from the plugin name, app name, and screen.

The host-generated unit is similar to:

```text
example-plugin-display-app-screen1.service
```

See [Display apps and systemd units](../13-display-apps/README.md).

## v1 fields to remove

The v2 typed manifest does not use `runtime`, `entry`, `ui.entry`,
`ui.title`, `ui.route`, `api.basePath`, `permissions`, or `database.file`.
See the [migration guide](../12-migration-v1-to-v2/README.md).

The canonical executable field is `cmds.entry` because that is the JSON tag on
`sdk.Manifest.Commands`. Top-level `entry` and `commands.entry` are not decoded
by the current SDK; a binary named exactly like the plugin still works through
the host fallback.

## Manifest helpers

The vendored SDK also exposes:

```go
sdk.ValidateManifest(manifest, currentVersion, allowedCaps)
sdk.ManifestJSON(manifest)
```

Use `ValidateManifest` when testing a package before release. `ManifestJSON`
produces an indented manifest for diagnostics or generated tooling.
