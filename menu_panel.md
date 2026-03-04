# SkyForge Palette HDA Documentation

Their shared goal is to provide a JSON-driven custom menu that can:

- list and organize HDAs
- list utility shelf tools
- build a user menu through drag and drop
- execute shelf tools
- create HDAs directly inside Houdini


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

The format is:

```json
{
  "menu": [
    "header:SkyForge",
    "hda:justi::sop_forge_edge_loop::1.0",
    "separator",
    "shelf:SF_reload_python"
  ]
}
```


### Supported Action Types

Entries in the JSON are `action_id` strings.

Possible values:

- `hda:<node_type_name>`
- `shelf:<tool_name>`
- `separator`
- `header:<text>`

Examples:

- `hda:justi::sop_forge_edge_flow::1.0`
- `shelf:SF_reload_python`
- `separator`
- `header:Modeling`


### How HDAs Are Detected

HDAs are listed through the node types currently loaded in Houdini.

The script:

- iterates through several categories (`SOP`, `OBJ`, `VOP`, `ROP`, `COP`, `LOP`)
- retrieves the `definition()` for each node type
- checks that the `libraryFilePath()` belongs to the SkyForge package

This keeps the `HDA` column limited to assets provided by the package.


### How Shelf Tools Are Detected

Tools are collected from:

- the shelves listed in `SHELF_NAMES`
- tools whose `toolMenuLocations()` starts with `TOOL_MENU_PREFIX`

By default:

- `SHELF_NAMES = ("skyforge_sh",)`
- `TOOL_MENU_PREFIX = "skyforge"`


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

Each tree leaf is draggable into the `Menu` column.


### `Menu` Column Behavior

The `Menu` column is a flat `QListWidget` that represents the exact final JSON order.

It supports:

- external drag from the `HDA` and `Tools` trees
- internal reordering
- double-click to remove an item

It can also receive:

- a `separator`
- a `header:<text>`

through the dedicated buttons.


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
- displays headers / separators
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
- `shelf:...`: adds a clickable action
- `hda:...`: adds a clickable action

Headers are displayed using a custom widget, intentionally different from a normal menu item:

- not hoverable
- not clickable
- visually more subtle than a standard entry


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
4. Optionally add `header` and `separator` entries
5. Reorder the list
6. Click `Save`


### Using the Menu

1. Open `simple_menu_hda.py`
2. The script reads the current JSON
3. The menu appears at the mouse position
4. Click an entry:
   - a utility tool runs
   - an HDA is created in the network


## Useful Configuration Points

In `custom_palette_hda.py`:

- `SHELF_NAMES`
  - defines the shelves that are explicitly scanned

- `TOOL_MENU_PREFIX`
  - defines the `toolMenuLocations()` prefix used to filter tools

- `DEFAULT_CFG`
  - defines the initial JSON content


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


## Summary

- `custom_palette_hda.py` builds a configurable user menu
- `simple_menu_hda.py` executes that menu
- HDAs and tools are visually separated
- the classification hierarchy is based on the tab submenu path
- SOP HDAs are created through `soptoolutils` with a forced viewer context
- headers and separators allow structuring the final menu

