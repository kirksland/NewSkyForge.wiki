# SkyForge Modular Viewer State API (Draft)

## Purpose
Define a stable, reusable API for modular Houdini Viewer States in SkyForge.

This document formalizes the workflow currently tested with:
- `pyd_loop_modular` (central orchestrator)
- `AstarTurnFeature`
- `TransversalLoopFeature`

The objective is to make feature development predictable, composable, and maintainable.

## Design Goals
- Separate orchestration from feature logic.
- Keep feature modules self-contained and reusable.
- Provide shared runtime services via a context object.
- Allow feature switching at runtime without state corruption.
- Standardize event contracts (`on_enter`, `on_mouse_event`, etc.).

## Core Components

### 1) Orchestrator State
Single class bound to `hou.ViewerStateTemplate`.

Responsibilities:
- Build and own `ViewerContext`.
- Register features.
- Route Houdini callbacks to active feature.
- Handle feature switching and lifecycle transitions.

Non-responsibilities:
- Mesh/path business logic.
- Feature-specific preview drawing behavior.

### 2) ViewerContext
Shared runtime object injected into features.

Responsibilities:
- Access node/geometry/parameters.
- Cache mesh/intersector rebuilds.
- Provide common conversion helpers.
- Offer common utilities to avoid duplicated plumbing.

### 3) ViewerFeature Interface
Each feature implements the same contract.

Responsibilities:
- Own end-to-end behavior for one interaction mode.
- Manage its own ephemeral runtime state and drawables.
- Return event handling decisions to orchestrator.

## Public Interface

## `ViewerFeature` contract
```python
class ViewerFeature:
    name: str = "base"

    def on_enter(self, ctx, kwargs): ...
    def on_exit(self, ctx, kwargs): ...

    def on_mouse_event(self, ctx, kwargs) -> bool: ...
    def on_selection(self, ctx, kwargs) -> bool: ...
    def on_start_selection(self, ctx, kwargs): ...
    def on_stop_selection(self, ctx, kwargs): ...
    def on_draw(self, ctx, kwargs): ...
```

### Return value semantics
- `True`: feature consumed the event.
- `False`: event not consumed; orchestrator may continue fallback handling.

## `ViewerContext` minimum API
```python
class ViewerContext:
    scene_viewer
    node
    geometry
    gi                  # GeometryIntersector
    mesh                # HalfEdgeMesh
    parm_string         # e.g. node.parm("grstr")

    def set_node(self, node): ...
    def ensure_geo(self): ...
    def ensure_mesh(self): ...

    def edge_to_hedge(self, p0: int, p1: int) -> int: ...
    def hedges_to_group_string(self, hedges: list[int]) -> str: ...
```

## Orchestrator Contract

### Feature registry
```python
self.features = {
    "astar_turn": AstarTurnFeature(),
    "transversal_loop": TransversalLoopFeature(),
}
self.active_feature_name = "astar_turn"
```

### Callback routing
Each Houdini callback delegates to active feature after `ctx.ensure_mesh()` where needed.

### Feature switching
Switching must call:
1. `old_feature.on_exit(ctx, kwargs)`
2. mutate `active_feature_name`
3. `new_feature.on_enter(ctx, kwargs)`

This prevents preview/drawable leakage across modes.

## Recommended Conventions

### Naming
- Package: `skyforge.forge_states`
- Base: `feature_base.py`
- Shared runtime: `context.py`
- Feature modules: `features/<feature_name>_feature.py`

### Feature purity
- Keep feature business logic inside feature module.
- Use `ViewerContext` for shared infra only.
- Avoid reaching into orchestrator internals from feature code.

### Drawable ownership
- Feature that creates drawable must hide/cleanup it in `on_exit`.
- Drawables should be namespaced per feature (unique drawable ids).

### Parm writes
- Commit writes should happen only at explicit commit points.
- Live preview should avoid destructive parm side effects when possible.

## Event Flow Pattern (Reference)

### Typical 2-step interaction feature
1. `on_selection`: initialize seed from first selected edge.
2. `on_mouse_event(Located)`: update preview from hover target.
3. `on_mouse_event(Start + LMB)`: commit.
4. `on_draw`: draw current preview.

### Stateless selection-driven feature
1. `on_selection`: compute result immediately from first selected edge.
2. optional preview update.
3. commit result.

This is the current pattern used by `TransversalLoopFeature`.

## Stability Levels
- `feature_base.ViewerFeature`: intended stable.
- `context.ViewerContext`: stable core, extensible surface.
- feature internals: intentionally flexible.

Breaking changes to stable APIs should increment an internal API version tag.

## Suggested API Version Tag
Add in `skyforge.forge_states`:
```python
API_VERSION = "0.1.0"
```

Use it to gate future migrations.

## Testing Strategy
- Syntax checks for each feature module.
- Houdini runtime smoke tests:
  - enter/exit state
  - switch features
  - selection + mouse path
  - drawables cleanly hide on switch/exit
- Functional assertions:
  - expected parm output (`grstr`)
  - no stale preview after mode switch

## Migration Plan to Production
1. Keep `pyd_loop_modular` as testbed.
2. Port existing `pyd_loop` behaviors into feature modules.
3. Validate feature parity in Houdini.
4. Switch production state to orchestrator architecture.
5. Remove legacy duplicated helpers from monolithic state.

## Minimal Example: New Feature Checklist
- Create `features/my_feature.py` implementing `ViewerFeature`.
- Add it to `features/__init__.py`.
- Register it in orchestrator feature dict.
- Add optional switch binding (key/menu).
- Ensure `on_exit` hides drawables and clears transient state.
- Document its input/commit behavior.

---
This API draft is intended as the baseline for reusable SkyForge Viewer State development.
