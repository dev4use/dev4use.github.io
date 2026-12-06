# EB-018 un site préparatoire

Pour adapter au mieux le travail en cours, le visualiser en avance de phase.

## Propositions

- Statuts : enonce_20261129
- Solution : présenter aussi les posts non finalisés
    - Solution pragmatique, ajouter un tiret bas "_" devant un nom de post conforme (avec rubrique ou sans)
    - Inutile de déplacer le contenu non finalisé en dossier "content" pour le visualiser puis de le retirer ensuite si le contenu n'est pas encore finalisé.
    - Soit disposer de deux types de génération : avec ou sans mode prépératoire.
    - Soit mettre cette mécanique dans le mode de déploiement automatique du site final (niveau 2 de version)
      - Dans le référentiel, identifier les fichiers md et html avec "_" : retirer pages et liens dan les rubriques.
      - Dans le référentitel, une rubrique qui n'a que des fichiers préparatoires en "_" doit être retirée.

## Arbitrages

- Importance : moyenne - fonctionnalité pratique qui autorise plus de souplesse de travail
- Urgence : basse - nécessite de refactorer avant l'applicatif pour gérer efficament les niveaux de version logiciel (3 de prévus)
- Difficulté : moyenne - décider du lieu d'applmication génération initiale, ou nettoyage avant déploiment

## Contrôles

- Assertions :
    - Les fichiers prépatoires et leurs liens sont visibles en site local.
    - Les fichiers prépatoires et leurs liens sont invisibles en site local et absents.
    - Les rubriques ne comprenant que des fichiers préparatoires sont invisibles en site local et absentes..
