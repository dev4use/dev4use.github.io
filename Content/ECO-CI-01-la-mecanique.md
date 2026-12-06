# Le CI comme outil incontournable

Bien sûr qu'on pourrait se passer de CI, utiliser les hooks git, les crons... mais à grande échelle aussi ?

## Précautions d'usage

Question CI,
Je ne peux parler que de ce que je connais un peu ou pas mal, cela dépend, pour l'avoir pratiqué en contexte professionnel :

- Gitlab CI, (et essentiellement cet outil, parce que ma mémoire est fraîche sur le sujet),
- Github Action,
- Azure Devops,
- Jenkins.

Cela pour vous donner le contexte et expliquer en quoi ma vision peut être orientée, teintée d'un vécu particulier.

**Je  n'aborde ici que le côté CI, le second point de la dénomination de ces outils**. Ces outils proposent tous (à l'exception de Jenkins) un vaste écosystème : au moins la gestion de dépôt de code source.

![mécanique ci](../Media/Les_Temps_modernes.jpg "l'Homme dans la mécanique")

## La mécanique à l'oeuvre

Ce qui retient tout particulièrement mon attention, c'est la logique à l'oeuvre. Pour avoir du transposer mes pratiques au travers de divers outils et pour répondre parfois à des problématiques différentes, des patterns sont apparus.   

Et je ne doute pas que les outils évoluent encore dans leur manière de traiter ces patterns relevant de problématiques à résoudre.  
[Jenkins le mal aimé](FOOTER-a-venir.md) est un parfait exemple d'outil qui a suivi des évolutions tant dans son fonctionnement que dans sa perception par ses utilisateurs. 
Mais il s'agit d'un autre article.

Voici donc la liste non exhaustive des éléments utiles à l'accomplissement d'un process de CI (Intégration Continue) ou de CD (Déploiement Continu). J'ajouterais même un sigle inconnu ou peu répandu, le CT (Test Continu).   
Je fais exprès de ne pas entrer dans le détail technique de la solution ni dans l'inventaire des options. Je vise plus la typologie de donnée que le donnée (comme en test MDR).   

### L'événement déclencheur

L'événement le plus évident est le "push".   
Paradoxe :   
cet événement peut pourtant aussi être parfois le plus embêtant.   
Exemple :   
"Je pousse une évolution sur une fonctionalité utilisée par d'autres éléments. Je ne veux pas qu'au moment de sauvegarder mes modifications, cela déclenche une réaction en chaine : de test ou de build. Je peux alors utiliser un garde fou.

### Les gardes fous

Le garde fou le plus évident est : ne pas citer le déclencheur, ou changer le "always" en "never".   
Pour être plus fin, comme en programmation, il faut recourir à des conditions avec des opérateurs de comparaison pouvant se baser sur N types de variables.  

Il est possible d'aller assez loin dans la finesse de ces conditions. Il est permis d'utiliser des patterns de type regex pour matcher certains sous types d'événéments.   
Exemple :
Dans les commit, je veux ceux dont le message ou la branche comporte cette regex...

### Le degré de finesse le plus élevé possible

Et pour finir cette première partie sur le CI, il est possible ou parfois pas, de mixer les deux :

- un événement très fin comme le "change" dans un répertoire,
- et seulement pour un pattern de fichier.

Débouché métier que je peux vous citer :

1. Un répertoire contient **les swaggers de l'api (documentation ou spécification ? cela dépend MDR)**.
1. Un nouveau swagger apparaît (car normalement seules sont pushées les versions abouties et donc un fichier existant ne peut connaître de changement ?[^3])
1. Le swagger est reconnu par  son pattern (en admettant qu'il y ait d'autres types d'élements dans ce même répertoire[^1]).
1. Un script déclenche la création d'un fichier d'analyse des changements entre les deux derniers documents.
1. Le fichier qui liste les changements (mise en pratique technique d'une stratégie de change request[^2]) lance un push.
1. On revient au point de départ dans une boucle sans fin puisqu'il y a à nouveau un nouveau fichier dans le dossier scruté ? Heureusement la petite note 1) nous sauve.

[^1]: parce que, au choix :   
- on détecte finement la règle de nommage de fichier et "un diff" de fichier est nommé différemment que chacun des fichiers comparés, donc la boucle infinie ne sera pas lancée;  
- on n'a pas affaire au même type de push, le pattern encore une fois est différent, mais au niveau du message de commit
[^2]: n'en déplaise à certains, le décisionnel devrait se répercuter en opérationel et **la stratégie devrait être mise en oeuvre par la technique et ce à tous les niveaux de la chaîne de fabrication**.
[^3]: Avec l'apparition des points d'interrogation, **vous aurez remarqué le principe d'incertitude qui règne dans nos métiers**. Tant que la mise en oeuvre n'aura pas été effective ni récurrente, impossible de savoir avec certitude comment va se comporter l'acteur de la situation pour peu qu'il ait une marge de liberté.
