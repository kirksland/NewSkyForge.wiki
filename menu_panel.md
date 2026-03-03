# Skyforge Menu / Palette Demo

## Overview

This demo showcases a simple but scalable architecture linking:

- A **Simple Menu** (QMenu)
- A **Palette Editor** (QDialog with drag & drop columns)
- A shared **JSON configuration file**

The goal is to demonstrate how a palette can be used to **customize the structure of a simple menu dynamically**.

---

# Architecture

## Core Concept

There are three main components:

1. **Action Registry (in-script dictionary)**
2. **Palette Editor (UI for editing menu layout)**
3. **Simple Menu (runtime menu built from saved config)**

The palette edits a configuration file.
The simple menu reads that configuration file and builds itself accordingly.

---

# Configuration File

## Location

The configuration is stored in:

```
$HOUDINI_USER_PREF_DIR/skyforge_menu_demo.json
```

On Windows this typically resolves to:

```
C:\Users\<username>\Documents\houdini21.0\skyforge_menu_demo.json
```

You can verify the exact path with:

```python
import hou
print(hou.expandString("$HOUDINI_USER_PREF_DIR/skyforge_menu_demo.json"))
```

---

## JSON Structure

Example configuration:

```json
{
  "columns": {
    "Left": ["demo.subd", "demo.reload"],
    "Mid": ["demo.bg", "demo.clear"],
    "Right": ["demo.banana", "demo.laser"]
  },
  "menu_active_column": "Left"
}
```

### Meaning

- `columns` → Defines which action IDs are inside each palette column
- `menu_active_column` → Determines which column is used by the simple menu

The simple menu does not care about layout.
It only reads the active column and builds actions in order.

---

# Action Registry

In this demo, actions are defined as a simple dictionary:

```python
ACTIONS = {
    "demo.subd": ("QuickSubdivide (fake)", callable),
    ...
}
```

Each action contains:

- A unique ID
- A label
- A callable function

The JSON stores only IDs — never code.

This keeps configuration data-driven and safe.

---

# Palette Editor

## Purpose

The palette is an **editor**, not a runtime menu.

It allows:

- Drag & drop between columns
- Changing the active menu column
- Saving configuration
- Resetting defaults

## Behavior

- Drag items between columns to reorganize
- Select which column feeds the simple menu
- Click **Save** to write JSON

No external modules are required.

---

# Simple Menu

## Purpose

The simple menu is minimal:

- Opens at cursor position
- Auto-closes after action
- Reads configuration
- Builds menu from selected column

If the selected column is empty, it shows a placeholder message.

---

# Data Flow

```
Palette Editor
    ↓ (Save JSON)
skyforge_menu_demo.json
    ↓ (Load)
Simple Menu
```

The menu is completely driven by the configuration file.

---

# Why This Pattern Scales

This demo is intentionally simple, but the structure supports:

- Separating UI from logic
- Adding icons
- Adding categories
- Supporting submenus
- Persisting user customization
- Shipping default configs
- Versioned migration systems

You can evolve this into:

- A full action registry module
- A persistent user tool layout system
- A pipeline-driven UI system

---

# Key Design Principle

**One source of truth: the JSON configuration.**

- Palette edits it
- Menu consumes it

UI and execution logic remain decoupled.

---

# Next Possible Extensions

- Add a 4th column: "Available Actions"
- Add search filtering in palette
- Add icon support
- Add submenu grouping
- Store multiple menu presets
- Add per-context menus (OBJ / SOP / DOP)

---

# Summary

This demo demonstrates a clean separation between:

- Action definitions
- Layout customization
- Runtime execution

It is intentionally minimal but architecturally sound.

From here, the system can evolve into a fully modular pipeline tool framework.

