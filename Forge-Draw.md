# forge_draw

The `forge_draw` module contains all **viewport drawing helpers** used to display guides,
overlays, gizmos, and visual feedback in the Scene Viewer.

---

## Files

### `forge_draw/__init__.py`

**Purpose:**  
Public entry point for the `forge_draw` package.

**Public API:**
- `LineFX`

---

### `forge_draw/line_fx.py`

**Purpose:**  
Reusable viewport line drawing helper for guides and overlays.

**Main API:**
- `class LineFX(scene_viewer, name, color, line_width=2.0)`
- `set_line(p0, p1)` — define line endpoints
- `draw()` — draw the line in the Scene Viewer
- `hide()` — disable drawing

**Typical Use:**  
Display interactive guides (drag axes, constraints, directions, measurements, etc.).

---

## Design Notes

- This module is responsible only for **visual feedback**.
- No tool logic or geometry modification should live here.
- Keep drawing helpers simple, reusable, and stateless when possible.
