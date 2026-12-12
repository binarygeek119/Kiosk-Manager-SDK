# Packaging and installation

Kiosk Manager installs a gzip-compressed tar archive. The archive must contain
the v2 `manifest.json` at its root.

## Recommended package layout

```text
example-plugin-v1.0.0.tar.gz
└── package root
    ├── manifest.json
    ├── plugin-binary
    ├── sdk/                    # if the SDK is vendored
    ├── ui/
    │   └── index.html
    ├── public/
    │   └── assets/
    └── display-app             # optional apps[].path executable
```

## Build and archive

```bash
go build -o plugin-binary .

rm -rf package
mkdir -p package
cp manifest.json plugin-binary package/
cp -R sdk ui public package/
chmod 0755 package/plugin-binary

tar -czf example-plugin-v1.0.0.tar.gz -C package .
tar -tzvf example-plugin-v1.0.0.tar.gz
```

The archive must not add an extra parent directory around `manifest.json`.

## Entry point behavior

The host:

1. uses `cmds.entry` when present;
2. otherwise looks for `plugin-binary`;
3. falls back to a binary named exactly like the plugin; and
4. makes a best-effort `node <entry>` fallback when direct execution fails.

Set `cmds.entry` explicitly when using a different executable or a Node entry
script. The v2 manifest does not use the old top-level `entry` field.

## Validation and installation

Before replacing the installed plugin, the host validates:

- root `manifest.json`;
- manifest name matching the requested store name;
- semver version;
- valid port;
- unique API operations and supported methods;
- capability allowlist;
- settings definitions; and
- minimum Kiosk Manager version.

If `package.json` exists, the host also makes a best-effort
`npm install --omit=dev` in the staging directory.

## SDK dependencies

The current SDK imports:

```text
github.com/gorilla/websocket
modernc.org/sqlite
```

Pin dependencies in the plugin's `go.mod`. Official examples use Go 1.23.

## Release checklist

- [ ] `manifest.json` is at archive root.
- [ ] `name` uses only supported characters.
- [ ] `version` is semver and was incremented.
- [ ] `port` is valid and does not conflict with another plugin.
- [ ] every `api.routes[].op` has a matching `Server.Handle` call.
- [ ] `cmds.entry` points to a packaged executable, if customized.
- [ ] static directories are declared in `files`.
- [ ] every `apps[].path` file is included and executable.
- [ ] settings are declared in `settings`.
- [ ] the plugin handles the injected token.
- [ ] no secrets are present in the archive.
