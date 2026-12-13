# BUG-057 signalement post sans h2 sans nom du fichier

RESOLU Le signalement d'erreur pour un post sans titre de niveau 2 ne précise pas le fichier.

## Historique

- statuts : / ouvert_261129_("erreur editoriale facilement évitable")
- contexte : ne produit pas d'extrait de ppost utile en page rubrique

## Criticité

- impact : mineur
- fréquence : récurrent
- detection : facile, absence de nom de fichier visible en console
- contournement : appliquer les bonnes pratiques éditoriales

## Correction

- arbitrage : poyrsuivre la logique de correction et de l'amélioration liée à la génération de l'extrait, BUG-055, BUG-056
- correctif :
  - appliquer le correctif du BUG-0556
  - lier les 2 incidents en imbriquante le H2 dans le cas passant du H1
- test : créer des cas de tests autour de cette situation de test des titres
  - un H1 absent : signalé
  - un H1 présent et H2 absent : signalé
  - un H1 absent et H2 absent : seul le H1 est signalé
