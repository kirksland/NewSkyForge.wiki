# dev

The `dev` module contains **development utilities** for SkyForge, mainly to speed up iteration during tool authoring (e.g. reloading Python modules without restarting Houdini).

---

## Files

### `dev.py`

**Purpose:**  
Provide safe helpers to **reload Python packages** already loaded in the Houdini session.

This is primarily used during development to:
- apply code changes immediately,
- avoid restarting Houdini,
- keep iteration cycles short when working on viewer states and tools.

**Main API:**
- `reload_package(prefix: str) -> None`  
  Reloads all loaded modules matching a given package prefix.

- `reload_skyforge(include_legacy_sforge: bool = False) -> None`  
  Convenience wrapper to reload the `skyforge` package, optionally also reloading the legacy `sForge` package.

---

## Functions

### `reload_package(prefix: str) -> None`

**Purpose:**  
Reload all loaded modules for a given package prefix.  
Example: `prefix="skyforge"` will reload `skyforge.*` and `skyforge` itself.

**Behavior:**
- Collects loaded module names from `sys.modules` matching:
  - `prefix`
  - `prefix.*`
- Sorts modules by depth (deepest first) so that:
  - children modules reload before parent packages  
    (e.g. `skyforge.a.b` → `skyforge.a` → `skyforge`)
- Calls `importlib.reload()` on each module
- Prints a status line for each module:
  - `[reload] <name>` on success
  - `[reload:FAILED] <name> -> <error>` on failure

**Typical Use:**
- Run from a shelf tool or Python shell during development
- Reload changes after editing any module under a package prefix

---

### `reload_skyforge(include_legacy_sforge: bool = False) -> None`

**Purpose:**  
Reload the current SkyForge package (`skyforge`) and optionally also reload the legacy package (`sForge`).

**Parameters:**
- `include_legacy_sforge`  
  If `True`, reloads both `skyforge` and `sForge`.

**Typical Use:**
- Use when actively developing SkyForge in Houdini and you need a single entry point to refresh the codebase.

---

## Design Notes

- Reloading is intended for **development only** and is not meant to be part of tool runtime behavior.
- Reload order matters: reloading deep modules first reduces issues with stale references inside parent packages.
- Some modules may still keep old references if their objects were cached elsewhere (e.g. stored callbacks, persistent singletons, or Houdini state instances). In those cases, re-entering the viewer state or rebuilding the tool may still be required.
