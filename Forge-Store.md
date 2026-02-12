# forge_store

The `forge_store` module handles **state, stash, and geometry persistence** for interactive tools.

It provides the backbone for workflows that require:
- temporary editable geometry
- synchronization with source geometry
- pushing results back to a stash or node

---

## Files

### `forge_store/__init__.py`

**Purpose:**  
Public entry point for the `forge_store` package.

**Public API:**
- `geo_signature`
- `stash_has_geo`
- `get_stash_geo`
- `push_geo_to_stash`
- `ForgeStashSession`

---

### `forge_store/stash_io.py`

**Purpose:**  
Low-level stash input/output helpers.

**Main API:**
- `geo_signature(geo)`
- `stash_has_geo(node)`
- `get_stash_geo(node)`
- `push_geo_to_stash(node, geo)`

**Typical Use:**  
- Detect geometry changes
- Retrieve or store geometry in a stash node
- Build safe edit / restore workflows

---

### `forge_store/stash_session.py`

**Purpose:**  
High-level session abstraction around an editable geometry linked to a stash node.

**Main API:**
- `class ForgeStashSession(node)`
- `init_editable_geo_from(src_geo)`
- `ensure_on_enter(src_geo)`
- `sync_if_needed(src_geo)`
- `push()`

**Typical Use:**  
- Manage the lifecycle of an editable geometry during a Viewer State session
- Keep source and edited geometry in sync
- Push results back safely

---

## Design Notes

- This module is the **state backbone** of interactive tools.
- It should remain robust and predictable.
- Higher-level tools should rely on this instead of ad-hoc stash logic.
