# Kiosk Manager Plugin SDK Documentation

Use the guides in order when creating a plugin. Each guide describes the
current Kiosk Manager host contract, not a generic plugin framework.

## Guides

1. [Overview and architecture](01-overview/README.md)
2. [Quick start](02-quickstart/README.md)
3. [Manifest reference](03-manifest/README.md)
4. [Runtime and lifecycle](04-runtime/README.md)
5. [HTTP API reference](05-http-api/README.md)
6. [Plugin UI](06-ui/README.md)
7. [Persistent storage](07-storage/README.md)
8. [Packaging and installation](08-packaging/README.md)
9. [Publishing a repository](09-publishing/README.md)
10. [Compatibility and troubleshooting](10-compatibility/README.md)
11. [Security](11-security/README.md)

## Important current-host notes

- A process plugin must set `"runtime": "process"` in its manifest.
- The host currently starts plugins as separate processes; there is no
  published standalone SDK module.
- The host UI route is `/plugins/<name>`.
- Proxied plugin API requests use
  `/plugins/<name>/proxy/<plugin-path>`.
- The host currently runs plugins with the same operating-system privileges as
  Kiosk Manager. Treat plugin packages as trusted code.
- Manifest `permissions` are descriptive metadata in the current host; they
  are not a sandbox or an enforcement mechanism.

Return to the [repository README](../README.md).
