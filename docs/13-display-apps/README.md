# Display apps and systemd units

The current SDK supports packaged applications that Kiosk Manager launches as
systemd services. This is useful for native display windows, media players,
and other plugin-owned applications that need a physical screen.

## Manifest

```json
{
  "name": "poster-plugin",
  "version": "1.0.0",
  "port": 9894,
  "apps": [
    {
      "name": "poster-display",
      "screen": 1,
      "path": "display-app",
      "env": {
        "MODE": "kiosk"
      },
      "wantedby": "graphical.target"
    }
  ]
}
```

## App fields

| Field | Required | Behavior |
| --- | --- | --- |
| `name` | Yes | Logical app name; used to derive the systemd unit name. |
| `screen` | No (defaults to `0`) | Screen value passed to the app as `SCREEN`; must not be negative. |
| `path` | Yes | Relative executable path inside the installed plugin directory. |
| `env` | No | Additional systemd environment variables. |
| `wantedby` | No | systemd install target; defaults to `graphical.target`. |
| `unit` | No | Legacy/compatibility field; the host derives the unit name. |

Paths must be relative and cannot contain traversal outside the plugin root.
The referenced file must be present in the archive when app units are
installed.

## Generated unit

For plugin `poster-plugin`, app `poster-display`, and screen `1`, the host
derives:

```text
poster-plugin-poster-display-screen1.service
```

The service is configured with:

```text
User=<detected desktop user>
WorkingDirectory=/var/lib/kiosk-manager/plugins/poster-plugin
Environment=SCREEN=1
Environment=ROTATION=<configured screen rotation>
Environment=DB_META=/var/lib/kiosk-manager/plugins/config/metadata.db
Environment=DB_STAGE=/var/lib/kiosk-manager/plugins/config/ScreenStage.db
Environment=DISPLAY=:0
ExecStart=<plugin root>/<app path>
Restart=always
RestartSec=3
```

`KIOSK_DESKTOP_USER` overrides desktop-user detection. `DISPLAY` can be
overridden by the host environment, and values from `env` are appended to the
unit.

## Lifecycle

- Installing a plugin creates app units, reloads systemd, enables them, and
  restarts them.
- Starting a plugin installs/restarts its app units.
- Screen layout changes restart apps assigned to the changed screen.
- The Plugins page shows each app's unit, screen, rotation, and state.
- App actions support `start`, `stop`, and `restart`.
- Uninstall stops, disables, removes, and reloads the app units.

The host action form posts to `/plugins/app-action` with the generated `unit`
and an `action` of `start`, `stop`, or `restart`.

App processes are separate from the plugin HTTP process. They do not receive
the plugin HTTP token automatically; use a secure local protocol or carefully
scoped environment configuration when they need to communicate.

## Packaging checklist

- [ ] Include each `apps[].path` file in the archive.
- [ ] Make each executable runnable by the detected desktop user.
- [ ] Use relative paths only.
- [ ] Use a unique `name` for every app in the plugin.
- [ ] Test screen rotation and layout changes.
- [ ] Test unit cleanup on plugin uninstall.
