# Séance 10 — *Topological sort* et Union-Find

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_10.html">Slides</a>
  <a href="exercices_seance_10.html">Exercices</a>
</nav>

## Plan

1. DAG et *topological sort*
2. Kahn et *DFS* post-ordre
3. Course Schedule I / II
4. Union-Find : `find`, compression, union par rang
5. Composantes, Redundant Connection, Graph Valid Tree, Accounts Merge
6. Alien Dictionary ; Kruskal (aperçu)

## Objectifs de la séance

- DAG et ordonnancement
- Topo : *DFS* post-ordre inversé ; Kahn (degrés entrants)
- Union-Find : compression de chemin, union par rang / taille

Ancres : Dürr 6.7–6.8, Karumanchi ch. 8–9, Goodrich ch. 14.

## DAG

**Directed Acyclic Graph** : orienté, **sans** cycle.

Un ordre topologique : chaque arête $u \to v$ a $u$ **avant** $v$.

Existe **ssi** le graphe est un DAG.

Usages : prérequis de cours, compilation, *DP* sur DAG.

## Kahn (degrés entrants)

1. calculer `indeg[v]`
2. enfiler tous les sommets de degré 0
3. dépiler $u$, l'ajouter à l'ordre, décrémenter les voisins ; enfiler ceux qui tombent à 0

Si l'ordre a moins de $V$ sommets : **cycle**.

Temps $O(V+E)$. Dürr 6.7 *Topological Sort*.

## Topo par *DFS*

*DFS*, à la **sortie** d'un sommet, l'empiler.  
L'ordre topo = pile inversée (post-ordre inversé).

Détection de cycle : état blanc / gris / noir.  
Un arc vers un gris = cycle.

## Exo immédiat : Kahn à la main

Graphe : `5→2`, `5→0`, `4→0`, `4→1`, `2→3`, `3→1`.

1. degrés entrants
2. un ordre topo possible
3. que se passe-t-il si on ajoute `1→5` ?

## ★ Course Schedule

**Contrat.** $n$ cours, prérequis `[a, b]` = « $b$ avant $a$ ». Peut-on tout suivre ?

Construire le graphe, détecter un cycle (Kahn ou *DFS*).

Clarifier le sens des arêtes (erreur fréquente).

## ★ Course Schedule II

**Contrat.** Renvoyer **un** ordre possible, ou `[]` s'il y a un cycle.

Kahn donne directement l'ordre.  
Si plusieurs sources degré 0, n'importe quel choix convient (sauf si l'énoncé demande l'ordre lexicographique : alors *heap* / tri).

## Union-Find (Disjoint Set)

Maintenir une partition de $\{0..n-1\}$ :

- `find(x)` : représentant de la classe de $x$
- `union(a, b)` : fusionner deux classes

Parent `p[x]`. Au départ `p[x] = x`.

## `find` et compression

```python
def find(x):
    while p[x] != x:
        p[x] = p[p[x]]   # compression partielle
        x = p[x]
    return x
```

Compression complète (récursive) : rattacher tout le chemin à la racine.

## Union par rang / taille

Toujours rattacher l'arbre **plus petit** sous le plus grand (ou rang inférieur sous supérieur).

Avec compression **et** union par rang : coût amorti quasi constant, $O(\alpha(n))$ (Ackermann inverse, $\le 4$ en pratique).

Sans ces heuristiques, un peigne rend `find` $O(n)$.

## Exo immédiat : UF papier

`n = 6`. Unions `(0,1)`, `(1,2)`, `(3,4)`.

1. forêts après chaque union (union par taille)
2. `find(2)`, `find(5)`
3. `union(2,4)` : nouvelle racine ?

## ★ Number of Connected Components

**Contrat.** $n$ nœuds, arêtes non orientées. Nombre de composantes.

UF : `n` au départ, chaque `union` réussie décrémente.  
Ou *DFS* S9 : les deux sont acceptables ; UF brille si les arêtes **arrivent en flux**.

## ★ Redundant Connection

**Contrat.** Arbre + **une** arête en trop. Renvoyer l'arête qui crée le cycle (la dernière dans l'ordre de l'énoncé).

Parcourir les arêtes : si `find(u) == find(v)`, c'est celle-là ; sinon `union`.

## Graph Valid Tree

**Contrat.** $n$ nœuds, arêtes non orientées. Est-ce un **arbre** ?

Deux conditions : exactement $n-1$ arêtes **et** connexe (ou : pas de cycle **et** connexe).

UF : une union qui échoue ⇒ cycle. À la fin, une seule composante.

## Accounts Merge

**Contrat.** Comptes `[nom, email...]`. Fusionner les comptes qui partagent un email. Même nom, emails triés.

UF sur les emails (indices). Relier tous les emails d'un compte au premier.  
Regrouper par racine, trier, préfixer le nom.

## Alien Dictionary

**Contrat.** Mots triés dans un ordre **inconnu** d'alphabet. Reconstruire un ordre des lettres (ou `""` si impossible).

Comparer deux mots consécutifs : premier caractère différent ⇒ arête $c_1 \to c_2$.  
Topo. Cycle ⇒ impossible. Préfixe plus long **avant** un préfixe plus court ⇒ impossible.

## Kruskal (aperçu) Dürr 10.4

MST : trier les arêtes par poids croissant.  
Ajouter si `find(u) != find(v)`, puis `union`.

UF empêche les cycles. On s'arrête à $n-1$ arêtes.

## Banque de séance

| Rôle | Problème |
| --- | --- |
| Échauffement | Kahn papier ; UF papier |
| ★ | Course Schedule ; Schedule II ; Components / Redundant |
| Autonomie | Valid Tree ; Accounts Merge ; Alien Dictionary ; Kruskal |
| Bonus | Critical Connections (Tarjan, hors programme strict) |

## Conclusion

- DAG ⇔ ordre topo
- Kahn : degrés 0 ; *DFS* : post-ordre + couleurs
- UF : `find` / `union`, compression + rang
- Cycle non orienté en flux d'arêtes ⇒ UF

Prochaine séance : *shortest paths*.

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_10.html">Slides</a>
  <a href="exercices_seance_10.html">Exercices</a>
</nav>

<footer class="site-footer"><a href="mailto:shuraux@he2b.be">Sylvain Huraux - HE2B - ISIB</a></footer>
