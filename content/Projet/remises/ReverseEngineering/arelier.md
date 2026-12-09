+++
title = "Atelier"
weight = 3
+++

# Décompilation d'un programme

## Objectif de l'atelier

L'objectif de cet atelier est d'apprendre à:

- Créer un programme simple
- Décompiler ce programme
- Constater des différences entre les 2 versions

À la fin de l'atelier, une version corrigé du projet d'exercices sera fournie.

## Scénario pédagogique

Pour cet atelier, on va utiliser un dépôt GitHub contenant la base du projet.
Le but n’est pas de réécrire toute la simulation, mais de comprendre :

1. Comment décompiler
2. Analyser les changements
3. bdfb

Vous allez donc:

- Forker le projet pour pouvoir le modifer librement,
- Utiliser un container Docker pour garantir que tout fonctionne,
- Compiler et exécuter la simulation,
- Effectuer des exercices guidés.

## Étape 1 — Installation et configuration

### 1.0 Récupérer le projet sur GitHUB

Avant tout, vous devez forker ce dépôt:

<!--lien vers le dépot github-->

Cela vous permet d'avoir votre propre copie modifiable.
Ensuite, clonez votre fork:

```bash
git clone https://github.com/<votre_nom>/reverseEngineering
cd reverseEngineering
```

### 1.1 Ouvrir le projet dans un conteneur

Nous allons utiliser Dev Containers afin d'avoir un environnement complet sans rien installer sur votre machine.

Dans VS Code:

1. Appuyer sur CTRL + SHIFT + P
2. Tapez : Dev Containers: Open Folder in Container
3. VS Code va construire l'image Docker automatiquement

![Dev Containers](/static/images/devContainers.png)
Vous pouvez aussi utiliser "Rebuild and Reopen in Container" si le container existe déjà.

### 1.2 Dockerfile utilisé

Le projet utilise le Dockerfile suivant:

<!-- Mettre le dockerfile -->

Ce Dockerfile installe toute les dépendances nécessaires: ....

### 1.3 Installation du décompilateur

## Étape 2 — Création d'un petit programme en C

### 2.1 Écrire un programme simple avec différentes fonctions

### 2.2 Compiler et exécuter le programme

## Étape 3 — Décompilation du programme

### 3.1 Ouvrir l'exécutable dans le décompilateur

### 3.2 Retrouver les fonctions

### 3.3 Comparer le code décompilé avec le code original

## Exercices

### Exercice 1 — Analyse statique : trouver le mot de passe caché

### Exercice 2 — Analyse dynamique : suivre l'exécution du programme

### Exercice 3 — Modifier le comportement du programme

## Récapitulatif des commandes importantes

## Corrigé des exercices

```

```
