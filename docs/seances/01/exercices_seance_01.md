# Séance 1 — Exercices

Banque d'énoncés de la séance (échauffement, ★, autonomie, bonus). Pour l'oral et la révision. Pas de corrigés.

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_01.html">Slides</a>
  <a href="syllabus_seance_01.html">Syllabus</a>
</nav>

## Échauffement

### Contains Duplicate

Liste d'entiers `nums`. Renvoyer `True` s'il existe deux indices distincts avec la même valeur.

### Valid Anagram

Deux chaînes `s` et `t`. Renvoyer `True` si elles ont exactement les mêmes lettres, avec les mêmes multiplicités. Cousin cité : EPI 9.1 *Is an anonymous letter constructible?*.

### Two Sum

Tableau d'entiers `nums`, cible `target`. Retourner les **indices** $i, j$ tels que `nums[i] + nums[j] == target`.

Variantes de séance : renvoyer les **valeurs** plutôt que les indices ; lister **toutes** les paires d'indices (attention aux doublons de valeurs).

## ★ Collectif

### Best Time to Buy and Sell Stock

`prices[i]` = prix au jour $i$. Un seul achat puis une seule vente **après**. Maximiser le profit (0 si impossible).

### Product of Array Except Self

Pour chaque `i`, le produit de tous les éléments **sauf** `nums[i]`. Interdit d'utiliser la division. Temps $O(n)$. Idée voisine : EPI 21.2 *maximum product of all entries but one*.

## Autonomie

### Group Anagrams

Grouper les mots qui sont anagrammes les uns des autres. L'ordre des groupes n'importe pas.

### Dürr 4.3 *Duplicates in a Range*

Dans une fenêtre de taille bornée (ou une plage de valeurs), détecter un doublon trop proche. Énoncé du livre : titre seulement, voir l'ouvrage.

## Bonus

### First Missing Positive

Premier entier **strictement positif** absent d'un tableau non trié. Viser $O(n)$ temps et $O(1)$ espace **hors énoncé** (mutation autorisée selon le contrat). Niveau Hard.

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_01.html">Slides</a>
  <a href="syllabus_seance_01.html">Syllabus</a>
</nav>

<footer class="site-footer"><a href="mailto:shuraux@he2b.be">Sylvain Huraux - HE2B - ISIB</a></footer>
