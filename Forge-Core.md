# forge_core

The `forge_core` module contains shared foundations and small utility systems used across SkyForge.

It should be considered the **core toolbox** of the project: lightweight, stable, and dependency-light.

---

## Files

### `forge_core/__init__.py`

**Purpose:**  
Public entry point for the `forge_core` package.

**Public API:**
- `safe_call`

**Notes:**  
Keep this module lightweight. Avoid importing heavy Houdini-dependent code here.

---

### `forge_core/guard.py`

**Purpose:**  
Small safety helpers for tool execution.

**Main API:**
- `safe_call(fn, *args, **kwargs)`  
  Calls a function and returns `None` if an exception is raised.

**Typical Use:**  
Wrap viewport callbacks or Viewer State operations during prototyping to avoid hard crashes.

---

## Design Notes

- `forge_core` should remain small and stable.
- It acts as a shared utility layer for the rest of the project.
- Higher-level logic should live in `forge_mesh`, `forge_motion`, or tool-specific modules.
