# Séance 10 — Exercices

Banque d'énoncés de la séance (échauffement, ★, autonomie, bonus). Pour l'oral et la révision. Pas de corrigés.

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_10.html">Slides</a>
  <a href="syllabus_seance_10.html">Syllabus</a>
</nav>

## Échauffement

### Kahn à la main

Graphe : `5→2`, `5→0`, `4→0`, `4→1`, `2→3`, `3→1`.

1. degrés entrants
2. un ordre topo possible
3. que se passe-t-il si on ajoute `1→5` ?

### Union-Find papier

`n = 6`. Unions `(0,1)`, `(1,2)`, `(3,4)`.

1. forêts après chaque union (union par taille)
2. `find(2)`, `find(5)`
3. `union(2,4)` : nouvelle racine ?

## ★ Collectif

### Course Schedule

$n$ cours, prérequis `[a, b]` = « $b$ avant $a$ ». Peut-on tout suivre ?

### Course Schedule II

Renvoyer **un** ordre possible, ou `[]` s'il y a un cycle. Dürr 6.7 *Topological Sort*.

### Number of Connected Components in an Undirected Graph

$n$ nœuds, arêtes non orientées. Nombre de composantes.

### Redundant Connection

Arbre + **une** arête en trop. Renvoyer l'arête qui crée le cycle (la dernière dans l'ordre de l'énoncé).

## Autonomie

### Graph Valid Tree

$n$ nœuds, arêtes non orientées. Est-ce un **arbre** ? (exactement $n-1$ arêtes **et** connexe, ou : pas de cycle **et** connexe)

### Accounts Merge

Comptes `[nom, email...]`. Fusionner les comptes qui partagent un email. Même nom, emails triés.

### Alien Dictionary

Mots triés dans un ordre **inconnu** d'alphabet. Reconstruire un ordre des lettres (ou `""` si impossible). Medium+ / Hard selon l'énoncé public.

### Kruskal (aperçu) Dürr 10.4 *Minimum Weight Spanning Tree—Kruskal*

MST : ajouter les arêtes par poids croissant si elles ne ferment pas de cycle. S'arrêter à $n-1$ arêtes. Titre seulement.

## Bonus

### Critical Connections in a Network

Graphe non orienté. Trouver les arêtes dont la suppression augmente le nombre de composantes (ponts). Hors programme strict (Tarjan).

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_10.html">Slides</a>
  <a href="syllabus_seance_10.html">Syllabus</a>
</nav>

<footer class="site-footer"><a href="mailto:shuraux@he2b.be">Sylvain Huraux - HE2B - ISIB</a></footer>
