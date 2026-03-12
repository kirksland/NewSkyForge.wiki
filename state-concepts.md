Central list of the key concepts that make the modular viewer state pipeline work.

## Feature

Small, focused unit of interaction with optional hooks:
- on_enter, on_exit, on_draw
- on_mouse_event, on_key_event
- handle_menu_action

## Dispatcher

FeatureHub is the ordered dispatcher that forwards viewer-state callbacks.
It is best-effort and never throws to the caller.

## Context

ToolContext is the shared runtime data bus.
It caches geometry, handles editable stash sessions, and stores services.

## Services

Services are named shared objects in `ctx.services`.
They are the only supported way for features to share data.

## Hover First

Hover is the base signal. Action features depend on hover outputs.
Always update hover before action features in onMouseEvent.

## Preview Channels

PreviewService channels are named drawables.
They are cheap to update and must be hidden on exit.

## Topology Awareness

`ensure_mesh()` only rebuilds on topology changes.
Call it whenever the topology might have changed.

## Commit Discipline

Never mutate geometry directly without push/commit.
Always commit changes through `ctx.push_edit_geo()`.


```mermaid
graph TD

ViewerState --> FeatureHub
FeatureHub --> HoverFeature
FeatureHub --> AstarTurnFeature
FeatureHub --> TransversalLoopFeature

HoverFeature --> ctx_hover
AstarTurnFeature --> ctx_hover
TransversalLoopFeature --> ctx_hover
```


## See Also

- [State Pipeline](state-state-pipeline)
- [Tool Context](state-tool-context)
- [Dispatcher](state-dispatcher)
- [Channels](state-channels)

## Navigation

- [State Index](state-index)
- [Wiki Index](Home)
