# SkyForge Overview

SkyForge is a Houdini package for building and using advanced interactive tools on top of Houdini.

It combines:

- custom Houdini UI integration
- interactive Viewer States
- reusable Python helper modules
- a native C++ topology core
- a large HDA library

The package is closer to a tool framework than a single toolset.


## What It Does

In practice, SkyForge gives you:

- custom shelves and popup menus
- configurable tool launchers
- interactive viewport workflows
- HDA-based execution blocks
- reusable geometry / topology helpers

It is meant to make complex Houdini tools easier to structure, reuse, and extend.


## Main Layers

### Houdini UI Layer

Files under [tools](/c:/Users/justi/Documents/houdini21.0/packages/SkyForge/tools) and [desktop](/c:/Users/justi/Documents/houdini21.0/packages/SkyForge/desktop) integrate SkyForge into Houdini through:

- shelf tools
- popup/context menus
- menu launchers
- desktop presets

This includes both older menu scripts like [forgeMenu.py](/c:/Users/justi/Documents/houdini21.0/packages/SkyForge/tools/forgeMenu.py) and the newer JSON-driven menu system built around:

- [custom_palette_hda.py](/c:/Users/justi/Documents/houdini21.0/packages/SkyForge/python/skyforge/forge_tools/custom_palette_hda.py)
- [simple_menu_hda.py](/c:/Users/justi/Documents/houdini21.0/packages/SkyForge/python/skyforge/forge_tools/simple_menu_hda.py)


### Python Package Layer

The main Python package is [python/skyforge](/c:/Users/justi/Documents/houdini21.0/packages/SkyForge/python/skyforge).

Its subpackages are split by role:

- `forge_mesh`
  - mesh and topology helpers
- `forge_motion`
  - axis, frame, and movement helpers for interactive tools
- `forge_draw`
  - viewport drawables and visual feedback helpers
- `forge_store`
  - stash and temporary geometry state helpers
- `forge_tools`
  - menu and tool orchestration
- `forge_core`
  - small shared base helpers

This is the main reusable scripting layer of the package.


### Viewer State Layer

The [viewerState](/c:/Users/justi/Documents/houdini21.0/packages/SkyForge/viewerState) folder contains interactive Houdini Viewer States such as:

- `flying_selector`
- `pyd_loop`
- `polypenv2`

This is where SkyForge handles:

- direct viewport input
- preview drawing
- stateful interaction
- selection-driven workflows

This is the package’s main interaction layer.


### Native C++ Core

The native core lives in:

- [cpp/skyforge_core/src/skyforge_core.cpp](/c:/Users/justi/Documents/houdini21.0/packages/SkyForge/cpp/skyforge_core/src/skyforge_core.cpp)
- [python/skyforge/skyforge_core.pyd](/c:/Users/justi/Documents/houdini21.0/packages/SkyForge/python/skyforge/skyforge_core.pyd)

This core exposes a `HalfEdgeMesh` Python type.

Its role is to provide fast topology operations that are more suitable for compiled code than pure Python.

The current C++ core includes:

- half-edge mesh construction from faces or compact vertex arrays
- direct half-edge accessors:
  - `pt_hedge`
  - `next`
  - `prev`
  - `twin`
  - `equiv_next`
  - `src`
  - `dst`
- traversal helpers:
  - `face_loop`
  - `vertex_ring_src`
  - `vertex_ring_dst`
- loop extraction helpers:
  - `edge_loop_quad`
  - `edge_loop_roll`
- pathfinding:
  - `astar_turn`

So this is not just a generic “compiled extension”: it is specifically a topology-oriented half-edge engine used to support loop, traversal, and path selection logic.


### HDA Library

The package ships a substantial HDA collection under [hda](/c:/Users/justi/Documents/houdini21.0/packages/SkyForge/hda).

This includes assets across multiple contexts:

- SOP
- VOP
- DOP
- LOP

There are also many backups and legacy assets under:

- `hda/backup`
- `OLD/hda`

So SkyForge is both code and a long-lived HDA library.


### Legacy Layer

The older [python/sForge](/c:/Users/justi/Documents/houdini21.0/packages/SkyForge/python/sForge) package is still present.

It appears to support older menu, toolkit, and package-management workflows.

The newer `skyforge` namespace appears to be the current direction, while `sForge` remains for compatibility with existing tools.


## Current Direction

The package appears to be moving toward:

- clearer separation between interaction, logic, and execution
- a cleaner `skyforge` Python namespace
- stronger use of reusable modules by responsibility
- more structured menu and tool orchestration

The newer palette/menu system is a good example of that direction: it turns the tool layer into a configurable front-end over the wider SkyForge ecosystem.


## Summary

SkyForge is a layered Houdini framework that combines:

- custom UI integration
- interactive Viewer States
- Python helper modules
- a C++ half-edge topology core
- a broad HDA library

Its purpose is to provide a structured base for building, organizing, and using advanced Houdini tools.

