This page walks from a cold machine to the first cut.

## 1. Connect the controller

Open **Service ▸ Settings ▸ Connection** and choose how the machine talks to the PC:

![Settings window](https://raw.githubusercontent.com/wiki/Denvi/Candle/images/settings.png)

| Type | Use for |
|------|---------|
| **Serial** | Direct USB/COM connection. Pick the port and baud rate (GRBL's default is `115200`). |
| **Telnet** | Wi-Fi serial bridges (ESP8266/ESP32). Enter the bridge's address and TCP port (usually `23`). |
| **WebSocket** | WebSocket-to-serial gateways; text or binary framing. |

Common options: **Status query period** (how often Candle polls the `?` real-time report, 10–9999 ms) and **Reset machine on connection** (sends a soft reset right after the link opens).

A healthy connection shows **Idle** in the *Status* field of the [State panel](Interface#state). **Port opened** means the serial port is open but the controller has not answered — check wiring, baud rate, and that nothing else holds the port.

## 2. Check the GRBL settings

Send `$$` in the Console window and review the firmware configuration. These settings directly affect Candle:

| Setting | Meaning | Working value |
|---------|---------|---------------|
| `$10` | Status report mask — must include machine coordinates, feed/speed, pins, work offsets, overrides | `1` (or `511` for grblHAL) |
| `$22` | Homing cycle enabled | `1` |
| `$23` | Homing direction mask | match your switches |
| `$5`, `$6` | Report invert / real-time ignore — affect homing and probe | per wiring |
| `$30`, `$31` | Spindle speed max/min — should match **Settings ▸ Machine information** | RPM range |
| `$100–$102` | Steps per mm per axis | calibrated value |
| `$110–$112` | Max feed per axis | machine limit |
| `$120–$122` | Acceleration per axis | machine limit |
| `$130–$132` | Travel limits — used by jogging | machine size |

Change a setting by sending `$CODE=VALUE` in the console, e.g. `$10=1`, then press **Reset** on the Control panel.

## 3. Load a program

**File ▸ Open** (or the *Open* button in the G-code program window). The Visualizer shows the toolpath, the machining bounds, and an estimated run time; the table lists every command.

## 4. Set the work origin

1. Clamp the workpiece (for milling, on a sacrificial surface).
2. Home the machine — **Home** on the Control panel.
3. Mount the tool you will run.
4. Position the tool over the desired XY zero with the Jog panel, then zero X and Y:
   - the **Coordinate system** panel writes the offset into the controller's non-volatile memory — it survives resets and power cycles (recommended for X/Y);
   - **User commands** zero buttons do not restore the work origin after a controller reset or emergency stop — convenient for Z, which is re-set for every tool.
5. Set Z zero by touching off the surface manually, or with the probe button on the User commands panel (wire and enable the probe in GRBL first — settings `$220–$230` in v1.1, `$9`/`$6` in v0.9; see the [GRBL wiki](https://github.com/gnea/grbl/wiki)).

You are ready to [run the program](Running-G-Code).

## 5. Shutting down

Make sure no program is being transmitted, power the machine off, then exit Candle (**File ▸ Exit**).