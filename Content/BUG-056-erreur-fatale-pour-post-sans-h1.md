# BUG-056 un post sans niveau h1 provoque une erreur fatale non explicite à la génération du site

RESOLU Arrêt de la génération du site sans explication utile pour une absence de titre de niveau 1 en post.

## Historique

- statuts : ferme 2612xx("date oubiée") / ouvert_261109_("erreur editoriale facilement évitable")
- contexte : peut influer sur le scoring ou la vitesse d'interprétation de la page

## Criticité

- impact : bloquant
- fréquence : permanente
- detection : moyenne, pas de message explicit
- contournement : appliquer les bonnes pratiques éditoriales

## Correction

- arbitrage : ne lésiner ni sur la robustesse ni sur le retour d'informations en cas d'erreur
- correctif : 
    - Lors du script géné et qui gêne à son tour (générationb d'extrait),
       - détecter l'absence de H1 et la signaler en console (et fichier d'audit et rapport d'erreur si existe)
       - l'absence de H2 est signalée sans être bloquante : le H1 doit-il être aussi non bloquant ? NON
- test : un fichier sans titre de niveau (h1 en html et # en markdown)

## Analyse

- cause racine : confiance ... en la qualité du rédacteur de post (cas d'erreur non prévu)
- preuve :
    ```
    Traceback (most recent call last):
      File "/home/user/Documents/marss/Code/__main__.py", line 114, in <module>
        main()
      File "/home/user/Documents/marss/Code/__main__.py", line 83, in main
        menuCat = marss.afficherPostsDeCategorie(menuListe[element], referentiel)  # EVOL
                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
      File "/home/user/Documents/marss/Code/marss.py", line 377, in afficherPostsDeCategorie
        mdExtract = extraitDeMarkdown(mdText)
                    ^^^^^^^^^^^^^^^^^^^^^^^^^
      File "/home/user/Documents/marss/Code/marss.py", line 290, in extraitDeMarkdown
        debut = int(start[0])
                    ~~~~~^^^
    IndexError: list index out of range
    ```