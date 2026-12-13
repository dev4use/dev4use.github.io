# BUG-053 l'extrait de post supprime les tirets et slahs

RESOLU Tout tiret, slash et élément du même type est supprimé, ce qui donne "aije faim, estil là".

## Historique

- statuts : ferme_261213_("simple regex à modifier") / ouvert_260926_()
- contexte : remplacé par rien, le script fourni un mot incorrect

## Criticité

- impact : majeur
- fréquence : haute, si l'extrait comporte des caractères remplacés par rien
- detection : moyenne, selon le contenu de l'accroche du post
- contournement : aucun

## Correction

- arbitrage : à corriger puisque nuit à l'image de marque
- correctif : oui
- changement :
    - adapter les patterns de détection de caractères

## Analyse

- cause racine : erreur humaine, copier coller d'un pattern de remplacement utilisé à d'autres fins.
