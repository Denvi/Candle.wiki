**Q: The status field shows "Alarm". Nothing moves. What now?**

GRBL locks the machine after a limit-switch event or a reset. Press **Unlock** (`$X`) on the Control panel. If alarms repeat at power-up, check your limit-switch wiring and the `$5`/`$23` polarity settings in GRBL.

**Q: Pressing Home gives `error: Setting disabled`.**

The homing cycle is switched off in firmware. Set `$22=1` in the console, then reset. See the [GRBL homing docs](https://github.com/gnea/grbl/wiki).

**Q: Probing (`G38.2`) gives `error: Alarm lock` or `Probe error`.**

The probe input is not configured or not wired. Enable it in firmware (`$220–$230` in GRBL v1.1, `$9=1` in v0.9), verify the pin works (`?` report shows `Prb:1` when triggered), and make sure the feed is in mm/min (`G94`) — see [Heightmap](Heightmap).

**Q: TX/RX LEDs on the controller blink constantly even when idle — is something wrong?**

No. Candle polls the controller with the `?` real-time command at the configured *Status query period* — blinking LEDs mean the link is alive.

**Q: The Visualizer shows nothing — not even axes.**

Your GPU/driver lacks OpenGL 2.0. Update the graphics driver; on very old hardware try a different GPU or an older Candle release.

**Q: The Visualizer is fine but my program's path is missing.**

The program probably never sets a Z coordinate, so the parser has no starting point for the projection. Add something like `G90 G0 Z0` at the beginning.

**Q: Status stays "Port opened" and never reaches "Idle".**

The serial port is open but GRBL is not answering: wrong baud rate (GRBL uses 115200 since v0.9), the port is held by another program (Arduino IDE serial monitor!), or the board needs its auto-reset fuse replaced (Arduino as GRBL host).

**Q: Candle cannot connect over Telnet (Wi-Fi bridge).**

Check the bridge's IP and TCP port, that only one client connects at a time, and try `telnet <ip> 23` from a terminal first. Set a generous *Status query period* on flaky Wi-Fi.

**Q: How do I change the interface language?**

**Service ▸ Settings ▸ User interface ▸ Language**, then restart Candle.

**Q: Where are my settings stored? Can I keep presets for several machines?**

Use **Service ▸ Profiles** to save, switch, import, and export complete settings sets per machine.

**Q: An MCP tool call returns "Another tool call is in progress; retry".**

The embedded server executes one call at a time; serialize your requests. If the stuck call opened a modal dialog, close the dialog (or use the `message_box` tool) — see [MCP Automation](MCP-Automation#behavior-notes).

**Q: Before I open an issue...**

Most problems are firmware-side. Check the GRBL wiki for your version — [v1.1](https://github.com/gnea/grbl/wiki), [v0.9](https://github.com/grbl/grbl/wiki) — and reproduce with the plain console before filing: [github.com/Denvi/Candle/issues](https://github.com/Denvi/Candle/issues).