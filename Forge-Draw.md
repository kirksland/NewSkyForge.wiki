# forge_draw

The `forge_draw` module contains **lightweight viewport drawing helpers** used to visualize interactive tools.

It focuses on simple, reusable primitives (such as lines) that can be updated and drawn during viewer state interactions.

---

## Files

### `forge_draw/__init__.py`

**Purpose:**  
Public entry point for the `forge_draw` package.

**Public API:**
- From `line_fx`:
  - `LineFX`

---

### `forge_draw/line_fx.py`

**Purpose:**  
Provides a small helper class to draw lines in the Houdini viewport.

This is mainly used for:
- transform axis guides,
- hovered edge highlights,
- temporary visual feedback during interactions.

**Main API:**
- `LineFX(scene_viewer, name, color, line_width=2.0)`
- `set_line(p0, p1)`
- `hide()`
- `show()`
- `draw(handle)`

**Typical Use:**  
- Display the current transform axis during a Move operation
- Highlight edges during Cut or hover interactions
- Provide clear, minimal visual feedback for interactive tools

---

## Design Notes

- Keep draw helpers **simple and lightweight**.
- Avoid tool logic here; this module only handles **visualization primitives**.
- Viewer States control *when* and *how* these drawables are updated and displayed.
