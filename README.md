# 🥚 Ellipse Packing Problem — Hybrid PSO + Tabu Search

Optimisation du placement de **67 ellipses** dans un rectangle de **surface minimale**, sans chevauchement, à l'aide d'un algorithme **hybride PSO (Particle Swarm Optimization) + Tabu Search**.

---

## 📌 Table des matières

- [Contexte et problématique](#-contexte-et-problématique)
- [Objectifs](#-objectifs)
- [Contraintes du problème](#-contraintes-du-problème)
- [Configurations étudiées](#-configurations-étudiées)
- [Méthodologie](#-méthodologie)
  - [Représentation d'une solution](#représentation-dune-solution)
  - [Fonction objectif](#fonction-objectif)
  - [Détection de collisions](#détection-de-collisions)
  - [Algorithme PSO (5 étapes)](#algorithme-pso-5-étapes)
  - [Recherche locale : Tabu Search](#recherche-locale--tabu-search)
  - [Hybridation PSO + Tabu](#hybridation-pso--tabu)
- [Initialisation volontairement mauvaise](#-initialisation-volontairement-mauvaise)
- [Structure du projet](#-structure-du-projet)
- [Installation](#-installation)
- [Utilisation](#-utilisation)
- [Résultats attendus](#-résultats-attendus)
- [Complexité et performances](#-complexité-et-performances)
- [Améliorations possibles](#-améliorations-possibles)
- [Auteur et licence](#-auteur-et-licence)

---

## 🧭 Contexte et problématique

Dans de nombreux domaines (logistique, conception industrielle, packing, PCB, découpe de matériaux…), il faut **organiser un ensemble d'objets dans un espace limité** en minimisant la surface occupée.

Le **Ellipse Packing Problem** consiste à placer `N = 67` ellipses identiques (par configuration) dans un rectangle, en respectant :

- **Aucun chevauchement** entre les ellipses ;
- **Contention** : chaque ellipse reste dans le rectangle englobant ;
- **Minimisation de l'aire** du rectangle.

Ce problème est **NP-difficile** (généralisation du bin packing / circle packing), avec un espace de recherche continu (positions + orientations) de très grande dimension :

---

## 🎯 Objectifs

1. **Minimiser l'aire** `A = W × H` du rectangle englobant toutes les ellipses.
2. **Garantir l'absence de chevauchement** (contrainte dure).
3. **Comparer trois configurations** de ratios d'ellipse.
4. **Démontrer l'apport** d'une hybridation **PSO → Tabu Search** par rapport au PSO seul.
5. **Partir d'une initialisation très mauvaise** (toutes les ellipses empilées au centre) pour visualiser l'amélioration.

---

## 📐 Contraintes du problème

### Paramètres

| Paramètre | Valeur | Description |
|---|---|---|
| `N` | `67` | Nombre d'ellipses |
| `NUM_POINTS` | `80` | Points d'approximation polygonale par ellipse |
| `COLLISION_SCALE` | `1.001` | Marge de sécurité pour la détection de collisions |
| `ellipse_shapes` | `(2,1)`, `(3,1)`, `(3,2)` | Ratios `a:b` des demi-axes |

### Contraintes géométriques

#### ✅ Contrainte 1 — Non-chevauchement

Pour toutes paires `(i, j)` d'ellipses :

Les ellipses sont approximées par des **polygones à 80 points** via `shapely.geometry.Polygon`, avec un **facteur d'échelle 1.001** pour rendre la détection prudente (évite les faux négatifs dus à l'approximation).

#### ✅ Contrainte 2 — Contention

Chaque ellipse doit rester **entièrement** contenue dans le rectangle englobant (calculé dynamiquement comme la bounding box de toutes les ellipses).

---

## 🔷 Configurations étudiées

| # | Ratio `a:b` | Demi-axes | Nombre d'ellipses |
|---|---|---|---|
| 1 | **2:1** | `a = 2, b = 1` | 67 |
| 2 | **3:1** | `a = 3, b = 1` | 67 |
| 3 | **3:2** | `a = 3, b = 2` | 67 |

Chaque configuration est optimisée indépendamment (3 runs par configuration pour estimer la moyenne).

---

## 🧠 Méthodologie

### Représentation d'une solution

Une solution est un tableau NumPy de forme `(N, 3)` :

```python
solution[i] = [x_i, y_i, theta_i]
┌─────────────────┐      ┌─────────────────┐
│   PSO (global)  │ ───▶ │  Tabu (local)   │
│  120 itérations │      │  40 itérations  │
└─────────────────┘      └─────────────────┘
        │                         │
        └──────────┬──────────────┘
                   ▼
          Meilleure solution
