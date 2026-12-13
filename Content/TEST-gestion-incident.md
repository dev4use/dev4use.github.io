# Gestion des incidents en test

La gestion de l'incident peut elle-même donner lieu à incident, susciter l'étonnement.  

Selon notre **degré d'exigence et vision idéalisée du monde du test**, des pratiques peuvent nous sembler dévoyées ou délaissées.  
Nous pouvons observer différents manquements dans le processus du gestion d'incident.   
Pour adopter une vision positive, nous regroupons ces manquements par **activités du processsus de gestion d'incident**.  


## Dédoublonner un incident

Manquement observé : créer en double un incident

Je n'ai jamais manipulé d'ouil d'autocomplétion ou de recherche par indexation mots clés permettant d'effecuer un dédoublonnage à la volée.

Cette activité se situe en début de processus.  
Pour ne pas ralentir la prise de note, ni permettre une perte de temps dans la consignation d'un incident déjà référencé, il faudrait que le dédoublonnage soit effectué **au plus tôt et rapide et efficace**. 

## Cerner un incident

Manquement observé : mettre plusieurs incidents dans un seul ticket, ne pas isoler le caractère spécifique d'un incident

Caractériser finement un incident permet de l'isoler, de définir sa spécificité et de juger s'il y a lieu de créer un nouvel objet incident (voir dédoublonner un incident).

Cas pratique :  

BUG-52 et BUG-58 portent sur :

- le même objet : un post,
- la même portion d'IHM : le bandeau de navigation entre incidents et de temps de lecture,
- le même contexte : une rubrique avec un seul post.

Malgré ces similitudes, des divergence essentielles demeurent :

- impact de l'incident : bloquant en BUG-52 uniquement
- fonctionnalité fine ciblée : pagination pour BUG-52, temps de lecture pour BUG-58

Ces deux différences justifient la création d'un nouvel incident distinct.

## Exploiter un incident

Manquement observé : ne pas suffisamment ou pas du tout exploiter l'incident.  

Pour rappel, l'incident est le pilier du test et l'élément de preuve principale.  
Un incident accepté est une preuve inconstestable de :

1. la présence d'un défaut dans le livrable,
1. un dysfonctionnment dans le processus de développement logiciel au sens large,
1. la capacité du test à détecter des défauts.

Cette activité se situe en fin de processus.  
Parce que l'incident est résolu, **grande est la tentation de l'oublier et de passer à autre chose**.
