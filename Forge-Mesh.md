# forge_mesh

The `forge_mesh` module contains **geometry and mesh-related utilities**.
It focuses on queries and small, atomic mesh edit operations used by interactive tools.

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
- Force geometry updates after procedural edits

---

## Design Notes

- Keep operations **small and predictable**.
- Avoid complex tool logic here; this module should expose building blocks.
- Viewer States orchestrate; `forge_mesh` executes atomic geometry operations.
