# Description, intérêt et objectif
Créer une page avec un calendrier sur une semaine avec les heures indiqué sur la gauche du calendrier. Les différents événements et les cours données seront affichés sur ce calendrier. Dans une autres US, les détails de ces événements pourront être consulter par un déploiement d'un fiche (exemple sur la maquettes).
L'intérêt de ce calendrier apportera au client une visibilité plus grande de ses événements et des cours pour les personnes qui visitent le site internet. Cette page est la deuxième page principale du site.

# Critères d'acceptation
* Un calendrier sur une semaine
* Changer de semaine, mois, jour, revenir à l'affichage du jour
* Afficher les événements avec des informations basiques

## Validations fonctionnelles spécifiques à la US
* Lors du clique du bouton "Calendrier" dans la bar de navigation, on arrive sur le calendrier qui se présente sur une semaine. Les événements sont chargés lors du clique.
* Il y a différents boutons en haut à droit pour changer la vue (Mois, semaine, jour et agenda). Chaque bouton arrive à un affichage différent du calendrier.
* Il y a différents boutons en haut à gauche du calendrier, pour changer de date. En fonction de la vue, la date change. Exemple de de mois en mois, de semaine en semaine, de jour en jour. Ce qui donne une mobilité au calendrier.



## Validations génériques
Critères de validations génériques| Validation
--|--
La US est couverte par plusieurs tests unitaires, et tous les tests passent| NON
Le taux de couverture de test de la US est de min| 10 %
Le client a testé lui-même la US et l'a validée| 100 % de la US
Au moins un autre développeur a fait une "review de code"| Une vérification par démonstration et vu du code
Le code de la US est déployé sur la branche production| 100%
La documentation de la US est réalisée| OUI

# Apparence / Layout
## Emplacement
La page sera accessible par un bouton dans la colonne de navigation à gauche nommé "CALENDRIER". La calendrier sera amener à la semaine du jour d'aujoud'hui.

### Maquettes
![Calendrier](https://user-images.githubusercontent.com/114523210/225557225-f630e325-325a-40a4-9e11-b362b8f48d23.png)

# Dépendances techniques
## Prérequis
* Le noyau du sites ( ce qu'il y a autour du calendrier)
* La navigation entre les différentes pages
* Implémentation de la base de données avec les tables

## Utilisation de l'API
Get:
* La listes des événements à partir du mois précédents (Date de début, date de fin, le prof, le level, le titre du cours)
 
## Librairies
* react-big-calendar : 1.6.9
* react-calendar : 4.2.1

## Impact sur la DB
La base de données va être sollicité en lecture seulement. Ce seront des requêtes "Get" qui seront demandées.

# Découpage en tâches
1. Faire le liens de la page quand on clique sur le bouton calendrier dans la barre de navigation verticale a gauche de l'écran.
2. Faire apparaitre la semaine actuelle
3. Faire la navigation entre les différentes semaines
4. Faire la navigation entre les différents mois et jours
5. Faire le chemin de la base de données au calendrier
6. Faire apparaitre les événements sur le calendrier


Estimation du temps de réalisation : 10h - 15h

# Bibliographie
- https://github.com/jquense/react-big-calendar
- https://www.npmjs.com/package/react-big-calendar
- https://jquense.github.io/react-big-calendar/examples/?path=/story/about-big-calendar--page

# Liens
[Vérification et validation de la US](https://ephec.sharepoint.com/:x:/r/sites/DEVIII-ProjetWeb2023-Etudiants-G10/_layouts/15/doc2.aspx?action=edit&sourcedoc=%7Bb7f01b2f-16b2-4ac0-92f8-c04539362e69%7D&wdOrigin=TEAMS-ELECTRON.teamsSdk.openFilePreview&wdExp=TEAMS-CONTROL&web=1)