# Séance 12 — *Dynamic programming* (1/2)

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_12.html">Slides</a>
  <a href="exercices_seance_12.html">Exercices</a>
</nav>

## Plan

1. Quand penser *DP* : sous-structure, chevauchement
2. État, récurrence, bases, ordre d'évaluation
3. *Top-down* vs *bottom-up*
4. Climbing Stairs, House Robber, Coin Change
5. LIS, Decode Ways, Unique Paths, Subset Sum
6. Compression *rolling* ; banque

## Objectifs de la séance

- Sous-structure optimale + sous-problèmes **chevauchants**
- *Top-down* (mémo) vs *bottom-up* (tabulation)
- État, récurrence, bases, ordre d'évaluation
- Compression spatiale (*rolling*) en *DP* 1D

Ancres : Dürr ch. 3 et 11, Karumanchi ch. 19. Lien S2 : Fibonacci mémoïsé.

## Quand penser *DP* ?

Deux conditions (à **vérifier**, pas à réciter) :

1. **Sous-structure optimale** : une solution optimale se construit à partir de solutions optimales de sous-problèmes
2. **Chevauchement** : les mêmes sous-problèmes reviennent (sinon *D&C* suffit)

Signaux d'énoncé : « nombre de façons », « min / max coût », « est-il possible », séquence / préfixe.

## Contre-exemple : plus court chemin ?

Sur un DAG, le plus court chemin a une sous-structure optimale : *DP* dans l'ordre topo.

Sur un graphe avec cycles, Dijkstra / BF (S11) gèrent mieux.  
*DP* n'est pas « tout problème d'optimisation ».

## Les 4 questions (toujours)

1. **État** : que signifie `dp[...]` en français ?
2. **Récurrence** : comment combiner des états plus petits ?
3. **Bases** : quels états sont connus sans calcul ?
4. **Ordre** : dans quel ordre remplir pour que les dépendances soient prêtes ?
5. (bonus) **Réponse** : quelle case (ou agrégat) est la sortie ?

Si l'état est flou, le code le sera aussi.

## *Top-down*

Récursion + mémo (`dict` ou `lru_cache`).

- on n'évalue que les états **atteints**
- pile d'appels
- plus proche de la récurrence écrite au tableau

```python
from functools import lru_cache

@lru_cache(None)
def f(i):
    if i <= 1:
        return i
    return f(i - 1) + f(i - 2)
```

## *Bottom-up*

Tableau, boucles, pas de récursion.

- ordre explicite
- souvent plus facile à compresser en mémoire
- calcule parfois des états inutiles

Même complexité asymptotique si tous les états sont utiles.

## Exo immédiat ★ Climbing Stairs

**Contrat.** $n$ marches, 1 ou 2 à la fois. Nombre de façons d'arriver en haut.

État : `dp[i]` = façons d'atteindre la marche $i$.  
`dp[i] = dp[i-1] + dp[i-2]`. Bases `dp[0]=1` (ou `dp[1]=1`, `dp[2]=2`).

Puis **deux variables** seulement : espace $O(1)$.

## ★ House Robber

**Contrat.** Maisons en ligne, valeurs `nums[i]`. Pas deux maisons **adjacentes**. Butin max.

`dp[i]` = max butin sur les `i` premières maisons.  
`dp[i] = max(dp[i-1], dp[i-2] + nums[i])`.

Naïf exponentiel : prendre / ne pas prendre sans mémo.  
Cible $O(n)$ temps, $O(1)$ espace.

## Démo + ★ Coin Change

**Contrat.** Pièces de valeurs données (illimitées), montant `amount`. Nombre **minimal** de pièces (`-1` si impossible). Dürr 11.2 *Making Change*.

État : `dp[x]` = min pièces pour faire `x`.  
`dp[0] = 0`, `dp[x] = 1 + min(dp[x-c] for c if c <= x)`.

Naïf glouton : **faux** en général (ex. pièces `1,3,4`, montant 6 : glouton 4+1+1, optimal 3+3).

## Coin Change : nombre de façons

Variante : **combien** de combinaisons (ordre indifférent).

Boucler les **pièces à l'extérieur**, montants à l'intérieur, pour ne pas compter les permutations comme distinctes.

Clarifier combinaisons vs permutations avant de coder.

## Longest Increasing Subsequence

**Contrat.** Plus longue sous-suite **strictement** croissante (pas forcément contiguë). Dürr 3.4.

*DP* $O(n^2)$ : `dp[i]` = LIS **finissant** en `i`.  
`dp[i] = 1 + max(dp[j] for j < i if a[j] < a[i])`.

$O(n\log n)$ : tableau `tails` + *binary search* (patience). À connaître comme variante.

## Decode Ways

**Contrat.** Chaîne de chiffres. `'1'..'26'` se décodent en lettres. Nombre de façons.

`dp[i]` = façons de décoder le préfixe `s[:i]`.  
Prendre 1 chiffre si `s[i-1] != '0'` ; 2 chiffres si `10..26`.

Piège : `'0'` seul est invalide.

## Unique Paths

**Contrat.** Grille $m\times n$, uniquement droite ou bas. Nombre de chemins. EPI 13.1.

`dp[r][c] = dp[r-1][c] + dp[r][c-1]`. Bords = 1.  
Compression : une seule ligne $O(n)$.

Formule combinatoire $\binom{m+n-2}{m-1}$ si pas d'obstacles. Unique Paths II : obstacles ⇒ rester en *DP*.

## Subset Sum (Dürr 11.3)

**Contrat.** Ensemble d'entiers positifs, cible $S$. Existe-t-il un sous-ensemble de somme $S$ ?

`dp[x]` booléen. Pour chaque nombre `v`, parcourir `x` de $S$ **vers le bas** (0/1 : chaque objet une fois).

Passerelle vers le sac à dos (S13).

## Compression *rolling*

Si `dp[i]` ne dépend que de `dp[i-1]` et `dp[i-2]`, deux variables suffisent.

Si une ligne de grille ne dépend que de la précédente : un tableau 1D, mis à jour dans le bon sens.

Toujours **écrire** d'abord la version tableau, compresser ensuite.

## Banque de séance

| Rôle | Problème |
| --- | --- |
| Échauffement | Climbing Stairs (après formalisation) |
| ★ | Climbing Stairs ; House Robber ; Coin Change |
| Autonomie | LIS ; Decode Ways ; Unique Paths ; Subset Sum |
| Bonus | Partition Equal Subset Sum |

## Bonus : Partition Equal Subset Sum

Peut-on partitionner en deux sous-ensembles de même somme ?

Si la somme totale est impaire : non.  
Sinon Subset Sum avec cible `somme/2`.

## Conclusion

- Écrire l'**état** avant le code
- Mémo ou tableau : même récurrence
- Glouton ≠ *DP* (Coin Change)
- Compresser l'espace une fois l'ordre compris

Prochaine séance : *DP* 2D, *greedy*, *backtracking*.

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_12.html">Slides</a>
  <a href="exercices_seance_12.html">Exercices</a>
</nav>

<footer class="site-footer"><a href="mailto:shuraux@he2b.be">Sylvain Huraux - HE2B - ISIB</a></footer>
