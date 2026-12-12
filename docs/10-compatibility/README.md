# Compatibility and troubleshooting

## Current target

The current Kiosk Manager host validates plugins as version `1.5.8` and the
official v2 example uses Go 1.23. Record the host commit, plugin version,
architecture, and SDK source commit in every plugin release.

## Test matrix

Before publishing, test:

1. fresh install;
2. `/__meta` handshake;
3. every declared API route and method;
4. UI load at `/plugins/<name>`;
5. static files under `/proxy/static/...`;
6. settings read and write;
7. event WebSocket connection;
8. every declared display app and generated systemd unit;
9. Kiosk Manager restart;
10. update with existing data; and
11. uninstall and reinstall.

## Common failures

### Handshake timed out

Check that:

- the process uses the manifest from `KIOSK_PLUGIN_ROOT`;
- `KIOSK_PLUGIN_TOKEN` is passed to `sdk.Handshake`;
- `KM_PLUGIN_PORT` is used when present;
- the server is listening on the manifest port; and
- the `/__meta` response contains the same name and version as the installed
  manifest.

### Invalid plugin token

Every process request must include the exact case-insensitive HTTP header name
`kiosk-token` and the token value from `KIOSK_PLUGIN_TOKEN`. `Server.Handle`
adds the response token automatically.

### Unknown operation

Declare the exact operation in `manifest.api.routes` and register the same
operation with `server.Handle`. The browser URL is
`/plugins/<name>/proxy/<op>`. If the operation is `api/info`, the URL includes
`/proxy/api/info`.

### Method not allowed

Use the same method in the manifest and `Server.Handle`. If omitted, the SDK
and manifest validation default the route to `POST`.

### Static file not found

Declare a mapping such as `"assets": "public/assets"` in `files`, then request
`/plugins/<name>/proxy/static/assets/<file>`. The host only serves mapped
directories.

### Settings are missing

Declare `settings` with valid `key`, `label`, and `type` values. Use
`KIOSK_PLUGIN_NAME` so `sdk.Open()` opens the same database as Kiosk Manager.

### A v1 plugin will not install

Add a valid semver `version`, numeric `port`, `api.routes`, and v2 startup code.
See the [migration guide](../12-migration-v1-to-v2/README.md).

### A display app does not start

Check that:

- `apps[].path` is relative and present in the archive;
- the file is executable by the desktop user;
- `apps[].screen` is valid;
- the generated unit name is used for `systemctl`; and
- the unit log shows the expected `DISPLAY`, `SCREEN`, and `ROTATION` values.
