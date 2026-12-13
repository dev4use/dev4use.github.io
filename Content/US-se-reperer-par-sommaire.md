# Présenter par défaut un sommaire si cela s'avère nécessaire

Pouvoir se répérer rapidement au sein d'un assez long contenu pour aller droit au but dans le cadre d'une lecture rapide.

## Récit

- AFIN DE trouver tout de suite l'information utile,
- EN TANT QUE lecteur,
- JE VEUX avoir un sommaire en cas de contenu "assez long"[^1].

## Assertions

- AVEC un sommaire présenté par défaut, en tant que lecteur,

    - JE PEUX accéder sans autre action à chaque niveau de titre en un clic".

- AVEC la configuration, en tant que administrateur,

    - ou JE PEUX définir le seuil de mots pour présenter automatiquement un sommaire,
    - ou JE PEUX forcer la présentation du sommaire par rubrique d'appartenance du post.

## Notes

- Cette US facilite le choix de lecture du lecteur, dans la même veine que [la présentation rapide en rubrique](./US-presenter-article.md)
- Le choix est à faire ([voir l'étude 001](./ET-001-plan-de-page-conditionnel.md)):
  - Aujourd'hui, la configuration d'affichage de sommaire est au niveau de tout le site.
    - Un aménagement permettrait de configurer la fonctionnalité par rubrique.
    - Un mode automatique permettrait de se passer de cette configuration et d'appliquer automatiquement l'affichage ou non du sommaire.
- A noter : les assertions portent sur deux acteurs différents, pourtant au sein d'une seule et même US. Pragmatisme excessif ?

[^1]: non mesurable, non smart : mise en évidence du besoin de définition d'un seuil