# Séance 9 — Représentations et parcours de graphes

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_09.html">Slides</a>
  <a href="exercices_seance_09.html">Exercices</a>
</nav>

## Plan

1. Vocabulaire ; matrice vs liste d'adjacence
2. Graphe implicite (grilles)
3. *DFS* / *BFS* ; visités, cycles, composantes
4. Démo Number of Islands
5. Clone Graph, Rotting Oranges, grilles
6. Mini-implémentation Dürr 6.3–6.5 ; banque

## Objectifs de la séance

- Graphes orientés / non orientés, pondérés
- Matrice vs liste d'adjacence
- *BFS* / *DFS* : visités, cycles, $O(V+E)$
- Composantes ; grilles comme graphes implicites

Ancres : Goodrich §14.1–14.3, Canning ch. 14, Dürr ch. 6.

## Vocabulaire

- $V$ sommets, $E$ arêtes
- **non orienté** : $\{u,v\}$ ; **orienté** : $(u,v)$
- **pondéré** : un poids sur chaque arête
- **degré** : nombre de voisins (entrant / sortant si orienté)
- **chemin**, **cycle**, **connexe** / **fortement connexe**

## Matrice d'adjacence

Tableau $V \times V$. `M[u][v] = 1` (ou le poids) s'il y a une arête.

- tester une arête : $O(1)$
- lister les voisins : $O(V)$
- mémoire : $\Theta(V^2)$

Utile si le graphe est **dense** ($E \approx V^2$) ou $V$ petit.

## Liste d'adjacence

Pour chaque sommet, la liste de ses voisins.

- mémoire $\Theta(V+E)$
- parcourir les voisins de $u$ : degré de $u$
- tester une arête : $O(\deg u)$ sauf si on ajoute un `set`

En Python : `dict[node, list]` ou `list[list]` si sommets $0..n-1$.

## Exo immédiat : choisir la représentation

Pour chacun, matrice ou liste, justifier :

1. $n = 10^5$ sommets, $m = 2\cdot 10^5$ arêtes, *BFS*
2. $n = 200$, on teste souvent « $u$ voisin de $v$ ? »
3. grille $1000 \times 1000$ (graphe **implicite**)

## Graphe implicite

On ne stocke pas toutes les arêtes. On **calcule** les voisins à la demande.

Grille : depuis `(r,c)`, voisins `(r\pm1,c)`, `(r,c\pm1)` s'ils sont dans les bornes.

$V = RC$, $E = O(RC)$.

## *DFS* sur liste d'adjacence

```python
def dfs(u, adj, seen):
    seen.add(u)
    for v in adj[u]:
        if v not in seen:
            dfs(v, adj, seen)
```

Itératif : *stack*.  
Temps $O(V+E)$, espace $O(V)$ (visit + pile).

Dürr 6.3.

## *BFS* sur liste d'adjacence

File, marquer **à l'enqueue** (sinon doublons dans la file).

```python
from collections import deque

def bfs(src, adj):
    q, seen = deque([src]), {src}
    while q:
        u = q.popleft()
        for v in adj[u]:
            if v not in seen:
                seen.add(v)
                q.append(v)
```

Dürr 6.4. Distance en arêtes : tableau `dist`.

## Cycles et visités

Sans `seen`, un cycle fait boucler *DFS* / *BFS*.

Non orienté : ignorer l'arête vers le **parent** pour détecter un cycle (un voisin déjà vu $\ne$ parent).

Orienté : un voisin **gris** (en cours dans la pile *DFS*) signale un cycle.

## Composantes connexes

Tant qu'il reste un sommet non vu : lancer *DFS* / *BFS*, compter $+1$. Dürr 6.5.

Temps toujours $O(V+E)$.

## Démo + ★ Number of Islands

**Contrat.** Grille `'1'` terre, `'0'` eau. Une île = composante 4-connexe de terres.

Pour chaque case terre non vue : *DFS* ou *BFS*, marquer toute l'île, `count += 1`.

EPI 15.1 *Paint a Boolean matrix* ; Dürr 6.2 *Implicit Graphs*.

Marquage : muter la grille (`'1'` → `'0'`) ou un `set` de couples.

## ★ Clone Graph

**Contrat.** Copie profonde d'un graphe non orienté (nœuds avec `neighbors`).

*Hash* ancien nœud → clone. *DFS* / *BFS* : créer le clone à la première visite, puis relier les voisins déjà clonés ou à cloner.

Attention aux cycles : le *hash* évite de recloner.

## ★ Rotting Oranges (*BFS* multi-source)

**Contrat.** `2` pourri, `1` frais, `0` vide. Chaque minute, un frais 4-voisin d'un pourri pourrit. Minutes jusqu'à plus de frais (`-1` si impossible).

Enfiler **toutes** les sources `2` au départ. *BFS* par niveaux = minutes.

## Flood Fill

**Contrat.** Image, pixel de départ, nouvelle couleur. Recolorer la composante 4-connexe de même couleur d'origine.

*DFS* / *BFS*. Si la nouvelle couleur = l'ancienne : ne rien faire (sinon boucle).

## Max Area of Island

Comme Islands, mais renvoyer la **taille** maximale d'une composante (0 si aucune).

## Pacific Atlantic Water Flow

**Contrat.** Hauteurs. L'eau coule vers une case $\le$ voisine. Cases d'où l'eau peut atteindre **Pacifique et Atlantique**.

Idée : partir des **bords**, remonter (voisin $\ge$), deux ensembles. Intersection.

*DFS* / *BFS* depuis plusieurs sources.

## Mini-implémentation Dürr 6.3–6.5

Sur un petit graphe non orienté donné en liste d'adjacence :

1. *DFS* depuis 0
2. *BFS* depuis 0 + distances
3. nombre de composantes

## Banque de séance

| Rôle | Problème |
| --- | --- |
| Échauffement | Flood Fill ; mini Dürr 6.3–6.5 |
| ★ | Islands ; Clone Graph ; Rotting Oranges |
| Autonomie | Pacific Atlantic ; Max Area |
| Bonus | Surrounded Regions |

## Bonus : Surrounded Regions

Capturer les régions de `'O'` **entièrement** entourées de `'X'`.

Les `'O'` reliés au **bord** survivent. Marquer depuis le bord, puis basculer le reste.

## Conclusion

- Liste si sparse ; matrice si dense / tests d'arête fréquents
- Toujours un ensemble (ou marquage) de visités
- *BFS* : plus court en **nombre d'arêtes** (S11)
- Grille = graphe implicite 4-connexe (sauf si l'énoncé dit 8)

Prochaine séance : *topological sort* et Union-Find.

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_09.html">Slides</a>
  <a href="exercices_seance_09.html">Exercices</a>
</nav>

<footer class="site-footer"><a href="mailto:shuraux@he2b.be">Sylvain Huraux - HE2B - ISIB</a></footer>
