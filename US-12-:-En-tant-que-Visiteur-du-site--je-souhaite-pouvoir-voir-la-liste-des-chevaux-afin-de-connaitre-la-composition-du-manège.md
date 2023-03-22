Le visiteur doit pouvoir avoir accès à une liste complète des chevaux. Cette liste sera affichée sous forme de barres d'informations succincte concernant chaque cheval comme son nom, son statuts, son propriétaire et sa robe.

# Critères d'acceptation
* La liste se réfère à la base de données pour récupérer les informations des chevaux.

* cliquer sur une barre d'information d'un cheval redirige vers la page d'information du cheval.

## Validations fonctionnelles spécifiques à la US
Lorsque le visiteur arrive sur la page, une liste ordonnée et complète de tous les chevaux est affichée.

Si le visiteur clique sur une des ligne de la liste, il est redirigé vers la page d'information du cheval correspondant.

la liste doit être à jour en fonction des informations conservées dans la base de données.

## Validations génériques
[Les critères choisis par votre équipe et applicables à toutes vos US.

Par ex :

La US est couverte par plusieurs tests unitaires, et tous les tests passent
Le taux de couverture de test de la US est de min XX %
Le client a testé lui-même la US et l'a validée
Au moins un autre développeur a fait une "review de code"
Le code de la US est déployé sur la branche production
La documentation de la US est réalisée
... ]
# Apparence / Layout
## Emplacement
Le visiteur aura accès à cette page après avoir cliqué sur le bouton "Chevaux" de la barre de navigation.

### Maquettes

<img src="https://user-images.githubusercontent.com/93404848/227055198-ab1dea65-2177-459b-bb02-64f0e61c051f.png" alt= “Listes_des_chevaux” width="800px" >

# Dépendances techniques
## Prérequis
* La barre de navigation doit amener à cette page.

* La base de données doit contenir les informations concernant les chevaux.

## Utilisation de l'API
[Liste des endpoints de l'API utilisés]

## Librairies
[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB
Utilise la DB en lecture GET uniquement pour avoir la liste des chevaux.

# Découpage en tâches
* mettre en place la liste de chevaux dans la DB.

* créer une page adéquate et une route vers cette page.

* modifier la navBar pour utiliser le chemin créé et pointer vers notre page.

*créer une liste ordonnée qui se mettra à jour en fonction des information de la base de donnée.

Estimation du temps de réalisation: 10h