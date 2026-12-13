
# Double alerte : code et test

Un cas concret d'exploitation de la couverture de code et des tests vient de se produire.  
Une double alerte est déclenchée : 

- la [couverture de code](#analyse-de-code) signale un manque,
- le [test de régression](#analyse-de-test) signale une cassure.

## Analyse de code

Je savais que j'avais laissé un point de côté : réalisé un fix (dévelopement) non couvert par les tests.  
La **couverture de code par les tests** me donne la confirmation visuelle de ce rapport d'équilibre, ce qui peut aider.  
J'ai tout de suite les lignes de code "incriminées" non couvertes par les tests.    

![code source sans test automatiqute](../Media/couvertureCodeParTest.png "code source sans test automatique")  

J'avais effectivement comme action d'ajouter la gestion des erreurs en test. Interception du retour d'erreur en console.

## Analyse de test

Sur ce même code, j'ai une erreur en test.  
Le dernier paramètre ou argument de fonction ou de méthode (débat terminologique de puriste) est nouveau et donc manquant en ancien test.  

![fonction cassée](../Media/ErreurTestFonctionCassee.png "fixture KO")  


C'est aussi **l'intérêt orienté TDD (Test Driven Development) des tests de régression** : lors de changement de l'existant, s'assurer que :

- certains tests ciblés cassent selon leur degré de finesse 
- ou/et que d'autres tests au contraire restent suffisamment robustes et insensibles à ce détail qu'ils n'ont pas pour objectif de tester.

Là, j'ai trois tests qui utilisent (et non pas testent) cette fonction, appelée en fixture.

## Analyse consolidée

Ce qui est bizarre, c'est que j'avais donc (copie d'écran à l'appui) un test qui vérifie explicitement l'absence de H2 : on le voit en titre.   
Pourtant, la couverture de code dit que le cas du H2 manquant est non couvert.   

Hypothèse :  
Le fait que le test soit en erreur et non en échec a annulé la couverture ?  
L'exécution de test et donc du code par le test est considérée comme incomplète ?  

Une telle mécanique serait dangereuse.   
A proprement parler, **un test peut être avorté cas de failure** aussi, la suite de l'exécution et des failures suivantes n'a pas lieu. En test, cela entraîne un **phénomène de masquage des défauts**.  

C'est fréquent dans le cadre des "développements courants", surtout en framework où on sort de l'algorithme à la première erreur au lieu de juste catcher et continuer à intercepter les autres erreurs éventuelles.   
C'est particulièrement préjudiciable pour des erreurs sytaxiques de type REST. Dans un tel cadre il est possible de vérifier en préambule la qualité de l'entrant avant de lancer d'autres traitemnts, qui eux peuvent être dépendants entre eux et introduire de la pollution des données.
