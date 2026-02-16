# forge_mesh

The `forge_mesh` module contains **geometry and mesh-related utilities**.  
It focuses on queries, small atomic mesh edit operations, and **LoopCut spec helpers** used by interactive tools.

---

## Files

### `forge_mesh/__init__.py`

**Purpose:**  
Public entry point for the `forge_mesh` package.

**Public API:**
- From `mesh_query`:
  - `prim_points_unique`
  - `prim_center`
  - `edge_midpoint`
  - `edge_tangent`
  - `connected_neighbors`
- From `point_ops`:
  - `apply_delta_to_points`
  - `touch_point_positions`
- From `loopcut_spec`:
  - `edge_t_from_mouse_ray`
  - `canonicalize_edge_and_t`
  - `format_cut_spec`
  - `append_spec`
  - `set_spec_parm`
  - `clear_spec_parm`

---

### `forge_mesh/mesh_query.py`

**Purpose:**  
Read-only geometry query helpers.

**Main API:**
- `prim_points_unique(prim)`
- `prim_center(prim)`
- `edge_midpoint(geo, ptnum_a, ptnum_b)`
- `edge_tangent(geo, ptnum_a, ptnum_b)`
- `connected_neighbors(geo, ptnum)`

**Typical Use:**  
- Build retopo helpers (edge loops, rings, snapping targets, projections)
- Compute directions, centers, and neighborhoods for interactive tools

---

### `forge_mesh/point_ops.py`

**Purpose:**  
Small, focused geometry edit helpers (write operations).

**Main API:**
- `apply_delta_to_points(geo, ptnums, delta)`
- `touch_point_positions(geo, ptnums)`

**Typical Use:**  
- Apply transformations to selected points
- Force geometry updates after procedural edits or interactive operations

---

### `forge_mesh/loopcut_spec.py`

**Purpose:**  
Helpers for building and managing the **LoopCut spec**, a small command format used to drive procedural cut operations (e.g. PolySplit).

The spec format is:

`p<a>-<b>:<t>`

Where:
- `a`, `b` are point numbers defining an edge
- `t` is a float in [0, 1] describing the cut position along the edge

**Main API:**
- `edge_t_from_mouse_ray(geo, a, b, ui_event)`  
  Computes a parameter `t` along an edge from a mouse ray.
- `canonicalize_edge_and_t(a, b, t)`  
  Ensures a stable edge order (`a < b`) and flips `t` if needed.
- `format_cut_spec(a, b, t, precision=6)`  
  Encodes a cut into a stable string `p<a>-<b>:<t>`.
- `append_spec(existing, spec)`  
  Appends a cut spec to a newline-separated list.
- `set_spec_parm(node, parm_name, spec, *, append=False, enable_parm_name=None, undo_label="Loop Cut Spec", undoable=True)`  
  Writes the spec into a Houdini parameter, optionally grouped in the undo stack.
- `clear_spec_parm(node, parm_name, *, undo_label="Clear Loop Cut Spec")`  
  Clears the spec parameter in a **non-undoable** way, ensuring the spec remains transient.

**Typical Use:**  
- Drive live preview of loop cuts during interactive tools
- Encode user intent (edge + position) into a procedural-friendly format
- Separate **preview updates** (non-undoable) from **commit actions** (undoable)

---

## Design Notes

- Keep operations **small and predictable**.
- Avoid complex tool logic here; this module should expose building blocks.
- Viewer States orchestrate; `forge_mesh` executes atomic geometry and spec operations.