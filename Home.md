**Candle** is a free, open-source GUI application for controlling CNC machines built on the [GRBL](https://github.com/gnea/grbl) firmware, with a built-in G-code visualizer, surface heightmap correction, and scripting. It drives up to 4-axis milling machines and laser engravers from Windows, Linux, and macOS — over a serial port, Telnet (Wi-Fi bridges such as ESP8266), or WebSocket.

![Candle main window](https://raw.githubusercontent.com/wiki/Denvi/Candle/images/main.png)

## Features

- Loading, editing, and saving of G-code programs with live table editing
- 3D toolpath visualization with progress tracking and run-time estimation
- Machine control: console, jog panel, keyboard jogging, overrides (feed / rapid / spindle)
- State monitoring: work and machine coordinates, controller mode, spindle and coolant state
- Heightmap (surface probing) to correct G-code for uneven stock — essential for PCB milling
- JavaScript scripting and a plugin system (user commands, coordinate system, emergency stop, camera)
- Embedded MCP (Model Context Protocol) server for AI-agent and CI automation
- Serial, Telnet, and WebSocket connections; multiple settings profiles

## Downloads

- Latest releases (Windows, Linux, macOS): [Releases](https://github.com/Denvi/Candle/releases)
- Nightly builds: [Nightly](https://github.com/Denvi/Candle/releases/tag/nightly)

System requirements: Windows / Linux (Ubuntu, Fedora, Raspberry Pi OS) / macOS; a CPU with SSE2 (x86) or ARM; an OpenGL 2.0-capable GPU; about 120 MB of free disk space.

## Wiki contents

| Page | What it covers |
|------|----------------|
| [Interface](Interface) | Main window, dock windows, and every instrument panel |
| [Getting Started](Getting-Started) | Connecting to the controller, GRBL settings, work zero |
| [Running G-Code](Running-G-Code) | Sending, pausing, overrides, editing programs |
| [Visualizer](Visualizer) | Reading the 3D toolpath view and its overlays |
| [Heightmap](Heightmap) | Probing a surface and correcting the toolpath |
| [Settings](Settings) | All option groups of the settings dialog |
| [Scripting](Scripting) | JavaScript automation inside Candle |
| [Plugins](Plugins) | Extending Candle with plugin folders |
| [MCP Automation](MCP-Automation) | Controlling Candle from agents and scripts |
| [Building](Building) | Compiling from source (Windows, Linux, macOS) |
| [FAQ](FAQ) | Common problems and their fixes |

The same documentation ships with the program — open it with **Help ▸ Documentation**.

## See also

- Source code and issue tracker: [github.com/Denvi/Candle](https://github.com/Denvi/Candle)
- GRBL firmware wiki (v1.1): [github.com/gnea/grbl/wiki](https://github.com/gnea/grbl/wiki)
- GRBL v0.9 wiki: [github.com/grbl/grbl/wiki](https://github.com/grbl/grbl/wiki)