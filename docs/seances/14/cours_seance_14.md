---
marp: true
theme: isib
title: "Séance 14 — Synthèse : signaux de pattern, intervalles, *bit manipulation*"
paginate: true
header: "DSA — Séance 14 [Sylvain Huraux - HE2B - ISIB](mailto:shuraux@he2b.be)"
footer: "[Accueil](../../index.html)"
---

## Séance 14

Synthèse : signaux de pattern, intervalles, *bit manipulation*

[Syllabus](syllabus_seance_14.html) · [Exercices](exercices_seance_14.html)

---

## Plan

1. Méthode d'entretien (rappel)
2. Signaux → famille d'algorithmes
3. Complexités à retenir
4. Intervalles : fusion, *greedy*, *sweep line*
5. *Bit manipulation* : XOR, masks
6. Signaux conflictuels, Hard, révisions, mock oral

---

## Objectifs de la séance

- Grille « signaux de l'énoncé → famille d'algorithmes »
- Complexités fondamentales (temps / espace)
- Intervalles : tri, fusion, *greedy* / *sweep line*
- *Bit manipulation* : XOR, masks, `x & (x - 1)`
- Signaux conflictuels : arbitrer
- Pièges d'oral / *coding interview*

Ancres : Dürr ch. 5 et 14, EPI ch. 1, Karumanchi ch. 21, Canning ch. 16.

---

## Méthode d'entretien (rappel)

1. Clarification  
2. Exemples  
3. Approche naïve  
4. Optimisation (pattern)  
5. Implémentation  
6. Validation  
7. Bilan complexité  

Aujourd'hui, l'étape 4 commence par **nommer le signal**, pas le tag LeetCode.

---

## Signaux → famille (1/2)

| Signal dans l'énoncé | Famille |
| --- | --- |
| *subarray* contigu, somme, *distinct* | *sliding window*, *prefix sums* |
| plus court / coût min, non pondéré | *BFS* |
| poids $\ge 0$ | Dijkstra |
| top $k$, flux, $k$ listes | *heap* / *quickselect* |
| nombre de façons, opt. séquentielle | *DP* |
| toutes les configs | *backtracking* |

---

## Signaux → famille (2/2)

| Signal | Famille |
| --- | --- |
| intervalles, agenda, chevauchement | tri + *greedy* / *sweep line* |
| unique, parité, flags | *bit manipulation* (souvent XOR) |
| prérequis, ordre | *topological sort* |
| composantes, fusion, cycle non orienté | Union-Find |
| préfixe de dictionnaire | Trie |
| tableau trié, complément | *two pointers* / *binary search* |

---

## Complexités à retenir

| Structure / algo | Temps typique | Espace |
| --- | --- | --- |
| *Hash table* (moyen) | $O(1)$ | $O(n)$ |
| *Heap* insert / pop | $O(\log n)$ | $O(n)$ |
| *Binary search* | $O(\log n)$ | $O(1)$ |
| Tri par comparaison | $\Omega(n\log n)$ | varie |
| *BFS* / *DFS* | $O(V+E)$ | $O(V)$ |
| Dijkstra (tas binaire) | $O((V+E)\log V)$ | $O(V)$ |
| *DP* 1D / 2D | $O(n)$ / $O(nm)$ | souvent compressible |
| Union-Find | quasi $O(1)$ amorti | $O(n)$ |

---

## Exo immédiat : nommer le signal

Sans coder, pour chaque titre, dire famille **et** complexité cible :

1. Course Schedule  
2. Subarray Sum Equals K  
3. Kth Largest in a Stream  
4. Edit Distance  
5. Number of Islands  

Corriger à voix haute (plusieurs familles parfois acceptables si justifiées).

---

## Intervalles : conventions

Paires `[start, end]`. Clarifier : fermé / demi-ouvert ; le contact `end == start` compte-t-il comme chevauchement ?

Premier réflexe : **trier** (par `start`, parfois par `end`).

Après tri, un balayage linéaire suffit souvent. Coût dominé par le tri : $O(n\log n)$.

Dürr ch. 5 *Intervals*.

---

## Fusion (*merge*)

Après tri par `start` :

- si l'intervalle courant chevauche le dernier gardé : `end = max(end, courant.end)`
- sinon : pousser un nouveau bloc

C'est Merge Intervals (S5), revu ici comme brique.

---

## Démo live : ★ Insert Interval

**Contrat.** Liste **déjà triée** sans chevauchement, plus un `newInterval`. Insérer et fusionner.

Trois phases linéaires :

1. intervalles entièrement à gauche de `new`
2. fusionner tous ceux qui chevauchent `new`
3. le reste à droite

Pas besoin de retrier. Temps $O(n)$.

---

## *Greedy* sur intervalles

Ordonnancement : choisir le prochain qui **finit le plus tôt** (parmi les compatibles).

Non-overlapping Intervals : trier par `end`, garder un intervalle s'il commence $\ge$ `end` du dernier gardé.  
Nombre à supprimer = $n$ − taille de ce sous-ensemble.

Argument : finir tôt laisse le plus de place à la suite.

---

## *Sweep line*

Événements `(temps, +1 début)` / `(temps, -1 fin)`.

Trier les événements. Balayer, compteur d'actifs.  
Le max du compteur = salles simultanées (Meeting Rooms II).

EPI 10.2 *Render a calendar* ; Dürr 5.2 *Union of Intervals*.

Attention à l'ordre début / fin à **égalité** de temps (réunion qui finit à $t$ et une qui commence à $t$).

---

## ★ Non-overlapping / Meeting Rooms II

Faire **les deux** en autonomie courte après la démo :

- Non-overlapping : min suppressions  
- Meeting Rooms II : min salles  

Dire à voix haute : tri par `end` vs *sweep*.

---

## Dürr 5.3 *Interval Point Cover*

Couvrir tous les intervalles par un **minimum de points**.

Glouton : trier par `end`, placer un point à la fin du premier non couvert, sauter tout intervalle qui contient ce point.

Même famille que le choix « finir le plus tôt ».

---

## *Bit manipulation* : opérateurs

`&` `|` `^` `~` `<<` `>>`

En Python, les entiers sont de précision arbitraire. `~x == -x-1`.  
Les énoncés « 32 bits » exigent parfois un masque `0xFFFFFFFF`.

EPI ch. 1 *Primitive Types* : EPI 1.1 *Computing the parity of a word* (échauffement).

---

## XOR : identités

- $x \oplus x = 0$
- $x \oplus 0 = x$
- commutatif, associatif

Donc XOR de tout un tableau où chaque valeur apparaît deux fois sauf une : il reste l'unique.

Échanger `a, b` sans temporaire : `a ^= b; b ^= a; a ^= b` (si adresses distinctes).

---

## Démo live : Single Number

**Contrat.** Chaque élément apparaît deux fois sauf un. Trouver l'unique. Espace $O(1)$.

XOR de tout le tableau.  
Naïf : `dict` de comptes, $O(n)$ espace.

---

## Masks et astuces

- tester le bit $k$ : `x & (1 << k)`
- fixer : `x |= (1 << k)`
- basculer : `x ^= (1 << k)`
- `x & (x - 1)` : ôte le bit 1 de poids faible
- `x & -x` : isole ce bit
- *popcount* : compter les 1 (boucle `x &= x-1`, ou `bin(x).count("1")`)

---

## ★ Single Number III

**Contrat.** Deux valeurs uniques, les autres en double. Les renvoyer.

XOR global = $a \oplus b$ (non nul). Isoler un bit où $a$ et $b$ diffèrent (`x & -x`).  
Partitionner le tableau selon ce bit, XOR dans chaque groupe.

---

## Counting Bits

**Contrat.** Pour chaque $i$ de $0$ à $n$, le nombre de bits 1.

*DP* : `bits[i] = bits[i >> 1] + (i & 1)`  
ou `bits[i] = bits[i & (i - 1)] + 1`.

Échauffement bits + récurrence.

---

## Sum of Two Integers

**Contrat.** $a + b$ **sans** `+` ni `-`.

Somme sans retenue : `a ^ b`.  
Retenue : `(a & b) << 1`.  
Répéter jusqu'à retenue nulle.

En Python, gérer le masque 32 bits et le signe (complément à deux) si l'énoncé l'exige.

---

## Quand les signaux conflictuent

1. Reformuler la contrainte dominante (contigu ? ordre ? optimal global ?)
2. Estimer le naïf et le plafond ($n \le 10^5$ ⇒ $O(n\log n)$ ou mieux)
3. Lister 2 patterns, dérouler **un** exemple sur chacun
4. Garder celui qui respecte **toutes** les contraintes
5. Préparer une variante pour les questions de suivi

---

## Démo : lire un Hard

Énoncé type Trapping Rain Water ou LRU, **sans** dire le pattern.

À voix haute :

- contigu ? deux bords ?
- structure auxiliaire ?
- naïf $O(n^2)$ acceptable selon $n$ ?
- seulement ensuite : *two pointers* / *stack* / *hash* + liste

---

## Trapping Rain Water (révision)

Eau sur la case $i$ : `max(0, min(maxGauche, maxDroite) - h[i])`.

*Two pointers* : avancer le côté du max le plus petit.  
Ou *monotonic stack* des creux. S3 bonus, ici synthèse.

---

## LRU Cache (révision)

`get` / `put` $O(1)$ moyen. Capacité $k$.

*Hash* + liste double (S4). `OrderedDict` : savoir ce que ça cache.

Questions de suivi : thread-safety hors sujet ; éviction, capacité 0.

---

## Pièges *coding interview*

- Coder avant un invariant / une complexité cible
- Oublier vide, singleton, déjà trié, doublons, overflow 32 bits
- Confondre *subarray* et *subsequence*
- Muter une structure pendant un parcours
- Stress : verbaliser, découper, naïf correct puis optimiser

---

## Banque de séance

| Rôle | Problème |
| --- | --- |
| Échauffement | Counting Bits ; Single Number (après démo) |
| ★ | Insert Interval ; Non-overlapping / Meeting Rooms II ; Single Number III |
| Autonomie | Sum of Two Integers ; Trapping Rain Water ; LRU ; Dürr 5.3 |
| Bonus | Number of 1 Bits ; mock oral (tirage S3–S13) |

---

## Mock oral (25 min)

Tirer un problème de la banque S3–S13 (★ ou warm-up).

Grille :

1. Communication et clarification (4)  
2. Complexité naïve vs optimale (4)  
3. Code Python (6)  
4. Tests et limites (3)  
5. Suivi / variantes (3)  

Un camarade joue l'examinateur.

---

## Conclusion du cours

- Lire le **signal** avant le catalogue de patterns
- Intervalles : trier, puis fusion / *greedy* / *sweep*
- Bits : XOR et masks, contraintes « sans + »
- L'oral récompense une démarche claire autant qu'un code optimal

Réviser la grille de signaux avant l'examen.
