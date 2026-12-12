# Sample 05: packaged display app

This sample declares a native display application in addition to the plugin
process. Kiosk Manager manages the app with systemd.

## Package tree

```text
poster-plugin/
├── manifest.json
├── plugin-binary
└── display-app
```

## `manifest.json`

```json
{
  "name": "poster-plugin",
  "version": "1.0.0",
  "port": 9894,
  "api": {
    "routes": [
      {"op": "api/status", "method": "GET"}
    ]
  },
  "apps": [
    {
      "name": "poster-display",
      "screen": 1,
      "path": "display-app",
      "env": {
        "POSTER_MODE": "movies"
      }
    }
  ],
  "cmds": {
    "entry": "plugin-binary"
  }
}
```

Do not add `unit` unless a legacy consumer needs it. The current host derives
the unit as:

```text
poster-plugin-poster-display-screen1.service
```

## Display app environment

The app receives host-generated values including `SCREEN`, `ROTATION`,
`DISPLAY`, `DB_META`, and `DB_STAGE`, plus `POSTER_MODE=movies` from the
manifest. It runs from the installed plugin directory as the desktop user.

## Release test

```bash
tar -czf poster-plugin-v1.0.0.tar.gz \
  manifest.json plugin-binary display-app
```

After installation, verify:

```bash
systemctl status poster-plugin-poster-display-screen1.service
journalctl -u poster-plugin-poster-display-screen1.service -f
```

Use the Kiosk Manager Plugins page to start, stop, or restart the app. Moving
the configured screen should regenerate its rotation environment and restart
the service.
