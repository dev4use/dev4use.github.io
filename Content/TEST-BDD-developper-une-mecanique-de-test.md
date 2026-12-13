# 4/5 : Entre le test et la spécification ?

Finalement, le praticien a tendance à s'y perdre... dans le BDD, confronté qu'il est à toutes ces théories et ces pratiques parfois en contradictions entre elles.  
L'acteur du processus de test a besoin de repère.

## Les 3 A

Ces mêmes trois étapes, ou ce même langage Gherkin, compris dans un contexte de test, peut perdre de toute sa superbe.   
Il s'agit du pattern des 3 A de tout test a priori automatique (test suffisament robuste pour être isolé de manière "unitaire").   

 - A(rrange) : aussi bien **Setup** que **Teardown** tant on peut préparer le système ou s'assurer de nettoyer le système par sécurité des fois que...
 - A(ct) : pour **Exercise** ou exécuter la fonction (en test unitaire) ou l'événement à tester (en test BDD)
 - A(ssert) : pour **Verify** ou tester au sens de comparer attendu et obtenu.

**Le BDD vu en tant que pattern des 3 A devient un simple pattern de test unitaire**, mais qui bien-sûr ne s'applique pas qu'au seul niveau unitaire.   

> Le développeur devient testeur unitaire.


## L'automatisation

L'intention initiale aussi bien que le contexte initial était **un cadre de développement avec du test outillé**.   
Dans un tel contexte,  

 - Dire que le BDD est une technique de test automatique ne relève pas du non sens.   
 - Contester l'appartenance du BDD à du test relèverait là du non sens, puisque le processus de test comprend des activités de spécification.  

De toute façon, s'exprimer en utilisant un modèle semi formel[^1], et en ayant recours à un pseudo algorithme ne s'apparente-t-il pas à une activité de codage et donc d'automatisation ?

> Le spécificateur BDD automatise ses propos


## La spécification

Comme énoncé au tout début, [le contexte historique amenait à un refus du terme "test"](./TEST-BDD-a-qui-la-tache.md#le-dev).   **Pour manifester l'évolution de la pratique, il fallait entamer une révolution lexicale**, et jeter bas la vocable du test.  

C'est chose faite aussi bien avec "comportement" que "spécification", deux termes de l'époque.  
Je fais référence au titre devenu formule : la spécification par l'exemple.

> Le développeur ne fait surtout pas de test.

[^1]: pas sûr de la chose, je n'ai pas le temps de consulter la taxonomie des langages de spécification.
