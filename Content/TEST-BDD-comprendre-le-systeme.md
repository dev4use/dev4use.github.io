# 3/5 : La vue métier ou système

Le système n'est pas le métier,  
la carte n'est pas le territoire,  
l'outil n'est pas le processus.

## Le système

Un malentendu est souvent à l'oeuvre avec la notion de comportement dans le BDD.   
Il s'agit du **comportement du système** (texto dans les sources). Il ne s'agit pas directement de comprendre le comportement métier de l'usager.  

Il faut que le développeur sache comment le système doit réagir, quels enchaînments d'action coder.  
Il ne s'agit rien de plus que de **coder le bon algorithme**, le programme qui répond comme attendu au stimulus.  

On en en revient à des notions agile très partagées.

- Non seulement le développeur doit coder un logiciel robuste et fiable concernant ce qu'il a compris : "**do the things right**",
- mais en plus il doit d'assurer d'avoir bien compris, au moins les enchainements d'action attendu, soit un début de : "**do the rights things**".

> Le développeur devient garant du système


## Les états transitions

Le BDD est de fait, tel qu'on peut le comprendre, très axé états transitions.   

1. Etat initial
1. Evenement
1. Etat final

"Mettre le BDD à toutes les sauces", **appliquer le BDD à tout contexte, n'est pas forcément la meilleure des idées**.  
C'est un peu ce que je tente de démontrer par l'absurde dans <a href="https://github.com/dev4use/marss" class="trademark">Marss</a>.   
Pour profiter pleinement du BDD, disposer d'un système sujet à changement d'état apporte sûrement le meilleur retour sur investissement. 
Mes expériences passées me portent à des exemples tels que :

- l'e-commerce, avec l'état des paniers et commandes
- la logistique, avec l'état des colis, stocks et expéditions 

> Le développeur devient modélisateur

## Le langage

Les trois étapes auxquelles je me réfère plus tôt sont celle du pseudo langage Gherkin.    

1. Given : Etant donné que : le système est dans tel contexte
1. When : Lorsque : tel événement survient
1. Then : Alors : le système réagit et change d'état

Lorsque le fondateur de la méthode de développement s'est vu dire qu'un tel pattern pourrait également s'appliquer à la spécification, le pattern est devenu un langage de spécification.

Le langage Gherkin peut être utilisé en artefact agile pour définir les critères d'acceptation.   
Ma remarque tient en deux réserves :   

- le langage est assez verbeux et pas forcément naturel,
- le critère d'acceptation a vocation à donner des idées (non exhaustives) de test et non **pas à forcément dicter déjà des tests**.

> Le développeur devient spécificateur
