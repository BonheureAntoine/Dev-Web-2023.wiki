# Description, intérêt et objectif

Le gérant du manège aura accès à une page qui lui sera réserver. Sur cette page il y aura une liste de cavalier avec pour chaque leur id dans la base de données, leur nom, leur prénom et leur montant de crédit de cours. En cliquant sur un des cavaliers le gérant vera une vue plus détaillèe du cavalier et pourra modifier le nombre de crédit de cours du cavalier. Il verra aussi un suivi des modifications faites au crédit (chaque modification faites par le gérant ainsi que les déductions faites a chaque fois que le cavalier participe a un cours. (voir US x)

# Critères d'acceptation
[Les éléments qui doivent être validés pour que la US soit considérée comme "DONE"]

## Validations fonctionnelles spécifiques à la US

L'utilisateur n'as pas accès à la route si il n'est pas connecter à son compte de gérant.

Quand l'utilisateur charge la route il y aura la liste de cavalier.

En cliquant sur l'élement cavalier la vue détaillée s'affiche.

Les modifications faitent au crédit de cours sont bien enregistrer dans la base de donnée. 

## Validations génériques

# Apparence / Layout
## Emplacement

Une fois que le gérant est connecter le lien pour la route "abonnements" s'affiche dans la bar de navigation sur la gauche. Le gérant peut ensuite cliquer dessus et le routeur affichera la page abonnement dans la case contenu.

### Maquettes
[Mock-ups, dessins, schémas permettant de comprendre l'apparence et l'agencement des pages web implémentant la fonctionnalité]

# Dépendances techniques
## Prérequis
Les tables d'abonnements et de cavalier sont misent en place dans la base de donnée.

L'authentication est implémenter.

## Utilisation de l'API

## Impact sur la DB

Lecture des tables cavaliers et abonnements.

Modification de la table abonnement.

# Découpage en tâches
Tâche 1 Création des procédures dans la db

Tâche 2 Création des éléments "cavalier"

Tâche 3 Création "vue détaillé"

Tâche 4 Mise en place bar de recherche

Tâche 5 Implémentation API