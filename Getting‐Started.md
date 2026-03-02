# Getting Started

SkyForge is a complete Houdini package that includes:

- Python modules
- Custom Viewer States
- HDAs (OTLs)
- Shelf tools
- Desktop layouts
- VEX components

---

## Package Installation

SkyForge uses Houdini’s native **package system**.

### 1️⃣ Clone the Repository

Clone the SkyForge repository inside your Houdini packages directory.

On Windows, this is typically:

```
C:\Users\<username>\Documents\houdiniXX.X\packages\
```

The folder structure should look like:

```
houdiniXX.X/
 └── packages/
      └── SkyForge/
           ├── python/
           ├── viewerState/
           ├── hda/
           ├── tools/
           ├── desktop/
           ├── vex/
           ├── config/
           └── SkyForge.json
```

Restart Houdini after installation.

---

## Package Configuration (Environment Variables)

SkyForge relies on a package definition file (`SkyForge.json`) that declares custom environment variables and path extensions.

Below is the reference configuration:

```json
{
    "file_format": "2.0",
    "name": "SkyForge",
    "enable": true,
    "env": [
        { "HPD": "$HOUDINI_USER_PREF_DIR/packages/SkyForge" },
        { "PYTHONPATH": "$HPD/python" },
        { "HOUDINI_VIEWERSTATE_PATH": "$HPD/viewerState" },
        { "HOUDINI_OTLSCAN_PATH": "$HPD/hda" },
        { "HOUDINI_TOOLBAR_PATH": "$HPD/tools" },
        { "PACK_PATH": "$HOUDINI_USER_PREF_DIR/packages" },
        { "HOUDINI_DESK_PATH": "$HPD/desktop" },
        { "SK_ICONS": "$HPD/config/icons" },
        { "HOUDINI_VEX_DSO_PATH": "$HPD/vex" }
    ],
    "oplibraries": [
        {
            "path": "HPD/hda/sop_justi.libtest.1.0.hda"
        }
    ]
}
```

---

## Environment Variables Explained

### `HPD`

Root path of the SkyForge package. All other paths are derived from this variable.

### `PYTHONPATH`

Adds the SkyForge Python module to Houdini’s Python environment. Required to:

```python
import skyforge
```

### `HOUDINI_VIEWERSTATE_PATH`

Registers custom Viewer States.

### `HOUDINI_OTLSCAN_PATH`

Adds SkyForge HDAs to Houdini’s OTL scan path.

### `HOUDINI_TOOLBAR_PATH`

Registers custom shelf tools.

### `HOUDINI_DESK_PATH`

Registers custom desktop layouts.

### `HOUDINI_VEX_DSO_PATH`

Registers custom compiled VEX operators.

### `SK_ICONS`

Internal icon path used by SkyForge tools.

---

## Development Mode

SkyForge is intended to run directly from source. No packaging or installation build step is required.

After modifying Python modules, you can reload them inside Houdini:

```python
import skyforge
import skyforge.dev
skyforge.dev.reload_skyforge()
```

This enables rapid iteration on:

- Core logic
- Viewer States
- Tool behavior
- Architectural experiments

---

## Verifying Installation

In Houdini’s Python Shell:

```python
import skyforge
print(skyforge.__file__)
```

If the printed path matches your package directory, the installation is correct.

You should also see:

- SkyForge tools in the shelf
- Registered Viewer States
- Available HDAs in the TAB menu

---

## Notes

SkyForge assumes:

- You are working in a development context
- You are comfortable modifying Python code
- You understand Houdini’s package system

This is a development framework, not a plug-and-play asset bundle.

