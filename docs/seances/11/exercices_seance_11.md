# Séance 11 — Exercices

Banque d'énoncés de la séance (échauffement, ★, autonomie, bonus). Pour l'oral et la révision. Pas de corrigés.

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_11.html">Slides</a>
  <a href="syllabus_seance_11.html">Syllabus</a>
</nav>

## Échauffement

### Tracer Dijkstra (papier)

Sommets `A B C D`. Arêtes `A-B:1`, `A-C:4`, `B-C:2`, `B-D:6`, `C-D:3`. Source `A`. Tableau `dist` après chaque figement. Chemin vers `D`.

### Shortest Path in Binary Matrix

Grille $n\times n$, `0` libre, `1` bloqué. Plus court chemin 8-connexe de $(0,0)$ à $(n-1,n-1)$, longueur en **cellules**. `-1` si impossible.

## ★ Collectif

### Word Ladder

`beginWord`, `endWord`, dictionnaire. Plus courte chaîne où l'on change **une** lettre à la fois, chaque mot intermédiaire dans le dictionnaire. Longueur (0 si impossible). Clarifier : `beginWord` compte-t-il dans la longueur ?

### Network Delay Time

Graphe orienté pondéré, $n$ nœuds, source $k$. Temps pour que le signal atteigne **tous** les nœuds (`-1` si un nœud est injoignable). Dürr 8.3 *Graphs with Non-negative Weights—Dijkstra*.

### Cheapest Flights Within K Stops

Vols pondérés, source, dest, au plus $K$ escales ($K+1$ arêtes). Prix min, ou `-1`.

## Autonomie

### Path With Minimum Effort

Grille de hauteurs. Un chemin 4-connexe. L'**effort** = max des écarts absolus entre cases consécutives. Minimiser l'effort.

### 0-1 BFS (Dürr 8.2 *Graphs with Weights 0 or 1*)

Graphe dont les poids sont dans $\{0,1\}$. Plus courts chemins depuis une source. Titre seulement.

### Bellman-Ford papier (Dürr 8.4)

Petit graphe : une arête négative **sans** cycle négatif, puis un cycle négatif. Observer `dist` après chaque passe. Détection de cycle de poids négatif. Titre seulement.

## Bonus

### Dürr 8.5 *Floyd–Warshall*

Toutes paires de plus courts chemins, $V$ petit, $O(V^3)$. Titre seulement.

### Swim in Rising Water

Grille de hauteurs. Le temps $t$ permet les cases $\le t$. Temps minimal pour aller de $(0,0)$ à $(n-1,n-1)$.

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_11.html">Slides</a>
  <a href="syllabus_seance_11.html">Syllabus</a>
</nav>

<footer class="site-footer"><a href="mailto:shuraux@he2b.be">Sylvain Huraux - HE2B - ISIB</a></footer>
