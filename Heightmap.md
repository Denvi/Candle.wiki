A heightmap is a scanned map of the stock surface. While a program runs with a map active, Candle shifts every Z move by the surface deviation at the current XY position — so shallow cuts (PCB milling, engraving, typically hundredths of a millimeter) stay at the right depth even on warped stock.

All controls are on the [Heightmap panel](Interface#heightmap) in the Modification window. A probe must be wired and enabled in GRBL (v1.1 settings `$220–$230`; G38.2 probing moves are used).

## Creating a map

1. **Set Z zero on the surface** of the workpiece.
2. Press **Create** on the Heightmap panel.
3. Define the map rectangle — press **Auto** to take it from the program bounds (or enter X/Y/width/height manually). The toolpath must stay inside the rectangle.
4. Define the **map origin** (reference point). You will have to re-zero Z at exactly this point before running, so keep it reachable by the probe throughout the job — especially if several programs run on the same workpiece.
5. Configure the **probe grid**: points along X and Y (e.g. 3 × 4), safe height `Zt` (e.g. 5 mm), probe depth `Zb` (e.g. −1 mm), and feed (e.g. 50 mm/min).
6. Configure the **interpolation grid** — the density of the corrected toolpath. Use at least 10× the number of probe points on each axis.
7. Press **Probe** in the heightmap window and wait for the probing cycle to finish. The original and corrected paths are rendered side by side.
8. Several programs on the same workpiece: save the map (**File ▸ Save** while the editor is open) and load it later with **Open** instead of probing again.
9. Press **Edit** on the panel to return to the normal editor.
10. Tick **Use heightmap** to make the correction active.
11. Re-zero Z for the map: raise the tool to a safe height, press **Origin** on the panel to move to the reference XY point, then set Z zero manually or with the probe button on the User commands panel.

## Panel controls

| Control | Purpose |
|---------|---------|
| **Use heightmap** | Enable Z correction for the running program |
| **Map** | File name of the loaded map ( *Absent* when none) |
| **Create / Open** | New map from the current program / load a saved `.map` file |
| **Edit** | Enter/leave the map editor (probing setup) |
| **Origin** | Rapid to the map reference point for Z re-zeroing |
| **Show border / Show probe grid / Show interpolation grid** | Overlay each grid in the visualizer for visual verification |

## Tips

- Probe slowly and keep `Zb` shallow enough to avoid pushing the stock down.
- After probing, visually confirm the overlays (`Show ...` checkboxes) before cutting.
- The heightmap feature was designed for PCB milling — it is most useful when the whole job is shallow.