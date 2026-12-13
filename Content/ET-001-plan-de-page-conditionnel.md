# ET-001 plan de page ou non

L'étude porte sur un choix de solution de [plan de page pour un billet](./US-se-reperer-par-sommaire.md).  
Le besoin d'une étude naît de l'existence d'un choix et de la nécessité de trouver des arguments pour guider la décision.  

## Solution par rubrique

La décision d'afficher ou non un plan de page par défaut peut être **gérée manuellement au niveau de la rubrique**.

  - Variable de conf existante : "menuVisible"
  - Variable utilisée par la fonction : "ajouterEtTransformerEnHtml"
  - La fonction détermine des variables "statusSite" et "statusPage" qui conditionne l'affichage ou non de tel menu par défaut.
  - Contrainte nouvelle :
    - connaître à cette étape la rubrique d'appartenance du post (OUI on la connaît, **l'effort de changement est moindre**),
    - aller en configuration chercher la valeur assignée à cette variable.

## Solution par taille

La décision d'afficher ou non un plan de page par défaut peut être **gérée automatiquement au niveau du post** par une analyse de son contenu.

  - Besoin de déterminer la faisabilité. Un seuil réaliste existe-il ? C'est-à-dire...
    - Les posts de bugs et d'US sont ils suffisament courts en toute circonstance pour échapper à un sommaire ?
      - Une US sur les hyperliens dépasse les 200 mots. Comment s'assurer de l'homogénéité éditoriale ? Il y a **un véritable risque** à s'appuyer sur un contexte peut-être fluctuant. 
      - Aucun bug ne dépasse les 200 mots. Question utile pour auditer : logs/flux.txt comporte-il un référentiel de ressources avec le nombre de mots ? NON **Un effort certain de changement** devra être fait pour remédier au manque d'information sur la taille du contenu. Diminuer le nombre de référentiel intermédiaire et aller au plus vite à un référentiel le plus complet possible semble êttre recommandé. Ce qui précipite l'urgence de la refactorisation de l'application.

## Solution retenue

**La solution par rubrique** presente les avantages suivant :

- La solution est plus proche de la gestion "habituelle" des templates d'un CMS.
- La solution est plus facile et rapide à réaliser, **retenir la solution du choix de sommaire par rubrique**.
- La solution s'adapte à l'existant et n'est pas tributaire d'une remise à plat de la solution actuelle pour être efficace.
