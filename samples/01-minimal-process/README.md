# Sample 01: minimal v2 process plugin

This sample implements one declared `GET` operation with the current SDK
handshake and token contract.

## Files

```text
hello-plugin/
├── go.mod
├── main.go
├── manifest.json
├── plugin-binary
├── sdk/
│   ├── db.go
│   ├── handshake.go
│   ├── http.go
│   └── plugin.go
└── ui/
    └── index.html
```

The current Kiosk Manager repository does not publish the SDK as a standalone
Go module. Copy the four SDK files into the plugin and pin the host commit.

## `go.mod`

```go
module hello-plugin

go 1.23

require (
    github.com/gorilla/websocket v1.5.3
    modernc.org/sqlite v1.34.1
)
```

## `manifest.json`

```json
{
  "name": "hello-plugin",
  "version": "0.1.0",
  "author": "Example Author",
  "description": "A minimal Kiosk Manager v2 process plugin.",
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

## `main.go`

```go
package main

import (
    "encoding/json"
    "log"
    "net/http"
    "os"
    "path/filepath"
    "strconv"

    "hello-plugin/sdk"
)

func loadManifest() *sdk.Manifest {
    root := os.Getenv("KIOSK_PLUGIN_ROOT")
    if root == "" {
        root = "."
    }
    data, err := os.ReadFile(filepath.Join(root, "manifest.json"))
    if err != nil {
        log.Fatal(err)
    }
    manifest := &sdk.Manifest{}
    if err := json.Unmarshal(data, manifest); err != nil {
        log.Fatal(err)
    }
    return manifest
}

func main() {
    manifest := loadManifest()
    port := manifest.Port
    if value := os.Getenv("KM_PLUGIN_PORT"); value != "" {
        port, _ = strconv.Atoi(value)
    }

    server := sdk.Handshake(
        manifest,
        port,
        os.Getenv("KIOSK_PLUGIN_TOKEN"),
    )
    server.Handle("api/info", http.MethodGet,
        func(_ *http.Request, _ any) (any, error) {
            return map[string]any{
                "name":   manifest.Name,
                "status": "running",
            }, nil
        },
    )

    select {}
}
```

## Run it locally

```bash
go build -o plugin-binary .
KIOSK_PLUGIN_ROOT="$PWD" \
KIOSK_PLUGIN_NAME=hello-plugin \
KIOSK_PLUGIN_TOKEN=dev-token \
KIOSK_PLUGIN_CONFIG=/tmp/hello-plugin-config \
KM_PLUGIN_PORT=9891 \
./plugin-binary
```

Check the handshake and operation:

```bash
curl -H 'kiosk-token: dev-token' \
  http://127.0.0.1:9891/__meta

curl -H 'kiosk-token: dev-token' \
  http://127.0.0.1:9891/info
```

Through Kiosk Manager, call:

```text
/plugins/hello-plugin/proxy/api/info
```
