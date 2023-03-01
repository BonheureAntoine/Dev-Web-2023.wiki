# Description, intérêt et objectif
Lorsque l'utilisateur sélectionne un cheval dans la liste de chevaux (voir autre user story), il se retrouveras sur une page lui affichant les différentes caractéristiques de celui ci:
* Photo du cheval
* Nom
* Sexe
* Date de naissance
* Race
* Eleveur(s)
* Robe
* Hauteur (cm)
* Echelle de prix
* Statuts (élevage, compétition, manège, etc.)
* Besoins médicaux

Grace à ces caractéristique le propriétaire peut avoir une bonne idée du profil du cheval.

L'objectif est de permettre au propriétaire d'avoir un suivi de des éleveurs et caractéristiques d'un cheval au cours du temps.

# Critères d'acceptation
* Une page se charge lors du click sur l'un des chevaux.
* La page affiche chacune des caractéristique du cheval sélectionné.



## Validations fonctionnelles spécifiques à la US
* La page s'affiche et indique "inconnu" lorsqu'une information pour ce cheval n'existe pas dans la base de données

## Validations génériques
**_Encore à voir_**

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
Lorsque le propriétaire est se connecte, il se retrouveras dans son tableau de bord. 

Dans celui-ci il pourras cliquer sur "Chevaux" et il verras alors une liste de tout les chevaux. 

Lorsqu'il clique sur l'un d'entre eux, il se retrouveras sur cette page de caractéristiques

### Maquettes
![Maquette Basique (paint)](https://user-images.githubusercontent.com/93406828/222238254-93ee13ec-2108-43d5-84a5-39a789bb0a98.png)

[Mock-ups, dessins, schémas permettant de comprendre l'apparence et l'agencement des pages web implémentant la fonctionnalité]


# Dépendances techniques
## Prérequis
* Liste de chevaux
* Base de données

## Utilisation de l'API
[Liste des endpoints de l'API utilisés]

## Librairies
[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB
Impact sur la Database en lecture

# Découpage en tâches
Tâche 1: Créer une requête à la base de données 

Tâche 2: gérer l'affichage des informations reçue lors de la requête

Estimation du temps de réalisation