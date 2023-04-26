# Description, intérêt et objectif
Créer une page avec un calendrier sur une semaine avec les heures indiqué sur la gauche du calendrier. Les différents événements et les cours données seront affichés sur ce calendrier. Les détails de ces événements pourront être consulter par un déploiement d'un fiche (exemple sur la maquettes).
L'intérêt de ce calendrier apportera au client une visibilité plus grande de ses événements et des cours pour les personnes qui visitent le site internet. Cette page est la deuxième page principale du site.

# Critères d'acceptation
* Un calendrier sur une semaine
* Changer de semaine
* Afficher les événements
* Afficher les détails des événements

## Validations fonctionnelles spécifiques à la US
* Lors du clique pour changer de semaine. La page changera à la semaine précédente ou prochaine. 
* Lors du clique sur une icone calendrier . La page affichera un petit calendrier par mois pour changer de mois.


## Validations génériques
Critères de validations génériques| Validation
--|--
La US est couverte par plusieurs tests unitaires, et tous les tests passent|
Le taux de couverture de test de la US est de min| XX %
Le client a testé lui-même la US et l'a validée|
Au moins un autre développeur a fait une "review de code"|
Le code de la US est déployé sur la branche production|
La documentation de la US est réalisée|

# Apparence / Layout
## Emplacement
La page sera accessible par un bouton dans la colonne de gauche nommé "CALENDRIER". La calendrier sera amener à la semaine du jour d'aujoud'hui.

### Maquettes
![Calendrier](https://user-images.githubusercontent.com/114523210/225557225-f630e325-325a-40a4-9e11-b362b8f48d23.png)

# Dépendances techniques
## Prérequis
* Le noyau du sites ( ce qu'il y a autour du calendrier)
* Implémentation de la base de données avec les tables

## Utilisation de l'API
Get:
* La listes des événements (Le nom, la date et les heures de début et de fin de l'événement)
 
## Librairies
* react-big-calendar : 1.6.9
* react-calendar : 4.2.1

## Impact sur la DB
La base de données va être sollicité en lecture seulement. Ce seront des requêtes "Get" qui seront demandées. 

# Découpage en tâches
1. Faire le liens de la page quand on clique sur le bouton calendrier dans la barre de navigation verticale a gauche de l'écran.
2. Faire apparaitre la semaine actuelle
3. Faire la navigation entre les différentes semaines
4. Faire la navigation entre les différents mois et années
5. Faire apparaitre les événements sur le calendriers

Estimation du temps de réalisation : 10h - 15h

# Bibliographie
- https://github.com/jquense/react-big-calendar
- https://www.npmjs.com/package/react-big-calendar
- https://jquense.github.io/react-big-calendar/examples/?path=/story/about-big-calendar--page