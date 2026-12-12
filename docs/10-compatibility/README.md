# Compatibility and troubleshooting

## Compatibility target

The current host and official examples use Go 1.23. The SDK source itself uses
the standard library, but a plugin may require additional dependencies. Build
for the Linux architecture used by the target Kiosk Manager machine.

There is currently no separately versioned SDK module. Record these values in a
plugin README or release notes:

- Kiosk Manager commit tested;
- plugin version;
- target OS and architecture;
- required environment variables; and
- database migration version.

## Test matrix

Before publishing, test:

1. fresh install;
2. Kiosk Manager restart with the plugin enabled;
3. UI load at `/plugins/<name>`;
4. API request at `/plugins/<name>/proxy/api/<operation>`;
5. stop, start, and restart;
6. update while data already exists; and
7. uninstall and reinstall.

## Common failures

### The plugin is installed but not running

Check that:

- `manifest.json` has `"runtime": "process"`;
- `entry` exists at the package root;
- the entry has execute permission when it is a binary;
- the process is listening on the manifest port; and
- the port is not already in use.

### The UI is blank or missing

Check that:

- `ui.entry` points to a file inside the archive;
- the entry path is relative and uses `/` separators;
- the archive has the expected root layout; and
- extra CSS/JavaScript is inline or served by a custom process route.

### The UI gets a 404 from the API

Use:

```text
/plugins/<name>/proxy/api/<operation>
```

Do not use the legacy-looking `/api/plugins/<name>/...` path. When using the
SDK helper, normalize the proxy prefix before calling `ServeHTTP`.

### Data disappears after an update

The code directory is replaceable. Move databases, settings, and caches to
`KIOSK_PLUGIN_CONFIG` and use `KIOSK_PLUGIN_ROOT` only for packaged assets.

### The plugin works locally but not in Kiosk Manager

Verify the host-provided `PORT`, bind to `127.0.0.1`, and remember that the
working directory is the persistent config directory, not the package root.

### The process has no graceful cleanup

The current host terminates child processes directly. Do not rely on
`OnUnload` being called by the host; make writes atomic and design recovery for
abrupt termination.
