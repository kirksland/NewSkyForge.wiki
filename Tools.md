# tools

The `tools` package contains **Houdini-facing entry points** for SkyForge.

This is where integration with Houdini lives:
- menus
- tool registration
- Viewer State hooks
- shelf / UI entry points

---

## Purpose

- Expose SkyForge features to Houdini
- Register tools and Viewer States
- Keep Houdini-specific glue code separate from core logic

---

## Design Notes

- Keep this layer thin.
- Avoid placing heavy logic here.
- This package should mostly **wire together**:
  - Viewer States
  - forge_core / forge_mesh / forge_motion
  - forge_draw
  - forge_store
