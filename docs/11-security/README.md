# Security

Plugin packages are trusted executable code. Kiosk Manager runs as root on the
target host, and child plugins inherit that operating-system privilege.

## Token boundary

Kiosk Manager generates a random per-process token and passes it through
`KIOSK_PLUGIN_TOKEN`. The SDK checks it for `/__meta`, API operations, and
events. Do not log or expose the token to the browser.

The browser is authenticated by Kiosk Manager before reaching host proxy
routes. The plugin should still validate its token because local callers may
reach the plugin port directly.

## Current listener behavior

The current `sdk.Handshake` implementation listens on `:<port>`, which binds
all interfaces. The host talks to `127.0.0.1`, but the plugin port may also be
reachable from the network. Until the SDK changes its bind address, protect
plugin ports with the host firewall or use a pinned local SDK modification that
binds to `127.0.0.1`.

## Capabilities are not a sandbox

`caps` is validated against the host allowlist (`sys.exec`, `sys.file`,
`docker`, and `net.out` by default). The current SDK does not expose a generic
capability API or sandbox the process. Treat every capability and plugin
archive as trusted.

## Plugin rules

- Validate all request bodies and query parameters.
- Avoid shell commands; use fixed arguments and allowlists if required.
- Keep credentials in the config directory with restrictive permissions.
- Never return secrets to the UI.
- Escape external data before rendering it.
- Treat `apps` as desktop-user systemd services with access to the display and
  declared environment values.
- Use HTTPS for release URLs.
- Make migrations and updates recoverable.
