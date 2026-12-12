# Sample 02: UI and declared API route

This sample adds a self-contained UI, a declared API operation, a static file
mapping, host-managed settings, and an event channel.

## `manifest.json`

```json
{
  "name": "status-panel",
  "version": "2.0.0",
  "author": "Example Author",
  "description": "A Kiosk Manager v2 status panel.",
  "port": 9892,
  "ui": {
    "page": "ui/index.html",
    "sidebar": true
  },
  "api": {
    "routes": [
      {
        "op": "api/info",
        "method": "GET",
        "desc": "Return current status",
        "result": {"type": "object"}
      }
    ]
  },
  "events": [
    {"name": "info.updated", "desc": "Status changed"}
  ],
  "settings": [
    {
      "key": "refresh_seconds",
      "type": "int",
      "label": "Refresh seconds",
      "default": 60,
      "required": true
    }
  ],
  "files": {
    "assets": "public/assets"
  },
  "cmds": {
    "entry": "plugin-binary"
  }
}
```

## `ui/index.html`

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Status Panel</title>
</head>
<body>
  <h1>Status Panel</h1>
  <p id="state">Loading…</p>
  <pre id="details"></pre>

  <script>
    async function refresh() {
      const state = document.querySelector("#state");
      const details = document.querySelector("#details");
      try {
        const response = await fetch(
          "/plugins/status-panel/proxy/api/info",
          { credentials: "same-origin" }
        );
        const payload = await response.json();
        if (!response.ok || !payload.ok) {
          throw new Error(payload.error?.msg || "Request failed");
        }
        state.textContent = "Connected";
        details.textContent = JSON.stringify(payload.result, null, 2);
      } catch (error) {
        state.textContent = "Request failed";
        details.textContent = String(error);
      }
    }

    const events = new WebSocket(
      `${location.origin.replace("http", "ws")}` +
      "/plugins/status-panel/proxy/events"
    );
    events.onmessage = ({ data }) => {
      const message = JSON.parse(data);
      if (message.type === "event") refresh();
    };

    refresh();
  </script>
</body>
</html>
```

Additional browser assets are requested through the manifest mapping:

```text
/plugins/status-panel/proxy/static/assets/app.js
```

Settings are available at `/plugins/status-panel/settings`, and the host API
uses `/plugins/status-panel/proxy/settings`.
