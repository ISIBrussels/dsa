---
marp: true
theme: isib
title: "Séance 3 — *Two pointers*, *sliding window*, *prefix sums*"
paginate: true
header: "DSA — Séance 3 [Sylvain Huraux - HE2B - ISIB](mailto:shuraux@he2b.be)"
footer: "[Accueil](../../index.html)"
---

## Séance 3

*Two pointers*, *sliding window*, *prefix sums*

Bloc : Structures linéaires et patterns

[Syllabus](syllabus_seance_03.html)

---

## Objectifs de la séance

- Lire les **signaux** : tableau trié, sous-tableau **contigu**, somme de plage
- *Two pointers* depuis les extrémités ou dans le même sens
- *Sliding window* : taille fixe vs taille variable
- Sommes préfixes et *hash* des préfixes déjà vus

Ancres : EPI ch. 14 (*Greedy Algorithms and Invariants*), Dürr ch. 4 (*Arrays*).

---

## Structure de cette séance (3 h)

- ~45–60 min : un pattern, puis un exo tout de suite
- démo : *3Sum* (tri + two pointers) ou fenêtre variable
- reste : résolution live, ★ collectifs, autonomie

On nomme enfin les patterns différés en S1.

---

## *Subarray* ≠ *subsequence*

- **sous-tableau / *subarray*** : éléments **contigus**
- **sous-suite / *subsequence*** : on peut sauter des cases, l'ordre relatif reste

Le signal « contigu » ouvre *sliding window* / *prefix sums*.  
« Sous-suite » ouvrira plutôt *DP* (S12).

---

## Signal 1 : tableau trié

Si `a` est trié, deux indices qui se rapprochent suffisent souvent.

```text
lo --------->          <--------- hi
```

Selon `a[lo] + a[hi]` vs cible : bouger `lo` ou `hi`.  
Chaque pas élimine une extrémité : $O(n)$ après un éventuel tri.

---

## Exo immédiat : Two Sum II

**Contrat.** `numbers` **trié** croissant, cible `target`. Renvoyer les indices **1-based** d'une paire de somme `target` (une solution existe).

7 étapes. Naïf $O(n^2)$. Cible $O(n)$ temps, $O(1)$ espace.

Invariant : si la somme est trop petite, `lo` doit avancer ; trop grande, `hi` recule.

---

## ★ Valid Palindrome

**Contrat.** Chaîne `s`. Ignorer la casse et les caractères non alphanumériques. Est-ce un palindrome ?

*Two pointers* : un index à chaque bout, avancer / reculer en sautant le bruit.

Naïf : construire la chaîne filtrée, puis comparer à son inverse (plus de mémoire).

Tests : vide, un caractère, `A man, a plan, a canal: Panama`.

---

## Signal 2 : sous-tableau contigu

On cherche le meilleur (ou un) intervalle `[L, R]`.

Deux familles :

- **fenêtre** : maintenir une propriété (somme, *distinct*, max) en glissant
- **préfixes** : toute plage `[L, R]` se lit `pref[R] - pref[L-1]`

---

## *Sliding window* : taille fixe

Fenêtre de longueur $k$.

```python
s = sum(a[:k])
best = s
for r in range(k, n):
    s += a[r] - a[r - k]
    best = max(best, s)
```

Chaque élément entre et sort une fois : $O(n)$.

---

## *Sliding window* : taille variable

`R` avance toujours. `L` avance seulement quand la fenêtre **viole** la contrainte.

Invariant typique : `[L, R]` est valide (ou « presque », selon l'énoncé).

On met à jour la réponse quand la fenêtre est dans l'état demandé.

Piège : oublier de retirer `a[L]` de l'état (somme, compteur, `set`).

---

## Exo immédiat : Minimum Size Subarray Sum

**Contrat.** Entiers **positifs**, cible `target`. Longueur minimale d'un *subarray* de somme $\ge$ `target` (0 si aucun).

Fenêtre variable : étendre `R`, tant que somme $\ge$ `target`, tenter de réduire `L`.

Pourquoi les **positifs** sont cruciaux ? Un négatif casserait la monotonie de la somme.

---

## ★ Longest Substring Without Repeating Characters

**Contrat.** Plus longue sous-chaîne **contiguë** sans caractère répété.

État : `set` ou `dict` des caractères de la fenêtre.  
Si `s[R]` est déjà présent, avancer `L` jusqu'à l'expulser.

Cousin : Dürr 4.7 *Windows with k Distinct Elements*.

Tests : `""`, `"bbbb"`, `"pwwkew"`, `"abcabcbb"`.

---

## *Prefix sums*

```python
pref = [0]
for x in a:
    pref.append(pref[-1] + x)
# somme a[L..R] = pref[R+1] - pref[L]
```

Construction $O(n)$, une requête de plage $O(1)$.

Utile dès qu'on a **beaucoup** de questions de somme, ou qu'on cherche une plage de somme donnée.

---

## Préfixes + *hash*

Chercher le nombre de *subarrays* de somme $K$.

`pref[R] - pref[L] = K` ⇔ `pref[L] = pref[R] - K`.

On compte, pour chaque préfixe vu, combien de fois on a déjà vu `pref - K`.

Dürr 4.2 *Sum Over a Range*. Attention aux préfixes **négatifs**.

---

## Exo immédiat : Subarray Sum Equals K

**Contrat.** Entiers (signes quelconques). Nombre de *subarrays* dont la somme vaut `k`.

Naïf : toutes les paires $(L,R)$, $O(n^2)$.  
Cible : un passage, `dict` des fréquences de préfixes, $O(n)$ moyen.

Initialiser le *hash* avec `{0: 1}` (préfixe vide).

---

## Démo live : ★ 3Sum

**Contrat.** Tous les triplets **uniques** de somme 0. EPI 14.1 *The 3-sum problem* ; Dürr 11.4 *The k-sum Problem*.

1. Clarifier : indices distincts, pas de triplets dupliqués dans la sortie
2. Exemple `[-1, 0, 1, 2, -1, -4]`
3. Naïf $O(n^3)$
4. Trier, fixer `i`, *two pointers* sur le reste → $O(n^2)$
5. Sauter les doublons de `i`, `lo`, `hi`
6. Coder, *dry run*
7. Bilan

---

## ★ 3Sum : points de vigilance

- tri $O(n\log n)$ dominé par la double boucle $O(n^2)$
- `i` s'arrête quand `nums[i] > 0` (le reste est $\ge 0$)
- unicité : avancer tant que la valeur ne change pas

---

## Container With Most Water

**Contrat.** Hauteurs `h[i]`. Deux lignes verticales forment un récipient. Maximiser l'aire.

*Two pointers* aux bouts. Aire = `min(h[lo], h[hi]) * (hi - lo)`.

Toujours avancer le **plus petit** poteau (l'autre ne peut qu'égaler ou baisser la largeur).

Justifier l'argument d'échange / d'élimination.

---

## Maximum Subarray (Kadane)

**Contrat.** *Subarray* contigu de somme maximale (au moins un élément). Dürr 4.4.

Idée : à l'indice `i`, soit on étend la somme courante, soit on recommence à `a[i]`.

```python
best = cur = a[0]
for x in a[1:]:
    cur = max(x, cur + x)
    best = max(best, cur)
```

Lien préfixes : Kadane = meilleur `pref[R] - min pref` vu avant `R`.

---

## Banque de séance

| Rôle | Problème |
| --- | --- |
| Échauffement | Valid Palindrome ; Two Sum II ; Min Size Subarray Sum |
| ★ | 3Sum ; Longest Substring Without Repeating ; (si temps) Kadane |
| Autonomie | Container With Most Water ; Subarray Sum Equals K |
| Bonus | Trapping Rain Water (aussi S14) |

---

## Bonus : Trapping Rain Water

**Contrat.** Hauteurs. Combien d'eau retenue après pluie ?

Signaux multiples : *two pointers* (max gauche / droite) **ou** *monotonic stack*.

Hors ★ si le temps manque. On le reprend en S14 comme révision.

---

## Conclusion

- Lire d'abord : **trié ?** **contigu ?** **somme de plage ?**
- *Two pointers* : éliminer sans tout reparcourir
- Fenêtre : état incrémental, `L` et `R` ne reculent pas
- Préfixes : plages en $O(1)$ ; *hash* si on cherche un complément de préfixe

Prochaine séance : *linked lists*, *stacks*, *queues*.
