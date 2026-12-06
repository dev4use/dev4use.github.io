# Visualiser le contenu modifié

Le contenu et son rendu en condition réelle sont-ils conformes à mes attentes ?

## Récit

- AFIN DE fournir le contenu final au plus tôt,
- EN TANT QUE rédacteur,
- JE VEUX voir en situation mon post pour dernières corrections

## Assertions

- AVEC un système de mise à jour du site en tempŝ réel(1)

    - JE PEUX voir les erreurs de transformation markdowns courantes : liste mal interprétée, sauts de ligne non effectués...
    - JE PEUX détecter des erreurs non visibles depuis la preview md/html d'un IDE tel que VSCode.
    - JE PEUX vérifier la cohésion du contenu nouveau et de sa mise en page avec le reste de l'existant en navigant.
    - JE PEUX contrôler l'intgération du contenu niveau dans les élments de navigation : menu, liste de rubrique...
    - ... 

## Notes

- (1) L'outil de surveillance watchdog peut être utilisé pour mettre à jour le site en cas de changement sur fichier markdown (CRUD), comme le fait mkdocs.
    - J'avoue que la mécanique est utile lorsque j'utilise mkdocs au travail.
