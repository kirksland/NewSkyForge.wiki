# skyforge_core

C++ extension module exposing a lightweight **Half-Edge Mesh** structure to Python.

Designed for fast topological traversal, edge navigation, vertex rings, face loops, and quad-strip edge loop walking.

---

# Installation

After compiling the extension:

```python
import skyforge_core as sk
```

---

# Module API

## `BUILD_ID`

```python
skyforge_core.BUILD_ID -> str
```

String identifying the compiled binary version.

Example:

```python
import skyforge_core as sk
print(sk.BUILD_ID)
```

Current build identifier:

```
HalfEdgeMesh_v3_edge_loop_quad
```

Useful to confirm that the correct binary is loaded.

---

## `add(a, b)`

```python
skyforge_core.add(a: int, b: int) -> int
```

Simple test function.

### Parameters

- `a` — integer
- `b` — integer

### Returns

- `a + b`

Example:

```python
sk.add(2, 3)  # 5
```

---

# Class: `HalfEdgeMesh`

A C++-backed half-edge mesh structure.

Supports:

- Construction from faces
- Construction from compact buffers
- Topological traversal
- Face loops
- Vertex rings
- Quad-strip edge loops

---

# Construction

## Empty Mesh

```python
m = sk.HalfEdgeMesh()
```

---

## From Faces

```python
m = sk.HalfEdgeMesh(faces, num_points)
```

### Parameters

- `faces` — `list[list[int]]`
- `num_points` — total number of points (>= 0)

Each face must contain at least 3 point indices.

Point indices must be within:

```
0 <= index < num_points
```

### Example

```python
faces = [
    [0, 1, 2, 3],
    [3, 2, 4]
]

m = sk.HalfEdgeMesh(faces, num_points=5)
```

### Errors

- `TypeError` if faces are malformed
- `ValueError` if point indices are invalid

---

# Rebuilding

## `rebuild`

```python
m.rebuild(faces, num_points)
```

Reconstructs the mesh from faces.

Same validation rules as constructor.

---

## `rebuild_compact`

```python
m.rebuild_compact(vtx_points, prim_counts, num_points)
```

Build from compact buffers.

### Parameters

- `vtx_points` — flat list of point indices
- `prim_counts` — vertex count per primitive
- `num_points` — total number of points

### Rules

- `sum(prim_counts)` must not exceed `len(vtx_points)`
- primitives with < 3 vertices are ignored
- all indices must be valid

### Example

```python
vtx_points  = [0,1,2,3, 3,2,4,5]
prim_counts = [4,4]

m.rebuild_compact(vtx_points, prim_counts, num_points=6)
```

---

## `clear`

```python
m.clear()
```

Removes all data.

---

# Core Half-Edge Accessors

All methods below take a half-edge index `he`.

If `he` is invalid, they return `-1`.

---

| Method | Signature | Description | Returns |
|--------|------------|------------|----------|
| `pt_hedge` | `m.pt_hedge(a, b)` | Returns a half-edge representing oriented edge `(a → b)`. If multiple exist, the first registered one is returned. | Half-edge index or `-1` if not found |
| `next` | `m.next(he)` | Next half-edge in the same face. | Half-edge index or `-1` if invalid |
| `prev` | `m.prev(he)` | Previous half-edge in the same face. | Half-edge index or `-1` if invalid |
| `twin` | `m.twin(he)` | Opposite half-edge `(dst → src)`. | Half-edge index or `-1` on boundary |
| `equiv_next` | `m.equiv_next(he)` | Next half-edge having identical `(src, dst)`. Used for duplicated or non-manifold edges. | Half-edge index or `-1` if unique |
| `src` | `m.src(he)` | Source point index. | Point index or `-1` if invalid |
| `dst` | `m.dst(he)` | Destination point index. | Point index or `-1` if invalid |


---

# Face Traversal

## `face_loop`

```python
m.face_loop(he0, max_steps=100000) -> list[int]
```

Walk around a face using `next`.

Stops when:

- returns to `he0`
- reaches `max_steps`
- topology is broken

Example:

```python
loop = m.face_loop(he0)
```

---

# Vertex Rings

## `vertex_ring_src`

```python
m.vertex_ring_src(he0, max_steps=100000)
```

One-ring traversal around `src(he0)`.

Traversal rule:

```
he -> twin(prev(he)) -> ...
```

Stops on:

- boundary
- loop closure
- max_steps

---

## `vertex_ring_dst`

```python
m.vertex_ring_dst(he0, max_steps=100000)
```

One-ring traversal around `dst(he0)`.

Traversal rule:

```
he -> prev(twin(he)) -> ...
```

Stops on:

- boundary
- loop closure
- max_steps

---

# Quad Edge Loop

## `edge_loop_quad`

```python
m.edge_loop_quad(he0, max_steps=10000, both_dir=1)
```

Traverse a modelling-style edge loop across quad strips.

### Algorithm

At each step:

1. Ensure face degree is 4
2. Compute opposite edge inside face:
   ```
   opp = next(next(he))
   ```
3. Cross to adjacent face:
   ```
   he = twin(opp)
   ```
4. Repeat

Stops when:

- face is not quad
- boundary reached
- edge already visited
- max_steps reached

---

### Parameters

- `he0` — starting half-edge
- `max_steps` — safety limit
- `both_dir`
  - `1` (default): walk forward and backward
  - `0`: forward only

---

### Example

```python
he0 = m.pt_hedge(10, 20)
loop = m.edge_loop_quad(he0)
```

Forward only:

```python
loop = m.edge_loop_quad(he0, 5000, 0)
```

---

# Internal Data Model

Each half-edge stores:

| Field        | Meaning                        |
|--------------|--------------------------------|
| `src`        | source point                   |
| `dst`        | destination point              |
| `next`       | next edge in face              |
| `prev`       | previous edge in face          |
| `twin`       | opposite edge                  |
| `equiv_next` | same-oriented duplicate edge   |

---

# Non-Manifold Behavior

- `twin` resolves to the first reverse edge found.
- `equiv_next` chains identical `(src,dst)` edges.
- No full manifold validation is performed.
- Optimized for traversal performance.

---

# Utility Example

Convert half-edges to `pA-pB` format:

```python
def hedges_to_string(m, hedges):
    return " ".join(
        f"p{m.src(he)}-{m.dst(he)}"
        for he in hedges
        if he >= 0
    )

loop = m.edge_loop_quad(he0)
print(hedges_to_string(m, loop))
```

---

# Design Goals

- Minimal overhead
- Fast topology traversal
- Python-friendly interface
- Safe index clamping
- No external geometry dependency

---

Add your project license section here if needed.

