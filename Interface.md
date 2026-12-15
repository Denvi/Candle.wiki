The main window consists of the menu bar, a set of **windows** (dockable areas), and **instrument panels** inside them.

## Windows

Each window has a title bar with its name and *Detach* / *Close* buttons; the content area holds controls, tables, or the 3D view.

| Window | Contents |
|--------|----------|
| **G-code program** | The command table of the loaded program and the send controls ([details](Running-G-Code)) |
| **Visualizer** | 3D toolpath projection ([details](Visualizer)) |
| **Console** | Command line to the GRBL controller and its replies |
| **Device** | Panels for controlling the machine (State, Control, Spindle, Jog) |
| **Modification** | Panels that modify the program (Overriding, Heightmap) |
| **User** | User-defined panels (plugins: Coordinate system, Emergency button, User commands, Camera) |
| **Script** | Script editor with run/debug buttons ([details](Scripting)) |
| **Log** | Application log, useful for debugging scripts and plugins |

Windows can be moved by dragging their title bar (the layout highlights the drop position), detached into standalone windows with the *Detach* button, and re-attached by dragging the detached title back. Closed windows are reopened from **View ▸ Windows**. Resize by dragging a window border. **View ▸ Lock windows** freezes the layout.

## Panels

Panels live inside the Device, Modification, and User windows. Their placement is not fixed — any panel can be dragged by its title bar into any window. **View ▸ Lock panels** freezes panel placement.

- Most panels are collapsible: click the title bar to collapse (header shows `≡`) or expand (`‑`).
- A panel header turns **red** when a critical function of that panel is active.
- Many panels stay inactive until the controller is connected.

### State

![State panel](https://raw.githubusercontent.com/wiki/Denvi/Candle/images/panel_state.png)

Shows work and machine coordinates per axis and the controller mode:

| Mode | Meaning |
|------|---------|
| **Idle** | Controller ready for commands |
| **Alarm** | Emergency state — unlock with `$X` (Unlock button) |
| **Run** | Executing a program |
| **Home** | Seeking the home position |
| **Hold** | Motion paused, awaiting resume or reset |
| **Check** | Parsing G-code without moving the tool |
| **Jog** | Executing jog commands |
| **Door** | Door sensor triggered |
| **Sleep** | Low-power standby |

Non-controller states: **Not connected** (port cannot be opened) and **Port opened** (serial port open, but no GRBL communication yet). The field background color changes with the state.

### Control

![Control panel](https://raw.githubusercontent.com/wiki/Denvi/Candle/images/panel_control.png)

Buttons that send core GRBL real-time and setting commands:

| Button | Command | Description |
|--------|---------|-------------|
| Home | `$H` | Homing cycle |
| Hold | `!` / `~` | Feed hold / resume |
| Reset | `0x18` | Software reset |
| Unlock | `$X` | Force unlock from Alarm |
| Check | `$C` / `0x18` | Enter / leave check mode |
| Sleep | `$SLP` | Low-power mode |
| Door | `0x84` | Force door state |
| Flood | `0xA0` | Toggle coolant |

Leaving check mode sends a software reset and then restores the controller state and work offsets.

### Coordinate system

![Coordinate system panel](https://raw.githubusercontent.com/wiki/Denvi/Candle/images/panel_coordinates.png)

Selects the active work coordinate system (G54–G57) and zeros the current position on X / Y / Z / A or all axes at once. Zeros written through this panel are stored in the controller's non-volatile memory and survive power cycles.

### Spindle

![Spindle panel](https://raw.githubusercontent.com/wiki/Denvi/Candle/images/panel_spindle.png)

Target spindle speed (field + slider) and an on/off button. The field shows black when the actual speed has reached the target, red while it differs. During a run the speed can be injected as an `S` command; switching the spindle on/off during a run is only allowed while the controller is in Hold.

### Jog

![Jog panel](https://raw.githubusercontent.com/wiki/Denvi/Candle/images/panel_jog.png)

Arrow buttons for X, Y, and Z, a central Stop button, *Step* and *Feed* selectors (predefined lists, any custom value can be typed), and a **Keyboard control** checkbox that maps the keyboard (arrow keys etc., configurable in [Settings](Settings)) to jogging. The step and feed values active when keyboard control is enabled are remembered between sessions.

### Overriding

![Overriding panel](https://raw.githubusercontent.com/wiki/Denvi/Candle/images/panel_overriding.png)

Feed rate, rapid speed, and spindle speed overrides applied while a program runs. The slider buttons inject GRBL v1.1 real-time override commands (feed ±10 %, rapid-mode cycling, spindle ±10 %). The spindle override has an enable checkbox instead of the on/off button.

### Heightmap

![Heightmap panel](https://raw.githubusercontent.com/wiki/Denvi/Candle/images/panel_heightmap.png)

Creates, loads, and applies surface maps that correct Z during a run. See [Heightmap](Heightmap) for the full workflow.

### User commands

![User commands panel](https://raw.githubusercontent.com/wiki/Denvi/Candle/images/panel_usercommands.png)

Custom buttons that send one or several G-code lines, or run a JavaScript snippet. Commands (tooltip, icon, code, order) are configured in **Settings ▸ User commands**. The panel is provided by the bundled `usercommands` plugin ([Plugins](Plugins)).

## Main menu

| Group | Items |
|-------|-------|
| **File** | New, Open, Recent files, Save, Save As, Save transformed as, Exit |
| **View** | Windows, Panels, Lock windows, Lock panels |
| **Service** | Settings, Profiles (select / create / delete / import / export) |
| **Help** | Documentation, About |

Many functions also have toolbar buttons and keyboard shortcuts; shortcuts are editable in **Settings ▸ Shortcuts**.

## Console window

![Console window](https://raw.githubusercontent.com/wiki/Denvi/Candle/images/console.png)

Type a command and press Enter (or *Send Command*) to send it to the controller; replies appear above as `Command < Response`. The `Clear console` button empties the output. In [Settings](Settings) you can also echo commands generated by UI buttons and by the program sender into the console.