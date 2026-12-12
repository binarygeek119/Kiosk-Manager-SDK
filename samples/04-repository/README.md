# Sample 04: plugin repository and release

This sample shows the two manifests involved in distribution:

1. the plugin's own `manifest.json`, included in the archive; and
2. the repository's `manifest.json`, which points Kiosk Manager to a release.

## Plugin archive

```text
status-panel-v1.0.0.tar.gz
├── manifest.json
├── status-panel
└── ui/
    └── index.html
```

Build and package it from the package root:

```bash
go build -o status-panel .
rm -rf package
mkdir -p package/ui
cp manifest.json status-panel package/
cp ui/index.html package/ui/
tar -czf status-panel-v1.0.0.tar.gz -C package .
```

Upload the archive to a GitHub release named `status-panel-v1.0.0` as
`plugin.tar.gz`.

## Repository `manifest.json`

```json
{
  "name": "Example Plugin Repository",
  "description": "Plugins maintained by Example Author.",
  "plugins": [
    {
      "name": "status-panel",
      "version": "1.0.0",
      "description": "A small status panel.",
      "author": "Example Author",
      "downloadUrl": "https://github.com/example/status-panel/releases/download/status-panel-v1.0.0/plugin.tar.gz",
      "repositoryUrl": "https://github.com/example/status-panel"
    }
  ]
}
```

Add the raw manifest URL in Kiosk Manager's Plugin Store. For a GitHub
repository, the conventional URL is:

```text
https://raw.githubusercontent.com/example/status-panel/main/manifest.json
```

When publishing a new version, update the plugin version, release archive, and
repository manifest together. Test the upgrade with an existing persistent
database before announcing the release.
