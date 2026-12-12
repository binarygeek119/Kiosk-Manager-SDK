# Security

Kiosk Manager currently runs as root on the kiosk host, and plugin processes
inherit that operating-system privilege. A plugin package is executable code,
not a sandboxed extension.

## Rules for plugin makers

- Install only packages you trust.
- Bind the plugin server to `127.0.0.1`.
- Do not expose an unauthenticated public listener.
- Validate all API input and cap request sizes.
- Avoid shell commands; when unavoidable, use fixed arguments and strict
  allow-lists.
- Keep credentials in the persistent config directory with restrictive file
  permissions.
- Never return secrets to the browser UI.
- Escape or safely render values returned by external services.
- Treat downloads, media metadata, and network responses as untrusted.
- Declare `permissions` honestly, while remembering that the current host does
  not enforce them.

## Authentication boundary

The Kiosk Manager web application authenticates the host routes before proxying
them. The plugin process itself should still listen only on localhost because
the current host does not provide a plugin-level authentication API.

## Updates

Plugin updates replace executable code and can run migration logic. Verify
release archives and use HTTPS release URLs. Keep database migrations
backward-compatible and make destructive changes explicit.
