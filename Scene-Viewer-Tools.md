# SkyForge - Modular Viewer State (A* Turn)

## Why This Refactor Exists
`pyd_loop.py` was doing too many jobs in one place:
- edge raycast/picking
- A* turn path logic
- preview drawing
- commit to parms
- lifecycle glue (`onEnter`, `onSelection`, `onMouseEvent`, `onDraw`)

This made the file harder to scale when adding new features.  
The goal is to move to a **modular viewer state architecture** where each feature owns its full behavior and the central state only orchestrates callbacks.

## Intent
Build a reusable pattern for Houdini Viewer States:
- one central state bound to `ViewerStateTemplate`
- many feature classes in Python modules
- shared runtime context (geo, mesh, intersector, parms)
- easy to add/remove/swap features without rewriting the whole state

This keeps feature logic cohesive, testable, and reusable across tools.

## What Was Implemented

### New Central Test State
- `SkyForge/viewerState/pyd_loop_modular.py`

This is a new state created to validate the modular pattern.  
It delegates all behavior to an active feature class.

### New Feature Framework (Python package)
- `SkyForge/python/skyforge/forge_states/feature_base.py`
- `SkyForge/python/skyforge/forge_states/context.py`
- `SkyForge/python/skyforge/forge_states/features/astar_turn_feature.py`
- `SkyForge/python/skyforge/forge_states/__init__.py`
- `SkyForge/python/skyforge/forge_states/features/__init__.py`

### Package Export Update
- `SkyForge/python/skyforge/__init__.py`

`forge_states` is now part of `skyforge.__all__`.

## Architecture

### 1) Central State = Orchestrator
`pyd_loop_modular.State`:
- creates a shared `ViewerContext`
- registers features in a dict
- routes Houdini callbacks to active feature:
  - `onEnter`
  - `onExit`
  - `onMouseEvent`
  - `onSelection`
  - `onStartSelection`
  - `onStopSelection`
  - `onDraw`

No A* business logic lives here.

### 2) ViewerContext = Shared Runtime
`ViewerContext` centralizes:
- node + geometry access
- mesh rebuild cache by topology id
- `GeometryIntersector`
- parm access (`grstr`)
- common mesh helpers:
  - edge `(p0,p1) -> hedge`
  - hedges -> Houdini edge group string

This removes duplicated plumbing from features.

### 3) Feature Class = Full Feature Logic
`AstarTurnFeature` owns:
- start edge lifecycle
- hover preview computation
- commit behavior
- optional initialization from `basegroup`
- drawing its preview drawable

This is the unit you can reuse or replace.

## Current User Flow in Modular Test State
1. Select or click an edge to set start.
2. Hover another edge to preview A* turn path (yellow drawable).
3. Click to commit result to `grstr`.
4. State resets to await a new start.

## Why This Is Better
- **Single responsibility**: orchestration vs feature logic is separated.
- **Scalability**: add new features without bloating a single file.
- **Reusability**: feature modules can be reused in other viewer states.
- **Maintainability**: easier debugging and targeted refactors.
- **Safer iteration**: new experimental behavior can live in a dedicated feature file.

## Technical Notes
- This is a new test state; existing `pyd_loop.py` remains available.
- Python syntax was validated after creation.
- C++ core improvements to `astar_turn` were done separately:
  - support for goal orientation check (`goal` and `goal twin`)
  - updated build id in `skyforge_core.cpp`

## Recommended Next Steps
1. Bind `pyd_loop_modular` in a test HDA and validate UX in Houdini.
2. Extract more reusable helpers from `AstarTurnFeature` into focused modules if needed.
3. Add more features using the same `ViewerFeature` interface.
4. Once stable, migrate production `pyd_loop.py` to the modular framework.

## Summary
This change establishes a clear foundation for **modular, reusable Viewer State development** in SkyForge:
- central callback router
- shared context
- independent feature classes

It is designed to keep future feature growth clean instead of monolithic.
