# Séance 2 — Exercices

Banque d'énoncés de la séance (échauffement, ★, autonomie, bonus). Pour l'oral et la révision. Pas de corrigés.

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_02.html">Slides</a>
  <a href="syllabus_seance_02.html">Syllabus</a>
</nav>

## Échauffement

### Canning ch. 6 : Tower of Hanoi / *mergesort* (papier)

Tower of Hanoi, $n$ disques : écrire la récurrence et le coût. *Mergesort* récursif : écrire la récurrence et conclure via le théorème maître. Titres cités seulement.

## ★ Collectif

### Power(x, n)

Calculer $x^n$ ($n$ entier, éventuellement négatif). Viser $O(\log |n|)$. Clarifier $x = 0$, $n = 0$, $n < 0$. Dürr 14.4 *Fast Exponentiation*.

### Binary Search

Tableau **trié** `a`, valeur `x`. Renvoyer un indice $i$ avec `a[i] == x`, ou `-1`.

Variante ★ *first occurrence* : renvoyer le premier indice où `x` apparaît (ne pas s'arrêter au premier hit). EPI 8.1 *Search a sorted array for first occurrence of k*.

### Merge Two Sorted Lists

Deux listes Python **déjà triées**. Produire une liste triée fusionnée. Dürr 4.1 *Merge of Sorted Lists*.

## Autonomie

### Search Insert Position

Tableau trié sans doublon, valeur `target`. Indice où l'insérer pour garder l'ordre.

### Find Peak Element

`nums[i] != nums[i+1]`. Un **pic** : `nums[i] >` ses voisins (bords : $-\infty$). Renvoyer **un** indice de pic. Temps $O(\log n)$.

### Generate Parentheses

Toutes les chaînes de $n$ paires de parenthèses **bien formées**.

## Bonus

### EPI 12.1 *Generate the power set*

Toutes les sous-ensembles de `{0..n-1}` (ou d'une liste distincte). Titre seulement ; réapparaît en S13 (*Subsets*).

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_02.html">Slides</a>
  <a href="syllabus_seance_02.html">Syllabus</a>
</nav>

<footer class="site-footer"><a href="mailto:shuraux@he2b.be">Sylvain Huraux - HE2B - ISIB</a></footer>
