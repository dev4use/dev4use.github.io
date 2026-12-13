# BUG-058 absence de temps de lecture avec un seul post

RESOLU Absence de l'affichage du temps de lecture pour un post seul dans sa rubrique.

## Historique

- statuts : ferme_261213_("simple à résoudre") \ ouvert_261212_()
- contexte : aucun comptage du nombre de mots et calcul du temps de lecture pour un post seul dans une rubrique

## Criticité

- impact : mineur
- fréquence : minime, reproductible que dans un cas à la marge, une rubrique pauvre ou nouvelle avec un seul article
- detection : facile, en haut et bas d'article, absence d'information relative au temps de lecture
- contournement : aucun

## Correction

- arbitrage : à corriger car permet d'améliorer le code et de dissocier les fonctions (finalement même pas, tel que conçu)
- correctif : oui
- changement :
    - décision déjà présente en code, qui retournait vide : il suffisait d'ajouter le comptage en retour

## Analyse

- cause racine : fix avec effet de bord du BUG-052 sur le même sujet. La pagination impossible d'un poste unique provoquait une errer fatale qui a été annulée. Reste à faire réapparaître un élément qui est le temps de lecture.
- incidents liés : BUG-052 (même objet de test)