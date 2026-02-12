# Architecture générale

SkyForge est pensé autour de 4 grands axes :

1. Interaction utilisateur (Scene Viewer / Viewer States)
2. Logique métier (forge_core, forge_mesh, etc.)
3. Affichage / feedback (forge_draw)
4. Stockage / état (forge_store)

Schéma simplifié :

Viewer State
   ↓
Core / Mesh / Motion
   ↓
Store (stash, état, cache)
   ↓
Draw (guides, overlays, feedback)

Cette séparation permet :
- de tester la logique indépendamment
- de réutiliser les modules
- de garder les Viewer States légers et lisibles