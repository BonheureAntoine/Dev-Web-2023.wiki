# US 2 : En tant que propriétaire, je souhaite modifier les caractéristiques de mes chevaux afin d'en garder un registre à jour.

Le propriétaire souhaite avoir la possibilité de stocker et d'éditer les informations concernant chaque cheval:

- Photo du cheval

- Nom

- Sexe

- Date de naissance

- Race

- Eleveur(s)

- Robe

- Hauteur (cm)

- Echelle de prix (not required)

- Statuts (élevage, compétition, manège, etc.)

- Besoins médicaux (not required)

# Description, intérêt et objectif
Aisément changer/créer une fiche concernant un cheval en particulier qui représentera sa "carte d'identité".

# Critères d'acceptation
- la page se lance et affiche la fiche du cheval sur lequel le propriétaire à cliqué

- la page permet de modifier toutes les informations citées ci-dessus

- les informations sont bien stockées dans une base de donnée

## Validations fonctionnelles spécifiques à la US

**Lorsque le propriétaire clique sur le la fiche du cheval sur la page listant tout les chevaux, il est redirigé vers un formulaire de modification de la fiche du cheval.**

Lorsque le propriétaire encode les informations du cheval et soumet le formulaire :

Si les informations respectent le format demandé et ne constituent pas un doublon avec la DB : La fiche est modifiée et le propriétaire est redirigé vers la fiche finie.
Si les informations ne sont pas conformes, un popup d'erreur s'affiche et invite le propriétaire à corriger les informations en mettant en rouge les informations concernées.




**Lorsque le propriétaire clique sur le le bouton d'ajout d'un nouveau cheval sur la page listant tout les chevaux, il est redirigé vers un formulaire de création de fiche de cheval.**

Lorsque le propriétaire encode les informations du cheval et soumet le formulaire :

Si les informations respectent le format demandé et ne constituent pas un doublon avec la DB : La fiche est créée et le propriétaire est redirigé vers la page listant tout les chevaux.
Si les informations ne sont pas conformes, un popup d'erreur s'affiche et invite le propriétaire à corriger les informations en mettant en rouge les informations concernées.



## Validations génériques

_**ENCORE A VOIR**_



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
Lorsque le propriétaire se trouve sur la page listant tout les chevaux, un bouton se trouve _**[emplacement sur la page]**_ permettant de créer une nouvelle fiche de cheval.



### Maquettes
[Mock-ups, dessins, schémas permettant de comprendre l'apparence et l'agencement des pages web implémentant la fonctionnalité]

# Dépendances techniques
## Prérequis
[Ce qui doit avoir été réalisé préalablement à l'implémentation de cette US]

## Utilisation de l'API
[Liste des endpoints de l'API utilisés]

## Librairies
[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB
Utilisation de la DB en lecture et en écriture sur la/les table(s) [Tables]

# Découpage en tâches
Tâche 1
Tâche 2 ...
Estimation du temps de réalisation