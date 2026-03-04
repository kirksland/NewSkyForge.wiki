# SkyForge Palette HDA Documentation

The goal is to provide a JSON-driven custom menu that can:

- list and organize HDAs
- list utility shelf tools
- build a user menu through drag and drop
- execute shelf tools
- create HDAs directly inside Houdini
- structure menu entries with headers, separators, and nested submenus


## Glossary / Quick Index

- `HDA`
  - A Houdini Digital Asset node type, referenced here as `hda:<node_type_name>`.
- `Shelf Tool`
  - A Houdini UI tool button, referenced here as `shelf:<tool_name>`.
- `action_id`
  - A string token stored in the JSON menu, used by the runtime to decide what to build or execute.
- `tab submenu path`
  - The hierarchy path from `tool.toolMenuLocations()`, used to group entries in the editor trees.
- `submenu markers`
  - Flat JSON markers used to define nested menus: `submenu_start:<label>` and `submenu_end`.

Quick links:

- [Overview](#overview)
- [custom_palette_hda.py](#1-custom_palette_hdapy)
- [Configuration File](#configuration-file)
- [Supported Action Types](#supported-action-types)
- [Dynamic Source Configuration](#dynamic-source-configuration)
- [Menu Column Behavior](#menu-column-behavior)
- [Visual Structure in the Menu Column](#visual-structure-in-the-menu-column)
- [simple_menu_hda.py](#2-simple_menu_hdapy)
- [Menu Rendering](#menu-rendering)
- [Building a Submenu](#building-a-submenu)
- [Known Limitations](#known-limitations)
- [Summary](#summary)


## Overview

The system is split into two layers:

- `custom_palette_hda.py`: configuration editor
- `simple_menu_hda.py`: runtime executor

The first script is used to build the menu structure.  
The second script reads that structure and displays the final menu.


## 1. `custom_palette_hda.py`

### Role

`custom_palette_hda.py` is the palette editor.

It builds a PySide UI with:

- a `Menu` column: the final list that will be saved into JSON
- an `HDA` column: available assets
- a `Tools` column: utility shelf tools

The user can drag and drop items from `HDA` or `Tools` into `Menu`, then save the result.


### Configuration File

The JSON file is stored at:

- `$HOUDINI_USER_PREF_DIR/skyforge_menu_hda.json`

The format is now:

```json
{
  "menu": [
    "header:SkyForge",
    "submenu_start:Modeling",
    "hda:justi::sop_forge_edge_loop::1.0",
    "hda:justi::sop_forge_edge_flow::1.0",
    "submenu_end",
    "separator",
    "shelf:SF_reload_python"
  ],
  "sources": {
    "shelf_names": ["skyforge_sh"],
    "tool_menu_prefixes": ["skyforge"]
  }
}
```


### Supported Action Types

Entries in the JSON are `action_id` strings.

Possible values:

- `hda:<node_type_name>`
- `shelf:<tool_name>`
- `separator`
- `header:<text>`
- `submenu_start:<text>`
- `submenu_end`

Examples:

- `hda:justi::sop_forge_edge_flow::1.0`
- `shelf:SF_reload_python`
- `separator`
- `header:Modeling`
- `submenu_start:Selection`
- `submenu_end`


### How HDAs Are Detected

HDAs are listed through the node types currently loaded in Houdini.

The script:

- iterates through several categories (`SOP`, `OBJ`, `VOP`, `ROP`, `COP`, `LOP`)
- retrieves the `definition()` for each node type
- checks that the `libraryFilePath()` belongs to the SkyForge package

This keeps the `HDA` column limited to assets provided by the package.


### How Shelf Tools Are Detected

Tools are collected from two configurable source lists:

- `sources["shelf_names"]`
- `sources["tool_menu_prefixes"]`

By default:

- `shelf_names = ["skyforge_sh"]`
- `tool_menu_prefixes = ["skyforge"]`

The script:

- scans the explicit shelf tabs listed in `shelf_names`
- scans all Houdini tools whose `toolMenuLocations()` starts with one of the configured prefixes

This means the source scope is no longer hardcoded in Python constants. It is part of the saved JSON config.


### Dynamic Source Configuration

The palette includes a compact source menu (a drop-down button with a down arrow).

From this menu, the user can:

- add a new shelf tab source
- add a new `toolMenuLocations()` prefix source

When a source is added:

- the HDA / Tools catalog is rebuilt immediately
- the source lists are preserved in the JSON on save

The active sources are also displayed in the UI in a compact status label.


### HDA / Tools Separation

The script makes an important distinction between:

- tools that are simple HDA wrappers
- tools that are truly nodeless / utility scripts

To do this, it inspects each tool script and looks for a pattern such as:

```python
soptoolutils.genericTool(kwargs, "foo::bar::1.0")
```

If a tool is an HDA wrapper:

- it does not appear in the `Tools` column
- its `toolMenuLocation` is used to classify the matching HDA in the `HDA` column

If a tool has no `toolMenuLocations()` but comes from an explicitly scanned shelf tab:

- the shelf tab label is used as the fallback group name

This avoids visual duplicates while preserving the correct categorization.


### Categorization / Accordion

The `HDA` and `Tools` columns are displayed as `QTreeWidget` trees.

The hierarchy is built from the tab submenu path, meaning:

- `tool.toolMenuLocations()`

Example:

- `skyforge/modeling/loops`

will be displayed as a hierarchy:

- `skyforge`
- `modeling`
- `loops`

If no menu path exists:

- the shelf tab label is used when available
- otherwise the item falls back to `uncategorized`

Each tree leaf is draggable into the `Menu` column.


### `Menu` Column Behavior

The `Menu` column is a flat `QListWidget` that represents the exact final JSON order.

It supports:

- external drag from the `HDA` and `Tools` trees
- internal reordering
- double-click to remove an item

It can also receive extra structural markers through the `Insert` menu:

- `separator`
- `header:<text>`
- `submenu_start:<text>`
- `submenu_end`


### Visual Structure in the `Menu` Column

The `Menu` column now includes a visual hierarchy layer so submenu structures are readable while editing.

Specifically:

- items inside a submenu are indented
- regular actions inside a submenu get a prefixed `-`
- `submenu_start` entries have a distinct visual treatment
- `submenu_end` entries have their own closing marker style
- `header` entries remain visually distinct and also follow submenu indentation
- `separator` entries also reflect the current submenu depth

This makes it much easier to understand which items belong to a submenu before saving.


### Singleton Window

The palette is designed not to open multiple times.

The script:

- keeps a global `_SKYFORGE_EDITOR_REF`
- assigns a stable `objectName` to the window
- searches for an existing window in `QApplication.topLevelWidgets()`

This keeps the behavior stable even after a Python reload.


## 2. `simple_menu_hda.py`

### Role

`simple_menu_hda.py` is the runtime menu.

It:

- reads the JSON
- builds a `QMenu`
- displays headers / separators / submenus
- executes the clicked actions


### Reading the JSON

The script reads the same file:

- `$HOUDINI_USER_PREF_DIR/skyforge_menu_hda.json`

If the file does not exist, it simply returns:

```json
{ "menu": [] }
```


### Menu Rendering

For each `menu` entry:

- `separator`: adds a visual separator
- `header:...`: adds a non-interactive section label
- `submenu_start:...`: opens a submenu level
- `submenu_end`: closes the current submenu level
- `shelf:...`: adds a clickable action
- `hda:...`: adds a clickable action

Headers are displayed using a custom widget, intentionally different from a normal menu item:

- not hoverable
- not clickable
- visually more subtle than a standard entry

Submenus are built using a menu stack internally, so nested submenus are supported.


### Shelf Tool Execution

For an action:

- `shelf:<tool_name>`

the script:

- retrieves the tool with `hou.shelves.tool(tool_name)`
- reads its Python script
- executes that script through `exec`

The injected `kwargs` uses a best-effort approach:

- if a `SceneViewer` is available, it is injected into `kwargs["pane"]`
- otherwise a minimal `kwargs` is used

This is suitable for utility tools.

For node creation, using `hda:...` is preferable to using a wrapper shelf tool.


### HDA Creation

For an action:

- `hda:<node_type_name>`

the script looks up the matching Houdini node type.

There are two cases:

- SOP HDA
- non-SOP HDA


### Case 1: SOP HDA

For a SOP HDA, the script calls:

```python
soptoolutils.genericTool(...)
```

But it does not just call it blindly.

It forces a context that is close to a real `SceneViewer` launch:

- `kwargs["pane"]` receives a real `hou.SceneViewer`
- a synthetic selection is built

The synthetic selection follows this logic:

- take the active SOP network from the `NetworkEditor`
- first choose the `current` node
- otherwise use `displayNode()`

The script then passes this tuple to `soptoolutils.genericTool()`:

```python
(container, [], selectednode)
```

This matches the `selection=` format expected by `soptoolutils` on the filter path.

Goal:

- encourage automatic connection of the new SOP to the node currently being worked on

A safety fallback also exists:

- if the node is created without input 0 connected
- and a `selectednode` exists
- then input 0 is connected manually


### Case 2: Non-SOP HDA

For other categories (`OBJ`, `ROP`, etc.), the script uses a simple fallback:

- `parent.createNode(node_type_name)`

It then:

- places the node cleanly
- selects it
- re-centers the Network Editor if possible


## User Workflow

### Building the Menu

1. Open `custom_palette_hda.py`
2. Browse the `HDA` and `Tools` trees
3. Drag and drop items into the `Menu` column
4. Use the source menu if you want to expand the scanned shelves or tool prefixes
5. Use the `Insert` menu if you want to add:
   - headers
   - separators
   - submenu start markers
   - submenu end markers
6. Reorder the list
7. Click `Save`


### Building a Submenu

To build a submenu in the `Menu` column:

1. Insert `submenu_start:<label>`
2. Place the desired actions below it
3. Insert `submenu_end` after the grouped actions

Example:

```json
{
  "menu": [
    "submenu_start:Modeling",
    "hda:justi::sop_forge_edge_loop::1.0",
    "hda:justi::sop_forge_edge_flow::1.0",
    "submenu_end"
  ]
}
```

At runtime, `Modeling` becomes a real submenu in `simple_menu_hda.py`.


### Using the Menu

1. Open `simple_menu_hda.py`
2. The script reads the current JSON
3. The menu appears at the mouse position
4. Click an entry:
   - a utility tool runs
   - an HDA is created in the network
   - a submenu expands if the entry is a submenu label


## Useful Configuration Points

In `custom_palette_hda.py`:

- `DEFAULT_CFG`
  - defines the initial JSON content and the default `sources`

- `sources["shelf_names"]`
  - defines the shelf tabs that are explicitly scanned

- `sources["tool_menu_prefixes"]`
  - defines the `toolMenuLocations()` prefixes used to filter tools


## Known Limitations

### Wrapper Tool Parsing

HDA wrapper detection relies on a simple parse of the tool script.

This works well for cases like:

```python
soptoolutils.genericTool(kwargs, "foo::bar::1.0")
```

But it is not a full Python parser.

If a tool uses a more complex script, it may:

- fail to be recognized as a wrapper
- or be classified as a utility tool


### `exec` for Shelf Tools

The `shelf:` path runs through `exec(script, ...)`.

This is intentionally pragmatic, but it is not identical to a fully native Houdini tool launch in every case.

For context-sensitive tools, prefer:

- `hda:<node_type_name>`

when the goal is simply to create a node.


### SOP Auto-Connection

Auto-connection through `soptoolutils.genericTool()` is mainly relevant for SOP filter-type nodes.

For SOP generator-type nodes, behavior may differ.


### Submenu Structure Is Marker-Based

Submenus are currently defined by flat markers in the JSON:

- `submenu_start:<label>`
- `submenu_end`

This is simple and robust, but the editor does not yet provide an automatic "wrap selection in submenu" operation.

The structure is still manual:

- insert the start marker
- place the desired items
- insert the end marker


## Summary

- `custom_palette_hda.py` builds a configurable user menu
- `simple_menu_hda.py` executes that menu
- HDAs and tools are visually separated
- the classification hierarchy is based on the tab submenu path
- source scopes are configurable from the UI and saved in JSON
- SOP HDAs are created through `soptoolutils` with a forced viewer context
- headers, separators, and submenu markers allow structuring the final menu
- the palette shows submenu structure visually while editing
