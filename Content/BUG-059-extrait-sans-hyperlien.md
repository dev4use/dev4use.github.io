# BUG-059 l'extrait de billet ignore le texte d'un hyperlien

RESOLU Absence de l'affichage d'un texte d'hyperlien en extrait.

## Historique

- statuts : ferme_261213_() \ ouvert_261213_()
- contexte : extrait de billet en rubrique, disparition de contenu

## Criticité

- impact : moyen, contenu incohérent
- fréquence : minime, reproductible que dans un cas à la marge, une rubrique pauvre ou nouvelle avec un seul article
- detection : facile, en rubrique d'article qui comporte un hyperlien en début de contenu sous h1
- contournement : oui, écrire le lien plus loin dans le texte

## Correction

- arbitrage : peut être (temporairement ?) contourné
- correctif : possible
- changement :
    - modifier la regex de la fonction de gestion d'extrait pour garder le contenu markdown entre crochet [...]
    - en corrigeant ce problème, un autre apparaît : la dispatition d'un point de fin de phrase (autre incident [BUG-060]()).

## Analyse

- cause racine : compétence, manque de maîtrise de la regex et d'anticipation de certains cas
- incidents liés : de nombreux incidents portent sur cette fonction d'extrait : BUG-053, BUG-055, BUG-056, BUG-057
