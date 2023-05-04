Le visiteur doit pouvoir avoir accès à une liste complète des chevaux. Cette liste sera affichée sous forme de petites fiches d'informations succincte concernant chaque cheval comme son nom, son statuts et son propriétaire.

# Critères d'acceptation
* La liste se réfère à la base de données pour récupérer les informations des chevaux.

* cliquer sur une fiche d'information d'un cheval redirige vers la page d'information du cheval.

## Validations fonctionnelles spécifiques à la US
Lorsque le visiteur arrive sur la page, une liste ordonnée et complète de tous les chevaux est affichée.

Si le visiteur clique sur une des fiches de la liste, il est redirigé vers la page d'information du cheval correspondant.

la liste doit être à jour en fonction des informations conservées dans la base de données.

# Apparence / Layout
## Emplacement
Le visiteur aura accès à cette page après avoir cliqué sur le bouton "Chevaux" de la barre de navigation.

### Maquettes

<img src="https://user-images.githubusercontent.com/93404848/234643504-2c72a8b4-1347-4b0c-894f-11beee628655.png" alt= “Listes_des_chevaux” width="800px" >

# Dépendances techniques
## Prérequis
* La barre de navigation doit amener à cette page.

* La base de données doit contenir les informations concernant les chevaux.

## Utilisation de l'API

Une requete GET:

/api/horse/getHorses Permet de récupérer une liste de chevaux avec leur nom, status, photo et genre.

## Impact sur la DB
Utilise la DB en lecture GET uniquement pour avoir la liste des chevaux.

# Découpage en tâches
* mettre en place la liste de chevaux dans la DB.

* créer une page adéquate et une route vers cette page.

* modifier la navBar pour utiliser le chemin créé et pointer vers notre page.

*créer une liste ordonnée qui se mettra à jour en fonction des information de la base de donnée.

Estimation du temps de réalisation: 10h