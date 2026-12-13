# Séance 4 — *Linked lists*, *stacks*, *queues*

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_04.html">Slides</a>
  <a href="exercices_seance_04.html">Exercices</a>
</nav>

## Plan

1. *Linked list* : nœud, sentinelle, liste double
2. Démo + ★ Reverse Linked List
3. Cycle : Floyd (tortue / lièvre)
4. *Stack* et *queue* (`deque`)
5. *Monotonic stack*
6. Banque de séance

## Objectifs de la séance

- Listes simplement / doublement chaînées, sentinelle
- Floyd (lièvre / tortue) pour un cycle
- *Stack* / *queue* : `deque` vs `list`
- *Monotonic stack* : maintenir un ordre utile

Ancres : Goodrich ch. 6–7, Canning ch. 4–5, Karumanchi ch. 3–5.

## Pourquoi une *linked list* ?

Dans une `list` Python, insérer en tête coûte $O(n)$ (décalage).

Une liste **chaînée** : chaque nœud connaît le suivant (`next`).

- insertion / suppression **si on tient le nœud précédent** : $O(1)$
- accès au $k$-ième : $O(k)$ (pas d'indexation $O(1)$)
- pas de localité mémoire (cache) aussi bonne qu'un tableau

## Nœud et parcours

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

def length(head):
    n, cur = 0, head
    while cur:
        n += 1
        cur = cur.next
    return n
```

Toujours un **curseur**. Ne jamais « perdre » la tête sans l'avoir sauvée.

## Sentinelle (*dummy*)

Un nœud factice avant la vraie tête simplifie les insertions / suppressions **en tête**.

```python
dummy = ListNode(0, head)
# travailler avec dummy.next
return dummy.next
```

Moins de cas particuliers `if head is None` / `if on_supprime_la_tete`.

## Liste doublement chaînée

Chaque nœud : `prev` et `next`.

- reculer en $O(1)$
- supprimer un nœud dont on a la référence, sans chercher le précédent
- coût mémoire : un pointeur de plus

Base de LRU Cache (bonus / S14) : *hash* + liste double.

## Démo + ★ Reverse Linked List

**Contrat.** Inverser une liste simplement chaînée. Renvoyer la nouvelle tête.

Trois pointeurs : `prev`, `cur`, `nxt`.

```python
prev = None
cur = head
while cur:
    nxt = cur.next
    cur.next = prev
    prev = cur
    cur = nxt
return prev
```

Dessiner 4 nœuds. Version récursive : espace pile $O(n)$.

## Cycle : idée naïve

Mémoriser les nœuds déjà vus dans un `set` d'identités (`id(node)`).

Temps $O(n)$, espace $O(n)$.

Floyd : deux curseurs, **sans** mémoire extra.

## Floyd (tortue / lièvre)

- tortue : +1 pas
- lièvre : +2 pas

S'il y a un cycle, le lièvre rattrape la tortue.  
Sinon le lièvre atteint `None`.

EPI 4.1 *Test for cyclicity*. Temps $O(n)$, espace $O(1)$.

Pour **trouver l'entrée** du cycle : après collision, un curseur à la tête, avancer les deux de 1 (démonstration par distances).

## Exo immédiat ★ Linked List Cycle

Coder la détection (booléen). Puis, en autonomie rapide : renvoyer le nœud d'entrée, ou `None`.

Tests : liste vide, un nœud sans cycle, un nœud qui pointe sur lui-même, cycle au milieu.

Ne jamais comparer les **valeurs** pour détecter un cycle (doublons légitimes).

## *Stack* (pile)

LIFO : dernier entré, premier sorti.

En Python : `list` suffit (`append` / `pop` en fin, $O(1)$ amorti).

Usages : parenthèses, DFS itératif, undo, *monotonic stack*.

## *Queue* (file)

FIFO : premier entré, premier sorti.

`list.pop(0)` est $O(n)$. Utiliser `collections.deque` :

```python
from collections import deque
q = deque()
q.append(x)     # enqueue
q.popleft()     # dequeue  O(1)
```

BFS (S6, S9) repose sur une file.

## Exo immédiat ★ Valid Parentheses

**Contrat.** Chaîne de `()[]{}`. Est-elle bien parenthésée ?

*Stack* : empiler les ouvrantes ; à chaque fermante, vérifier le sommet.

Échecs : fermante sans ouvrante, mauvaise paire, pile non vide à la fin.

Tests : `""` (vrai), `"("`, `"(]"`, `"([)]"`, `"([])"`.

## Min Stack

**Contrat.** *Stack* avec `push`, `pop`, `top`, `getMin` en $O(1)$.

Idée : une seconde pile des minima (ou paires `(val, min_courant)`).

EPI 5.1 *Implement a stack with max API* (symétrique).

## *Monotonic stack*

On maintient une pile **strictement** (ou largement) croissante / décroissante.

Quand un nouvel élément casse l'ordre, on dépile : ces éléments ont trouvé leur « prochain plus grand / plus petit ».

Chaque indice entre et sort **une** fois : $O(n)$ amorti.

## Daily Temperatures (*monotonic stack*)

**Contrat.** `T[i]` températures. Pour chaque jour, combien de jours attendre une température **strictement** plus chaude (0 si jamais).

Pile d'**indices** de températures décroissantes.

À l'arrivée d'un jour plus chaud : dépiler et écrire `i - j`.

## Remove Nth Node From End

**Contrat.** Supprimer le $n$-ième nœud depuis la **fin**. Un seul passage souhaité.

*Two pointers* : avancer `fast` de $n$ pas, puis `slow` et `fast` ensemble.  
`slow` s'arrête **avant** le nœud à supprimer (sentinelle utile).

## Merge Two Sorted Lists (révision)

Même idée qu'en S2, mais sur des nœuds : recoller les `next`.

Sentinelle + curseur de queue. Ne pas allouer de nouveaux nœuds si l'énoncé demande de réutiliser ceux fournis.

## Banque de séance

| Rôle | Problème |
| --- | --- |
| Échauffement | Reverse Linked List (après démo) ; Valid Parentheses |
| ★ | Reverse ; Cycle ; Valid Parentheses |
| Autonomie | Daily Temperatures ; Min Stack ; Merge Two Sorted Lists ; Remove Nth |
| Bonus | LRU Cache ; Dürr 13.3 *Largest Rectangle in a Histogram* |

## Bonus : LRU Cache

Capacité $k$. `get` / `put` en $O(1)$ moyen.

*Hash* clé → nœud, liste double pour l'ordre d'usage.  
En Python, `OrderedDict` est une implémentation de bibliothèque ; à l'oral, savoir expliquer les deux structures.

Dürr 13.3 : histogramme, *monotonic stack* des hauteurs croissantes, largeur à chaque dépilement.

## Conclusion

- Chaînage : dessiner avant de coder ; sentinelle
- Floyd : cycle sans `set`
- `deque` pour une file ; `list` suffit souvent pour une pile
- Pile monotone : prochain plus grand, $O(n)$

Prochaine séance : *sorting* et recherche avancée.

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_04.html">Slides</a>
  <a href="exercices_seance_04.html">Exercices</a>
</nav>

<footer class="site-footer"><a href="mailto:shuraux@he2b.be">Sylvain Huraux - HE2B - ISIB</a></footer>
