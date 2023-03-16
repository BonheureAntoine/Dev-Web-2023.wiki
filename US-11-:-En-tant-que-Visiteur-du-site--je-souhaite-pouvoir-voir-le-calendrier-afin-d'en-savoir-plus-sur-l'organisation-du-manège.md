[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US.

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif
Créer une page avec un calendrier sur une semaine avec les heures indiqué sur la gauche du calendrier. Les différents événements et les cours données seront affichés sur ce calendrier. Les détails de ces événements pourront être consulter par un déploiement d'un fiche (exemple sur la maquettes).
L'intérêt de ce calendrier apportera au client une visibilité plus grande de ses événements et des cours pour les personnes qui visitent le site internet. Cette page est la deuxième page principale du site.

# Critères d'acceptation
* Un calendrier sur une semaine
* Changer de semaine
* Afficher les événements
* Afficher les détails des événements

## Validations fonctionnelles spécifiques à la US
[Par exemple :

Lorsque l'utilisateur non connecté clique sur le bouton "s'enregistrer" sur l'en-tête de n'importe quel page, il est redirigé vers un formulaire de création de compte/profil.

Lorsque l'utilisateur encode les informations de son profil et soumet le formulaire :

Si les informations respectent le format demandé et ne constituent pas un doublon avec la DB : Le profil est créé et l'utilisateur est redirigé vers la page reprenant les informations du profil
Si les informations ne sont pas conformes, un popup d'erreur s'affiche et invite l'utilisateur à corriger les informations en mettant en rouge les informations concernées.
]
* Lors du clique pour changer de semaine. La page changera à la semaine précédente ou prochaine. 
* Lors du clique sur une icone calendrier . La page affichera un petit calendrier par mois pour changer de mois.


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
La page sera accessible par un bouton dans la colonne de gauche nommé "CALENDRIER". La calendrier sera amener à la semaine du jour d'aujoud'hui.

### Maquettes
![Calendrier](https://user-images.githubusercontent.com/114523210/225557225-f630e325-325a-40a4-9e11-b362b8f48d23.png)

# Dépendances techniques
## Prérequis
[Ce qui doit avoir été réalisé préalablement à l'implémentation de cette US]

## Utilisation de l'API
[Liste des endpoints de l'API utilisés]

## Librairies
[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB
[Utilisation de la DB en lecture? En écriture? Sur quelles tables?]

# Découpage en tâches
Tâche 1
Tâche 2 ...
Estimation du temps de réalisation