# Séance 5 — *Sorting* et recherche avancée

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_05.html">Slides</a>
  <a href="exercices_seance_05.html">Exercices</a>
</nav>

## Plan

1. Tris quadratiques : insertion, sélection
2. *Mergesort*, *quicksort*, partition
3. Borne $\Omega(n\log n)$ ; tris linéaires ; Timsort
4. ★ Sort Colors, Merge Intervals
5. *Binary search on answer* ; Quickselect ; tableau tourné
6. Banque de séance

## Objectifs de la séance

- Tris quadratiques : insertion, sélection
- *Mergesort*, *quicksort* : partition, pire cas, pivot
- Borne $\Omega(n\log n)$ des tris par comparaison
- Tris linéaires : comptage, *radix*
- Python : Timsort, stabilité, `key`
- *Binary search on answer*

Ancre borne : Goodrich §12.4.1. Canning ch. 3 et 7.

## Pourquoi trier ?

Beaucoup d'algos deviennent simples **après** un tri :

- dédoublonner en un passage
- *two pointers* (S3)
- fusion d'intervalles (S14)
- *binary search*

Coût du tri : souvent $O(n\log n)$, puis un balayage linéaire.

## Insertion et sélection

**Insertion.** Pour chaque `i`, insérer `a[i]` dans le préfixe déjà trié.  
Meilleur cas $O(n)$ si presque trié ; pire $O(n^2)$. Stable. Bon sur petites tailles.

**Sélection.** À chaque tour, extraire le min du suffixe. Toujours $\Theta(n^2)$ comparaisons. Instable dans la version naïve.

Warm-up Canning : tracer les deux sur `[5, 2, 4, 1]`.

## Exo immédiat : papier insertion vs sélection

Sur `[3, 1, 4, 1, 5]` :

1. les tableaux après chaque passe d'insertion
2. idem sélection
3. dire stabilité (les deux `1` gardent-ils leur ordre ?)

## *Mergesort*

*Divide and conquer* : trier gauche, trier droite, fusion linéaire.

$T(n) = 2T(n/2) + \Theta(n) = \Theta(n\log n)$ (maître, S2).

Stable si la fusion prend la gauche en cas d'égalité.  
Espace $O(n)$ pour la fusion (version tableau).

## *Quicksort*

Partitionner autour d'un **pivot** : petits à gauche, grands à droite, puis récursion.

Moyen $O(n\log n)$ si partitions équilibrées.  
Pire $O(n^2)$ si pivot toujours min ou max (tableau déjà trié + pivot en bout).

Pivot : aléatoire, médiane de trois, ou milieu.

Espace pile moyen $O(\log n)$, pire $O(n)$.

## Partition (idée Lomuto)

Pivot = `a[hi]`. Un indice `i` marque la zone `< pivot`.

Parcourir `j`, échanger dès qu'on voit un élément `< pivot`.  
Placer le pivot à sa position finale.

Invariant : `[lo, i)` `< pivot`, `[i, j)` $\ge$ pivot.

## Point d'ancrage : $\Omega(n\log n)$

Modèle : tri par **comparaisons** seulement (arbre de décision).

$n!$ permutations possibles ⇒ au moins $n!$ feuilles.

Un arbre binaire de hauteur $h$ a $\le 2^h$ feuilles, donc $h \ge \log_2(n!)$.

Stirling : $\log(n!) = \Theta(n\log n)$.  
Donc tout tri par comparaisons est $\Omega(n\log n)$ **pire cas**.

Goodrich §12.4.1. Les tris linéaires **sortent** de ce modèle (ils utilisent la structure des clés).

## Exo immédiat : comprendre la borne

Vrai ou faux, justifier en une phrase :

1. *Heapsort* peut être $O(n)$ sur toutes les entrées
2. le tri par comptage contredit la borne
3. $\Omega(n\log n)$ concerne aussi le **meilleur** cas de tout algo de tri

## Tris linéaires

**Comptage.** Clés entières dans `{0..k}`. Compter, préfixes, placer. $O(n+k)$. Stable si on place de droite à gauche.

**Radix.** Trier par chiffres successifs (souvent du moins significatif au plus), avec un tri **stable** à chaque passe. $O(d(n+b))$.

Si $k = O(n)$, le comptage est linéaire.

## Timsort et Python

`sorted` / `list.sort` : Timsort (hybride *mergesort* + insertion sur *runs*).

- $O(n\log n)$ pire cas
- stable
- `key=` : une fonction de projection, calculée une fois par élément
- `reverse=True`

Ne pas réécrire un tri pour un exo sauf si l'énoncé le demande (Dutch flag, *quickselect*).

## ★ Sort Colors (Dutch national flag)

**Contrat.** Tableau de `0,1,2`. Trier **sur place**, un passage, $O(1)$ espace. EPI 2.1.

Trois indices : `low`, `mid`, `high`.

- `0` : échanger avec `low`, avancer `low` et `mid`
- `1` : avancer `mid`
- `2` : échanger avec `high`, **ne pas** avancer `mid` (la valeur ramenée est inconnue)

## ★ Merge Intervals

**Contrat.** Liste d'intervalles `[start, end]`. Fusionner ceux qui se chevauchent.

Trier par `start`. Balayer : si l'intervalle courant chevauche le dernier fusionné, étendre `end` ; sinon ouvrir un nouveau bloc.

Temps $O(n\log n)$. Lien S14.

## *Binary search on answer*

La réponse est un nombre dans un intervalle **monotone** : si une valeur $x$ est faisable, tout $x' > x$ l'est (ou l'inverse).

On dichotomise sur $x$, et on teste la faisabilité en $O(n)$ (ou mieux).

Coût typique : $O(n\log(\text{plage}))$.

## Démo + ★ Koko Eating Bananas

**Contrat.** Piles `piles[i]` bananes, $h$ heures. Vitesse entière $k$ (bananes / heure, une pile à la fois). Plus petit $k$ pour finir en $\le h$ heures.

Faisable($k$) : $\sum \lceil p/k\rceil \le h$, monotone.

`lo = 1`, `hi = max(piles)`. *Binary search* sur $k$.

## Kth Largest (Quickselect)

**Contrat.** $k$-ième plus grand, sans trier entièrement. Goodrich ch. 12 (*Sorting and Selection*).

Partition comme *quicksort*, ne récurser que du côté utile.

Moyen $O(n)$, pire $O(n^2)$ (même sensibilité au pivot).  
Alternative : *heap* de taille $k$, $O(n\log k)$ (S8).

## Search in Rotated Sorted Array

**Contrat.** Tableau trié distinct, **tourné** un nombre inconnu de fois. Trouver `target`.

À chaque `mid`, une moitié est encore triée.  
Décider si `target` est dans la moitié triée, sinon aller de l'autre côté.

Invariant plus délicat qu'en S2 : le tracer sur `[4,5,6,7,0,1,2]`.

## Intersection de deux tableaux triés

EPI 10.1 *Compute the intersection of two sorted arrays*.

*Two pointers* : avancer le plus petit. Temps $O(n+m)$.

Si un tableau est beaucoup plus petit : *binary search* des éléments du petit dans le grand.

## Banque de séance

| Rôle | Problème |
| --- | --- |
| Échauffement | Canning insertion vs *quicksort* (petit jeu) |
| ★ | Sort Colors ; Merge Intervals ; Koko Eating Bananas |
| Autonomie | Quickselect ; Rotated Search ; EPI 10.1 |
| Bonus | Find Median Sorted Arrays ; Meeting Rooms II (S14) |

## Conclusion

- Insertion utile si $n$ petit ou presque trié
- Comparaisons ⇒ $\Omega(n\log n)$ ; comptage / radix hors modèle
- Python : `sort` stable + `key`
- Réponse monotone ⇒ *binary search on answer*

Prochaine séance : *binary trees* et parcours.

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_05.html">Slides</a>
  <a href="exercices_seance_05.html">Exercices</a>
</nav>

<footer class="site-footer"><a href="mailto:shuraux@he2b.be">Sylvain Huraux - HE2B - ISIB</a></footer>
