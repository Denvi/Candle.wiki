Candle embeds a JavaScript (ECMAScript / ECMA-262) engine with Qt class bindings. Scripts can drive the machine, show dialogs, and extend the UI.

Scripts run in three places:

- the **Script window** — write, run, debug, and save scripts ad hoc;
- **User commands** — a command code in the [User commands panel](Interface#user-commands) may be a JavaScript snippet;
- **Plugins** — each plugin is a `script.js` ([Plugins](Plugins)).

## A first script

Create a new script (**New** in the Script window) and enter:

```js
script.importExtension("qt.core");
script.importExtension("qt.widgets");

const x = QInputDialog.getDouble(app.window, "", "Move X", 1, 0.0, 100.0, 0, Qt.Dialog);

if (x) {
    app.device.sendCommand("G21 G91 G0 X" + x);
}
```

The first two lines load bindings for Qt globals and widgets. The script asks for a distance and then moves the tool by that amount along X (relative move).

## Running and debugging

Press **Start** to run. Press **Debug** to open the debugger — source view, breakpoints, step over/into — like any IDE. Once a script works, move it into a User command or a plugin.

![Script window](https://raw.githubusercontent.com/wiki/Denvi/Candle/images/script.png)

## Available objects

| Object | Contents |
|--------|----------|
| `app` | Application root: actions (`addAction`), main window access, message boxes |
| `app.device` | Controller access: `sendCommand`, parser state store/restore, state enumerations |
| `app.program` | Loaded program: line count and contents, bounds, current line |
| `app.sender` | Program sender: `state` (sending-state enumerations), control |
| `app.settings` | Program settings as properties (`port`, `baud`, and the rest of the [Settings](Settings) values) |
| `app.storage` | Persistent per-script storage: `group(key)` → group/sub-group objects with keys |
| `script` | The script itself: `importExtension(name)`, source, execution control |

The full member reference (methods, arguments, return values) is in the in-app manual under **Help ▸ Documentation ▸ Scripting ▸ Objects**, with Qt-level bindings documented under *Script bindings reference* (Qt Script for C++/ECMAScript: [doc.qt.io](https://doc.qt.io/archives/qt-5.15/qtscript-index.html)).

Beyond standard Qt classes, Candle adds widget classes for building UIs in scripts: `Slider`, `SliderBox`, `StyledToolButton`, `ColorPicker` (see *Additional Classes* in the in-app manual).

## Examples in the repository

Ready-to-read scripts live in [`help/en/scripting/examples/`](https://github.com/Denvi/Candle/tree/master/help/en/scripting/examples) (with Russian counterparts in `help/ru/`):

- **centerfinder** — find the center of a hole or a rectangular boss by probing, using `app.device` and mouse-free dialogs;
- **zprobe** — zero the Z axis with the probe, saving and restoring modal state around the probing moves;
- **bounds** — read program bounds and reposition;
- **loadfile** — load a G-code file from script;
- **tcpserver** — listen on a TCP socket and react to external commands.

## Tips

- Wrap interactive code in an IIFE `(function(){ ... })()` so a cancelled dialog can abort cleanly.
- `app.storage.group("MyScript")` keeps your settings between runs.
- Probing scripts should set `G94` (mm/min) explicitly — a controller left in `G93` inverse-time mode makes probe moves dangerously fast.