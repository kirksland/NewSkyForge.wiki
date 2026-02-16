# forge_store

The `forge_store` module manages **stash-backed editable geometry sessions**.

It provides a small abstraction layer around a Stash SOP to keep an editable `hou.Geometry` in sync with the node network, while supporting interactive tools and stable undo/redo behavior inside viewer states.

---

## Files

### `forge_store/__init__.py`

**Purpose:**  
Public entry point for the `forge_store` package.

**Public API:**
- From `stash_session`:
  - `ForgeStashSession`

---

### `forge_store/stash_session.py`

**Purpose:**  
Provides a session object that manages the lifecycle of an **editable geometry** backed by a Stash SOP.

This class is responsible for:
- Initializing editable geometry from either the Stash SOP or the INPUT node
- Tracking changes to the stash via a signature / hash
- Detecting external changes (undo/redo, recook)
- Resynchronizing the editable geometry when needed
- Pushing edited geometry back into the stash

**Main API:**
- `ForgeStashSession(node, stash_node_name="stash1", input_node_name="INPUT")`
- `ensure_on_enter()`
- `sync_if_needed(force=False, allow_sync=True)`
- `push()`

**Typical Use:**  
- Create one session per viewer state instance
- Use `ensure_on_enter()` when entering the state to get a valid editable geometry
- Call `sync_if_needed()` during drawing to detect undo/redo or recook events
- Call `push()` after modifying the editable geometry to commit it to the stash

---

## Design Notes

- The stash is treated as the **single source of truth** for committed geometry.
- The viewer state works on a local `edit_geo` copy, then pushes it back to the stash.
- This design allows:
  - stable undo/redo inside the viewer state,
  - resync after external changes,
  - safe integration of procedural previews (e.g. cache/bake workflows).
- This module should not contain tool logic; it only manages **geometry storage and synchronization**.
