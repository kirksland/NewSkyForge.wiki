# SkyForge Palette HDA User Guide

This tool lets you build your own custom SkyForge menu in Houdini.

<img width="1200" height="450" alt="image" src="https://github.com/user-attachments/assets/17c5f200-b28e-46f5-89b6-c394e6b4721d" />

Use it to:

- keep only the tools you actually use
- group them the way you want
- access HDA and utility tools faster


## How It Works

There are two scripts:

- `custom_palette_hda.py`
  - the editor
- `simple_menu_hda.py`
  - the runtime menu

You build the menu in the editor, save it, then use the runtime menu as your launcher.


## Build the Menu

Open `custom_palette_hda.py`.

You will see:

- `HDA`
- `Tools`
- `Menu`

Use drag and drop:

1. drag items from `HDA` or `Tools`
2. drop them into `Menu`
3. reorder them as needed

Double-click an item in `Menu` to remove it.


## Organize the Menu

Use the `Insert` menu to add:

- `Header`
- `Separator`
- `Submenu Start`
- `Submenu End`

Use headers and separators for simple visual structure.  
Use submenu start/end if you want a real nested submenu in the final menu.


## Add More Sources

Use the small source drop-down to add:

- another shelf tab
- another tool menu prefix

This updates the available `HDA` / `Tools` lists immediately.


## Save and Use

When the menu is ready:

1. click `Save`
2. open `simple_menu_hda.py`

## Why Use It

It gives you a smaller, cleaner, faster menu built around your own workflow instead of Houdini’s default layout.

