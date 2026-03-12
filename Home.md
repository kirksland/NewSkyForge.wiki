<p align="center">
  <img width="350" height="350" alt="newForgewhite" src="https://github.com/user-attachments/assets/a60308ed-7f06-442b-9150-1e22c5cf6eff">
</p>

# Preview Feature

## Purpose

Shared preview service wrapper.
Draws hover/guide channels (points, edges, faces) in a centralized place.

## Inputs / Dependencies

- Requires a PreviewService (created if missing).
- Consumes `ctx.services["hit"]` for generic hover preview when enabled.

## Lifecycle

- on_enter: creates preview service and hover channels.
- on_exit: hides all channels.
- on_mouse_event: updates hover channels from `hit`.
- on_draw: draws all channels.

## Notes

- Typically used by states that rely on `hit_info` (legacy or non‑gadget).
- Point radius can be updated via `apply_point_radius(ctx)`.

## See Also

- [Channels](state/channels.md)
- [Tool Context](state/tool_context.md)
- [State Pipeline](state/state_pipeline.md)

## Navigation

- [State Index](state/index.md)
- [Wiki Index](Home.md)
