The Visualizer renders the loaded G-code program as a 3D projection and overlays live controller information while a program runs.

![Visualizer](https://raw.githubusercontent.com/wiki/Denvi/Candle/images/visualizer.png)

## Toolpath legend

| Rendering | Meaning |
|-----------|---------|
| Solid black lines | Linear and arc motion |
| Dashed lines | Rapid (G0) moves |
| Red lines | Vertical (plunge) moves |
| Gray segments | Already executed during the current run |
| Violet segments | Transmitted to the controller, not executed yet |
| Red circle | Start of the path |
| Green circle | End of the path |
| Purple circle | Segment of the line currently selected in the program table |
| Red rectangle, colored axes | Work origin (X red, Y green, Z blue) |
| Orange wireframe | Tool model (type/size set in Settings ▸ Visualizer) |

## Navigation

| Gesture / button | Action |
|------------------|--------|
| Drag with LMB | Rotate the projection |
| Shift + drag | Pan |
| Mouse wheel | Zoom |
| Top / Front / Left / Isometric buttons | Standard views |
| Fit button | Frame the whole path |
| Perspective button | Toggle perspective / orthogonal projection |

## Status overlays

**Upper-left** — live controller state: the interpreter status string, current feed and spindle speed, and component flags. The status string lists the active mode of each modal group, for example:

```
[GC:G1 G54 G17 G21 G90 G94 M3 M9 T0 F75 S8000]
```

Modal groups: motion (G0/G1/G2/G3/G38.x/G80), coordinate system (G54–G59), plane (G17–G19), distance mode (G90/G91), arc distance mode (G91.1), feed mode (G93/G94), units (G20/G21), cutter compensation (G40), tool length offset (G43.1/G49), program flow (M0/M1/M2/M30), spindle (M3/M4/M5), coolant (M7/M8/M9).

Next to it a component string like `AS: SFM`: `S` spindle clockwise (`C` counter-clockwise, absent when off), `F` flood coolant, `M` mist coolant.

**Lower-left** — program bounds per axis and the size of the machining area.

**Lower-right** — elapsed time under the current program and the estimated total run time.

**Below the view** — sender statistics: commands sent/processed, processed count, and injected commands; plus vertex count and render FPS.

## Rendering modes

Settings ▸ Visualizer offers vector (lines) and raster (points) draw modes. Raster mode can shade points by the `S` value (laser power) or by `Z` — useful for judging laser engraving depth maps before cutting. Line width, anti-aliasing (MSAA), smoothing, FPS lock, V-sync, z-buffer, arc approximation, and all colors are configurable there as well.