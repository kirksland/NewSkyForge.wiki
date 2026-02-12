# Architecture

SkyForge is built around a clear separation of concerns between:

1. User Interaction (Scene Viewer / Python Viewer States)
2. Tool Logic (forge_core, forge_mesh, forge_motion)
3. Visualization (forge_draw)
4. State & Data (forge_store)

---

## High-Level Flow

Typical flow for an interactive tool:

Viewer State (input, events, UI)
        ↓
Core / Mesh / Motion (logic, operations, constraints)
        ↓
Store (state, stash, cache, history)
        ↓
Draw (guides, overlays, visual feedback)
        ↓
Scene Viewer (user sees and interacts again)

---

## Why This Separation?

This architecture allows:

- Cleaner code
- Easier debugging
- Reusable logic outside of Viewer States
- Lighter, more readable Viewer States
- Independent evolution of:
  - Interaction layer
  - Geometry logic
  - Visualization
  - Data management

---

## Viewer States as Orchestrators

In SkyForge, Python Viewer States should:

- Handle user input (mouse, keyboard, selections)
- Decide *what* happens
- Delegate *how* it happens to:
  - forge_core
  - forge_mesh
  - forge_motion
- Ask forge_draw to display feedback
- Ask forge_store to save or restore state

They should **not** contain heavy business logic.

---

## Long-Term Vision

This architecture is designed to support:

- Interactive modeling tools
- Retopology workflows
- Gesture-based viewport tools
- A small pipeline layer (batch render, USD export, publishing tools)

While keeping the codebase:
- Modular
- Maintainable
- Extensible
