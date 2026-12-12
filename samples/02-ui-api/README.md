# Sample 02: UI and API plugin

This sample adds a self-contained host-served UI to the minimal process
plugin. The page calls the API through Kiosk Manager's authenticated proxy.

## Manifest additions

```json
{
  "name": "status-panel",
  "version": "1.0.0",
  "description": "A small status panel.",
  "runtime": "process",
  "port": 9892,
  "entry": "status-panel",
  "ui": {
    "title": "Status Panel",
    "route": "/plugins/status-panel",
    "entry": "ui/index.html"
  },
  "api": {
    "basePath": "/api/plugins/status-panel"
  }
}
```

`ui.route` and `api.basePath` document the intended identity. The current host
uses `/plugins/status-panel` for the page and
`/plugins/status-panel/proxy/api/...` for proxied calls.

## `ui/index.html`

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Status Panel</title>
  <style>
    body { font: 16px system-ui, sans-serif; margin: 2rem; }
    pre { background: #20242b; color: #e8edf2; padding: 1rem; }
    .error { color: #b42318; }
  </style>
</head>
<body>
  <h1>Status Panel</h1>
  <p id="state">Loading…</p>
  <pre id="details"></pre>

  <script>
    const state = document.querySelector("#state");
    const details = document.querySelector("#details");

    async function refresh() {
      try {
        const response = await fetch(
          "/plugins/status-panel/proxy/api/info",
          { credentials: "same-origin" }
        );
        if (!response.ok) throw new Error(await response.text());
        const data = await response.json();
        state.textContent = "Connected";
        details.textContent = JSON.stringify(data, null, 2);
      } catch (error) {
        state.textContent = "Request failed";
        state.className = "error";
        details.textContent = String(error);
      }
    }

    refresh();
  </script>
</body>
</html>
```

Keep the page self-contained because the current host serves only the manifest
entry file directly. Add an API operation such as `info` in the Go process as
shown in [sample 01](../01-minimal-process/README.md).
