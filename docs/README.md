# Kiosk Manager Plugin SDK Documentation

These guides describe the current Kiosk Manager Plugin SDK v2 contract.

Source-of-truth host commit: `098084425005c8d486088c84ecdf49dff1f2bccb`.

## Guides

1. [Overview and architecture](01-overview/README.md)
2. [Quick start](02-quickstart/README.md)
3. [Manifest reference](03-manifest/README.md)
4. [Runtime and handshake](04-runtime/README.md)
5. [HTTP API and routes](05-http-api/README.md)
6. [Plugin UI, settings, and static files](06-ui/README.md)
7. [Persistent storage](07-storage/README.md)
8. [Packaging and installation](08-packaging/README.md)
9. [Publishing a repository](09-publishing/README.md)
10. [Compatibility and troubleshooting](10-compatibility/README.md)
11. [Security](11-security/README.md)
12. [v1 to v2 migration](12-migration-v1-to-v2/README.md)
13. [Display apps and systemd units](13-display-apps/README.md)

## v2 at a glance

- `manifest.json` is decoded into a typed `sdk.Manifest`.
- `name`, semver `version`, and a valid `port` are required.
- API operations are declared in `api.routes` and exposed at the exact `op`
  path. No prefix is added automatically; current examples use `api/info`.
- `sdk.Handshake` starts the authenticated plugin server.
- `sdk.Server.Handle` registers GET, POST, PUT, or DELETE operations.
- Responses use `{ "ok": true, "result": ... }` or an error envelope.
- `events`, `settings`, `caps`, `req_km`, `cmds`, `files`, and `apps` are part
  of the manifest contract.
- The host injects `KIOSK_PLUGIN_TOKEN` and verifies the plugin's handshake.

The [migration guide](12-migration-v1-to-v2/README.md) is the best starting
point for an existing plugin.

Return to the [repository README](../README.md).
