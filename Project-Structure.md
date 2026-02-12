# Project Structure

The core of the project is the `skyforge` Python package.

skyforge/
├── init.py

├── dev.py # Development utilities (hot reload, etc.)

├── forge_core/ # Core logic, helpers, shared systems

├── forge_mesh/ # Geometry and mesh-related tools (retopo, etc.)

├── forge_motion/ # Interaction and transforms (drag, space, movement)

├── forge_draw/ # Viewport drawing (guides, gizmos, overlays, feedback)

├── forge_store/ # State, stash, cache, data persistence

└── tools/ # Houdini integration (menus, tools, entry points)


## Module Responsibilities

- **forge_core**  
  Shared foundations: helpers, base classes, common patterns, core systems.

- **forge_mesh**  
  Geometry-focused logic: mesh operations, retopo helpers, topology tools.

- **forge_motion**  
  Interaction and transformation logic: dragging, spaces, movement, constraints.

- **forge_draw**  
  Viewport rendering: guides, overlays, gizmos, visual feedback for tools.

- **forge_store**  
  Data storage: state management, stash systems, caches, restore mechanisms.

- **tools**  
  Houdini-facing entry points: menus, tool registration, Viewer State hooks.

---

## Design Principles

- Keep modules **focused and decoupled**
- Separate:
  - Interaction (Viewer States)
  - Logic (core / mesh / motion)
  - Visualization (draw)
  - State (store)
- Make systems **reusable and testable**
- Keep Viewer States as **thin orchestration layers**