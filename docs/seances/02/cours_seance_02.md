---
marp: true
theme: isib
title: "Séance 2 — Récursivité et *divide and conquer*"
paginate: true
header: "DSA — Séance 2 [Sylvain Huraux - HE2B - ISIB](mailto:shuraux@he2b.be)"
footer: "[Accueil](../../index.html)"
---

## Séance 2

Récursivité et *divide and conquer*

Bloc : Fondations

[Syllabus](syllabus_seance_02.html)
[Quiz](quiz_seance_02.html)
[Exercices](exercices_seance_02.html)

---

## Objectifs de la séance

- Pile d'appels, condition d'arrêt, limites de récursion (`sys.setrecursionlimit`).
- Mémoïsation (`functools.lru_cache`).
- *Divide and conquer*, théorème maître (énoncé et utilisation pratique).
- Recherche binaire : invariant de boucle, preuve de terminaison et correction.
- Introduction au backtracking.

---

## Démo live

Fibonacci (récursif naïf → mémoïsé), puis Binary Search avec preuve d'invariant.

---

## Point d'ancrage théorique

Preuve d'exactitude de la dichotomie via un invariant de boucle.

---

## Structure type (3 h)

- ~45 min : cours magistral (concepts et rigueur)
- ~15 min : démo live coding
- ~2 h : exercices pratiques avec correction collective de 1–2 problèmes clés

---

## Pour la suite

Les slides détaillés seront enrichis séance par séance.
Appliquer la méthode d'entretien sur chaque exercice.
