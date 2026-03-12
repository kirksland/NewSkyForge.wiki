# Channels

## Purpose

Explain preview channels and how features share a PreviewService instance.

## PreviewService Overview

PreviewService owns named channels for drawables.
Each channel is one of:
- line
- point
- face

## Channel Lifecycle

- ensure_* creates or updates a channel (line/point/face).
- set_* updates the channel geometry or indices.
- hide hides a channel without deleting it.
- draw_* renders the channel on a draw handle.

## Shared Service Pattern

- The PreviewService is stored in `ctx.services["preview"]`.
- Features reuse the same service and define their own channel names.
- Channel names should be stable and unique within a state.

## Why Channels Matter

- They isolate visuals per feature without duplicating draw handles.
- They keep previews cheap: hide/show instead of rebuilding every frame.

## Notes

- A channel is not visible until it has geometry and is shown.
- Always hide channels on feature exit to avoid stale visuals.

## See Also

- [Preview Feature](state-preview-feature)
- [Hover Draw Feature](state-hover-draw-feature)
- [A* Turn Feature](state-astar-turn-feature)
- [Transversal Loop Feature](state-transversal-loop-feature)

## Navigation

- [State Index](state-index)
- [Wiki Index](Home)
