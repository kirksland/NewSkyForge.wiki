# Getting Started
## Package Installation

Clone the SkyForge repository inside your Houdini packages directory.

On Windows, this is typically:

```
C:\Users\<username>\Documents\houdiniXX.X\packages\
```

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


<div style="display:flex; gap:16px;">
  <div style="flex:1;">
    Contenu colonne 1
  </div>
  <div style="flex:1;">
    Contenu colonne 2
  </div>
</div>
