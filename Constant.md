# constants

The `constants` module centralizes **shared conventions and stable identifiers** used across SkyForge.

It is meant to avoid:
- string duplication,
- naming drift between tools,
- inconsistencies between Viewer States, HDAs, and internal SOP networks.

This module does **not** contain tool-specific values. It only hosts **shared, cross-tool constants**.

---

## Files

### `constants.py`

**Purpose:**  
Provide a single, centralized place for **stable, shared identifiers**, such as:
- HDA parameter names
- Internal SOP node names
- Common mode / tool / selection strings
- Other cross-tool conventions

These values act as **contracts** between:
- Viewer States
- HDAs
- Internal node networks
- Supporting Python modules

**Typical Content:**
- Parameter names (e.g. loopcut spec, stash reset buttons)
- Node names (e.g. cache output, stash node, input node)
- Shared mode or tool identifiers (e.g. LOCAL, WORLD, EDGE, MOVE, CUT, etc.)

---

## Usage Convention

Modules and Viewer States should **import the module, not individual names**, to keep imports clean and scalable:

```python
import skyforge.constants as K

K.PARM_EDGELOOP_SPEC
K.NODE_CACHE_GEO
K.MODE_LOCAL
