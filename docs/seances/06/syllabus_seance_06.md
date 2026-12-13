# Séance 6 — *Binary trees* et parcours

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_06.html">Slides</a>
  <a href="exercices_seance_06.html">Exercices</a>
</nav>

## Plan

1. Vocabulaire des *binary trees*
2. *DFS* : préfixe, infixe, postfixe (récursif / itératif)
3. *BFS* / *level order*
4. Raisonnement ascendant vs descendant
5. Banque : profondeur, invert, LCA, diamètre, Path Sum
6. Height-balanced (EPI 6.1)

## Objectifs de la séance

- Vocabulaire : arité, profondeur, hauteur, complet, équilibré
- *DFS* : préfixe, infixe, postfixe, récursif et itératif
- *BFS* par niveau avec une *queue*
- Récursion : retour ascendant vs accumulation descendante

Ancres : Goodrich ch. 8, Canning ch. 8, Karumanchi ch. 6.

## Nœud d'arbre binaire

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right
```

Chaque nœud a au plus **deux** enfants.  
Un arbre vide = `None`.

## Vocabulaire

- **racine** : nœud sans parent
- **feuille** : pas d'enfant
- **profondeur** d'un nœud : distance à la racine (racine = 0, ou 1 selon l'énoncé : **clarifier**)
- **hauteur** d'un arbre : plus grande profondeur
- **complet** : tous les niveaux remplis sauf éventuellement le dernier, tassé à gauche
- **équilibré** (sens courant d'exo) : pour tout nœud, $|h_L - h_R| \le 1$

## Exo immédiat : lire un arbre

Dessiner l'arbre

```text
      3
     / \
    9  20
       / \
      15  7
```

Donner : hauteur, feuilles, profondeur de `15`, liste des nœuds niveau par niveau.

## *DFS* : trois ordres

Pour un nœud $u$ :

- **préfixe** (*preorder*) : $u$, gauche, droite
- **infixe** (*inorder*) : gauche, $u$, droite
- **postfixe** (*postorder*) : gauche, droite, $u$

Sur un *BST* (S7), l'infixe donne l'ordre **trié**.

## *DFS* récursif

```python
def preorder(u, out):
    if u is None:
        return
    out.append(u.val)
    preorder(u.left, out)
    preorder(u.right, out)
```

Temps $\Theta(n)$, espace pile $O(h)$ ($h$ hauteur).  
Pire $h = n$ (arbre « peigne »).

## *DFS* itératif (préfixe)

*Stack* : empiler la racine ; dépiler, visiter, empiler **droite puis gauche** (pour sortir gauche d'abord).

Infixe itératif : descendre tout à gauche en empilant, visiter, puis aller à droite.

## *BFS* / *level order*

File : on visite niveau par niveau.

```python
from collections import deque

def bfs(root):
    if not root:
        return []
    q, out = deque([root]), []
    while q:
        u = q.popleft()
        out.append(u.val)
        if u.left:  q.append(u.left)
        if u.right: q.append(u.right)
    return out
```

Pour grouper par niveau : mémoriser `len(q)` au début de chaque niveau.

## Ascendant vs descendant

**Ascendant** (*bottom-up*) : les enfants renvoient une info, le parent la combine.  
Ex. hauteur = `1 + max(hL, hR)`.

**Descendant** (*top-down*) : on transmet un état depuis la racine (somme de chemin, profondeur).

Choisir selon **où** se calcule la réponse (à la feuille, ou à chaque nœud).

## Démo + ★ Maximum Depth

**Contrat.** Nombre de nœuds sur le plus long chemin racine → feuille (souvent hauteur + 1 si racine seule = 1 : **lire l'énoncé**).

Ascendant : `0` si `None`, sinon `1 + max(depth(left), depth(right))`.

Version *BFS* : compter les niveaux.

## ★ Invert Binary Tree

**Contrat.** Pour chaque nœud, échanger `left` et `right`.

```python
def invert(u):
    if not u:
        return None
    u.left, u.right = invert(u.right), invert(u.left)
    return u
```

Itératif : *stack* ou *queue*, même échange à chaque nœud.

## ★ Binary Tree Level Order Traversal

**Contrat.** Liste de listes : valeurs niveau par niveau, gauche → droite.

EPI 5.2 *Compute binary tree nodes in order of increasing depth*.

*BFS* + taille de file. Variante : zigzag (inverser un niveau sur deux).

## Lowest Common Ancestor

**Contrat.** Arbre binaire **quelconque** (pas forcément *BST*). Ancêtre commun le plus bas de `p` et `q`. Dürr 10.2.

Ascendant : si le sous-arbre contient `p` ou `q`, le nœud le remonte.  
Si gauche **et** droite ramènent quelque chose, le nœud courant est le LCA.

Hypothèse classique : `p` et `q` existent dans l'arbre.

## Diameter of Binary Tree

**Contrat.** Plus long chemin (en **arêtes**) entre deux nœuds. Pas forcément via la racine.

À chaque nœud : diamètre local = `hL + hR` (hauteurs en arêtes).  
La hauteur remontée reste `1 + max(hL, hR)`.

Cousin : Dürr 10.3 *Longest Path in a Tree*.

## Path Sum

**Contrat.** Existe-t-il un chemin **racine → feuille** dont la somme vaut `target` ?

Descendant : soustraire `u.val` à `target` restant.  
À une feuille : tester `reste == 0`.

Variante : lister tous ces chemins (*backtracking* + copie du chemin).

## Height-balanced (EPI 6.1)

**Contrat.** Pour tout nœud, les hauteurs gauche / droite diffèrent d'au plus 1.

Naïf : pour chaque nœud, recalculer les hauteurs → $O(n^2)$ sur un peigne.

Ascendant : renvoyer `-1` dès qu'un sous-arbre est déséquilibré ; sinon la hauteur. Un seul passage $O(n)$.

## Banque de séance

| Rôle | Problème |
| --- | --- |
| Échauffement | lecture d'arbre ; Maximum Depth |
| ★ | Depth ; Invert ; Level Order |
| Autonomie | LCA ; Diameter ; Path Sum ; EPI 6.1 |
| Bonus | Serialize / Deserialize (début S7) |

## Conclusion

- Dessiner l'arbre, clarifier hauteur vs profondeur
- *DFS* : ordre de visite ; *BFS* : niveaux + `deque`
- Ascendant pour agréger ; descendant pour propager un état
- Un passage $O(n)$ dès qu'on combine hauteur + réponse

Prochaine séance : *BST* et équilibrage.

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_06.html">Slides</a>
  <a href="exercices_seance_06.html">Exercices</a>
</nav>

<footer class="site-footer"><a href="mailto:shuraux@he2b.be">Sylvain Huraux - HE2B - ISIB</a></footer>
