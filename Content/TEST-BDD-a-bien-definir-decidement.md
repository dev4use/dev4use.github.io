# 1/5 : Test et BDD

Les rapports entre le BDD et le test amènent sur le terrain glissant de la théorie et de la pratique.  
Aussi le BDD signifie dans mon bestiaire mental : à Bien Définir Décidément.   

## Avertissement

Le BDD (Behaviour Driven Development) est du développement piloté par le comportement.

Ce qu'il faut, c'est éviter les polémiques stériles ou les petits jeux dangereux...  
Parmi les jeux dangereux je citerai la seule messe du CFTL à laquelle j'ai assistée.   
Un quizz demandait de positionner le BDD : langage, test, automatisation de test...   
Historiquement le BDD est tout cela à la fois.   
De toute façon, **le BDD sera ce que vous voudrez bien en faire**.
 
## En résumé

Concernant le contexte :

Comme toutes les méthodes de l'époque Agile, le BDD est tourné vers le développeur.  
Le testeur moderne est absent des considérations de l'époque. **A trop penser test, on frise l'anachronisme**.   
Il est sûrement permis de s'approprier aujourd'hui une méthode d'hier, et de la dévoyer en partie. Le tout est de le savoir.   
Pour s'assurer que le développement cadre avec l'attendu, le comportement du système est (d)écrit dans les tests.   
Ce sont des test automatisés réalisés **par et pour** les développeurs, pour mieux cadrer les développements.     
Les patterns semblent si pertinents que l'idée vient d'élargir l'utilisation de ces patterns aux critères d'acceptation agile.   

Concernant les réserves :

En ISTQB, un critère d'acceptation est plus l'idée d'un test qu'un test.   
Le pattern est plus profitable à certains contextes - liés aux effets transitions - que d'autres.   
Le pattern peut être source de dérive en test IHM, lorsque implémenté en une procédure ultra détaillée qui rend illisible le pattern trop de fois répété.   
L'enseignement métier du pattern ne peut être pleinement exploité en approche régression dans un long rapport de test.   
Pour tirer pleinement parti du pattern, autant être également en développement DDD reflétant les termes du métier.   
**L'usage d'exemple concret privilégié par la méthode s'éloigne de la vue cas de test abstrait** explicitant le choix de telle typologie de donnée discriminante. 

> Le recours à la donnée consitue un recours à l'implicite.  

## En détails

Pour suivre le raisonnement tenu, suivez l'enchainement des différentes parties :

1. [Entre le développement et le test](TEST-BDD-a-qui-la-tache.md)
1. [La modélisation du comportement système](TEST-BDD-comprendre-le-systeme.md)
1. [Entre le test et la spécification](TEST-BDD-developper-une-mecanique-de-test.md) 
1. [Les dérives et limites de la méthode]( TEST-BDD-limites-de-la-pratique.md)
