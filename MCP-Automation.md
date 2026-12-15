Candle embeds a minimal [Model Context Protocol](https://modelcontextprotocol.io) server over HTTP so AI agents, test harnesses, and CI scripts can drive the UI without a human. It is disabled by default and binds to `127.0.0.1` only.

## Enabling

```
candle --mcp                # endpoint at http://127.0.0.1:8765/mcp
candle --mcp-port 9000      # custom port
candle --mcp-allow-motion   # unlock gcode_send / jog / motion_control / job_control
```

`GET /health` answers `{"app":"Candle","mcp":"http://127.0.0.1:8765/mcp","version":"..."}`.

The endpoint is plain JSON-RPC 2.0 — no MCP client required:

```bash
curl -X POST http://127.0.0.1:8765/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Tools

Read-only / UI tools (always available):

| Tool | Arguments | Purpose |
|------|-----------|---------|
| `machine_state` | – | Connection, device and sender state, work/machine coordinates, loaded-program summary; `modalDialog: true` when a popup blocks the main window |
| `status_report` | – | The `?` real-time report from the controller |
| `grbl_query` | `command`, `waitMs` | Print queries only (`$$`, `$G`, `$#`, `$I`...); `?` is rejected — use `status_report` |
| `console_tail` | lines | Trailing console lines |
| `program_summary` / `program_lines` | – / range | Loaded program info and lines |
| `file_load` | `path` | Load a G-code file into the editor and visualizer |
| `ui_tree` | `root`, `filter`, `maxNodes` | Widget tree of all windows: objectName, class, text, rect, visibility |
| `ui_click` | `objectName` or `text` | Click a widget; `text` targets a button in an open dialog |
| `ui_set` | `objectName`, `value` | Set editors (including multi-line `QPlainTextEdit`/`QTextEdit`), checkboxes, combos, sliders |
| `action_list` / `action_trigger` | `objectName` | Enumerate and trigger menu/toolbar actions |
| `message_box` | `accept`, `button` | Inspect (`no args`) or dismiss blocking message popups (recent builds) |
| `screenshot` | `widget`, `savePath` | PNG of a widget or the whole main window (visualizer included); returned as image content and saved to a file |

Motion tools (require `--mcp-allow-motion`):

| Tool | Purpose |
|------|---------|
| `gcode_send` | Send G-code / GRBL commands |
| `jog` | Relative jog via `$J=` |
| `motion_control` | `$X` unlock, `$H` home, feed hold, resume, sleep, soft reset |
| `job_control` | Transfer control through the main-window buttons (Send / Pause / Abort / From line) |

Actions that can move the machine or change controller settings (Settings dialog, Start, ...) are gated the same way and report `... is gated. Restart Candle with --mcp-allow-motion` when locked.

## Behavior notes

- **One tool call at a time.** A second concurrent call gets `"Another tool call is in progress; retry."` — serialize requests and retry.
- **Modal dialogs block the server.** A tool that opens a modal dialog returns only after the dialog closes. Use `message_box` to inspect/dismiss popups; `ui_click` with `text` presses buttons in open dialogs.
- `ui_click`/`ui_set` work with `objectName` values taken from `ui_tree`; hidden windows (e.g. the Settings form) can still be rendered with `screenshot` by `objectName`.
- The server is loopback-only, but it runs with your user's rights: `--mcp-allow-motion` genuinely moves the machine. Keep it off for inspection-only automation.

## Example: state snapshot + screenshot

```bash
# current machine state
curl -X POST http://127.0.0.1:8765/mcp -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"machine_state","arguments":{}}}'

# load a file and capture the visualizer
curl -X POST http://127.0.0.1:8765/mcp -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"file_load","arguments":{"path":"C:/jobs/pcb.nc"}}}'
curl -X POST http://127.0.0.1:8765/mcp -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"screenshot","arguments":{"widget":"glwVisualizer","savePath":"C:/tmp/pcb.png"}}}'
```

A companion firmware simulator for connection testing without hardware is in [`tools/firmwaresim.py`](https://github.com/Denvi/Candle/blob/master/tools/firmwaresim.py) — run it, point Candle at its TCP port with a **Telnet** connection, and automate against the fake controller.