# Quick start

This creates a small v2 process plugin with one declared `GET` operation.

## 1. Create the package tree

```text
hello-plugin/
├── go.mod
├── main.go
├── manifest.json
├── plugin-binary          # executable produced by go build
├── sdk/
│   ├── db.go
│   ├── handshake.go
│   ├── http.go
│   └── plugin.go
└── ui/
    └── index.html
```

The current host expects `manifest.json` at the archive root. The recommended
binary name is `plugin-binary`; it can also be set with `cmds.entry`.

## 2. Add a v2 manifest

```json
{
  "name": "hello-plugin",
  "version": "0.1.0",
  "author": "Example Author",
  "description": "A small Kiosk Manager v2 example.",
  "port": 9891,
  "ui": {
    "page": "ui/index.html",
    "sidebar": true
  },
  "api": {
    "routes": [
      {
        "op": "api/info",
        "method": "GET",
        "desc": "Return plugin information",
        "result": {"type": "object"}
      }
    ]
  },
  "cmds": {
    "entry": "plugin-binary"
  }
}
```

Unlike the v1 contract, this manifest does not use `runtime`, `ui.route`, or
`api.basePath`. The operation path is whatever is declared in `api.routes`; in
this example it is `api/info`.

## 3. Implement the server

Copy the four current SDK files into `sdk/` and use
`Handshake(manifest, port, token)` plus `Server.Handle`. The complete
[minimal sample](../../samples/01-minimal-process/README.md) includes a
working program.

The process should:

1. read `manifest.json` from `KIOSK_PLUGIN_ROOT`;
2. read `KIOSK_PLUGIN_TOKEN`;
3. start `sdk.Handshake` on the manifest port; and
4. register every operation declared in `api.routes`.

## 4. Build and test locally

```bash
go build -o plugin-binary .
mkdir -p /tmp/hello-plugin-config
KIOSK_PLUGIN_ROOT="$PWD" \
KIOSK_PLUGIN_NAME=hello-plugin \
KIOSK_PLUGIN_TOKEN=dev-token \
KIOSK_PLUGIN_CONFIG=/tmp/hello-plugin-config \
KM_PLUGIN_PORT=9891 \
./plugin-binary
```

In another terminal:

```bash
curl -H 'kiosk-token: dev-token' \
  http://127.0.0.1:9891/__meta

curl -H 'kiosk-token: dev-token' \
  http://127.0.0.1:9891/api/info
```

The host URL is:

```text
http://<kiosk-manager-host>:8780/plugins/hello-plugin/proxy/api/info
```

## 5. Package the plugin

```bash
mkdir -p package
cp manifest.json plugin-binary package/
cp -R ui sdk package/
tar -czf hello-plugin-v0.1.0.tar.gz -C package .
tar -tzf hello-plugin-v0.1.0.tar.gz
```

See [packaging](../08-packaging/README.md) and
[publishing](../09-publishing/README.md) before releasing it.
