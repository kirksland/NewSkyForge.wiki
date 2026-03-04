# SkyForge Palette HDA Documentation

Short technical reference for:

- `custom_palette_hda.py`
- `simple_menu_hda.py`

Goal:

- build a JSON-driven custom menu
- list HDA and utility tools
- let the user compose the menu with drag and drop
- execute shelf tools
- create HDA nodes in Houdini


## Quick Index

- [Overview](#overview)
- [JSON Format](#json-format)
- [custom_palette_hda.py](#custom_palette_hdapy)
- [Source Discovery](#source-discovery)
- [HDA and Tool Discovery](#hda-and-tool-discovery)
- [Menu Editing](#menu-editing)
- [simple_menu_hda.py](#simple_menu_hdapy)
- [Runtime Behavior](#runtime-behavior)
- [Summary](#summary)


## Overview

The system is split into two parts:

- `custom_palette_hda.py`
  - editor
- `simple_menu_hda.py`
  - runtime menu

`custom_palette_hda.py` builds and saves the menu structure.  
`simple_menu_hda.py` reads that structure and executes it.


## JSON Format

The JSON file is stored at:

- `$HOUDINI_USER_PREF_DIR/skyforge_menu_hda.json`

Structure:

```json
{
  "menu": [
    "header:SkyForge",
    "submenu_start:Modeling",
    "hda:justi::sop_forge_edge_loop::1.0",
    "shelf:SF_reload_python",
    "submenu_end",
    "separator"
  ],
  "sources": {
    "shelf_names": ["skyforge_sh"],
    "tool_menu_prefixes": ["skyforge"]
  }
}
```

Supported `action_id` values:

- `hda:<node_type_name>`
- `shelf:<tool_name>`
- `header:<text>`
- `separator`
- `submenu_start:<text>`
- `submenu_end`


## `custom_palette_hda.py`

### Role

The editor UI has three columns:

- `Menu`
- `HDA`
- `Tools`

`HDA` and `Tools` are source lists.  
`Menu` is the final ordered list written to JSON.


### Source Discovery

Source discovery is driven by `sources` in the JSON:

- `sources["shelf_names"]`
- `sources["tool_menu_prefixes"]`

Mechanic:

- shelf tools are scanned from the listed shelf tabs
- tools are also scanned from all Houdini tools whose `toolMenuLocations()` starts with one of the configured prefixes

The UI exposes this through the compact source drop-down:

- `Add Shelf Tab`
- `Add Tool Prefix`

When a source is added:

- the HDA / Tools catalog is rebuilt immediately
- the source config is saved back into JSON


### HDA and Tool Discovery

HDA discovery:

- iterate through loaded Houdini node types
- keep categories such as `SOP`, `OBJ`, `VOP`, `ROP`, `COP`, `LOP`
- use `definition().libraryFilePath()`
- keep only definitions that belong to the SkyForge package path

Tool discovery:

- scan configured shelves
- scan tools matching configured `toolMenuLocations()` prefixes

Wrapper filtering:

- if a tool script looks like `soptoolutils.genericTool(kwargs, "...")`
- it is treated as an HDA wrapper
- it is not shown in `Tools`
- its menu path is reused to classify the matching HDA in `HDA`

Fallback grouping:

- if a tool has no `toolMenuLocations()`
- the shelf tab label is used as the group name when available


### Categorization

`HDA` and `Tools` are shown as `QTreeWidget` trees.

Grouping is based on:

- `tool.toolMenuLocations()`

So a path like:

- `skyforge/modeling/loops`

becomes a nested tree:

- `skyforge`
- `modeling`
- `loops`

Leaves in the tree are draggable into the `Menu` list.


### Menu Editing

The `Menu` column is a flat `QListWidget`.

It supports:

- drag from `HDA` / `Tools`
- internal reordering
- double-click to remove

Extra structure is inserted through the `Insert` menu:

- `Add Header`
- `Add Separator`
- `Add Submenu Start`
- `Add Submenu End`

These insert JSON markers directly into the list.


### Visual Menu Structure

The `Menu` list has a structural preview layer:

- items inside a submenu are indented
- normal entries inside a submenu get a `-` prefix
- `submenu_start` and `submenu_end` have a distinct visual style
- `header` and `separator` also reflect submenu depth

This is only an editor-side preview.  
The actual structure still comes from the flat JSON markers.


### Singleton Window

The editor is designed as a singleton:

- global reference `_SKYFORGE_EDITOR_REF`
- stable `objectName`
- lookup in `QApplication.topLevelWidgets()`

This prevents duplicate windows, including after reloads.


## `simple_menu_hda.py`

### Role

The runtime script:

- reads the JSON
- builds a `QMenu`
- renders structure
- executes actions


### Runtime Behavior

For each `menu` entry:

- `header:...`
  - non-interactive label
- `separator`
  - visual separator
- `submenu_start:...`
  - opens a submenu level
- `submenu_end`
  - closes the current submenu level
- `shelf:...`
  - clickable utility action
- `hda:...`
  - clickable node-creation action

Submenus are built with an internal menu stack, so nested submenus are supported.


### Shelf Tools

For `shelf:<tool_name>`:

- retrieve the shelf tool
- read its script
- execute it with `exec`

The script injects a best-effort `kwargs`:

- if possible, a `SceneViewer` is passed in `kwargs["pane"]`
- otherwise a minimal context is used


### HDA Creation

For `hda:<node_type_name>`:

- resolve the Houdini node type
- branch depending on whether it is SOP or not

SOP case:

- call `soptoolutils.genericTool(...)`
- force a real `SceneViewer` in `kwargs["pane"]`
- build a synthetic selection tuple:
  - active SOP network
  - current node if available
  - otherwise display node
- pass `(container, [], selectednode)` into `selection=...`

This is meant to preserve Houdini’s native SOP tool behavior and encourage auto-connection to the current working node.

Non-SOP case:

- fallback to `parent.createNode(node_type_name)`


## Typical Workflow

1. Open `custom_palette_hda.py`
2. Add sources if needed
3. Drag HDA / Tools into `Menu`
4. Insert headers, separators, or submenu markers if needed
5. Reorder
6. Save
7. Open `simple_menu_hda.py`
8. Use the resulting menu


## Summary

- `custom_palette_hda.py` is the editor
- `simple_menu_hda.py` is the runtime
- HDA and Tools are discovered from configurable sources
- HDA wrappers are filtered out of the `Tools` column
- grouping is based on `toolMenuLocations()`
- menu structure is stored as flat JSON markers
- submenus are supported both in the editor preview and at runtime

