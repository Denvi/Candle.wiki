Candle is extensible with plugins: folders of configuration, JavaScript, and resources loaded at startup from the **candleplugins** directory of the installation folder.

## Bundled plugins

| Plugin | Adds |
|--------|------|
| `camera` | Camera window — live image with reticle for visual workpiece alignment |
| `coordinatesystem` | Coordinate system panel (G54–G57 select, zero axes; offsets persist in the controller) |
| `emergencybutton` | Emergency stop button panel |
| `usercommands` | User commands panel (configurable G-code / script buttons) |

## Plugin layout

```
candleplugins/
└── myplugin/
    ├── config.ini      # metadata
    ├── script.js       # implementation
    └── resources...    # optional: .ui (Qt Designer), images, translation_xx.qm
```

`config.ini` requires two keys in the `[General]` group:

```ini
[General]
title="My plugin"
name="MyPlugin"
```

## Plugin lifecycle

When Candle loads a plugin it calls, in order, whichever of these global functions the script defines:

| Function | Returns | Purpose |
|----------|---------|---------|
| `init()` | – | Initialization |
| `createPanelWidget()` | `QWidget` | Panel for the Device / Modification / User windows |
| `createWindowWidget()` | `QWidget` | Standalone window in the main area |
| `createSettingsWidget()` | `QWidget` | Extra group in the Settings dialog |

Inside the script the same global objects are available as in ordinary scripts (`app`, `app.device`, `app.program`, `app.sender`, `app.settings`, `app.storage`, `script`) — see [Scripting](Scripting#available-objects) — plus the extra widget classes and Qt bindings.

## Translating a plugin

UI strings are translated with compiled Qt language files named `translation_xx.qm` (`xx` = ISO language code) placed next to `config.ini`. Build them from `.ts` sources with Qt Linguist or `lrelease`.

## Studying the bundled sources

The sources of the four bundled plugins live in [`src/candleplugins/`](https://github.com/Denvi/Candle/tree/master/src/candleplugins) — the smallest complete examples of `config.ini` + `script.js` you can copy.