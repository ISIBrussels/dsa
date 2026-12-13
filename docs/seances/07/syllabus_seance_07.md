# Séance 7 — *BST* et équilibrage

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_07.html">Slides</a>
  <a href="exercices_seance_07.html">Exercices</a>
</nav>

## Plan

1. Propriété *BST* ; recherche, insertion, suppression
2. Infixe et ordre trié
3. Banque *BST* : Validate, Kth, reconstruction, serialize
4. Dégénérescence et équilibrage
5. Rotations ; AVL et rouge-noir (principe)
6. Python : `bisect`, arbres ordonnés

## Objectifs de la séance

- Propriété *BST* ; recherche, insertion, suppression
- Infixe ↔ ordre trié
- Dégénérescence en liste ; besoin d'équilibrer
- AVL / rouge-noir : rotations, garanties (principe)
- Python pratique : `bisect`, `sortedcontainers`

Ancres : Goodrich ch. 11, Canning ch. 8–10.

## Propriété de recherche

Pour **chaque** nœud $u$ :

- toutes les clés du sous-arbre **gauche** sont $< u.val$
- toutes les clés du sous-arbre **droit** sont $> u.val$

(Les égalités : clarifier si l'énoncé interdit les doublons.)

Ce n'est **pas** seulement « enfant gauche $<$ parent $<$ enfant droit ».

## Recherche

```python
def search(u, x):
    while u and u.val != x:
        u = u.left if x < u.val else u.right
    return u
```

Temps $O(h)$. Si l'arbre est équilibré, $h = O(\log n)$.  
Si peigne, $h = n$.

## Insertion

Descendre comme une recherche jusqu'à un `None`, accrocher le nouveau nœud.

L'ordre d'insertion décide de la forme.  
Insérer $1,2,3,\ldots,n$ dans cet ordre : liste chaînée vers la droite.

## Suppression (trois cas)

1. feuille : détacher
2. un seul enfant : remplacer par cet enfant
3. deux enfants : remplacer la clé par le **successeur** infixe (min du sous-arbre droit), puis supprimer ce successeur (cas 1 ou 2)

Dessiner un exemple avant de coder `Delete Node in a BST`.

## Infixe d'un *BST*

L'infixe d'un *BST* produit les clés **triées**.

Conséquence : pour le $k$-ième plus petit, un infixe qui s'arrête à $k$ suffit ($O(h+k)$).

## Exo immédiat ★ Validate BST

**Contrat.** L'arbre satisfait-il la propriété *BST* stricte ? EPI 11.1.

Erreur fréquente : ne comparer qu'aux enfants.

Correct : transmettre des **bornes** `(lo, hi)` ouvertes.  
Gauche : `(lo, u.val)` ; droite : `(u.val, hi)`.

Alternative : infixe strictement croissant.

## ★ Kth Smallest Element in a BST

**Contrat.** $k$-ième plus petite valeur ($k$ 1-based).

Infixe itératif avec *stack*, compteur. S'arrêter dès $k$.

Si l'arbre était modifié souvent, on stockerait la taille des sous-arbres (arbre d'ordre). Hors programme d'implémentation aujourd'hui.

## Construct from Preorder and Inorder

**Contrat.** Reconstruire l'arbre binaire (clés uniques) à partir du préfixe et de l'infixe.

Le premier préfixe est la racine. Dans l'infixe, elle coupe gauche / droite.  
Récursion sur les deux segments. Un `dict` valeur → indice d'infixe évite de rechercher $O(n)$.

Variante *BST from Preorder* : pas besoin d'infixe (bornes ou *stack*).

## Serialize / Deserialize Binary Tree

**Contrat.** Encoder l'arbre en chaîne, puis le reconstruire **à l'identique**.

Préfixe avec marqueurs `None` (ex. `#`) suffit.  
*BFS* avec `#` aussi.

Le contrat exige un aller-retour : tester `deserialize(serialize(t))` structurellement.

## Insert / Delete

Coder `insert` (récursif ou itératif).  
`delete` : les trois cas, successeur = min à droite.

Tests : supprimer une feuille, une racine à deux enfants, une clé absente.

## Convert Sorted Array to BST

**Contrat.** Tableau trié. Construire un *BST* **équilibré en hauteur**.

Prendre le milieu comme racine, récursion gauche / droite.  
Hauteur $O(\log n)$.

## Pourquoi équilibrer ?

Sans invariant de hauteur, les opérations $O(h)$ deviennent $O(n)$.

Un arbre **équilibré** garantit $h = O(\log n)$ après insertions / suppressions.

## Rotations (idée)

Rotation droite sur `y` (enfant gauche `x`) :

```text
      y              x
     / \            / \
    x   C    →     A   y
   / \                / \
  A   B              B   C
```

L'infixe est **préservé**. La hauteur locale peut baisser.

Rotation gauche : symétrique.

## AVL et rouge-noir (garanties)

**AVL.** Pour tout nœud, $|h_L - h_R| \le 1$. Après insertion / suppression, remonter et tourner (cas LL, RR, LR, RL). Hauteur $\le 1.44\log n$ environ.

**Rouge-noir.** Coloration + règles (racine noire, pas deux rouges de suite, même nombre de noirs sur tout chemin). Hauteur $\le 2\log(n+1)$. Moins rigide que AVL, souvent moins de rotations.

Aujourd'hui : **comprendre** rotations et garanties. Canning ch. 10 : exercice papier, pas un AVL complet.

## Exo papier : rotations

Insérer `10, 20, 30` dans un AVL vide.  
Montrer le déséquilibre RR et la rotation gauche.

Puis `30, 10, 20` : cas LR (deux rotations).

## Python : `bisect` et arbres ordonnés

`bisect.bisect_left(a, x)` : recherche d'insertion dans une **liste triée**, $O(\log n)$.  
Mais `insort` décale : insertion $O(n)$.

`sortedcontainers` (SortedList) : insertions / recherches plus adaptées si on a besoin d'un ordre dynamique.  
En entretien, on décrit souvent le *BST* / *heap* même si la stdlib suffit en prod.

## Banque de séance

| Rôle | Problème |
| --- | --- |
| Échauffement | recherche / insertion papier |
| ★ | Validate BST ; Kth Smallest ; Construct from Pre/In |
| Autonomie | Serialize ; Insert/Delete ; Sorted Array to BST ; rotations papier |
| Bonus | Recover Binary Search Tree |

## Bonus : Recover Binary Search Tree

Deux nœuds d'un *BST* ont été **échangés**. Les remettre en place.

Infixe : détecter les deux inversions. Espace $O(1)$ possible (Morris), hors exigence si le temps manque.

## Conclusion

- *BST* : invariant **global** de sous-arbres, pas local seulement
- $O(h)$ : la forme compte
- Rotations = rééquilibrer sans casser l'infixe
- AVL / RN : garanties $O(\log n)$ ; en Python, connaître aussi `bisect`

Prochaine séance : *heaps*, *priority queues*, Tries.

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_07.html">Slides</a>
  <a href="exercices_seance_07.html">Exercices</a>
</nav>

<footer class="site-footer"><a href="mailto:shuraux@he2b.be">Sylvain Huraux - HE2B - ISIB</a></footer>
