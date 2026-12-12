# Plugin UI

The current host serves one manifest-selected UI entry file at:

```text
/plugins/<plugin-name>
```

For a manifest containing:

```json
{
  "name": "example-plugin",
  "ui": {
    "entry": "ui/index.html"
  }
}
```

Kiosk Manager serves `ui/index.html` from the installed plugin directory.
If `ui.entry` is omitted, the host uses `ui/index.html`.

## Calling the plugin API from the UI

Use the host proxy path so the request remains behind Kiosk Manager's
authentication:

```html
<script>
  async function loadInfo() {
    const response = await fetch(
      "/plugins/example-plugin/proxy/api/info",
      { credentials: "same-origin" }
    );

    if (!response.ok) {
      throw new Error(await response.text());
    }

    document.querySelector("#result").textContent =
      JSON.stringify(await response.json(), null, 2);
  }
</script>
<button onclick="loadInfo()">Refresh</button>
<pre id="result">Loading…</pre>
```

## Static asset limitation

The current host serves the selected entry file with `http.ServeFile`; it does
not register a general static-file handler for every file under `ui/`. For a
portable plugin UI:

1. inline small CSS and JavaScript in `index.html`;
2. serve extra assets through a custom plugin process handler; or
3. package a self-contained HTML document.

Do not assume `/plugins/<name>/app.js` is automatically available just because
`ui/app.js` is in the archive.

## UI design guidance

- Keep the page self-contained and responsive.
- Show API failures instead of silently displaying stale data.
- Never place secrets in HTML or browser JavaScript.
- Use unique IDs and prefixes if the page is later embedded in a host shell.
- Treat values returned by plugin APIs as untrusted display data.

See the [UI and API sample](../../samples/02-ui-api/README.md).
