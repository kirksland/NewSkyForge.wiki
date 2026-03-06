# SkyForge - Architecture Overview (Viewer States)

## Intent
Today’s work established a reusable architecture for interactive Viewer States in SkyForge.

The goal is to avoid monolithic state files and instead separate:
- event orchestration
- shared runtime services
- feature behavior
- visual style constants

This enables cleaner growth when adding tools and interaction modes.

## Architectural Layers

### 1) Orchestrator Layer
**Responsibility:** route Houdini callbacks and compose features.

Typical concerns:
- receive `onEnter/onExit/onMouseEvent/onKeyEvent/onDraw/...`
- detect global input chords
- call the right feature API
- coordinate reset/commit flows

The orchestrator should stay thin and avoid embedding heavy tool logic.

---

### 2) Shared Context Layer
**Responsibility:** provide common runtime infrastructure to all features.

Provided services include:
- node/geometry access
- intersector setup
- mesh rebuild/caching by topology id
- shared conversion helpers (edge/half-edge, string formatting)

This layer removes duplicated plumbing from each feature.

---

### 3) Feature Layer
**Responsibility:** encapsulate one interaction behavior end-to-end.

A feature can own:
- pick/preview/commit logic
- local session state
- dedicated drawables
- optional feature-specific key handling

Features are composable and replaceable.  
New behaviors are added as new feature classes, not by inflating the orchestrator.

---

### 4) Style Layer
**Responsibility:** centralize visual constants.

Shared constants (colors, line widths, etc.) are defined once and reused by features.

Benefits:
- consistent look across tools
- easier visual tuning
- no scattered hardcoded values

## Core Design Principles

1. **Single responsibility**
- orchestrator routes
- context serves infrastructure
- features implement behaviors

2. **Composition over monolith**
- combine multiple features under one state
- keep each feature independently maintainable

3. **State isolation**
- feature runtime data stays local to the feature
- shared data only through context API

4. **Explicit contracts**
- features expose small public methods used by orchestrator
- callback handling and command-style methods are clearly separated

5. **Non-destructive iteration**
- behavior can be changed at orchestration level without rewriting topology algorithms
- core C++ algorithms remain focused on geometry/path computation

## Interaction Flow Model

High level flow:
1. Orchestrator receives event.
2. It resolves intent (global chord/state).
3. It calls feature method(s).
4. Feature updates drawables/params through context.
5. Orchestrator stays stateless regarding feature internals.

This pattern scales well when the number of gestures and modes grows.

## Folder-Level Organization

Recommended structure:

- `viewerState/`
  - orchestrator states (thin)
- `python/skyforge/forge_states/`
  - `context.py` (shared services)
  - `feature_base.py` (feature contract)
  - `features/` (feature implementations)
  - `style.py` (visual constants)

This keeps runtime interaction code close together while preserving boundaries.

## Relationship with C++ Core

C++ (`skyforge_core`) handles algorithmic heavy work:
- pathfinding/topology traversal
- low-level mesh operations

Python architecture handles:
- interaction semantics
- mode routing
- session behavior
- UI drawables and parameter writes

This split is intentional and should remain.

## Why This Matters

Without this architecture, adding one new gesture/mode tends to create:
- callback sprawl
- duplicated helpers
- fragile state coupling

With this architecture, adding a feature is mostly:
1. implement a feature class
2. expose minimal public methods
3. wire orchestrator routing
4. reuse context and style

That is the core framework introduced today.
