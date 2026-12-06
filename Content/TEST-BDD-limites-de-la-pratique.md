# 5/5 :  Les dérives et limites

Compliqué de manier des concepts interprétés différemment selon les intérêts de chacun.    
Ce qu'il faut, c'est déterminer le parti que compte tirer votre organisation de telle ou telle pratique, ici le BDD. 

## Le niveau processus

Concernant le BDD,   
Il s'agit d'une spécification de niveau processus et non procédure.    
L'écueil assez répandu survient avec **l'usage du BDD en test IHM**.   
Il est tentant de créer une procédure de test ultra détaillée et de bas niveau.  

> Plutôt que de modéliser le comportement du système, l'automaticien singe  le comportement de l'utilisateur, voir du clavier et de la souris.  

Et la multiplication des patterns "Given When Then", même contournée par l'usage d'alias tels que "And" nuit à la lisibilité du script de test.  
C'est alors l'intention même du BDD qui est perdue. Le lecteur est guidé dans une interface graphique, mais pas dans une logique de traitement système.   

> Le BDD résume ou balise un processus.


## La valeur de l'exemple

En tant que testeur, ce qui me gêne dans l'implémentation du BDD c'est la notion d'exemple même.

  - L'exemple parle certes au métier,
  - mais **la typologie discriminante pour un algorithme parle plus au testeur**.  

J'avais écrit un article polémique du type : [en tant que testeur je me moque de la donnée](https://phpdudimanche.github.io/koorok/faux-positif.html) (article avoisinant, mais pas réellement celui là).
Cela reste vrai : le testeur est ou devrait être plus intéressé par la typologie de la donnée que par la donnée elle-même.  
C'est parce que la donnée appartient à telle typologie discriminante qu'elle est choisie, a priori au hasard dans ses consoeurs du même type (notion ISTQB). 
Bien-sûr, pour des raisons annexes telles que la RGPD il faut faire attention à la donnée qu'on manipule ; mais il s'agit d'autres considérations que celles du test.  

Je préférerais par exemple que la sortie verbeuse de test BDD soit, dans la logique clé valeur, la clé de la variable (son nom alors évocateur de sa typologie discriminante) plutôt que sa valeur (dont le testeur risquerait de perdre le sens).   

De tels concepts font référence à la distinction entre deux concepts :  

  - le cas de test abstrait (typologie),
  - le cas de test concret (donnée)

> Le développeur/testeur agit avant tout sur l'algorithme.


## La valeur métier

Le métier lui, préfère peut-être l'exemple concret, et encore, cela dépend du niveau de l'interlocuteur et de son mode de pensée et de modélisation.  

Cette portée métier du BDD soulève de nombreux doutes.   
Le rapport de test complet lisible comme une spécification exécutée est-il réellement lu à chaque itération ?

Je rappelle que dans une approche basée régression, telle que adaptée à l'Agile, seule compte l'interception de la régression.  

  - En tant qu'automaticien de test je ne lis pas les résultats de mes 500 tests OK.  
  - En tant qu'automaticien de test, je lis les résultats de mes 2 tests NOK.  

Le bénéfice de **la spécification exécutable** (orientée ATDD) ne se trouve pas exploité dans la lecture complète de chaque rapport de test.  
Au mieux, l'inventaire des tests au format BDD permet un niveau de lecture assez détaillé.   

Faire du BDD sans en exploiter toute la valeur peut prêter à réfléchir.   

>  Le BDD est-il exploité au maximum ?


### L'extension DDD

Faire du BDD, historiquement encourage a être en contexte DDD (Domain Driven Development).   
Quel pourcentage des organisations exécutant des tests BDD ont des développements DDD ?  

Le DDD est dans la même veine de guidage des développements et des développeurs que le BDD.   
Nommer classes, méthodes, fonctions, variables d'un point de vue métier permet de **mieux savoir ce que l'on fait, quel traitement métier on réalise, quelle création de valeur on réalise**.

>  Le BDD implique-t-il d'aller au bout de la démarche ?