# SkyForge — Code & Architecture Conventions

This document defines the **coding, architecture, and design conventions** used in the SkyForge Python package.

The goal is to:
- keep the codebase **maintainable and predictable**,
- make refactors **safe and incremental**,
- avoid turning viewer states into unmanageable “god tools”,
- clearly separate **interaction logic** from **core functionality**.

These rules are intentionally **pragmatic** and tailored to SkyForge’s use case: interactive tools, viewer states, and geometry workflows in Houdini.

---

## 1. High-Level Architecture

SkyForge follows a **layered responsibility model**:

- **Viewer States**
  - Orchestrate user interaction and UX
  - Handle input, modes, tool states, and UI flow
  - Call into `forge_*` modules to perform actual work
  - Should not contain complex geometry or math logic

- **`forge_*` modules**
  - Contain **pure logic and services**
  - No UI, no viewer state assumptions
  - Expose **small, reusable building blocks**
  - Are designed to be shared across multiple tools

- **`dev` module**
  - Contains development-only helpers (debug, reload, experiments)
  - Not part of the runtime or stable API
  - Must not be depended on by production tools

---

## 2. Responsibility Split

**Rule of thumb:**

> Viewer States **decide what happens**.  
> `forge_*` modules **do the work**.

- Viewer States:
  - Manage interaction state (drag, cut sessions, modes, selection)
  - Manage undo scopes and preview vs commit flow
  - Convert user intent into calls to services

- `forge_*` modules:
  - Implement geometry operations
  - Implement math / axis logic
  - Implement storage and synchronization
  - Implement drawing primitives
  - Must remain **tool-agnostic**

---

## 3. Function & API Design

- Functions should be:
  - **Small**
  - **Single-purpose**
  - **Predictable**
  - **Stateless** whenever possible

- Prefer:
  - `apply_delta_to_points(geo, points, delta)`
  - over large “do everything” functions

- Avoid:
  - hidden side effects
  - implicit global state
  - tight coupling to viewer state internals

- Public APIs should:
  - live in `__init__.py` of each module
  - be explicit about what is considered stable and reusable

---

## 4. Naming Conventions

- Modules: `forge_mesh`, `forge_motion`, `forge_store`, `forge_draw`, `forge_core`
- Functions: `snake_case`
- Classes: `PascalCase`
- Private/internal attributes: prefixed with `_`
- Constants: `UPPER_CASE`

Examples:
- `ForgeStashSession`
- `apply_delta_to_points`
- `_cut_active`
- `LOOPCUT_SPEC_PARM`

---

## 5. Preview vs Commit (Undo Rules)

SkyForge tools must follow a strict **preview vs commit** model:

- **Preview**
  - Can update live
  - Must be **non-undoable**
  - Used for interactive feedback (dragging, hovering, live spec updates)

- **Commit**
  - Happens on explicit user validation (e.g. mouse release)
  - Must create **exactly one undo step**
  - Must produce a stable, committed result

- **Command-like parameters** (e.g. `edgeloop_spec`)
  - Are **transient**
  - Must be cleared in a **non-undoable** way
  - Must never be restored by redo

---

## 6. Geometry & Data Ownership

- The **stash** is the source of truth for committed geometry
- Viewer States operate on a local `edit_geo`
- Changes are:
  - previewed locally
  - then pushed to the stash on commit
- `forge_store` is responsible for:
  - synchronization
  - undo/redo detection
  - resync after external changes

---

## 7. Viewer State Design Rules

- Avoid “god functions” where possible
- Split large interaction handlers into:
  - start / update / commit phases
- Keep viewer state code focused on:
  - control flow
  - interaction state
  - UX decisions
- Move reusable logic into `forge_*` modules as soon as it appears in more than one tool

---

## 8. Development Utilities (`dev`)

- The `dev` module:
  - is for **development only**
  - can contain reload helpers, debug tools, experiments
  - must not be used by production logic
- If a helper becomes stable and useful:
  - move it to an appropriate `forge_*` module

---

## 9. Refactoring Rules

- Refactors should:
  - preserve behavior first
  - improve structure second
- Prefer:
  - small, incremental refactors
  - clear commit messages
  - one conceptual change per commit
- Before large refactors:
  - document current behavior
  - stabilize the tool
  - only then restructure

---

## 10. Philosophy

- SkyForge is a **toolkit**, not a monolith.
- Viewer States are **experiments and orchestration layers**.
- `forge_*` modules are the **engine room**.
- Clarity, separation of concerns, and predictability are more important than cleverness.
