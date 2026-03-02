# SkyForge `skyforge_core.HalfEdgeMesh`

C++/Python module for Houdini: compact half-edge mesh construction + loop utilities (face/vertex/edge loops) + A*/Dijkstra pathfinding with turn cost.

> Goal: expose a fast and *scriptable* half-edge topology for Viewer States (selection / edge-loop / path tools) when native Houdini tools behave like black boxes.

---

## Installation

### Requirements

- Houdini (Python 3.11 for H21)
- A C++ toolchain (MSVC on Windows)

### Build (Windows / MSVC)

Important:

- The file **must** be compiled as C++ (`.cpp`), otherwise you will get errors such as `PyObject_HEAD` or invalid syntax.
- Ensure `cl` is invoked in C++ mode (either via `.cpp` extension or `/TP` flag).

General idea:

- `build.bat` compiles `skyforge_core.cpp` into a `.pyd`
- The resulting `.pyd` must be placed inside `python3.11libs/skyforge/` (or equivalent package path)

### Verify the correct binary is loaded

```python
import skyforge.skyforge_core as core
print(core.BUILD_ID)
```

---

## Concepts

### Half-edge

A half-edge (hedge) is a **directed edge** `src -> dst`.

Each hedge stores:

- `next` / `prev` → neighbors inside the face
- `twin` → opposite hedge on adjacent face (`dst -> src`)
- `equiv_next` → chain of equivalent hedges (same `src,dst`) for non-manifold / duplicates

### Indices

- Points are referenced by their Houdini number (`point().number()`).
- Hedges are referenced by an integer id `he` (index in internal arrays).

---

## API — Construction

### `HalfEdgeMesh()`

Creates an empty mesh.

```python
m = core.HalfEdgeMesh()
```

### `HalfEdgeMesh(faces, num_points)`

Build from a list of faces.

- `faces`: `list[list[int]]`
- `num_points`: `int`

```python
faces = [[0,1,2,3], [3,2,4,5]]
m = core.HalfEdgeMesh(faces, 6)
```

### `rebuild(faces, num_points)`

```python
m.rebuild(faces, num_points)
```

### `rebuild_compact(vtx_points, prim_counts, num_points)`

Recommended path when building from Houdini geometry.

- `vtx_points`: flattened list of vertex point numbers
- `prim_counts`: vertex count per primitive
- `num_points`: total point count

Example extraction:

```python
vtx_points = []
prim_counts = []

for prim in geo.prims():
    if prim.type() != hou.primType.Polygon:
        continue

    nv = prim.numVertices()
    if nv < 3:
        continue

    prim_counts.append(nv)
    for v in prim.vertices():
        vtx_points.append(v.point().number())

m.rebuild_compact(
    vtx_points,
    prim_counts,
    geo.intrinsicValue("pointcount")
)
```

### `clear()`

Clears the mesh.

---

## API — Topology Access

### `pt_hedge(a, b) -> he`

Returns hedge id for `a -> b`, or `-1` if not found.

```python
he = m.pt_hedge(12, 34)
```

### `src(he)` / `dst(he)`

Return source and destination point.

```python
a = m.src(he)
b = m.dst(he)
```

### `next(he)` / `prev(he)`

Face-local neighbors.

### `twin(he)`

Opposite hedge (may be `-1` on boundaries).

### `equiv_next(he)`

Next equivalent hedge (non-manifold cases).

---

## API — Loop Utilities

All loop functions return `list[int]` (hedge ids).

### `face_loop(he, max_steps=100000)`

Traverses a face using `next()` until returning to the starting hedge.

```python
loop = m.face_loop(he)
```

### `vertex_ring_src(he, max_steps=100000)`

One-ring around `src(he)`.

Traversal pattern:

```
he → twin(prev(he)) → ...
```

```python
ring = m.vertex_ring_src(he)
```

### `vertex_ring_dst(he, max_steps=100000)`

One-ring around `dst(he)`.

Traversal pattern:

```
he → prev(twin(he)) → ...
```

```python
ring = m.vertex_ring_dst(he)
```

### `edge_loop_quad(he, max_steps=10000, both_dir=1)`

Quad-strip edge loop:

- Cross opposite edge inside the quad
- Then cross `twin`
- Stops if face is not a quad

```python
eloop = m.edge_loop_quad(he)
```

### `edge_loop_roll(he, max_steps=10000, both_dir=1)`

Roll-based traversal.

```
roll(he) = next( twin( next(he) ) )
```

```python
eloop = m.edge_loop_roll(he)
```

---

## API — Pathfinding (`astar_turn`)

### Signature

```python
astar_turn(
  start_he: int,
  goal_he: int,
  max_visits: int = 200000,
  w_step: float = 1.0,
  w_turn: float = 5.0,
  backtrack_pen: float = 1e6,
  require_quads: int = 1,
  P = None,
) -> list[int]
```

### Cost Model

The path cost combines:

- `w_step` per step
- `w_turn` when not going straight
- `backtrack_pen` for U-turns (`twin`)

### Successors (continuity at `dst`)

From `cur`:

- **straight** → `roll(cur)`
- **left** → `next(cur)`
- **right** → `twin(prev(twin(cur)))`
- **u-turn** → `twin(cur)` (penalized)

If you omit the **right** successor, valid turns around the vertex are missed and path continuity breaks.

### `require_quads`

- `1` → only traverse quad faces
- `0` → allow all polygons

### Heuristic (`P`)

- `P=None` → behaves like Dijkstra
- `P` → flat float array `[x0,y0,z0, x1,y1,z1, ...]`

Heuristic used: Euclidean distance between `dst(cur)` and `dst(goal)`.

### Example

```python
P = []
for i in range(num_points):
    x, y, z = geo.point(i).position()
    P += [x, y, z]

path = m.astar_turn(
    start_he,
    goal_he,
    w_step=1.0,
    w_turn=3.0,
    P=P
)
```

---

## Houdini Utility Format

Convert hedge list to string format:

```python
def hedges_to_string(m, hedges):
    return " ".join(
        [f"p{m.src(he)}-{m.dst(he)}" for he in hedges]
    )
```

Example output:

```
p12-34 p34-56 p56-78
```

Can be stored in a string parameter and parsed later in SOP context.

---

## Notes / Pitfalls

- `pt_hedge(a,b)` is **oriented**.
- `twin(he)` may return `-1` on boundaries.
- Always guard against `< 0` when chaining operations.
- Non-manifold cases rely on `equiv_next` chains.

---

## Roadmap

- C++ iterators to avoid Python list allocations on large meshes
- Optional edge-length step cost mode
- More explicit non-manifold support

---

## Changelog

### `v6_turn_right_successors_keep_loops`

- Preserves all loop functions
- Adds explicit **right successor** in `astar_turn`
- Adds explicit U-turn state

