# Séance 6 — Exercices

Banque d'énoncés de la séance (échauffement, ★, autonomie, bonus). Pour l'oral et la révision. Pas de corrigés.

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_06.html">Slides</a>
  <a href="syllabus_seance_06.html">Syllabus</a>
</nav>

## Échauffement

### Lire un arbre

Dessiner l'arbre

```text
      3
     / \
    9  20
       / \
      15  7
```

Donner : hauteur, feuilles, profondeur de `15`, liste des nœuds niveau par niveau.

### Maximum Depth of Binary Tree

Nombre de nœuds sur le plus long chemin racine → feuille (souvent hauteur + 1 si racine seule = 1 : **lire l'énoncé**).

## ★ Collectif

### Maximum Depth of Binary Tree

Même énoncé que l'échauffement (correction collective possible).

### Invert Binary Tree

Pour chaque nœud, échanger `left` et `right`.

### Binary Tree Level Order Traversal

Liste de listes : valeurs niveau par niveau, gauche → droite. EPI 5.2 *Compute binary tree nodes in order of increasing depth*. Variante : zigzag (inverser un niveau sur deux).

## Autonomie

### Lowest Common Ancestor

Arbre binaire **quelconque** (pas forcément *BST*). Ancêtre commun le plus bas de `p` et `q`. Hypothèse classique : `p` et `q` existent dans l'arbre. Dürr 10.2 *Lowest Common Ancestor*.

### Diameter of Binary Tree

Plus long chemin (en **arêtes**) entre deux nœuds. Pas forcément via la racine. Cousin : Dürr 10.3 *Longest Path in a Tree*.

### Path Sum

Existe-t-il un chemin **racine → feuille** dont la somme vaut `target` ? Variante : lister tous ces chemins.

### EPI 6.1 *Test if a binary tree is height-balanced*

Pour tout nœud, les hauteurs gauche / droite diffèrent d'au plus 1. Titre seulement.

## Bonus

### Serialize and Deserialize Binary Tree

Encoder l'arbre en chaîne, puis le reconstruire **à l'identique**. Début S7.

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_06.html">Slides</a>
  <a href="syllabus_seance_06.html">Syllabus</a>
</nav>

<footer class="site-footer"><a href="mailto:shuraux@he2b.be">Sylvain Huraux - HE2B - ISIB</a></footer>
