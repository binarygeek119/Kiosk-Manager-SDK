# Manifest reference

Kiosk Manager reads `manifest.json` from the root of every installed package.
The installer requires a matching `name` and a `version` field. The package
name must contain only letters, numbers, `_`, or `-`.

## Recommended manifest

```json
{
  "name": "example-plugin",
  "version": "1.0.0",
  "description": "Example plugin with a UI and API.",
  "author": "Kiosk Manager Community",
  "runtime": "process",
  "port": 9891,
  "entry": "example-plugin",
  "permissions": ["database", "network"],
  "ui": {
    "title": "Example Plugin",
    "route": "/plugins/example-plugin",
    "entry": "ui/index.html"
  },
  "api": {
    "basePath": "/api/plugins/example-plugin"
  },
  "database": {
    "file": "example-plugin.db"
  }
}
```

## Field behavior

| Field | Required | Current behavior |
| --- | --- | --- |
| `name` | Yes | Must match the store item and the package directory name. |
| `version` | Yes | Stored by Kiosk Manager and used for update checks. Semantic versioning is recommended. |
| `description` | No | Displayed in plugin repositories and the store. |
| `author` | No | Displayed in plugin repositories and the store. |
| `runtime` | For process plugins | Must be exactly `process` or the current host will not start the process. |
| `port` | No | Local process port; defaults to `9890`. Use a unique port per plugin. |
| `entry` | No | Executable or script to start; defaults to `index.js`. |
| `ui.entry` | No | File served at `/plugins/<name>`; defaults to `ui/index.html`. |
| `ui.title` | No | Descriptive metadata for plugin UIs. |
| `ui.route` | No | Descriptive metadata; the current host route is derived from `name`. |
| `permissions` | No | Descriptive metadata only; not enforced by the current host. |
| `api.basePath` | No | Documentation metadata; use the host proxy path described below. |
| `database.file` | No | Documentation metadata; the plugin chooses how to open its files. |

## Important details

### `runtime` is not optional for a running plugin

The installer accepts a manifest without `runtime`, but the current process
manager returns without starting it unless the value is `process`.

### `entry` is run from the persistent directory

Kiosk Manager sets the process working directory to the plugin configuration
directory. Use `KIOSK_PLUGIN_ROOT` to locate packaged assets and use
`KIOSK_PLUGIN_CONFIG` for persistent files.

### `ui.entry` is a single host-served file

The current host calls `http.ServeFile` for this entry. It does not expose a
general static-file directory at `/plugins/<name>`. Inline small assets or
serve additional assets through a custom plugin HTTP handler.

### Repository entries use `downloadUrl`

A repository manifest uses `downloadUrl` for the archive, not `entry` or a
plugin source URL. See [publishing](../09-publishing/README.md).
