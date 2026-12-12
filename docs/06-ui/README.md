# Plugin UI, settings, and static files

## UI page

The host serves the file in `manifest.ui.page` at:

```text
/plugins/<plugin-name>
```

`/plugins/<plugin-name>/ui` is an alias. Unlike v1, the field is `page`, not
`entry`.

```json
{
  "ui": {
    "page": "ui/index.html",
    "sidebar": true
  }
}
```

## Calling the API

API requests use the operation name directly and return the v2 envelope:

```html
<script>
  async function loadInfo() {
    const response = await fetch(
      "/plugins/example-plugin/proxy/api/info",
      { credentials: "same-origin" }
    );
    const payload = await response.json();
    if (!response.ok || !payload.ok) {
      throw new Error(payload.error?.msg || "Plugin request failed");
    }
    document.querySelector("#result").textContent =
      JSON.stringify(payload.result, null, 2);
  }
</script>
<button onclick="loadInfo()">Refresh</button>
<pre id="result">Loading…</pre>
```

Do not use the old `/api/plugins/...` path. `/proxy/api/...` is valid when the
manifest declares operations such as `api/info`.

## Static files

Declare package directories with `manifest.files`:

```json
{
  "files": {
    "assets": "public/assets"
  }
}
```

If the archive contains `public/assets/app.js`, the browser URL is:

```text
/plugins/example-plugin/proxy/static/assets/app.js
```

The host normalizes the mapped path and rejects traversal outside the declared
directory. This is the v2 replacement for assuming every `ui/` asset is
directly available.

## Host-managed settings

Declare settings in the manifest:

```json
{
  "settings": [
    {
      "key": "refresh_seconds",
      "type": "int",
      "label": "Refresh seconds",
      "default": 60,
      "required": true
    }
  ]
}
```

Kiosk Manager renders the settings page at:

```text
/plugins/example-plugin/settings
```

The settings API is:

```text
GET  /plugins/example-plugin/proxy/settings
POST /plugins/example-plugin/proxy/settings
```

The page uses form encoding by default; JSON is also supported for POST.

## WebSocket events

The browser can subscribe to:

```javascript
const events = new WebSocket(
  `${location.origin.replace("http", "ws")}` +
  "/plugins/example-plugin/proxy/events"
);

events.onmessage = ({ data }) => {
  const message = JSON.parse(data);
  if (message.type === "event") {
    console.log(message.name, message.payload);
  }
};
```

The host bridges this connection to the plugin's `/events` endpoint and adds
the plugin token on the server side.
