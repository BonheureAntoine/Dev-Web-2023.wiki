# US xx : En tant que gérant du manège je souhaite voir un suivi des opérations faites sur les crédits d'un cavalier afin de justifier son numéro de crédit

## Description

Il y aura sur la page de gestion des crédits d'un cavalier une zone de texte dans lequel on verra ligne par ligne chaque opération réaliser sur les crédits
du cavalier en question. Chaque ligne comprendra la date de l'opération, l'opération en tant que tel (que ce soit ajouter ou retirer des crédits) et un
potentiel commentaire. Ces opérations comprendront les opérations automatique (opération sur les crédits l'hors de la réservation de cours ou annulation)
La zone de texte aura une taille fixe de base avec une barre élévateur sur le coté. En haut a gauche de la zone de texte il y aura 
un bouton pour mettre la zone en mode pleine écran afin de plus facilement consulter le suivi. A cote de ce bouton ce trouvera un bouton refresh pour mettre
à jour le suivi.

Cette user story dépend de la us 22 dans la mesure ou il n'y aura pas d'opération a suivre sans elle.

## Maquette

![image](https://user-images.githubusercontent.com/116933854/233967084-cbed6521-7d91-4a0b-b883-11818b2345de.png)

## Critères d'acceptation

Un utilisateur gérant ajoute des crédits à un cavalier. Il clique sur le bouton de rafraichissement du suivi. L'opération s'affiche dans le cadre de suivi.

## Étapes

1. Mise en place suivi dans la base de données

2. Mise en place endpoint API

3. Création structure d'affichage

4. Implémentation des fonctions expand et refresh

Création zone d'affichage

## Dépendance technique

### API

Le suivis sera fetch avec l'API /User/logs.

### Impact sur la DB

Au chargement ainsi que l'hors du rafraichissemt de la zone suivi il y aura un appel a une procédure dans la base de données qui fait de la lecture pour
renvoyer le suivi pour un cavalier x.