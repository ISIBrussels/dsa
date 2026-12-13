# Séance 9 — Exercices

Banque d'énoncés de la séance (échauffement, ★, autonomie, bonus). Pour l'oral et la révision. Pas de corrigés.

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_09.html">Slides</a>
  <a href="syllabus_seance_09.html">Syllabus</a>
</nav>

## Échauffement

### Flood Fill

Image, pixel de départ, nouvelle couleur. Recolorer la composante 4-connexe de même couleur d'origine. Si la nouvelle couleur = l'ancienne : ne rien faire.

### Mini-implémentation Dürr 6.3–6.5

Sur un petit graphe non orienté donné en liste d'adjacence :

1. *DFS* depuis 0
2. *BFS* depuis 0 + distances
3. nombre de composantes

Titres : Dürr 6.3–6.5 (*DFS* / *BFS* / *Connected Components*).

## ★ Collectif

### Number of Islands

Grille `'1'` terre, `'0'` eau. Une île = composante 4-connexe de terres. Compter les îles. EPI 15.1 *Paint a Boolean matrix* ; Dürr 6.2 *Implicit Graphs*.

### Clone Graph

Copie profonde d'un graphe non orienté (nœuds avec `neighbors`).

### Rotting Oranges

`2` pourri, `1` frais, `0` vide. Chaque minute, un frais 4-voisin d'un pourri pourrit. Minutes jusqu'à plus de frais (`-1` si impossible).

## Autonomie

### Pacific Atlantic Water Flow

Hauteurs. L'eau coule vers une case $\le$ voisine. Cases d'où l'eau peut atteindre **Pacifique et Atlantique**.

### Max Area of Island

Comme Number of Islands, mais renvoyer la **taille** maximale d'une composante (0 si aucune).

## Bonus

### Surrounded Regions

Capturer les régions de `'O'` **entièrement** entourées de `'X'`. Les `'O'` reliés au **bord** survivent.

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_09.html">Slides</a>
  <a href="syllabus_seance_09.html">Syllabus</a>
</nav>

<footer class="site-footer"><a href="mailto:shuraux@he2b.be">Sylvain Huraux - HE2B - ISIB</a></footer>
