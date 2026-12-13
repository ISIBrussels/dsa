# Séance 13 — *Dynamic programming* (2/2), *greedy*, backtracking

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_13.html">Slides</a>
  <a href="exercices_seance_13.html">Exercices</a>
</nav>

## Plan

1. *DP* 2D : LCS, Edit Distance, Knapsack
2. *Greedy* : choix local, contre-exemples, Jump Game
3. *Backtracking* : cadre, élagage
4. Subsets / Permutations, Combination Sum, N-Queens, Word Search
5. Banque de séance

## Objectifs de la séance

- *DP* 2D : grilles, alignement, sous-suites communes
- *Greedy* : choix local, argument d'échange, contre-exemples
- *Backtracking* : espace d'états, élagage

Ancres : Dürr ch. 3, 11, 15 ; Karumanchi ch. 17–19 ; EPI ch. 12–14.

## *DP* 2D : pourquoi deux indices ?

L'état a besoin de **deux** préfixes / positions :

- deux chaînes `i`, `j`
- une case de grille `(r, c)`
- capacité restante + indice d'objet

Table `dp[n+1][m+1]`. Coût typique $O(nm)$.

## ★ Longest Common Subsequence

**Contrat.** LCS de deux chaînes (sous-suite, pas forcément contiguë). Dürr 3.3.

`dp[i][j]` = LCS des préfixes `a[:i]`, `b[:j]`.

- si `a[i-1] == b[j-1]` : `1 + dp[i-1][j-1]`
- sinon : `max(dp[i-1][j], dp[i][j-1])`

Bases : ligne / colonne 0 = 0. Réponse `dp[n][m]`.

## Démo + ★ Edit Distance

**Contrat.** Min opérations (insert, delete, replace) pour passer de `word1` à `word2`. Dürr 3.2 *Levenshtein*.

`dp[i][j]` = distance des préfixes.

Si caractères égaux : `dp[i-1][j-1]`.  
Sinon : `1 + min(delete, insert, replace)` =  
`1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])`.

Tracer la table sur `kitten` / `sitting`.

## 0/1 Knapsack

**Contrat.** Objets poids / valeur, capacité $W$. Chaque objet 0 ou 1 fois. Valeur max. Dürr 11.1.

`dp[i][w]` = meilleur avec les `i` premiers objets, capacité $w$.

`max( sans i , avec i si poids <= w )`.

1D : parcourir $w$ **décroissant**.

## *Greedy* : définition de travail

À chaque pas, un choix **localement** optimal, sans revenir en arrière.

Correct seulement si on peut prouver :

- **choix glouton** : il existe un optimum qui commence par ce choix
- ou **argument d'échange** : tout optimum peut être transformé sans perdre

Sinon : contre-exemple, puis *DP*.

## Contre-exemples classiques

- Rendu de monnaie : glouton OK pour le système euro usuel ; **faux** pour `{1,3,4}` et 6 (S12)
- Sac 0/1 : prendre le meilleur ratio valeur/poids peut rater l'optimum (contrairement au sac **fractionnaire**)
- Plus court chemin : toujours prendre l'arête la moins chère **n'est pas** Dijkstra (Dijkstra est glouton **sur les sommets figés**, avec preuve S11)

## Jump Game (*greedy* vs *DP*)

**Contrat.** `nums[i]` = saut max depuis $i$. Peut-on atteindre la fin ?

*DP* : `can[i]` si un $j < i$ atteint et `j + nums[j] >= i`. $O(n^2)$.

*Greedy* : maintenir la plus lointaine portée `reach`. Si `i > reach`, échec. $O(n)$.

Jump Game II (min sauts) : aussi glouton par couches.

## Exo immédiat : Jump Game

7 étapes. Montrer un cas où un saut « trop gourmand » vers une case locale max échoue, alors que la portée globale suffit.

## *Backtracking* : cadre

```text
def bt(état):
    if état complet:
        enregistrer / return
    for choix in options(état):
        if choix illégal: continue   # élagage
        appliquer(choix)
        bt(état)
        annuler(choix)
```

Temps souvent exponentiel : l'élagage décide si c'est utilisable.

## ★ Subsets / Permutations

**Subsets.** EPI 12.1. Pour chaque indice : prendre ou non. $2^n$ sous-ensembles.

**Permutations.** Dürr 15.5. *Swap* ou `used[]`. $n!$ feuilles.

Clarifier : doublons dans l'entrée ? Alors trier et sauter les mêmes valeurs au même niveau.

## Combination Sum

**Contrat.** Candidats distincts, cible. Combinaisons (répétition autorisée selon l'énoncé) qui somment à la cible.

Trier. *Backtracking* avec indice de départ (pour éviter les permutations du même multiensemble).  
Élaguer si la somme dépasse.

## N-Queens

**Contrat.** $n$ reines sur $n\times n$, aucune ne s'attaque (ligne, colonne, diagonales).

Placer une reine par ligne. Ensembles (ou booléens) : colonnes, diag `r-c`, diag `r+c`.

Élagage fort. Compter ou lister selon l'énoncé.

## Word Search

**Contrat.** Grille, un mot. Chemin 4-voisin, case une fois.

*DFS* depuis chaque case. Marquer la case visitée, restaurer après (*backtracking*).

Élagage : caractère différent, hors grille.

(Word Search II : Trie, S8 bonus.)

## Bonus : Sudoku / Palindrome Partitioning

Dürr 15.4 *Sudoku* : *backtracking* + contraintes ligne / colonne / bloc.

Palindrome Partitioning : couper une chaîne en palindromes, lister toutes les partitions. *DP* possible pour « min cuts ».

## Banque de séance

| Rôle | Problème |
| --- | --- |
| Échauffement | Jump Game (signal *greedy*) |
| ★ | LCS ; Edit Distance ; Subsets ou Permutations |
| Autonomie | Knapsack ; Combination Sum ; N-Queens ; Word Search |
| Bonus | Sudoku ; Palindrome Partitioning |

## Conclusion

- *DP* 2D : deux préfixes, table, bases sur les bords
- *Greedy* : preuve ou contre-exemple, jamais « ça a l'air optimal »
- *Backtracking* : appliquer / récursion / annuler ; élaguer tôt
- S14 : lire le **signal** avant de choisir le paradigme

Prochaine séance : synthèse, intervalles, *bit manipulation*.

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_13.html">Slides</a>
  <a href="exercices_seance_13.html">Exercices</a>
</nav>

<footer class="site-footer"><a href="mailto:shuraux@he2b.be">Sylvain Huraux - HE2B - ISIB</a></footer>
