# Outils d'analyse de performance

S'il est un outil de test particulièrement délicat à appréhender, c'est celui là.  

Pour la forme et le fun, je vais quand même l'utiliser sur Marss.

## Les éléments parasites

Déjà,  
plusieurs éléments sont à prendre en compte qui peuvent impacter (voir fausser) les résultats.  
Il convient donc de mesurer chacun de ces élements pris séparément, puis de les retrancher un par un de la mesure.  

Prenons un exemple :  
une interface web, servie par des apis.  

Les points à prendre en compte, uniquement sur le SUT (System Under Test ou système sous test) sont les suivant :

- temps de connection à l'url initiale,
- temps de redirection vers un backend (dans le cas d'un reverse proxy),
- temps de réponse du backend,
- temps de réponse des apis sollicitées,
- temps d'appel et réception des données par l'api au système de stockage des données.

Les points à prendre en compte sur le réseau :

- bande passante allouée à chaque flux,
- longueur du chemin réseau parcouru.

Les points à prendre en compte sur l'outil de test :

- capacités réelles de l'outil et état de son parémétrage,
- capacité réseau disponible, tel que débit de la connection internet,
- les éléments parasites de l'outil : phases de montée en charge et de descente en charge propres à l'outil

## Les points mesurés

Ensuite,  
il faut savoir précisément quel indicateur est retenu.  
Je ne parle même pas de la métrique, mais du moment où on prend la mesure.  

C'est particulièrement vrai pour un test de performance IHM :  

- premier hit de la page, temps initial,
- chargement complet du DOM, de la structure HTML de la page,
- moment où la page est utilisable (le lazy loading se poursuivra durant la navigation),
- dernier hit de la page, chargement complet, dernier script ou dernière image chargée.

## La compréhension des mesures

Enfin, il faut parvenir à comprendre les mesures :

- si max
- et min
- et average sont faciles à comprendre,
- si on rentre dans l'analyse des medianes,
- qu'on poursuit par les percentiles les plus représentatifs comme choisir les 80% de pareto
- et qu'ensuite on termine par des unités de mesure qui ne sont même pas calairement définies et qu'il faut aller retrouver profondément dans la doc de l'outil...

## Le choix du scenario

Et j'allais peut-être oublier le plus important,  
ce qu'on veut mesurer au sens simuler.  
Il s'agit alors du type de test de performance à effectuer, et ces tests revêtent parfois des variantes de nommage. 

En excluant ces conventions de nommage lorsque possible et avec des mots courants, voici quelques exemples :

- un test nominal qui sert de base ou de référence, ce que l'on estime être un trafic normal, ou autre chose si on n'en a aucune idée,
- un test d'usage plus poussé, peut-être ce qu'on aimerait bien dans un premier temps, dans un avenir moyen, avec une prévision réaliste d'augmentation du trafic,
- un test de pic, comme un événement craint et redouté : l'effet d'un buzz marketing soudain, un effet de saisonnalité attendu,
- un test d'observation progressive des limites du système :   
   - jusqu'à le faire tomber, 
   - ou juste assez pour qu'ensuite le système puisse se rétablir de lui même.

Et je vois qu'il est difficile de se passer de la terminologie : charge, stress.  
Mais même en employant ces termes, de la finesse ou précision est demandée, telle qu'oin peut la voir dans le dernier exemple.

Exemple de variantes : 

- Le test de charge est soudain, 
- ou la montée en charge est progressive.

La détermination précise du contexte est plus que jamais importante en test de performance

## La méthode heuristique

Et puis, bien-sûr,  
la démarche mise en oeuvre par l'humain est-elle appropriée.

Ces tests de performances demandent beaucoup de mises au point, d'ajustements, d'observations, d'essais erreurs.  
Difficile d'avoir bon de suite, d'être content du type de mesure et du résultat.

## La méthode comparative

Et là, le coup de massue : rien de ce que j'ai dit plus haut n'importe.  
C'est ce qu'il est possible de se dire pour se rassurer.

De toute façon, ce qui importe c'est de se construire une base de référence.  

- Dans une approche de test basée régression, ce qui importe c'est l'observation des différences.
- Dans une étude comparative, un benchmark, ce qui importe c'est de se comparer à d'autres solutions. On peut se poser des questions du type "pour obtenir le même résultat métier, la solution sur mesure est-elle plus rapide que la solution sur étagère ?

Ne pas être sûr et certain de la pertinence d'un test ou de la fiabilité d'une mesure importe moins que l'effet de comparaison.  
 > La "vérité "importe moins que la variance,  

 à ceci près qu'il devient difficile de pondérer les impacts, d'ajuster tel curseur de valeur à telle variation de résultat.

## L'attendu du test

Mais on entre alors dans une autre question : à quoi ça sert ?

- on fait du capacitaire pour prédire et absorber l'avenir,
- on fait de l'analyse poussée et reproduction de trafic pour analyser un incident ?

Pour Marss, surtout avec un hébergement Github sur lequel il ne faudrait pas atteindre les limites : au risque de se faire bannir ou d'avoir consommé tout le trafic mensuellement alloué, vous avez compris que je ne pousserai pas l'exercice trop loin.
