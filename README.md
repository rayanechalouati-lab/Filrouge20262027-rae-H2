# template-filrouge
Template minimal pour le fil rouge
# NOM_DU_PROJET

Fil rouge AAP 2026-2027 : labyrinthes.

## Équipe
- Rayane : formats et adaptateurs (branche `rayane`)
- Alice : génération de labyrinthes (branche `alice`)
- Eliott : résolution et affichage (branche `eliott`)

## Objectif du projet
Représenter, générer, résoudre et afficher des labyrinthes parfaits
(connexes et sans cycle) à partir d'un format JSON de notre conception,
F1, plus compact que le format natif FN fourni en TP8.
F1 permet aussi de stocker la solution du labyrinthe.

## Organisation du dépôt
| Branche  | Responsable | Contenu |
|----------|-------------|---------|
| `main`   | équipe      | Ce README et la version finale intégrée |
| `rayane` | Rayane      | Format F1, encodage mémoire, adaptateurs FN ↔ F1 |
| `alice`  | Alice       | Générateur de labyrinthes et métriques |
| `eliott` | Eliott      | Solveur et affichage PNG |

Chaque branche contient un README qui détaille le cahier des charges
de son auteur.

## Chaîne de traitement
1. Génération : `generateur` produit un labyrinthe F1.json
2. Adaptation : `fn2f1` et `f12fn` convertissent entre FN et F1
3. Résolution : `solveur` lit F1.json et écrit F1_avec_corrige.json
4. Affichage : `afficheur` produit une image PNG du labyrinthe et de sa solution

## Compilation et utilisation
(à compléter quand le code sera prêt)

    make
    ./generateur W H algo sortie_F1.json
    ./solveur sortie_F1.json sortie_F1_avec_corrige.json
    ./afficheur sortie_F1_avec_corrige.json image.png

## Format F1
Voir `FORMAT_F1.md` (spécification écrite par Rayane).

## Résultats et mesures
(à compléter : taille des fichiers F1 par rapport à FN, temps de
génération, temps de résolution, temps d'affichage)

## Calendrier
- Avant le 25/12 : travail individuel et slide d'architecture (PDF)
  poussés sur chaque branche
- Avant le vendredi 8 janvier à 20h : code final, rapport et présentation

## Ressources
- https://ilay.org/yann/articles/maze/
- https://fr.wikipedia.org/wiki/R%C3%A9solution_de_labyrinthe
