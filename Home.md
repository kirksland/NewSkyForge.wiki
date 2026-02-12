# SkyForge Wiki

Welcome to the **SkyForge** documentation.

SkyForge is a Python-based project for **SideFX Houdini** focused on building
**interactive Scene Viewer tools** using Python Viewer States, with a strong emphasis on:

- Modeling tools
- Retopology workflows
- Viewport interaction and feedback
- A small, modular pipeline layer (batch rendering, USD export, etc.)

This wiki is meant to:
- Document the project architecture and structure
- Serve as a development guide
- Describe the design goals of the tools
- Keep track of technical decisions and workflows

> Current status: SkyForge is in a **foundation phase**.  
> The core architecture and modules are being set up.  
> The main modeling and retopo tools will be built on top of this base.

---

## Project Goals

- Build **interactive modeling and retopo tools** directly in the Scene Viewer
- Favor a **gesture-based, visual workflow** (click, drag, snap, draw, guide)
- Use **Python Viewer States** as the main interaction layer
- Keep a **modular and extensible architecture**
- Provide a small **pipeline layer** for batch render and USD export
- Serve as a **portfolio / R&D project** around Houdini tool development

---

## Scope

SkyForge is not meant to be a full production framework.
It is primarily:

- A technical and artistic R&D project
- A playground for tool design in Houdini
- A showcase of:
  - Python Viewer States
  - Viewport UX
  - Tool architecture
  - Pipeline-oriented utilities
