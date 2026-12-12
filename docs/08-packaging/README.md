# Packaging and installation

Kiosk Manager installs a gzip-compressed tar archive. The archive must contain
the plugin manifest at its root.

## Recommended package layout

```text
example-plugin.tar.gz
└── package root
    ├── manifest.json
    ├── example-plugin       # executable, mode 0755
    └── ui/
        └── index.html
```

Do not create an archive whose contents begin with
`example-plugin/manifest.json`; that adds an extra directory level and will
fail manifest loading.

## Build and archive

```bash
go build -o example-plugin .

rm -rf package
mkdir -p package/ui
cp manifest.json example-plugin package/
cp ui/index.html package/ui/
chmod 0755 package/example-plugin

tar -czf example-plugin-v1.0.0.tar.gz -C package .
tar -tzvf example-plugin-v1.0.0.tar.gz
```

The package installer:

1. downloads the archive;
2. extracts it into a staging directory;
3. reads root `manifest.json`;
4. verifies `manifest.name` matches the requested store name;
5. requires a `version` field;
6. optionally runs `npm install --omit=dev` when `package.json` exists; and
7. replaces the installed code while preserving the shared config root.

## Executable and Node entry points

For a compiled plugin, `entry` should point to an executable file. The host
attempts to run it directly and falls back to `node <entry>` if direct
execution fails. A Go binary is the simplest portable process entry point for
the current Linux host.

## Manual installation

For development only, extract the package into:

```text
/var/lib/kiosk-manager/plugins/<plugin-name>/
```

The plugin still needs to be registered in Kiosk Manager's database before it
appears as an enabled installed plugin. Prefer the Plugin Store or a repository
manifest for normal distribution.

## Checklist before release

- [ ] `manifest.json` is at archive root.
- [ ] `name` contains only supported characters.
- [ ] `name` and archive/store identity match.
- [ ] `version` was incremented.
- [ ] `runtime` is `process`.
- [ ] `entry` exists and is executable when it is a binary.
- [ ] `port` is unique in the target installation.
- [ ] UI calls `/plugins/<name>/proxy/api/...`.
- [ ] persistent files use the config directory.
- [ ] the archive does not contain secrets.
