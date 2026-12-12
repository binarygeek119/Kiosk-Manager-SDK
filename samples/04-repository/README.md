# Sample 04: v2 plugin repository and release

Distribution uses two manifests:

1. the v2 plugin `manifest.json`, included in the archive; and
2. the repository catalog `manifest.json`, which points Kiosk Manager to a
   release asset.

## Plugin archive

```text
status-panel-v2.0.0.tar.gz
├── manifest.json
├── plugin-binary
├── sdk/
│   ├── db.go
│   ├── handshake.go
│   ├── http.go
│   └── plugin.go
└── ui/
    └── index.html
```

Build and package from the plugin project:

```bash
go build -o plugin-binary .
rm -rf package
mkdir -p package
cp manifest.json plugin-binary package/
cp -R sdk ui package/
tar -czf status-panel-v2.0.0.tar.gz -C package .
```

Upload the archive to a GitHub release as `plugin.tar.gz`.

## Repository `manifest.json`

```json
{
  "name": "Example Plugin Repository",
  "description": "Plugins maintained by Example Author.",
  "plugins": [
    {
      "name": "status-panel",
      "version": "2.0.0",
      "description": "A Kiosk Manager v2 status panel.",
      "author": "Example Author",
      "downloadUrl": "https://github.com/example/status-panel/releases/download/status-panel-v2.0.0/plugin.tar.gz",
      "repositoryUrl": "https://github.com/example/status-panel"
    }
  ]
}
```

Add the raw catalog URL to Kiosk Manager's Plugin Store:

```text
https://raw.githubusercontent.com/example/status-panel/main/manifest.json
```

When releasing a new version, update the plugin manifest, archive, and
repository catalog together. Test handshake, declared routes, settings,
events, static files, update, and reinstall behavior.
