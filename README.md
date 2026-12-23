# Fil rouge Labyrinthes – Branche `eliott`

**Auteur :** Eliott  
**Équipe :** Rayane, Alice, Eliott  
**Rôle :** Résolution et affichage

## 1. Objectif de ma partie
Résoudre un labyrinthe donné au format F1, enregistrer la solution dans
le fichier, puis produire une image PNG du labyrinthe avec son chemin
solution.

## 2. Ce que je vais développer
- Programme `solveur` : lit un F1.json, calcule le chemin de l'entrée à la
  sortie, écrit F1_avec_corrige.json
- Plusieurs algorithmes de résolution (par exemple parcours en profondeur,
  parcours en largeur, A*)
- Programme `afficheur` : génère un PNG du labyrinthe et de la solution

## 3. Entrées et sorties
- `python solveur.py entree_F1.json sortie_F1_avec_corrige.json`
- `python afficheur.py entree_F1_avec_corrige.json image.png`

## 4. Algorithmes et choix techniques
- Parcours de graphe avec file ou pile selon l'algorithme
- Le parcours en largeur donne le plus court chemin (graphe non pondéré)
- Dessin des murs et du chemin en PNG
- Langage : Python, bibliothèque d'images Matplotlib ou PIL

## 5. Dépendances avec les autres branches
- J'attends de Rayane : la bibliothèque de lecture F1
- J'attends d'Alice : des labyrinthes de test
- Fixtures : je génère des labyrinthes de test (`fixtures.py`) en attendant

## 6. Critères de qualité visés
- Temps de résolution sur de grands labyrinthes
- Qualité du résultat (le chemin trouvé est-il le plus court ?)
- Temps de production de l'image

## 7. Planning
- Avant le 25/12 : solveur fonctionnel, affichage de base, slide d'architecture (PDF)
- Avant le 08/01 : algorithmes supplémentaires, mesures pour le rapport
