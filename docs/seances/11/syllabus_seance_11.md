# Séance 11 — *Shortest paths*

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_11.html">Slides</a>
  <a href="exercices_seance_11.html">Exercices</a>
</nav>

## Plan

1. *BFS* comme plus court chemin non pondéré
2. Relaxation et Dijkstra
3. Preuve de correction (arêtes $\ge 0$)
4. 0-1 *BFS*
5. Bellman-Ford ; cycle négatif ; Cheapest Flights
6. Banque de séance

## Objectifs de la séance

- *BFS* : graphes non pondérés (ou poids 1)
- Dijkstra : relaxation, tas, $O((V+E)\log V)$
- Preuve de correction (arêtes $\ge 0$)
- Bellman-Ford : poids négatifs, cycle négatif
- Tableau d'usage

Ancres : Goodrich ch. 14, Canning ch. 15, Dürr ch. 8.

## Quel problème ?

Plus court chemin **d'une source** $s$ vers tous (ou une cible).

La distance dépend des **poids** :

| Poids | Algo naturel |
| --- | --- |
| tous 1 (ou non pondéré) | *BFS* |
| 0 ou 1 | 0-1 *BFS* (`deque`) |
| $\ge 0$ | Dijkstra |
| négatifs, pas de cycle $< 0$ | Bellman-Ford |
| toutes paires, $V$ petit | Floyd-Warshall $O(V^3)$ |

## *BFS* = plus court en arêtes

En graphe non pondéré, le premier *BFS* qui atteint $v$ donne une distance minimale en **nombre d'arêtes**.

Invariant : la file est ordonnée par `dist` croissante (couches 0, 1, 2, …).

## Exo immédiat ★ Word Ladder

**Contrat.** `beginWord`, `endWord`, dictionnaire. Plus courte chaîne où l'on change **une** lettre à la fois, chaque mot intermédiaire dans le dictionnaire. Longueur (0 si impossible).

Graphe implicite : mots = sommets, arête si différence 1.  
*BFS*. Générer les voisins en mutant chaque position (`26` lettres).

Clarifier : `beginWord` compte-t-il dans la longueur ? (lire l'énoncé)

## Shortest Path in Binary Matrix

**Contrat.** Grille $n\times n$, `0` libre, `1` bloqué. Plus court chemin 8-connexe de $(0,0)$ à $(n-1,n-1)$, longueur en **cellules**. `-1` si impossible.

*BFS* 8 directions. Si départ ou arrivée bloqué : `-1`.

## Relaxation

Pour une arête $u \to v$ de poids $w$ :

```text
si dist[u] + w < dist[v] :
    dist[v] = dist[u] + w
    parent[v] = u
```

Tous les algos de plus courts chemins **relaxent**. Ils diffèrent par **l'ordre**.

## Dijkstra : idée

Poids $\ge 0$. Toujours extraire le sommet **non figé** de `dist` minimale, le figer, relaxer ses sorties.

Tas binaire : paires `(dist, u)`.  
On ignore une entrée périmée si `d > dist[u]`.

Dürr 8.3 *Graphs with Non-negative Weights* (Dijkstra).

## Dijkstra : code

```python
import heapq

def dijkstra(adj, s, n):
    dist = [float("inf")] * n
    dist[s] = 0
    h = [(0, s)]
    while h:
        d, u = heapq.heappop(h)
        if d != dist[u]:
            continue
        for v, w in adj[u]:
            nd = d + w
            if nd < dist[v]:
                dist[v] = nd
                heapq.heappush(h, (nd, v))
    return dist
```

## Complexité

Avec tas binaire : $O((V+E)\log V)$ si on pousse à chaque relaxation réussie (tas éventuellement $> V$).

Tas de Fibonacci : $O(E + V\log V)$ théorique, rare en entretien.

## Point d'ancrage : correction de Dijkstra

Hypothèse : tous les poids $\ge 0$.

**Invariant.** Quand on fige $u$, `dist[u]` est optimale.

**Induction.** Le premier sommet figé est $s$ (`dist=0`).  
Soit $u$ le prochain figé, $P$ un plus court chemin $s \leadsto u$.  
Soit $x$ le premier sommet de $P$ pas encore figé, $y$ son prédécesseur (figé).  
Alors `dist[x] \le dist[y] + w(y,x) = \delta(x) \le \delta(u) \le dist[u]`  
(car le suffixe $x \leadsto u$ a un poids $\ge 0$).  
Or $u$ a été choisi de `dist` minimale parmi les non figés, donc `dist[u] \le dist[x]`. Égalité : `dist[u] = \delta(u)`.

Poids négatif : le suffixe peut **baisser** $\delta$, l'argument casse. Goodrich ch. 14.

## Exo immédiat : tracer Dijkstra

Sommets `A B C D`. Arêtes `A-B:1`, `A-C:4`, `B-C:2`, `B-D:6`, `C-D:3`. Source `A`.

Tableau `dist` après chaque figement. Chemin vers `D`.

## ★ Network Delay Time

**Contrat.** Graphe orienté pondéré, $n$ nœuds, source $k$. Temps pour que le signal atteigne **tous** les nœuds (`-1` si un nœud est injoignable).

Dijkstra depuis $k$. Réponse = `max(dist)` si tous finis.

## Path with Minimum Effort

**Contrat.** Grille de hauteurs. Un chemin 4-connexe. L'**effort** = max des écarts absolus entre cases consécutives. Minimiser l'effort.

Dijkstra où le « poids » d'un chemin est le **max** des arêtes, pas la somme.  
Relaxation : `nd = max(effort[u], |h[u]-h[v]|)`.

## 0-1 *BFS* (Dürr 8.2)

Poids dans $\{0,1\}$. `deque` :

- relaxation d'une arête 0 : `appendleft`
- arête 1 : `append`

Comme *BFS*, mais les 0 restent dans la couche courante. $O(V+E)$.

## Bellman-Ford

Répéter $V-1$ fois : relaxer **toutes** les arêtes.  
Un plus court chemin simple a au plus $V-1$ arêtes.

$O(VE)$. Dürr 8.4.

**Cycle négatif** accessible : une $V$-ième passe relaxe encore.

## ★ Cheapest Flights Within K Stops

**Contrat.** Vols pondérés, source, dest, au plus $K$ escales ($K+1$ arêtes). Prix min, ou `-1`.

Bellman-Ford **borné** : $K+1$ passes, en copiant `dist` pour ne pas utiliser trop d'arêtes dans la même passe.

Dijkstra naïf (sans état « escales ») est **faux** : un chemin plus cher en prix peut être le seul à respecter $K$.

## Bellman-Ford : petit graphe

Dürr 8.4. Inclure une arête négative **sans** cycle négatif, puis un cycle négatif.

Observer `dist` après chaque passe.

## Bonus : Floyd-Warshall / Swim

Dürr 8.5 *Floyd–Warshall* : $dp[k][i][j]$ = meilleur $i\to j$ en n'utilisant que $\{1..k\}$ comme intermédiaires. $O(V^3)$, $V$ petit.

Swim in Rising Water : le temps $t$ permet les cases $\le t$. *Binary search on t* + *BFS*/*DFS*, ou Dijkstra sur le max du chemin (comme Minimum Effort).

## Banque de séance

| Rôle | Problème |
| --- | --- |
| Échauffement | tracer Dijkstra ; Binary Matrix |
| ★ | Word Ladder ; Network Delay Time ; Cheapest Flights K Stops |
| Autonomie | Minimum Effort ; 0-1 BFS ; Bellman-Ford papier |
| Bonus | Floyd-Warshall ; Swim in Rising Water |

## Conclusion

- Lire les **poids** avant de choisir l'algo
- *BFS* si uniforme ; Dijkstra si $\ge 0$ ; BF si négatif ou contrainte d'étapes
- Relaxation = brique commune
- Dijkstra : preuve par induction, l'hypothèse $\ge 0$ est indispensable

Prochaine séance : *dynamic programming* (1/2).

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_11.html">Slides</a>
  <a href="exercices_seance_11.html">Exercices</a>
</nav>

<footer class="site-footer"><a href="mailto:shuraux@he2b.be">Sylvain Huraux - HE2B - ISIB</a></footer>
