# BUG-060 l'extrait de billet ignore le point

RESOLU Absence de point de fin de phrase

## Historique

- statuts : ferme_261213_() \ ouvert_261213_()
- contexte : extrait de billet en rubrique, pas de point

## Criticité

- impact : mineur, à peine visible
- fréquence : minime, reproductible que dans un cas à la marge, un extrait de p^lusieurs phrases
- detection : facile, en rubrique d'article
- contournement : oui, écrire une phrase plus grande, mais serait dommage et difficile à contrôler.

## Correction

- arbitrage : peut être ignoré
- correctif : possible
- changement :
    - trouvé en corrigeant un autre incident. 
    - c'est la regex de nettoyage d'une liste numérotée qui supprime le point dans tous les cas de gigure. Peu de chance vd'avoir une liste dès l'extrait.

## Analyse

- cause racine : compétence, manque de maîtrise de la regex et d'anticipation de certains cas
- incidents liés : de nombreux incidents portent sur cette fonction d'extrait : BUG-053, BUG-055, BUG-056, BUG-057, BUG-059
