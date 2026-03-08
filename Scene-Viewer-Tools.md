# Modular Viewer State API (SkyForge)

## Objectif
Cette API unifie:
- le **runtime context** partagé entre states (`ToolContext`)
- le **rendu preview** partagé (`PreviewService` + `PreviewFeature`)
- le **contrat de communication** entre features (services + hit data standardisé)

Scope actuel: `pyd_loop_modular` et `auto_axis_modular`.

---

## 1) `ToolContext`
Fichier: `SkyForge/python/skyforge/forge_states/tool_context.py`

### Rôle
Contexte runtime unique pour:
- mesh half-edge + ray picking
- geo éditable (stash session)
- helpers group-string (`grstr`, `basegroup`)
- état commun des outils (mode/select/tool/radius)

### API principale
- `set_node(node)`
- `ensure_geo()`
- `ensure_mesh(geo=None)`
- `hit_edge(ui_event) -> (p0, p1, he) | None`
- `hit_info(ui_event, geo=None) -> dict`
- `edge_to_hedge(p0, p1) -> int`
- `hedges_to_group_string(hedges) -> str`
- `hedges_from_group_string(group_str) -> list[int]`
- `first_edge_from_group_string(group_str) -> (p0, p1)`
- `set_basegroup_from_points(p0, p1)`
- `append_edge_to_grstr(p0, p1)`
- `clear_group_parms(parm_names=("grstr","basegroup"))`
- `ensure_edit_geo(...)`
- `sync_edit_geo(force=False, allow_sync=True)`
- `push_edit_geo()`

### Contrat `hit_info`
`hit_info()` retourne:
- `edge`: tuple `(p0, p1)` ou `None`
- `hedge`: `int` ou `-1`
- `point`: `int` ou `-1`
- `prim`: `int` ou `-1`
- `hitpos`: `hou.Vector3` ou `None`

---

## 2) `PreviewService`
Fichier: `SkyForge/python/skyforge/forge_states/preview_service.py`

### Rôle
Bus de rendu avec **channels nommés** (`line`, `point`, `face`).
Les features écrivent dans des channels, puis un draw central fait `draw_all()`.

### API principale
- `ensure_line_channel(name, color, line_width=2.0)`
- `ensure_point_channel(name, color, radius=5.0, style=...)`
- `ensure_face_channel(name, color, style=...)`
- `set_line_segment_world(name, p0, p1)`
- `set_line_from_hedges(name, geo_src, mesh, hedges, segments=False)`
- `set_points(name, geo_src, indices)`
- `set_faces(name, geo_src, indices)`
- `set_point_channel_params(name, radius=None, color=None, style=None)`
- `hide(name)`
- `hide_all()`
- `draw_all(handle)`

---

## 3) `PreviewFeature`
Fichier: `SkyForge/python/skyforge/forge_states/features/preview_feature.py`

### Rôle
Feature commune de preview:
- crée/récupère `PreviewService`
- gère optionnellement le hover générique (`point/edge/face`)
- dessine tous les channels (`on_draw`)

### Construction
```python
PreviewFeature(prefix="auto_axis_mod", enable_hover=True)
PreviewFeature(prefix="pyd_loop_modular", enable_hover=False)
```

### API publique
- `on_enter(ctx, kwargs)`
- `on_exit(ctx, kwargs)`
- `on_mouse_event(ctx, kwargs)` (si hover activé)
- `on_draw(ctx, kwargs)` (toujours)
- `refresh_geometry(ctx)`
- `apply_point_radius(ctx)`

---

## 4) Contrat de communication entre features

## Services partagés dans `ctx`
- `ctx.set_service("preview", PreviewService(...))` ou via `PreviewFeature.on_enter`
- `ctx.set_service("hit", ctx.hit_info(ui_event, geo=...))`

### Pattern recommandé
1. State calcule `hit` à chaque `onMouseEvent`:
```python
hit = ctx.hit_info(ui_event, geo=ctx.edit_geo or ctx.geometry)
ctx.set_service("hit", hit)
```
2. Features lisent `hit` et écrivent dans leurs channels preview.
3. Une seule feature (`PreviewFeature`) fait le draw global.

---

## 5) Channels actuels

### Auto Axis
- Hover:
  - `hover_edge`
  - `hover_point`
  - `hover_face`
  - `point_rest`
- Move:
  - `move_guide`

### pyd_loop_modular
- A*:
  - `astar_preview` (jaune)
  - `astar_committed` (orange)
- Loop:
  - `loop_preview` (jaune)
  - `loop_committed` (orange)

---

## 6) Intégration state (résumé)

### `auto_axis_modular_state`
- utilise `ToolContext`
- utilise `PreviewFeature(enable_hover=True)`
- fournit `hit` via `ToolContext.hit_info(...)`
- `MoveFeature` écrit le guide dans preview channels

### `pyd_loop_modular`
- utilise `ToolContext`
- utilise `PreviewFeature(enable_hover=False)`
- `AstarTurnFeature` et `TransversalLoopFeature` écrivent dans preview channels

---

## 7) Règles d’implémentation (pour futures features)
- Ne pas créer de drawables locaux si possible.
- Déclarer des channels via `PreviewService`.
- Lire les données de pick depuis `ctx.services["hit"]`.
- Utiliser `ToolContext` pour toutes conversions hedge/group-string.
- Garder le state orchestrateur léger: routing events + sync context.

---

## 8) Migration restante recommandée
- Renommer `AutoAxisMoveFeature` -> `MoveFeature` (classe) pour cohérence API.
- Optionnel: retirer les fallbacks legacy drawables dans A*/Loop une fois validé en prod.
- Optionnel: formaliser un fichier constants pour les noms de channels.
