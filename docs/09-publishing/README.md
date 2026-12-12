# Publishing a plugin repository

Kiosk Manager can load a repository manifest from a raw JSON URL, a GitHub
repository URL, or a directory URL that contains `manifest.json`.

## Repository manifest

Create `manifest.json` at the repository root:

```json
{
  "name": "Example Kiosk Manager Plugins",
  "description": "Plugins maintained by Example Author.",
  "plugins": [
    {
      "name": "example-plugin",
      "version": "1.0.0",
      "description": "Example plugin with a UI and API.",
      "author": "Example Author",
      "downloadUrl": "https://github.com/example/example-plugins/releases/download/example-plugin-v1.0.0/plugin.tar.gz",
      "repositoryUrl": "https://github.com/example/example-plugins"
    }
  ]
}
```

The store uses `name`, `version`, `description`, `author`, and `downloadUrl`.
`repositoryUrl` is useful metadata and is stored with the installed plugin.

## Repository URL resolution

When a repository is added in Kiosk Manager:

- a URL ending in `.json` is fetched as-is;
- a GitHub repository URL is converted to
  `https://raw.githubusercontent.com/<owner>/<repo>/main/manifest.json`; and
- another URL gets `/manifest.json` appended.

For predictable behavior, publish a raw URL ending in `manifest.json` or keep
the repository manifest on the `main` branch.

## Release workflow

For each plugin version:

1. build the executable for the supported host architecture;
2. create an archive with root `manifest.json`;
3. upload it to a stable release URL;
4. update the repository `manifest.json`; and
5. test install, enable, UI, API, update, and uninstall behavior.

The official plugin repository uses release URLs shaped like:

```text
https://github.com/binarygeek119/Kiosk-Manager-Plugins/releases/download/<name>-v<version>/plugin.tar.gz
```

## Versioning

Use semantic versions (`MAJOR.MINOR.PATCH`). Kiosk Manager compares up to the
first three numeric components and treats a differing non-semver value as an
update. Increment the version whenever the archive or plugin contract changes.

See the [repository sample](../../samples/04-repository/README.md).
