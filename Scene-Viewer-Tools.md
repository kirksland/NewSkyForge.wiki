Pipeline Viewer States (hover-gadget)

Objectif
Ecrire clairement comment le pipeline fonctionne en termes de workflow, roles, et ordre des actions.
Pas un guide de fonctions, mais une vision "qui fait quoi".

Vue d'ensemble
Le pipeline est construit autour de 5 pieces :
1. State (orchestrateur)
2. Context (donnees runtime + acces a la geo editable)
3. Features (actions modulaires)
4. HoverGadgetFeature (capteur d'hover, source du payload)
5. FeatureHub (dispatcher optionnel)

Roles et responsabilites
State
- Decide l'assemblage des features.
- Controle le cycle de vie (onEnter/onExit/onDraw/onMouseEvent).
- Gere l'ordre critique (hover d'abord, actions ensuite).
- Gere le stash (ensure_edit_geo, sync_edit_geo, push_edit_geo si besoin).

Context (ToolContext)
- Stocke la reference au node, scene_viewer, services.
- Gere la geometrie editable (stash session).
- Fournit des helpers communs (mesh, picking, group strings).
- Partage des "services" entre features (ex: hover payload).

Features
- Unites modulaires qui font une action specifique.
- Exemples: hover move, astar, transversal loop, preview.
- Peuvent etre actives/desactivees sans toucher au reste.
- Doivent se concentrer sur "faire", pas sur le cycle de vie global.

HoverGadgetFeature
- Capteur unique de hover (point/edge/face).
- Produit un payload standardise: point/edge/prim/visible.
- Doit etre execute avant les features qui consomment le hover.

FeatureHub
- Dispatcher optionnel qui appelle les hooks des features.
- Simplifie les states en evitant le boilerplate.
- Ne remplace pas le role du state sur l'ordre critique.

Ordre d'execution (workflow)
1. onEnter
   - State cree le context et la geo editable.
   - HoverGadgetFeature est attache.
   - Features sont initialisees (hub.enter ou appels directs).

2. onMouseEvent
   - HoverGadgetFeature calcule le hover.
   - Payload hover est stocke dans ctx.services.
   - Les features d'action consomment ce hover.
   - Exemple: HoverMoveFeature deplace des points via drag.

3. onDraw
   - HoverGadgetFeature dessine les gadgets/hover.
   - Features dessinent leurs previews (si besoin).

4. onExit
   - Detach hover.
   - Cleanup des features.

Workflow possibles
- Hover + Move
  - HoverGadgetFeature produit le point/edge/face.
  - HoverMoveFeature deplace la selection en LMB drag.

- Hover + Astar + Loop
  - HoverGadgetFeature produit la cible.
  - AstarTurnFeature et TransversalLoopFeature consomment le hover.
  - Commit dans grstr ou basegroup selon la feature.

Gestion des modes
- HoverGadgetFeature peut changer de mode (point/edge/face/face_point).
- Les states peuvent limiter les modes autorises.
- Le menu de state peut deleguer a HoverGadgetFeature (handle_menu_action).

Frictions possibles
- Ordre d'execution
  - Si une feature deplace avant le hover, elle ne sait pas quoi faire.
  - Solution: hover d'abord, action ensuite.

- Concurrence sur la geo
  - Plusieurs features qui modifient la meme geo peuvent se marcher dessus.
  - Solution: coordonner via le state, ou des flags "is_interacting".

- Stash et sync
  - sync_edit_geo au mauvais moment peut annuler un drag en cours.
  - Solution: le state decide quand sync, selon les features actives.

- HUD et UX
  - Sans HUD modulaire, l'utilisateur ne sait pas quoi controler.
  - Solution: fragments HUD fournis par chaque feature + assembleur dans le state.

Bonnes pratiques
- Garder le state minimal, mais garder l'ordre critique sous controle.
- Utiliser FeatureHub pour reduire le boilerplate.
- Garder HoverGadgetFeature comme source unique du hover.
- Les features qui modifient la geo doivent appeler push_edit_geo.
