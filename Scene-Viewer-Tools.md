Architecture globale du pipeline viewer states

Vision generale
Le pipeline est pense comme une chaine d'execution claire et previsible, ou chaque piece a un role unique.
L'objectif est de garder un systeme modulaire, mais stable, avec un ordre d'execution explicite.

Pieces de l'architecture
State (orchestrateur)
- C'est la couche qui connait le contexte Houdini.
- Elle assemble les briques et garde le controle de l'ordre.
- Elle decide quand la geo editable est creee, quand elle est synchronisee, et quand elle est poussee.

Context (runtime)
- C'est la memoire de travail.
- Il porte le node, la scene, et la geo editable.
- Il sert de bus pour partager des infos entre les briques.

Pipeline d'execution
Le pipeline suit toujours la meme logique temporelle :
1. Setup (onEnter)
   - Creation du contexte runtime.
   - Preparation de la geo editable.
   - Initialisation des briques actives.

2. Interaction (onMouseEvent / onKeyEvent)
   - Lecture du contexte de la scene.
   - Production d'un "etat courant" (hover, selection, etc).
   - Application des actions selon cet etat.

3. Rendu (onDraw)
   - Dessin des guides, previews, ou feedback.

4. Cleanup (onExit)
   - Liberation des ressources et reset de l'etat.

Dispatcher optionnel
- Un dispatcher peut router les evenements vers les briques automatiquement.
- Son but est de reduire le code repetitif dans les states.
- Il ne remplace pas la logique d'ordre : le state reste responsable de l'ordre critique.

Principes de stabilite
- Ordre clair : les donnees doivent etre produites avant d'etre consommees.
- Separation des responsabilites : orchestration d'un cote, action de l'autre.
- Modulaire mais previsible : chaque brique fait une chose simple, sans effets de bord cachés.

Points de friction possibles
- Ordre d'execution non respecte = actions sans contexte.
- Synchronisation de geo faite trop tot ou trop tard = drag casse ou data perdue.
- Absence de feedback utilisateur = pipeline difficile a comprendre.

Ce document reste volontairement conceptuel.
Les details des briques et leurs roles sont traites ailleurs.
