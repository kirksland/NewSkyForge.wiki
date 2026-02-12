# Getting Started

## Objectif

SkyForge est un package Python pour Houdini. Il est conçu pour être utilisé en développement
directement dans Houdini via le PYTHONPATH.

## Installation (dev)

1. Cloner le repo SkyForge
2. Ajouter le dossier `SkyForge/python` au PYTHONPATH de Houdini
   - via un package Houdini
   - ou via houdini.env

## Test rapide

Dans la Python Shell de Houdini :

```python
import skyforge
import skyforge.dev
skyforge.dev.reload_skyforge()
