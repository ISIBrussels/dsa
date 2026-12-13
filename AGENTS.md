# Règles du dépôt (dsa)

Sources : `labo-info-pass` (`AGENTS.md`), commits / templates de `labo-tech-info-2`, `labo-tech-info-3`, `tech-info-1`, `methodo-algo`, `outils-info-ia`.

Public Master : **aucun quiz** dans ce dépôt.

## Flux de séance (strict)

1. **Concept puis exo** — après chaque bloc de cours, un court exercice. La banque de séance vit **dans** `cours_seance_NN.md`, en une seule liste (pas de ★, collectif, autonomie, ni Bonus).
2. **Pages `exercices_seance_NN.md`** — banque d'énoncés pour l'oral / la révision individuelle : titre + contrat court (contraintes, I/O si déjà dans les slides). Liste unique, tous les problèmes au même niveau. Pas de corrigé, pas de code solution, pas de parcours en 7 étapes, pas de quiz. Les slides gardent le flux concept → exo.
3. **Structure type (3 h)** — ~45–60 min de concepts entrelacés avec la pratique ; démo live ; le reste en pratique individuelle. Pas de bloc quiz. L'examen est individuel ; s'entraider en séance est possible.

## Titres Pages (strict)

4. **Onglet accueil** — `DSA — ISIB` (em dash). Long course title stays in body H1 only. Marp `header` keeps short `DSA — Séance N …`.
5. **Marp `title` des slides** — `Séance N — <thème>` ; le `header` garde la marque du cours (`DSA — Séance N …`).
6. **Onglet syllabus** — `Séance N — Syllabus` (markdown plat scrollable ; même contenu que les slides, sans slide d'intro boutons).
7. **Onglet exercices** — `Séance N — Exercices` (markdown plat ; uniquement les énoncés de la banque).

## Slides (style)

8. **Pas de tirets cadratins « IA » dans la prose** des slides (séparateurs de propositions) — préférer virgules / parenthèses / points-virgules ; garder `—` dans titres / headers / plages numériques.

## Terminologie (strict)

9. **Franglais CS / industrie** — garder en **anglais** les termes techniques informatiques et d'industrie dans la prose française (titres, thèmes, objectifs, exemples) : *heap*, *queue*, *stack*, *linked list*, *sliding window*, *coding interview*, *Two Sum*, *BFS* / *DFS*, *dynamic programming*, *greedy*, *topological sort*, *shortest paths*, *hash table*, etc. Italique à la manière des siblings (`tech-info-1`) quand le terme est enchâssé dans une phrase française. **Garder le français** pour le cadrage pédagogique : séance, objectifs, consignes, structure d'évaluation, formulations de cours. Ne pas retraduire un terme anglais déjà installé.
10. **Séance 1** — vocabulaire progressif ; pas de cadrage *coding interview* avant les bases (complexité, *hash*). Méthode en 7 étapes ensuite.

## Nommage des fichiers

11. **Fichiers** : `cours_seance_NN.md`, `syllabus_seance_NN.md`, `exercices_seance_NN.md` (underscores, pas de tiret long dans le nom de fichier). Les tirets longs (`—`) sont réservés aux **titres de pages** et en-têtes Marp.

Toute page générée doit respecter 4–11.
