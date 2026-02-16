# 🗺️ SkyForge — Development Roadmap

> Objectif : Construire un ensemble d’outils de modélisation / retopo interactifs dans Houdini  
> basés sur des Viewer States, avec une architecture modulaire, undo/redo propre, et une UX fluide.

---

## 🧱 Phase 0 — Foundations (Core Architecture)

**Goal:** Avoir un socle stable pour tous les tools.

- [ ] ForgeStashSession robuste
  - [ ] Init depuis INPUT ou stash
  - [ ] Sync auto si input change / undo / redo / recook
  - [ ] Gestion preview vs commit
- [ ] Système d’Undo/Redo in-state
  - [ ] `begin_op(name)` / `commit_op()` / `cancel_op()`
  - [ ] Wrapping propre avec `hou.undos.group()`
- [ ] Op Stack (préparation non-destructif)
  - [ ] Structure d’op sérialisable (dict / JSON)
  - [ ] Rebuild depuis op stack (MVP)
- [ ] Pipeline de Preview
  - [ ] `hou.Geometry` en mémoire pour preview
  - [ ] Drawables viewport synchronisés
- [ ] Base Viewer State unifiée
  - [ ] Event loop (mouse/key)
  - [ ] Picking / snapping centralisés
  - [ ] HUD minimal

**Deliverable:**  
✔️ On peut éditer la géo, voir un preview, commit, et faire undo/redo sans quitter le state.

---

## ✏️ Phase 1 — Guides Tool (Draw & Edit)

**Goal:** Pouvoir créer et éditer des guides.

- [ ] Création de guides
  - [ ] Click / stroke pour poser des points
  - [ ] Ajout / suppression de points
- [ ] Édition de guides
  - [ ] Drag points
  - [ ] Insert point on segment
- [ ] Data model guides
  - [ ] Attributs : `guide_id`, `guide_type`, `role`, `width`, `sharpness`, etc.
- [ ] Affichage viewport
  - [ ] Draw curves + points
  - [ ] Highlight / selection

**Deliverable:**  
✔️ L’utilisateur peut dessiner et modifier des guides dans le viewport.

---

## 🧩 Phase 2 — Patch Generator (Uniform Topology)

**Goal:** Générer un patch quad uniforme depuis des guides.

- [ ] Génération patch depuis 2 ou 4 guides
- [ ] Paramétrisation U/V
- [ ] Resample uniforme (arc-length)
- [ ] Génération grille quad
- [ ] Options :
  - [ ] Résolution U / V
  - [ ] Relax / smooth
- [ ] Preview temps réel + commit dans stash

**Deliverable:**  
✔️ 4 guides → patch quad propre et uniforme, réglable.

---

## 🪜 Phase 3 — Internal Edge Loops (Parametric)

**Goal:** Ajouter des loops internes paramétriques dans les patchs.

- [ ] Système de divisions internes
  - [ ] `loop_count`
  - [ ] `spacing`
  - [ ] `bias`
- [ ] Intégration dans le générateur de patch
- [ ] Stockage comme opération (rebuildable)
- [ ] Preview interactif

**Deliverable:**  
✔️ Patch avec edge loops internes contrôlables et rebuildables.

---

## 🔁 Phase 4 — Edge Loop Extraction

**Goal:** Pouvoir récupérer et exploiter des edge loops existants.

- [ ] Détection de loop depuis une edge
  - [ ] Full loop
  - [ ] Partial (until pole/border)
  - [ ] Ring
- [ ] Preview de la loop (highlight)
- [ ] Conversion loop → guide
- [ ] Tagging loop (attrib / group)

**Deliverable:**  
✔️ Une loop peut être sélectionnée et convertie en guide ou en donnée exploitable.

---

## 🌊 Phase 5 — Edge Flow Tool

**Goal:** Améliorer et contrôler le flow des edges.

- [ ] Mode Relax
  - [ ] Lissage en respectant la surface
- [ ] Mode Reproject
  - [ ] Projection sur surface de référence (input / hi-res)
- [ ] Sélection de loops / edges
- [ ] Preview + commit
- [ ] Stockage comme opération

**Deliverable:**  
✔️ Outil d’edge flow utilisable en prod (relax + reprojection).

---

## ✒️ Phase 6 — Stroke-Based Patch Tool

**Goal:** Créer des patchs à partir de strokes “intentionnels”.

- [ ] Capture de stroke dans le viewport
- [ ] Analyse du stroke :
  - [ ] Contour fermé → patch
  - [ ] Deux strokes → bridge
  - [ ] Stroke sur surface → cut / guide
- [ ] Génération automatique des guides depuis stroke
- [ ] Génération patch uniforme
- [ ] Feedback visuel clair (preview intention)

**Deliverable:**  
✔️ Un stroke fermé génère directement un patch propre.

---

## 🧭 Phase 7 — Context Menu & Customization

**Goal:** Avoir un menu contextuel rapide et personnalisable.

### Phase 7A — Menu de base
- [ ] Menu contextuel dans le state
- [ ] Actions :
  - [ ] Modes (select, guide, patch, loop, flow)
  - [ ] Options rapides (snap, divisions, spacing, etc.)
  - [ ] Commit / Cancel
- [ ] Raccourcis clavier liés

### Phase 7B — Customisation
- [ ] Fichier de config (JSON / dict)
- [ ] Chargement depuis le package
- [ ] Override user prefs
- [ ] Mapping hotkeys / sections

**Deliverable:**  
✔️ Menu contextuel rapide + système de config user.

---

## 🚀 Long Term / Bonus

- [ ] Historique non-destructif complet (rebuild 100%)
- [ ] Support symétrie
- [ ] Support surface de référence multiple
- [ ] Presets de patch / topo patterns
- [ ] Export / bake tools
- [ ] Mode retopo sur mesh hi-res

---



