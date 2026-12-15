## Starting a run

Press **Send** in the G-code program window. The State panel should switch to **Run**; the Visualizer paints completed segments gray and queued-to-the-controller segments violet, and the status line shows the current modal G-code state, feed, and spindle speed. When the program finishes, Candle shows a dialog with the actual run time.

## Pause, hold, abort, reset — what is the difference

| Control | Effect |
|---------|--------|
| **Pause** (G-code program window) | Stops *sending* new lines; the controller keeps executing what is already in its buffer. |
| **Abort** (G-code program window) | Stops sending and marks the transfer aborted; buffered lines still run out. |
| **Hold** (Control panel, `!`) | Instant feed hold at the controller — motion stops immediately. Press again (`~`) to resume. While held, the Spindle on/off button is available. |
| **Reset** (Control panel, soft reset `0x18`) | Instantly stops everything and clears the controller state. Work offsets are kept, but the position in the program is lost — return to **Idle** before sending again. |

For an emergency stop use **Hold**, then **Reset** if needed.

## Overrides during a run

Use the [Overriding panel](Interface#overriding) to adjust feed rate, rapid moves, and spindle speed live. Overrides are reset by the controller on program end or reset.

## Starting from a specific line

Select a line in the table and press **From Line** — useful after an interruption or a tool change. If the option *"Automatically set parser state before sending from selected line"* (Settings ▸ Sender) is on, Candle sends the parser-state commands (units, distance mode, planes, active CS...) reconstructed from the preceding lines before the first moved line, so the fragment behaves exactly as the full program would.

## Editing the program in place

The command table is fully editable — no external editor needed:

| Action | How |
|--------|-----|
| Change a command | Double-click the cell (or `F2`), confirm with `Enter`, cancel with `Esc` |
| Insert a line | Select the row, then `Ins` or context menu ▸ *Insert line* |
| Delete lines | Select rows, then `Del` or context menu ▸ *Delete lines* |

Changes can be saved back with **File ▸ Save** (or written to another file with **Save As**).

![Program table](https://raw.githubusercontent.com/wiki/Denvi/Candle/images/program_table.png)

The **Scroll** checkbox keeps the currently transmitted line in view; scrolling the table by hand during a run turns it off automatically.

## Errors during transmission

If the controller rejects a line, Candle shows a dialog with the error and two choices: **Skip** (continue with the next line) or **Abort**. With *"Ignore error responses"* (Settings ▸ Sender) enabled, transmission continues without asking. Tool changes (`M6`) pause the sender if *"Pause sender on M6 command"* is enabled.

## Check mode (dry run)

Turn on **Check** on the Control panel — the controller parses everything without moving — then send the program to validate it. Leave check mode with **Reset**; Candle restores the controller state and work offsets automatically.