# BUG-054 certaines conventions web ne sont pas respéctées

RESOLU : Un rapport d'audit de Google retourne quelques préconisations à appliquer.

## Historique

- statuts : ferme_261003_() / ouvert_261003_()
- contexte : peut influer sur le scoring ou la vitesse d'interprétation de la page

## Criticité

- impact : mineur
- fréquence : permanente
- detection : moyenne, audit web de la barre développeur du navigateur
- contournement : aucun

## Correction

- arbitrage : corriger ce qui est le plus aisé et avec un retour sur investissement assuré
- correctif : 
    - L'élément <html> n'a pas d'attribut [lang] :  --> <html lang="fr">
    - La page n'a pas d'attribut doctype HTML, ce qui déclenche le mode quirks : --> <!DOCTYPE html>
    - <meta name="description" content="Put your description here.">  --> récupérer le script de présentation d'accroche : REJETE (dans 70 % des cas, balise inutilisée par Google)

## Analyse

- cause racine : intention première de page html fonctionnelle de debug classique pour affichage, pas plus d'orientation convention, optimisation...
