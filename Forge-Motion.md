# forge_motion

The `forge_motion` module contains **math and interaction helpers** for building
intuitive, stable interactive transformations in the Scene Viewer.

It focuses on frames, axes, projections, and mouse-driven decisions.

---

## Files

### `forge_motion/__init__.py`

**Purpose:**  
Public entry point for the `forge_motion` package.

**Public API:**
- `world_to_screen`
- `pick_axis_from_mouse`
- `frame_from_normal`
- `point_frame_from_avg_normal`
- `prim_frame_from_normal`
- `axes_for_space`

---

### `forge_motion/axis_auto.py`

**Purpose:**  
Utilities for interactive transform logic:
- screen projection
- axis picking from mouse movement
- building frames from normals

**Main API:**
- `world_to_screen(scene_viewer, pos)`
- `pick_axis_from_mouse(scene_viewer, origin, axes, mouse_pos)`
- `frame_from_normal(n)`
- `point_frame_from_avg_normal(geo, ptnums)`
- `prim_frame_from_normal(prim)`
- `axes_for_space(frame, space)`

**Typical Use:**  
- Build LOCAL / WORLD transform spaces
- Choose the most intuitive axis based on mouse direction
- Generate stable frames for dragging, rotating, or aligning geometry

---

## Design Notes

- This module is key to achieving an **organic and predictable modeling feel**.
- Math should be robust and consistent.
- Keep APIs focused on interaction needs, not tool-specific behavior.
