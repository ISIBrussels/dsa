# Séance 8 — *Heaps*, *priority queues*, Tries

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_08.html">Slides</a>
  <a href="exercices_seance_08.html">Exercices</a>
</nav>

## Plan

1. *Priority queue* et tas binaire
2. Tableau compact ; sift-up / sift-down ; `heapify`
3. `heapq` ; Top K, Merge K Lists, stream
4. Deux *heaps* : médiane en flux
5. Trie : insertion, recherche, autocomplétion
6. Banque de séance

## Objectifs de la séance

- Tas binaire : propriété, tableau compact
- `heapify` $O(n)$ vs $n$ insertions $O(n\log n)$
- `heapq` : min-heap, max-heap par signe
- Trie : coût par mot, autocomplétion

Ancres : Goodrich ch. 9, Canning ch. 13, Karumanchi ch. 7, Dürr ch. 2.

## *Priority queue*

On extrait toujours l'élément de **priorité** extrême (min ou max), pas le premier arrivé.

Opérations : `insert`, `peek`, `pop`.  
Implémentation classique : **tas binaire**.

## Propriété de tas (min-heap)

Arbre binaire **complet** :

- chaque parent $\le$ ses enfants
- la racine est le minimum global
- **pas** d'ordre gauche / droite comme un *BST*

Hauteur $\lfloor\log_2 n\rfloor$.

## Représentation tableau

Indices 0-based :

- parent de `i` : `(i - 1) // 2`
- gauche : `2*i + 1`
- droite : `2*i + 2`

Pas de pointeurs. Tas complet ⇒ tableau compact.

## Sift-up / sift-down

**Insert.** Placer en fin, remonter tant que plus petit que le parent. $O(\log n)$.

**Pop min.** Remplacer la racine par le dernier, réduire, descendre en échangeant avec le **plus petit** enfant. $O(\log n)$.

**Peek.** $O(1)$.

## Exo immédiat : tracer un tas

Partir de `[]`. Insérer `5, 3, 8, 1, 4`.

1. tableau après chaque insert
2. un `pop`
3. dire la hauteur

## `heapify` en $O(n)$

Construire un tas à partir de $n$ éléments **déjà là** :

partir du dernier parent, *sift-down* vers la racine.

Les nœuds bas sont nombreux mais descendent peu.  
Somme des hauteurs : $O(n)$.

$n$ insertions successives : $O(n\log n)$.

## `heapq` en Python

```python
import heapq
h = [5, 3, 8]
heapq.heapify(h)          # O(n)
heapq.heappush(h, 1)
x = heapq.heappop(h)      # plus petit
```

**Max-heap** : pousser `-x`, ou paires `(-priorité, item)`.

`heapq.nlargest(k, a)` / `nsmallest` : utiles, mais savoir le faire avec un tas de taille $k$.

## Warm-up : Last Stone Weight

**Contrat.** Pierres. Toujours frapper les deux plus lourdes. Si inégales, remettre la différence. Dernière pierre (ou 0) ?

Max-heap via signes négatifs. $O(n\log n)$.

## ★ Top K Frequent Elements

**Contrat.** Les $k$ valeurs les plus fréquentes (ordre libre).

1. `Counter` $O(n)$
2. tas de taille $k$ sur les fréquences : $O(n\log k)$
3. ou seau de fréquences si on veut $O(n)$

Signal : « top $k$ » ⇒ *heap* (ou *quickselect* S5).

## ★ Merge K Sorted Lists

**Contrat.** $k$ listes chaînées triées. Une liste triée fusionnée. EPI 7.1 *Merge sorted files*.

Tas de $k$ têtes `(valeur, index_liste, nœud)`.  
À chaque pop, avancer dans la liste gagnante.

Temps $O(N\log k)$ pour $N$ nœuds au total. Espace $O(k)$.

## ★ Kth Largest Element in a Stream

**Contrat.** Flux d'entiers. Après chaque `add`, renvoyer le $k$-ième plus grand.

Min-heap de **taille $k$** : la racine est le $k$-ième plus grand.

`add` : push, si `len > k` pop. $O(\log k)$ par ajout.

## Find Median from Data Stream

Deux tas :

- max-heap de la moitié basse
- min-heap de la moitié haute

Équilibrer les tailles ($\pm 1$). Médiane : racine du plus grand, ou moyenne des deux racines.

`add` $O(\log n)$, `median` $O(1)$.

## Task Scheduler

**Contrat.** Tâches A–Z, refroidissement $n$ entre deux mêmes lettres. Temps CPU minimal (idle autorisé).

Tas des fréquences restantes + file d'attente des tâches en cooldown.  
Ou formule : le goulot est la tâche la plus fréquente.

Voir le tas comme « toujours prendre la plus restante disponible ».

## Trie (arbre préfixe)

Chaque arête = un caractère. Un nœud marque éventuellement une **fin de mot**.

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.end = False
```

Insert / search d'un mot de longueur $L$ : $O(L)$, **indépendant** du nombre de mots (alphabet fixé : $O(L)$ aussi en pire cas de *hash*).

## ★ Implement Trie

**Contrat.** `insert(word)`, `search(word)`, `startsWith(prefix)`.

Dürr 2.3 *Spell Checking with a Lexicographic Tree*.

`startsWith` : même descente, sans exiger `end`.

## Autocomplétion

Préfixe $p$ : descendre jusqu'au nœud de $p$, puis *DFS* des fins de mots en dessous.

Coût : $O(|p| + \text{taille du sous-arbre visité})$.

## Banque de séance

| Rôle | Problème |
| --- | --- |
| Échauffement | Last Stone Weight ; tracer un tas |
| ★ | Top K Frequent ; Merge K Lists ; Kth in Stream |
| Autonomie | Median stream ; Trie ; Task Scheduler |
| Bonus | Word Search II (Trie + *backtracking*) |

## Bonus : Word Search II

Grille de lettres, liste de mots. Trouver tous les mots formables en chemin 4-voisin, sans réutiliser une case dans un même mot.

Trie des mots + *DFS* / *backtracking* sur la grille.  
Élaguer dès que le préfixe n'existe pas dans le Trie.

## Conclusion

- *Heap* : extrême en $O(1)$, mise à jour $O(\log n)$
- `heapify` $O(n)$ ; `heapq` est un min-heap
- Top $k$ / flux / fusion de $k$ listes : réflexes *heap*
- Trie : $O(L)$ par mot, préfixes partagés

Prochaine séance : représentations et parcours de graphes.

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_08.html">Slides</a>
  <a href="exercices_seance_08.html">Exercices</a>
</nav>

<footer class="site-footer"><a href="mailto:shuraux@he2b.be">Sylvain Huraux - HE2B - ISIB</a></footer>
