# Séance 2 — Récursivité et *divide and conquer*

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_02.html">Slides</a>
  <a href="exercices_seance_02.html">Exercices</a>
</nav>

## Plan

1. Récursion : cas de base, pile d'appels, limite Python
2. Mémoïsation (`lru_cache`) ; démo Fibonacci
3. *Divide and conquer* et théorème maître
4. Recherche binaire : contrat, code, invariant
5. Introduction au *backtracking*
6. Banque de séance

## Objectifs de la séance

- Pile d'appels, condition d'arrêt, limites de récursion (`sys.setrecursionlimit`)
- Mémoïsation (`functools.lru_cache`)
- *Divide and conquer*, théorème maître (énoncé et usage pratique)
- Recherche binaire : invariant, terminaison, correction
- Introduction au *backtracking*

Ancres : Goodrich ch. 4, Karumanchi ch. 2.

## Une fonction qui s'appelle

Récursion = résoudre $P(n)$ en se ramenant à $P$ plus petit.

Trois pièces obligatoires :

1. **Cas de base** (arrêt)
2. **Pas de réduction** (argument qui « descend »)
3. **Combinaison** (assembler les sous-résultats)

Sans 1 ou 2 : boucle infinie, puis `RecursionError`.

## Pile d'appels

Chaque appel empile un **cadre** (arguments, variables locales, adresse de retour).

```python
def fact(n):
    if n <= 1:
        return 1
    return n * fact(n - 1)
```

Pour `fact(4)` : cadres 4, 3, 2, 1. Puis on dépile en multipliant.

Espace de la pile : $\Theta(n)$ ici. Profondeur ≠ temps si l'arbre d'appels est large.

## Limite Python

CPython borne la profondeur (`sys.getrecursionlimit()`, souvent 1000).

- arbre trop profond : `RecursionError`, même si l'idée est correcte
- `sys.setrecursionlimit` : outil de dernier recours, pas un design
- si la profondeur peut être $n \sim 10^5$ (liste chaînée, graphe en ligne) : préférer une version **itérative**

## Exo immédiat : tracer fact

Sur papier, pour `fact(5)` :

1. dessiner la pile juste avant le premier `return`
2. dire l'ordre des retours
3. donner temps et espace de `fact`

Puis écrire une version **itérative** $O(n)$ temps, $O(1)$ espace.

## Récursion arborescente

```python
def fib(n):
    if n <= 1:
        return n
    return fib(n - 1) + fib(n - 2)
```

Arbre d'appels : beaucoup de sous-problèmes **identiques**.

Temps : $\Theta(\varphi^n)$ (exponentiel). Espace pile : $O(n)$ (profondeur).

## Mémoïsation

Retenir `fib(k)` la première fois qu'on le calcule.

```python
from functools import lru_cache

@lru_cache(maxsize=None)
def fib(n):
    if n <= 1:
        return n
    return fib(n - 1) + fib(n - 2)
```

Après mémo : $O(n)$ états, $O(n)$ temps et espace.  
C'est déjà l'idée de *top-down* *DP* (S12).

## Démo live : Fibonacci

1. Clarifier $F_0 = 0$, $F_1 = 1$
2. Exemple $F_6$
3. Naïf récursif, coût
4. Mémo / tableau *bottom-up*
5. Coder les deux
6. `fib(40)` : lequel termine ?
7. Bilan temps / espace

## *Divide and conquer*

Schéma :

1. **Diviser** en sous-problèmes de taille $n/b$
2. **Résoudre** récursivement
3. **Combiner** en temps $f(n)$

Récurrence type : $T(n) = a\, T(n/b) + f(n)$.

Exemples : *mergesort* ($a=2$, $b=2$, $f=O(n)$), *binary search* ($a=1$, $b=2$, $f=O(1)$).

## Théorème maître (usage)

Si $T(n) = a T(n/b) + \Theta(n^d)$ avec $a \ge 1$, $b > 1$ :

Comparer $d$ et $\log_b a$ :

| Cas | Condition | Conclusion |
| --- | --- | --- |
| 1 | $d < \log_b a$ | $T(n) = \Theta(n^{\log_b a})$ |
| 2 | $d = \log_b a$ | $T(n) = \Theta(n^d \log n)$ |
| 3 | $d > \log_b a$ | $T(n) = \Theta(n^d)$ |

Hors cadre : tailles irrégulières, $f$ non polynomiale. On revient alors à l'arbre de récursion.

## Exo immédiat : théorème maître

Donner $\Theta$ de :

1. $T(n) = 2T(n/2) + \Theta(n)$ (*mergesort*)
2. $T(n) = T(n/2) + \Theta(1)$ (*binary search*)
3. $T(n) = 4T(n/2) + \Theta(n)$
4. $T(n) = T(n-1) + \Theta(1)$ (le maître s'applique-t-il ?)

## Warm-up pédagogique : Hanoi / *mergesort*

Canning ch. 6 : Tower of Hanoi et *mergesort* récursif.

Hanoi, $n$ disques : $T(n) = 2T(n-1) + \Theta(1) = \Theta(2^n)$.

*Mergesort* : découper, trier chaque moitié, fusion linéaire.

Exo papier : écrire la récurrence de *mergesort* et conclure via le maître.

## Recherche binaire : contrat

Tableau **trié** `a`, valeur `x`. Renvoyer un indice $i$ avec `a[i] == x`, ou `-1`.

Invariant (intervalle fermé `[lo, hi]`) :

- si `x` est dans `a`, alors `x` est dans `a[lo..hi]`
- on réduit `hi - lo` à chaque tour

## *Binary search* : code

```python
def binary_search(a, x):
    lo, hi = 0, len(a) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if a[mid] == x:
            return mid
        if a[mid] < x:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1
```

## Point d'ancrage : invariant (Goodrich §4.1.3)

**Initialisation.** `x` éventuellement dans tout le tableau.

**Conservation.** Si `a[mid] < x`, tout `a[0..mid]` est trop petit (tableau trié), donc `lo = mid + 1` garde l'invariant. Symétrique si `a[mid] > x`.

**Terminaison.** `hi - lo` diminue strictement tant que `lo <= hi` et `a[mid] != x`.

**Sortie.** Si la boucle s'arrête sans hit, l'intervalle est vide : `x` absent.

EPI 8.1 : variante *first occurrence of k* (ne pas s'arrêter au premier hit).

## Démo live : invariant en action

Sur `a = [1, 3, 3, 5, 8]`, chercher `3`, puis *first occurrence*.

Tableau des `lo`, `hi`, `mid` à chaque tour.  
Montrer qu'un mauvais `lo = mid` peut **boucler**.

## Exo immédiat ★ Binary Search

Coder la version standard, puis **★ first occurrence** :

- si `a[mid] == x`, continuer à gauche (`hi = mid` ou `hi = mid - 1` selon l'intervalle)
- à la fin, vérifier que l'indice retenu est bien un hit

Tests : absent, unique, toutes égales, `x` plus petit / plus grand que tout.

## Introduction au *backtracking*

Explorer un arbre de choix :

1. choisir une option
2. descendre
3. **annuler** le choix (revenir en arrière)

Élagage : dès qu'un préfixe est impossible, on ne développe pas la suite.

Aujourd'hui : un premier arbre (parenthèses). Approfondissement en S13.

## Banque de séance

| Rôle | Problème |
| --- | --- |
| Échauffement | Canning ch. 6 Hanoi / *mergesort* (papier) |
| ★ | Power(x, n) ; Binary Search (+ first occ.) ; Merge Two Sorted Lists |
| Autonomie | Search Insert Position ; Find Peak Element ; Generate Parentheses |
| Bonus | EPI 12.1 *Generate the power set* |

## ★ Power(x, n)

**Contrat.** Calculer $x^n$ ($n$ entier, éventuellement négatif). Viser $O(\log |n|)$.

Dürr 14.4 *Fast Exponentiation* : $x^n = (x^{n/2})^2$ si $n$ pair, sinon $x \cdot x^{n-1}$.

Clarifier : $x = 0$, $n = 0$, $n < 0$ ($x^{-n} = 1/x^n$).

Version récursive **et** itérative (bits de $n$).

## ★ Merge Two Sorted Lists

**Contrat.** Deux listes Python **déjà triées**. Produire une liste triée fusionnée. Dürr 4.1.

Deux pointeurs, toujours prendre le plus petit tête. Temps $O(n+m)$, espace $O(n+m)$ si nouvelle liste.

Variante S4 : mêmes idées sur *linked list*.

Tests : une liste vide, longueurs inégales, doublons.

## Search Insert Position

**Contrat.** Tableau trié sans doublon, valeur `target`. Indice où l'insérer pour garder l'ordre.

C'est une *binary search* qui renvoie `lo` (ou `hi+1`) à l'échec.

Ne pas reconstruire un scan linéaire « pour être sûr ».

## Find Peak Element

**Contrat.** `nums[i] != nums[i+1]`. Un **pic** : `nums[i] >` ses voisins (bords : $-\infty$). Renvoyer **un** indice de pic.

Dichotomie sur unimodal par morceaux : comparer `mid` et `mid+1`, aller du côté qui monte.

Temps $O(\log n)$. Justifier pourquoi on ne rate pas tout pic.

## Generate Parentheses (*backtracking* léger)

**Contrat.** Toutes les chaînes de $n$ paires de parenthèses **bien formées**.

État : `ouvertes` utilisées, `fermees` utilisées.

Choix : ajouter `(` si `ouvertes < n` ; ajouter `)` si `fermees < ouvertes`.

Élagage intégré. Nombre de solutions : $n$-ième Catalan.

## Bonus : EPI 12.1 *Generate the power set*

Toutes les sous-ensembles de `{0..n-1}` (ou d'une liste distincte).

Deux vues : récursion « prendre / ne pas prendre », ou *bitmask* $0..2^n-1$.

Hors correction si le temps manque. Réapparaît en S13 (*Subsets*).

## Conclusion

- Récursion = cas de base + réduction + pile
- Mémo : tuer les sous-problèmes répétés
- Maître : lire une récurrence *D&C*
- Dichotomie : **invariant** avant le code
- *Backtracking* : choix, descente, annulation

Prochaine séance : *two pointers*, *sliding window*, *prefix sums*.

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_02.html">Slides</a>
  <a href="exercices_seance_02.html">Exercices</a>
</nav>

<footer class="site-footer"><a href="mailto:shuraux@he2b.be">Sylvain Huraux - HE2B - ISIB</a></footer>
