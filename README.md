# Kiosk Manager Plugin SDK

Documentation and copy/paste samples for developers building plugins for
[Kiosk Manager](https://github.com/binarygeek119/Kiosk-Manager).

This repository is documentation-only. It contains SDK information, contract
references, migration notes, and samples in Markdown. It does not contain a
plugin runtime, compiled binaries, or a second implementation of Kiosk Manager.

> **Contract status:** this documentation follows Kiosk Manager `main` at
> commit `098084425005c8d486088c84ecdf49dff1f2bccb` (Plugin SDK v2).

The v2 SDK source currently lives in
[`kiosk-manager-go/sdk/`](https://github.com/binarygeek119/Kiosk-Manager/tree/main/kiosk-manager-go/sdk)
and is not published as a standalone Go module.

## Start here

- [Documentation index](docs/README.md)
- [Quick start](docs/02-quickstart/README.md)
- [Manifest reference](docs/03-manifest/README.md)
- [Runtime and handshake](docs/04-runtime/README.md)
- [HTTP API and routes](docs/05-http-api/README.md)
- [Plugin UI, settings, and static files](docs/06-ui/README.md)
- [Display apps and systemd units](docs/13-display-apps/README.md)
- [v1 to v2 migration](docs/12-migration-v1-to-v2/README.md)

## Samples

- [Minimal v2 process plugin](samples/01-minimal-process/README.md)
- [UI and declared API route](samples/02-ui-api/README.md)
- [SDK settings and SQLite](samples/03-sqlite/README.md)
- [Plugin repository and releases](samples/04-repository/README.md)
- [Display app](samples/05-display-app/README.md)

## What a v2 plugin is

A plugin is an installable `tar.gz` package with a root `manifest.json` and an
executable entry point. Kiosk Manager validates the typed manifest, starts the
plugin with a per-process token, verifies `/__meta`, and proxies only the API
operations declared in `manifest.api.routes`. A manifest may also declare
display apps that Kiosk Manager runs as systemd services.

```text
browser
  ├─ /plugins/<name>                    -> manifest.ui.page
  ├─ /plugins/<name>/manifest          -> authenticated manifest JSON
  ├─ /plugins/<name>/proxy/<operation> -> plugin process /<operation> (exact op)
  ├─ /plugins/<name>/proxy/events      -> WebSocket event bridge
  └─ /plugins/<name>/proxy/static/...   -> manifest.files mapping
```

API responses use the v2 envelope:

```json
{"ok": true, "result": {"example": "value"}}
```
