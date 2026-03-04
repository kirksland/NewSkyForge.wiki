# SkyForge Palette HDA Documentation

Cette documentation couvre les deux scripts suivants :

- `custom_palette_hda.py`
- `simple_menu_hda.py`

Leur but commun est de fournir un menu custom piloté par JSON, capable de :

- lister et organiser des HDA
- lister des shelf tools utilitaires
- construire un menu utilisateur via drag and drop
- exécuter des shelf tools
- créer des HDA directement dans Houdini


## Vue d'ensemble

Le système est séparé en deux couches :

- `custom_palette_hda.py` : éditeur de configuration
- `simple_menu_hda.py` : exécuteur runtime

Le premier sert à composer la structure du menu.  
Le second lit cette structure et affiche le menu final à l'écran.


## 1. `custom_palette_hda.py`

### Rôle

`custom_palette_hda.py` est l'éditeur de palette.

Il construit une interface PySide avec :

- une colonne `Menu` : la liste finale qui sera sauvée dans le JSON
- une colonne `HDA` : les assets disponibles
- une colonne `Tools` : les shelf tools utilitaires

L'utilisateur peut drag and drop des éléments depuis `HDA` ou `Tools` vers `Menu`, puis sauver le résultat.


### Fichier de configuration

Le JSON est stocké dans :

- `$HOUDINI_USER_PREF_DIR/skyforge_menu_hda.json`

Le format est :

```json
{
  "menu": [
    "header:SkyForge",
    "hda:justi::sop_forge_edge_loop::1.0",
    "separator",
    "shelf:SF_reload_python"
  ]
}
```


### Types d'actions supportés

Les entrées du JSON sont des `action_id`.

Valeurs possibles :

- `hda:<node_type_name>`
- `shelf:<tool_name>`
- `separator`
- `header:<texte>`

Exemples :

- `hda:justi::sop_forge_edge_flow::1.0`
- `shelf:SF_reload_python`
- `separator`
- `header:Modeling`


### Comment les HDA sont détectés

Les HDA sont listés via les `node types` chargés dans Houdini.

Le script :

- parcourt plusieurs catégories (`SOP`, `OBJ`, `VOP`, `ROP`, `COP`, `LOP`)
- récupère la `definition()` de chaque `node type`
- vérifie que le `libraryFilePath()` appartient au package SkyForge

Cela permet de limiter la colonne `HDA` aux assets fournis par le package.


### Comment les shelf tools sont détectés

Les tools sont récupérés depuis :

- les shelves listées dans `SHELF_NAMES`
- les tools dont `toolMenuLocations()` commence par `TOOL_MENU_PREFIX`

Par défaut :

- `SHELF_NAMES = ("skyforge_sh",)`
- `TOOL_MENU_PREFIX = "skyforge"`


### Séparation HDA / Tools

Le script fait une distinction importante :

- les tools qui sont de simples wrappers HDA
- les tools réellement nodeless / utilitaires

Pour cela, il inspecte le script de chaque tool et cherche un pattern de type :

```python
soptoolutils.genericTool(kwargs, "foo::bar::1.0")
```

Si un tool est un wrapper HDA :

- il n'apparaît pas dans la colonne `Tools`
- son `toolMenuLocation` sert à classer le HDA correspondant dans la colonne `HDA`

Cela permet d'éviter les doublons visuels tout en conservant la bonne catégorisation.


### Catégorisation / accordéon

Les colonnes `HDA` et `Tools` sont affichées sous forme de `QTreeWidget`.

La hiérarchie est construite à partir du `tab submenu path`, c'est-à-dire :

- `tool.toolMenuLocations()`

Exemple :

- `skyforge/modeling/loops`

sera affiché comme une hiérarchie :

- `skyforge`
- `modeling`
- `loops`

Chaque feuille du tree est draggable vers la colonne `Menu`.


### Comportement de la colonne `Menu`

La colonne `Menu` est une liste plate (`QListWidget`) qui représente exactement l'ordre final du JSON.

Elle supporte :

- drag externe depuis les arbres `HDA` et `Tools`
- réorganisation interne
- double-clic pour supprimer un item

Elle peut aussi recevoir manuellement :

- un `separator`
- un `header:<texte>`

via les boutons dédiés.


### Fenêtre singleton

La palette est conçue pour ne pas s'ouvrir plusieurs fois.

Le script :

- garde une référence globale `_SKYFORGE_EDITOR_REF`
- donne un `objectName` stable à la fenêtre
- recherche une fenêtre existante dans `QApplication.topLevelWidgets()`

Cela rend le comportement robuste même après un reload Python.


## 2. `simple_menu_hda.py`

### Rôle

`simple_menu_hda.py` est le menu runtime.

Il :

- lit le JSON
- construit un `QMenu`
- affiche les headers / séparateurs
- exécute les actions cliquées


### Lecture du JSON

Le script lit le même fichier :

- `$HOUDINI_USER_PREF_DIR/skyforge_menu_hda.json`

Si le fichier n'existe pas, il retourne simplement :

```json
{ "menu": [] }
```


### Affichage du menu

Pour chaque entrée de `menu` :

- `separator` : ajoute un séparateur visuel
- `header:...` : ajoute un bloc d'intertitre non interactif
- `shelf:...` : ajoute une action cliquable
- `hda:...` : ajoute une action cliquable

Les headers sont affichés avec un widget custom, volontairement différent d'une entrée normale :

- non hoverable
- non cliquable
- style plus discret qu'un item standard


### Exécution des shelf tools

Pour une action :

- `shelf:<tool_name>`

le script :

- récupère le tool avec `hou.shelves.tool(tool_name)`
- lit son script Python
- exécute ce script via `exec`

Le `kwargs` injecté est un mode `best effort` :

- si un `SceneViewer` est disponible, il est injecté dans `kwargs["pane"]`
- sinon, un `kwargs` minimal est utilisé

Ce mode est correct pour les tools utilitaires.

Pour la création de nodes, il est préférable d'utiliser `hda:...` plutôt qu'un shelf tool wrapper.


### Création des HDA

Pour une action :

- `hda:<node_type_name>`

le script cherche le `node type` Houdini correspondant.

Deux cas :

- HDA SOP
- HDA non SOP


### Cas 1 : HDA SOP

Pour un HDA SOP, le script appelle :

```python
soptoolutils.genericTool(...)
```

Mais il ne se contente pas d'un appel brut.

Il force un contexte proche d'un vrai launch depuis le `SceneViewer` :

- `kwargs["pane"]` reçoit un vrai `hou.SceneViewer`
- une sélection synthétique est construite

La sélection synthétique suit cette logique :

- prendre le réseau SOP actif depuis le `NetworkEditor`
- choisir d'abord le node `current`
- sinon prendre le `displayNode()`

Puis le script passe à `soptoolutils.genericTool()` un tuple :

```python
(container, [], selectednode)
```

Ce format correspond au paramètre `selection=` attendu par `soptoolutils` sur le chemin "filter".

But :

- favoriser l'auto-connexion du nouveau SOP au node en cours de travail

Un fallback de sécurité existe aussi :

- si le node est créé sans input 0 connecté
- et qu'un `selectednode` existe
- alors l'input 0 est forcé manuellement


### Cas 2 : HDA non SOP

Pour les autres catégories (`OBJ`, `ROP`, etc.), le script utilise un fallback simple :

- `parent.createNode(node_type_name)`

Puis il :

- place le node proprement
- le sélectionne
- recentre le Network Editor si possible


## Workflow utilisateur

### Construire le menu

1. Ouvrir `custom_palette_hda.py`
2. Parcourir les arbres `HDA` et `Tools`
3. Drag and drop vers la colonne `Menu`
4. Ajouter éventuellement des `header` et `separator`
5. Réorganiser l'ordre
6. Cliquer sur `Save`


### Utiliser le menu

1. Ouvrir `simple_menu_hda.py`
2. Le script lit le JSON courant
3. Le menu s'affiche à la position de la souris
4. Cliquer une entrée :
   - un tool utilitaire s'exécute
   - un HDA se crée dans le network


## Points de configuration utiles

Dans `custom_palette_hda.py` :

- `SHELF_NAMES`
  - détermine les shelves explicitement parcourues

- `TOOL_MENU_PREFIX`
  - détermine le préfixe de `toolMenuLocations()` utilisé pour filtrer les tools

- `DEFAULT_CFG`
  - définit le contenu initial du JSON


## Limitations connues

### Parsing des wrapper tools

La détection d'un tool wrapper HDA repose sur un parsing simple du script du tool.

Cela fonctionne bien pour les cas du type :

```python
soptoolutils.genericTool(kwargs, "foo::bar::1.0")
```

Mais ce n'est pas un parseur Python complet.

Si un tool utilise un script plus complexe, il peut :

- ne pas être reconnu comme wrapper
- ou être classé comme tool utilitaire


### `exec` des shelf tools

L'exécution des `shelf:` passe par `exec(script, ...)`.

Cela reste volontairement pragmatique, mais ce n'est pas identique à un déclenchement natif 100% Houdini dans tous les cas.

Pour les tools sensibles au contexte, privilégier :

- `hda:<node_type_name>`

quand le but est simplement de créer un node.


### Auto-connexion SOP

L'auto-connexion via `soptoolutils.genericTool()` est surtout pertinente pour les SOP de type "filter".

Pour les SOP de type "generator", le comportement peut être différent.


## Résumé

- `custom_palette_hda.py` construit un menu utilisateur configurable
- `simple_menu_hda.py` exécute ce menu
- les HDA et les tools sont séparés visuellement
- la hiérarchie de classement repose sur le `tab submenu path`
- les HDA SOP sont créés via `soptoolutils` avec un contexte viewer forcé
- les headers et separators permettent de structurer le menu final

