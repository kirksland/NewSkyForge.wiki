# 🧱 3. Project-Structure


# Structure du projet

Le cœur du projet est le package `skyforge`.

skyforge/

├── dev.py

├── forge_core/

├── forge_mesh/

├── forge_motion/

├── forge_draw/

├── forge_store/

└── tools/


## Rôle des modules

- forge_core : bases communes, helpers, patterns, logique centrale
- forge_mesh : opérations géométriques, retopo, mesh tools
- forge_motion : interactions, transformations, drag, spaces, etc.
- forge_draw : affichage viewport, guides, gizmos, feedback visuel
- forge_store : stockage d’état, stash, caches, restauration
- tools : points d’entrée Houdini (menus, tools, viewer states, hooks)

Objectif : garder chaque module **clair, réutilisable et découplé**.