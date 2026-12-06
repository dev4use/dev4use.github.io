# Titre 02

Episode 2 du CI : une modélisation censée être axée autour de la réutilisation.

## En tete

### Les variables

Certaines variables peuvent être bien utiles :  

- sauvegarder les authentifications : authentification entre jobs pour éviter les credentials git, credentials docker pour gérer les images docker;
- proposer des listes restreintes : tags de runners ensuite alloués selon les ressources;
- sauver des fichiers entiers : clés ssh, configurations secrètes car d'environnment de production.

Mais la mécanique peut être dangereuse lorsque de petis détails frôlent l'incident. La mécanique d'héritage peut parfois être surprenante : entre organisation, projet, pipeline, job, jobs de composants ou de templates... Ansi, pour l'avoir déjà vécu, une variable de niveau bas, telle qu'un input de pipeline component transformée en variable de job peut se voir écraser sans avertissement par une variable pourtant de très haut niveau liée à l'organisation.

De la nécessité d'avoir des réflexes de débug, comme afficher toutes les variables existantes pour détecter des conflits éventuels.
Du coup j'en oubliais la variété de variable suivante :

- les variables systèmes : celles que le CI utilise et veut bien nous transmettre.

Et là encore des quiproquos subsistent. Toutes ces variables propres à l'outil CI ne sont pas disponibles dans tous les éléments. Il faut attentivement se référer à la documentation si on veut pouvoir utiliser ces variables à bon escient.  

Et certains types de variables ne sont pas portées telles quelles dans les nouveautés : le type fichier demeure cantonné à la variable et n'est pas porté en input.

### La réutilisation d'éléments

Puisqu'on parle de nouveautés, **quid du template déprécié au profit du composant ?** Le template continue d'être massivement utilisé (du moins d'après mes observations).    

Template et composant sont des éléments réutilisables, et selon leur niveau de refactoring et d'optimisation, ils peuvent s'accorder à plusieurs contextes et être partagés entre plusieurs projets. La limite observée est leur niveau de complexité. Si la complexité est trop poussée, elle se fait au détriment de la maintenance et de l'adoption du modèle. Pour fuir de telles usines à gaz chaque équipe réalise une solution sur mesure dans son coin.

Un autre exemple d'élément qui peut aussi faire l'objet d'un usage trop poussé à mon goût c'est la fonction ou le code réutilisable.   
Exemple :
Une véritable fonction ou une portion de code citée et appelable comme une ancre, par exemple avec un point [.] Et si le niveau et la profondeur d'héritage sont trop importants : la compréhension d'emblée est difficile, difficile de remonter à la source et d'embrasser une vue d'ensemble.  
Encore un choix stratégique d'implémentation d'outil : à privilégier une maintenance en cascade, la mécanique peut entrainer un incident en chaine faute de maîtrise des tenants et aboutissants et des impacts liés à une utilisation multiple.

J'en veux pour preuve **la profondeur possible** permise dans certains outils :

- le niveau de profondeur et nombre d'héritage **dans un outil de test mot clé tel que RobotFramework**,
- le niveau d'héritage de templates ou de variables **dans un outil d'orchestration de déploiement tel qu'Ansible**.

## La réutilisation d'artefact

artefact transmis au job suivant

variables embarquées en reminder.env

compréhension native d'arteact : fichier xunit
rapport markdown (pas gitlab, mais azure)
