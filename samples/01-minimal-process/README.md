# Sample 01: minimal process plugin

This sample implements one API operation and can be packaged as a compiled Go
binary.

## Files

```text
hello-plugin/
├── go.mod
├── main.go
├── manifest.json
├── sdk/
│   └── plugin.go       # pinned copy of the current Kiosk Manager SDK source
└── ui/
    └── index.html
```

The current Kiosk Manager repository does not publish `sdk` as a standalone Go
module. Copy the SDK source into the sample and pin the source commit in your
project notes.

## `go.mod`

```go
module hello-plugin

go 1.23
```

## `manifest.json`

```json
{
  "name": "hello-plugin",
  "version": "0.1.0",
  "description": "A minimal Kiosk Manager process plugin.",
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

## `main.go`

```go
package main

import (
    "errors"
    "log"
    "net/http"
    "os"
    "strconv"
    "strings"

    "hello-plugin/sdk"
)

type helloPlugin struct{}

func (p *helloPlugin) OnLoad(ctx sdk.Context) error {
    return nil
}

func (p *helloPlugin) OnUnload() error {
    return nil
}

func (p *helloPlugin) Info() sdk.Info {
    return sdk.Info{Status: "running"}
}

func (p *helloPlugin) API(op string, req sdk.Request) (any, error) {
    switch op {
    case "info":
        return map[string]any{
            "name":   "hello-plugin",
            "status": p.Info().Status,
        }, nil
    default:
        return nil, errors.New("unknown operation: " + op)
    }
}

func main() {
    configDir := sdk.ConfigDirectory()
    ctx := sdk.Context{
        Name:            "hello-plugin",
        DataDirectory:   configDir,
        ConfigDirectory: configDir,
    }

    plugin := &helloPlugin{}
    if err := plugin.OnLoad(ctx); err != nil {
        log.Fatal(err)
    }

    handler := normalizeProxy(sdk.ServeHTTP(plugin, ctx))
    address := "127.0.0.1:" + port()
    log.Printf("hello-plugin listening on %s", address)
    log.Fatal(http.ListenAndServe(address, handler))
}

func port() string {
    if value := os.Getenv("PORT"); value != "" {
        if _, err := strconv.Atoi(value); err == nil {
            return value
        }
    }
    return "9891"
}

func normalizeProxy(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        if i := strings.Index(r.URL.Path, "/api/"); i >= 0 {
            forwarded := r.Clone(r.Context())
            forwarded.URL.Path = r.URL.Path[i:]
            next.ServeHTTP(w, forwarded)
            return
        }
        next.ServeHTTP(w, r)
    })
}
```

## Run it

```bash
go build -o hello-plugin .
PORT=9891 KIOSK_PLUGIN_CONFIG=/tmp/hello-plugin-config ./hello-plugin
curl http://127.0.0.1:9891/api/info
```

Through Kiosk Manager, call:

```text
/plugins/hello-plugin/proxy/api/info
```
