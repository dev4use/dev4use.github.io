# Pytest en mode BDD

Il faut le vouloir et le pouvoir pour implémenter le BDD :

- vouloir implémenter le BDD, c'est une contrainte réelle, un morcellement du code,
- pouvoir implémenter le BDD, si on est aidé par l'IDE, c'est mieux.

## Cas pratique

Pour vérifier la pénibilité de la tâche dûe au morcellement des objets, il suffit de s'appuyer sur un cas pratique déjà cité dans ce post sur [l'exploitation des rapports de test et de couverture de code](./CODE-du-code-vers-le-test.md).  
Nous allons procéder ensemble au traitement d'un incident de test.   
Voici la cinématique d'analyse et de résolution d'incident avec un code de test en BDD.

1. Sur un scénario donné, un step échoue.  
     - Nous avons le détail du step, qui permet de **lier le label du step au nom de la méthode**.  
     Première correspondance : "je génère l'extrait du post" correspond à "generer_extrait".  
     D'autres labels pourraient être mis en synonyme, soit plusieurs libellés qui pointent vers une seule et même méthode.
    - Autres informations utiles, le problème porte sur la mécanique de "fixture", le passage de donnée effectué du step 1 vers le step 2 s'appuie sur une méthode qui a changé.   
      La méthode a un second "argument" **déjà codé en déclaration de code applicatif, mais pas encore en code de test**.   
      L'incident déclaré en step 2 trouve en partie sa résolution en step 1
1. "generer_extrait" se trouve en steps : Steps/generation.py   
    Ce step 2 insère un seul argument et non deux, et cet argument est récupéré de plus haut, en step 1.   
    On peut anticiper et ajouter ce second argument, non encore créé.   
    **FIX du step 2**
1. Pour savoir d'où vient la donnée transmise par fixture du step 1 au step 2, il faut regarder le dénomination du step 1 : "mon post a un contenu sans H2".   
    Cette dénomination n'est pas si simple à retrouver. Le terme complet est absent. Il s'agit d'un test paramétré.
1.   Remonter à la feature - Features/generation.feature - permet de trouver l'information suivante :
    - Le step du test parémlétré est "Given mon post a <type de post>"
1. Retourner aux steps - Step/generation.py" permet de trouver la méthode
    - "mon post a {type_de_post}" est trouvé dans la méthode "contenu_pour_extrait".  
    Il suffit d'ajouter à cette méthode du step 1 l'élément qui servira d'argument à la méthode du step 2 : à savoir une valeur de fichier.  
    **FIX du step 1**

Résultat :  

- le test passe à nouveau
- la couverture de test s'améliore : 

    - il me manquait 1 cas que le code traite désormais : pas de H1, j'avais juste H1 sans paragraphe ou sans H2.  
    **FIX de couverture** : ajouter un nouveau test en feature et en steps avec "un contenu sans h1".
    - Je vois aussi un élément que la couverture ne voit pas, et toujours pas après réexécution, vu que je reviens à 100 % de couverture.   
     Je vois mon test (mais avec mes yeux de testeur) :

        - le test vérifie que l'extrait n'est pas généré en cas d'erreur,  
        - **le test ne vérifie pas que la console renvoit une notification, et la bonne**.

Retour au code :
```
    if len(start) == 0:
        print(f"--- pas de H1 dans le post {fichier}")  # VERIFICATION non faite
        res = ""  # VERIFICATION faite, pas d'extrait retourné

```

Cette dernière remarque est normale.
Comme dit en post sur [la couverture de code par les tests](./TEST-couverture-de-code.md), 

- une couverture de code vérifie que le test exécute le code, 
- **une couverture de test ne vérifie pas que le test exécute des tests**,   
même sans assertion, ou **juste avec 'pass', tout passe à 100%**;

    >   une couverture de code par les tests ne vérifie :  
         - ni que les tests exécutent des vérifications,   
         - ni que les vérifications sont pertinentes,   
         - et encore moins que toutes les vérifications pertinentes sont effectuées.  

