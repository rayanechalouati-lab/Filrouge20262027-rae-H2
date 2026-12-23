# Fil rouge Labyrinthes – rae H2

AAP 2026-2027. Générer, résoudre et afficher des labyrinthes via un format JSON F1, plus compact que le format natif FN et capable de contenir la solution. Langage : **Python**.

## Équipe
| Branche | Responsable | Code | Étude théorique |
|---------|-------------|------|-----------------|
| `rayane` | Rayane | F1, adaptateurs FN ↔ F1, bibliothèque commune | compacité des formats |
| `alice` | Alice | génération, métriques | algorithmes de génération |
| `eliott` | Eliott | résolution, affichage PNG | complexité et optimalité des solveurs |

`main` : version intégrée. Chaque branche a son cahier des charges dans son README.

## Chaîne de traitement
    python generateur.py W H algo F1.json
    python f12fn.py F1.json FN.json
    python fn2f1.py FN.json F1.json
    python solveur.py F1.json F1_avec_corrige.json
    python afficheur.py F1_avec_corrige.json image.png

## Interface commune (proposition à confirmer)
- Mémoire : `grille[y][x]`, entier codant les murs (N=1, E=2, S=4, O=8 ; bit à 1 = mur)
- Coordonnées `(x, y)`, origine en haut à gauche
- F1 : largeur, hauteur, entrée, sortie, passages, solution (détail à venir dans `FORMAT_F1.md`, branche `rayane`)
- Priorité : un exemple de F1.json et la bibliothèque de lecture/écriture avant le 24/12

## Qualité
- Mesures : taille F1 / FN ; temps de génération, résolution et affichage ; mémoire à la génération
- Tests : aller-retour FN → F1 → FN ; grands labyrinthes ; cycles ; sortie inaccessible (message, pas de plantage)

## Livrables
- **Avant le 25/12** : travail individuel et slide d'architecture (PDF) sur chaque branche
- **Avant le 8/01 à 20h** : code intégré, rapport et présentation (chacun rédige sa partie)

## Ressources
- https://ilay.org/yann/articles/maze/
- https://fr.wikipedia.org/wiki/R%C3%A9solution_de_labyrinthe
