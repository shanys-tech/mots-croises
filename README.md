# Mots Croisés

Résolveur automatique de grilles de mots croisés en Python, basé sur des algorithmes de satisfaction de contraintes (CSP).

---

## Description

A partir d'une grille et d'un dictionnaire de mots, le programme trouve automatiquement quels mots placer et à quelle position pour compléter la grille.

---

## Algorithmes implémentés

- Backtracking simple : explore toutes les combinaisons possibles et revient en arrière en cas de conflit
- Forward Checking : supprime les mots incompatibles du domaine des autres variables à chaque placement
- Forward Checking + MRV : sélectionne en priorité la variable avec le moins de mots restants dans son domaine

---

## Technologies

- Langage : Python 3
- Aucune librairie externe de résolution de contraintes

---

## Auteure

Shanys Segnou - github.com/shanys-tech
