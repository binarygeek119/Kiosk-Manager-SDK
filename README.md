# Kiosk Manager Plugin SDK

Documentation and copy/paste samples for developers building plugins for
[Kiosk Manager](https://github.com/binarygeek119/Kiosk-Manager).

This repository is intentionally documentation-only. It contains SDK
information and examples in Markdown; it does not contain a plugin runtime,
compiled binaries, or a second implementation of Kiosk Manager.

> **Contract status:** the documentation follows the current `main` branch of
> Kiosk Manager. The host SDK source currently lives at
> [`kiosk-manager-go/sdk/plugin.go`](https://github.com/binarygeek119/Kiosk-Manager/blob/main/kiosk-manager-go/sdk/plugin.go)
> rather than in a published Go module.

## Start here

- [Documentation index](docs/README.md)
- [Quick start](docs/02-quickstart/README.md)
- [Manifest reference](docs/03-manifest/README.md)
- [Runtime and lifecycle](docs/04-runtime/README.md)
- [HTTP API reference](docs/05-http-api/README.md)
- [Packaging and installation](docs/08-packaging/README.md)

## Samples

- [Minimal process plugin](samples/01-minimal-process/README.md)
- [UI and API plugin](samples/02-ui-api/README.md)
- [SQLite persistence](samples/03-sqlite/README.md)
- [Plugin repository and releases](samples/04-repository/README.md)

## What a Kiosk Manager plugin is

A plugin is an installable `tar.gz` package with a root `manifest.json`. For a
process plugin, Kiosk Manager starts the declared entry point on a local port,
serves the plugin UI, and proxies plugin API requests through the authenticated
Kiosk Manager web application.

```text
browser
  ├─ /plugins/<name>                  -> UI entry file from the package
  └─ /plugins/<name>/proxy/api/<op>   -> plugin process /api/<op>
                                        127.0.0.1:<port>
```

## Repository map

| Path | Purpose |
| --- | --- |
| `docs/` | Organized SDK and host-contract documentation |
| `samples/` | Complete sample designs and source snippets, all in README files |
