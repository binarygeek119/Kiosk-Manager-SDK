# Quick start

This is the shortest path to a process plugin that can be installed by
Kiosk Manager.

## 1. Create the package tree

```text
hello-plugin/
├── manifest.json
├── hello-plugin          # executable produced by go build
└── ui/
    └── index.html
```

The archive must contain `manifest.json` at its root, not inside an extra
parent directory.

## 2. Add a manifest

Start with this minimum process-plugin manifest:

```json
{
  "name": "hello-plugin",
  "version": "0.1.0",
  "description": "A small Kiosk Manager example.",
  "author": "Example Author",
  "runtime": "process",
  "port": 9891,
  "entry": "hello-plugin",
  "ui": {
    "title": "Hello Plugin",
    "entry": "ui/index.html"
  }
}
```

`runtime: process` is required for the current host to start the plugin. See
the [manifest reference](../03-manifest/README.md) for all fields.

## 3. Implement the SDK interface

Copy or vendor the current `sdk/plugin.go` source from Kiosk Manager into the
plugin source tree, then implement `sdk.Plugin`. The
[minimal sample](../../samples/01-minimal-process/README.md) includes a
complete bootstrap pattern.

The current host does not publish the SDK as a separate Go module. Pin the
Kiosk Manager commit from which the SDK source was copied and update it when
the host contract changes.

## 4. Build and test locally

```bash
go build -o hello-plugin .
mkdir -p /tmp/hello-plugin-config
PORT=9891 \
KIOSK_PLUGIN_CONFIG=/tmp/hello-plugin-config \
./hello-plugin
```

In another terminal:

```bash
curl http://127.0.0.1:9891/api/info
```

When testing through an installed Kiosk Manager, the browser URL is:

```text
http://<kiosk-manager-host>:8780/plugins/hello-plugin/proxy/api/info
```

The UI page is:

```text
http://<kiosk-manager-host>:8780/plugins/hello-plugin
```

## 5. Package the plugin

```bash
mkdir -p package
cp manifest.json hello-plugin package/
cp -R ui package/
tar -czf hello-plugin-v0.1.0.tar.gz -C package .
tar -tzf hello-plugin-v0.1.0.tar.gz
```

The archive can be uploaded to a release and referenced by a repository
manifest. See [packaging](../08-packaging/README.md) and
[publishing](../09-publishing/README.md).
