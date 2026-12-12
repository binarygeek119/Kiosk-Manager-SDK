# Publishing a plugin repository

Kiosk Manager's repository catalog still uses a separate repository
`manifest.json`. The catalog points to a release archive; the archive contains
the v2 plugin manifest documented in [Manifest reference](../03-manifest/README.md).

## Repository manifest

```json
{
  "name": "Example Kiosk Manager Plugins",
  "description": "Plugins maintained by Example Author.",
  "plugins": [
    {
      "name": "example-plugin",
      "version": "1.0.0",
      "description": "A Kiosk Manager v2 plugin.",
      "author": "Example Author",
      "downloadUrl": "https://github.com/example/example-plugins/releases/download/example-plugin-v1.0.0/plugin.tar.gz",
      "repositoryUrl": "https://github.com/example/example-plugins"
    }
  ]
}
```

The catalog's `name`, `version`, `description`, `author`, and `downloadUrl` are
used by the Plugin Store. The downloaded archive is then validated using the
typed plugin manifest.

## Repository URL resolution

When a repository is added:

- a URL ending in `.json` is fetched as-is;
- a GitHub repository URL becomes the raw `main/manifest.json` URL; and
- another URL gets `/manifest.json` appended.

For predictable behavior, publish a raw URL ending in `manifest.json`.

## Release workflow

For each plugin version:

1. validate the v2 plugin manifest;
2. build the executable for the target Linux architecture;
3. create an archive with root `manifest.json`;
4. upload it to a stable release URL;
5. update the repository catalog version and URL; and
6. test handshake, API routes, UI, settings, events, update, and uninstall.

The official plugin repository uses release URLs shaped like:

```text
https://github.com/binarygeek119/Kiosk-Manager-Plugins/releases/download/<name>-v<version>/plugin.tar.gz
```

Use semantic versions in both manifests. The host compares up to the first
three numeric components when checking updates.
