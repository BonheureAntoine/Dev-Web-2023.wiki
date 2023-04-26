## Description

Il y aura sur la page de gestion des crédits d'un cavalier une table dans laquel on verra ligne par ligne chaque opération réaliser sur les crédits du cavalier en question. Chaque ligne comprendra la date de l'opération, l'opération en tant que tel (que ce soit ajouter ou retirer des crédits) et un potentiel commentaire. Ces opérations comprendront les opérations automatique (opération sur les crédits l'hors de la réservation de cours ou annulation). L'hors de ces operations "automatique" le commentaire dans le log expliquera l'operation. Par exemple, "Cours reserver pour le 5/11/2022". La table aura une taille fixe de base avec une barre élévateur sur le coté. En haut a gauche de la zone de texte il y aura un bouton pour mettre la zone en mode pleine écran afin de plus facilement consulter le suivi. A cote de ce bouton ce trouvera un bouton refresh pour mettre à jour le suivi.

Cette page ne sera accessible qu'aux utilisateur de type gerant.

Cette user story dépend de la us 22 dans la mesure ou il n'y aura pas d'opération a suivre sans elle et qu'elle s'afiche sur la meme page.

## Maquette

![image](https://user-images.githubusercontent.com/116933854/233967084-cbed6521-7d91-4a0b-b883-11818b2345de.png)

## Acces

Le suivi des operations faite sur les credits sera afficher sur la page de gestion des credits d'un utilisateur. Cette page la sera accessible depuis une liste des utilisateurs.

## Critères d'acceptation

Un utilisateur gerant se connecte sur la page de gestion de credit d'un utilisateur qui as fait des reservations de cours. Ces operations sont afficher dans la table de suivi.

Un utilisateur gérant sur la page de gestion des credits ajoute des crédits à un cavalier. L'opération s'affiche dans le cadre de suivi.

## Étapes

1. Mise en place suivi dans la base de données

2. Mise en place endpoint API

3. Création structure d'affichage

4. Implémentation des fonctions expand et refresh

Création zone d'affichage

## Dépendance technique

### API

Le suivis sera fetch avec l'API /User/logs/:id.

### Impact sur la DB

Au chargement ainsi que l'hors du rafraichissemt de la zone suivi il y aura un appel a une procédure dans la base de données qui fait de la lecture pour renvoyer le suivi pour un cavalier x.

### Temp estime

6 heures de travail