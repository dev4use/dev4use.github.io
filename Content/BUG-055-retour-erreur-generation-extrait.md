# BUG-055 des erreurs fatales liées à la génération de l'extrait ne sont pas identifiées comme telles

RESOLU La raison de l'erreur de génération d'extrait n'est pas explicitement signifiée en console.RE

## Historique

- statuts : ferme_261004_() / ouvert_261004_()
- contexte : le site n'est pas généré et l'explication n'est pas donnée

## Criticité

- impact : bloquant
- fréquence : récurrent
- detection : moyenne, pas d'explication claire
- contournement : appliquer els règels éditoriales

## Correction

- arbitrage : signaler les erreurs utilisateurs avec répercussions sur le système
- correctif : 
    - erreur signalée en console de manière non bloquante

## Analyse

- cause racine : confiance (en la qualité éditoriale du contenu)
