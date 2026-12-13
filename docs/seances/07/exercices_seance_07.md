# Séance 7 — Exercices

Banque d'énoncés de la séance (échauffement, ★, autonomie, bonus). Pour l'oral et la révision. Pas de corrigés.

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_07.html">Slides</a>
  <a href="syllabus_seance_07.html">Syllabus</a>
</nav>

## Échauffement

### Recherche / insertion (papier)

*BST* vide. Insérer `5, 2, 8, 1, 3`. Dessiner l'arbre. Chercher `3`, puis `4` (chemin parcouru). Insérer `7` et redessiner.

## ★ Collectif

### Validate Binary Search Tree

L'arbre satisfait-il la propriété *BST* stricte ? EPI 11.1 *Test if a binary tree satisfies the BST property*.

### Kth Smallest Element in a BST

$k$-ième plus petite valeur ($k$ 1-based).

### Construct Binary Tree from Preorder and Inorder Traversal

Reconstruire l'arbre binaire (clés uniques) à partir du préfixe et de l'infixe.

Variante : *BST* à partir du seul préfixe (pas besoin d'infixe).

## Autonomie

### Serialize and Deserialize Binary Tree

Encoder l'arbre en chaîne, puis le reconstruire **à l'identique**. Tester `deserialize(serialize(t))` structurellement.

### Insert into a BST / Delete Node in a BST

Coder `insert`. `delete` : feuille, un enfant, deux enfants (successeur = min à droite). Tests : supprimer une feuille, une racine à deux enfants, une clé absente.

### Convert Sorted Array to Binary Search Tree

Tableau trié. Construire un *BST* **équilibré en hauteur**.

### Rotations AVL (papier)

Canning ch. 10. Insérer `10, 20, 30` dans un AVL vide : déséquilibre RR et rotation gauche. Puis `30, 10, 20` : cas LR. Pas d'AVL complet. Titre de chapitre seulement.

## Bonus

### Recover Binary Search Tree

Deux nœuds d'un *BST* ont été **échangés**. Les remettre en place.

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_07.html">Slides</a>
  <a href="syllabus_seance_07.html">Syllabus</a>
</nav>

<footer class="site-footer"><a href="mailto:shuraux@he2b.be">Sylvain Huraux - HE2B - ISIB</a></footer>
