# SkyForge `skyforge_core.HalfEdgeMesh`

Module C++/Python pour Houdini : construction d’un half-edge mesh compact + utilitaires de boucles (face/vertex/edge loop) + pathfinding A\*/Dijkstra avec coût de virage.

> Objectif : exposer une topo half-edge rapide et *scriptable* pour les Viewer States (sélection/edge-loop/chemins) quand les outils natifs Houdini sont des boîtes noires.

---

## Installation

### Pré-requis

- Houdini (Python 3.11 pour H21)
- Un toolchain C++ (MSVC sur Windows)

### Build (Windows / MSVC)

Points à respecter :

- Le fichier doit être compilé **en C++** (`.cpp`), sinon tu auras des erreurs type `PyObject_HEAD` / syntax.
- Vérifie que `cl` est bien invoqué en mode C++ (extension `.cpp` ou option `/TP`).

Exemple (idée générale) :

- `build.bat` compile `skyforge_core.cpp` en `.pyd`
- le `.pyd` doit finir dans ton package `python3.11libs/skyforge/` (ou équivalent)

### Vérifier que le bon binaire est chargé

Dans Python Houdini :

```python
import skyforge.skyforge_core as core
print(core.BUILD_ID)
```

---

## Concepts

### Half-edge

Un half-edge (hedge) est une arête **orientée** `src -> dst`. Chaque hedge pointe vers :

- `next` / `prev` : voisins dans la face
- `twin` : hedge opposé sur la face adjacente (`dst -> src`)
- `equiv_next` : chaîne d’“équivalents” (même `src,dst`) si non-manifold/duplication

### Indices

- Les points sont référencés par leur numéro Houdini (`point().number()`).
- Les hedges sont référencés par un id entier `he` (index dans les tableaux internes).

---

## API — Construction

### `HalfEdgeMesh()`

Crée un mesh vide.

```python
m = core.HalfEdgeMesh()
```

### `HalfEdgeMesh(faces, num_points)`

Construit depuis une liste de faces.

- `faces`: `list[list[int]]` (indices de points)
- `num_points`: int

```python
faces = [[0,1,2,3], [3,2,4,5]]
m = core.HalfEdgeMesh(faces, 6)
```

### `rebuild(faces, num_points)`

Reconstruit depuis `faces`.

```python
m.rebuild(faces, num_points)
```

### `rebuild_compact(vtx_points, prim_counts, num_points)`

Chemin recommandé pour Houdini.

- `vtx_points`: séquence d’ints = concat des points par primitive (ordre des vertices)
- `prim_counts`: séquence d’ints = nombre de vertices par primitive
- `num_points`: int

Pseudo-extraction Houdini :

```python
vtx_points = []
prim_counts = []
for prim in geo.prims():
    if prim.type() != hou.primType.Polygon: continue
    nv = prim.numVertices()
    if nv < 3: continue
    prim_counts.append(nv)
    for v in prim.vertices():
        vtx_points.append(v.point().number())

m.rebuild_compact(vtx_points, prim_counts, geo.intrinsicValue("pointcount"))
```

### `clear()`

Vide le mesh.

---

## API — Accès topo

### `pt_hedge(a, b) -> he`

Retourne l’id du hedge `a -> b`, ou `-1` si absent.

```python
he = m.pt_hedge(12, 34)
```

### `src(he)`, `dst(he)`

Retourne le point source / destination.

```python
a = m.src(he)
b = m.dst(he)
```

### `next(he)`, `prev(he)`

Voisins dans la face.

### `twin(he)`

Hedge opposé (peut être `-1` en boundary).

### `equiv_next(he)`

Équivalent suivant (non-manifold / duplicates). Peut être `-1`.

---

## API — Boucles

Toutes ces fonctions retournent `list[int]` (liste de hedges).

### `face_loop(he, max_steps=100000)`

Parcourt la face via `next()` jusqu’au retour au hedge initial.

Usage :

```python
loop = m.face_loop(he)
```

### `vertex_ring_src(he, max_steps=100000)`

One-ring autour du **sommet src(he)**.

Trajet : `he -> twin(prev(he)) -> ...`.

```python
ring = m.vertex_ring_src(he)
```

### `vertex_ring_dst(he, max_steps=100000)`

One-ring autour du **sommet dst(he)**.

Trajet : `he -> prev(twin(he)) -> ...`.

```python
ring = m.vertex_ring_dst(he)
```

### `edge_loop_quad(he, max_steps=10000, both_dir=1)`

Edge loop “quad strip” : traverse l’arête opposée dans la face puis croise le `twin`.

- s’arrête si la face n’est pas un quad
- `both_dir=1` tente de marcher dans les deux sens

```python
eloop = m.edge_loop_quad(he)
```

### `edge_loop_roll(he, max_steps=10000, both_dir=1)`

Edge loop “roll-based”.

Définition du roll : `roll(he) = next( twin( next(he) ) )`.

```python
eloop = m.edge_loop_roll(he)
```

---

## API — Pathfinding (`astar_turn`)

### Signature

```python
astar_turn(
  start_he: int,
  goal_he: int,
  max_visits: int = 200000,
  w_step: float = 1.0,
  w_turn: float = 5.0,
  backtrack_pen: float = 1e6,
  require_quads: int = 1,
  P = None,
) -> list[int]
```

### Intuition

- L’algorithme cherche un chemin de hedges entre `start_he` et `goal_he`.
- Le coût combine :
  - `w_step` par pas
  -
    - un coût de virage `w_turn` quand on ne va pas “tout droit”
  -
    - une grosse pénalité `backtrack_pen` pour les demi-tours (inverse via `twin`)

### Successors (continuité au sommet `dst`)

À partir de `cur` :

- **straight**: `roll(cur)`
- **left**: `next(cur)`
- **right**: `twin(prev(twin(cur)))`
- **u-turn**: `twin(cur)` (pénalisé)

> Pourquoi : si tu ne considères pas `twin(prev(twin(cur)))`, tu loupes un “vrai” virage autour du sommet `dst(cur)` et tu crées des chemins bizarres (circuit/zigzag).

### `require_quads`

- `1` : ignore les états dont la face courante n’est pas un quad (edge loop propre)
- `0` : autorise tout

### Heuristique `P` (A\*)

- `P=None` : heuristique 0 ⇒ comportement Dijkstra
- `P` : séquence de floats de longueur `3*num_points` (`x,y,z` par point)

Heuristique utilisée : distance euclidienne entre `dst(cur)` et `dst(goal)`.

### Exemple

```python
# optionnel: positions pour A*
P = []
for i in range(num_points):
    x,y,z = geo.point(i).position()
    P += [x,y,z]

path = m.astar_turn(start_he, goal_he, w_step=1.0, w_turn=3.0, P=P)
```

---

## Formats utiles (Houdini)

### Convertir un chemin en string de type `pA-B pC-D ...`

```python
def hedges_to_string(m, hedges):
    return " ".join([f"p{m.src(he)}-{m.dst(he)}" for he in hedges])
```

Cette string peut être stockée dans un parm string et relue dans un SOP (group parsing custom / ou via ton pipeline).

---

## Notes / pièges

- `pt_hedge(a,b)` est **orienté** : si tu veux “trouver l’arête peu importe le sens”, teste `(a,b)` puis `(b,a)`.
- `twin(he) == -1` sur les boundaries : beaucoup d’opérations (roll/right/u-turn) peuvent échouer ⇒ toujours check `<0`.
- Non-manifold : `equiv_next` peut créer des chaînes d’équivalents, mais `pt_hedge` retourne un “primary”.

---

## Roadmap (idées)

- Exposer des iterators C++ (éviter allocations Python list) pour gros meshes.
- Ajouter un mode “edge-length” (w\_step = longueur) si tu passes `P`.
- Support explicite des non-manifold dans `twin` (aujourd’hui: premier trouvé).

---

## Changelog

- `v6_turn_right_successors_keep_loops`: conserve toutes les fonctions de boucle + ajoute successor **right** dans `astar_turn` (`twin(prev(twin(cur)))`) + u-turn explicite.

