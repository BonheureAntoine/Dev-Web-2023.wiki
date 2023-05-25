# Organisation du groupe

Chaque membre du groupe tient les autres au courant au jour le jour soit en se voyant ou alors par message/appel sur discord. Des réunions sont quand même organisée lorsqu'il est nécessaire comme par exemple pour organiser de grosses US ou des périodes de pause.

# Ambiance dans le groupe 

L'ambiance et la communications dans le groupe est bonne même si il y a une tendance, pour certains, à repousser les deadlines au dernier moment.

# Outils utilisés

## [Git](https://github.com/BonheureAntoine/Dev-Web-2023/wiki) 

### Utilisations

Le groupe utilise Github desktop et Gitkraken.

Github est un site ou tout les membres du groupes ont accès. C'est sur ce site que le groupe écrit toute sa documentation et dépose les différents fichiers qu'il veut partager. On utilise git ou Github Desktop pour toutes manipulations de fichier entre nos fichiers locals et mis en ligne sur github.

Chaque user stories à une branche où la personne qui la fait à un espace de travail et peu faire des commits sur cette branche.

Lors que la user storie est fini, la personne en question fait une pull request de sa branche.

Celle-ci devrait être vérifier par une ou plusieurs personne. Enfin une personne accepte la pull request et merge la branche dans la branche principal (main). 

Cela arrive que nous faisons un commit directement sur la branche main pour rectifier des problèmes directs.

### Difficultés

* Le nom des commits ne sont pas biens écrites
* Les demandes de pull request attendent et personnes ne les vérifie ce qui amène à la non correction des autres.
* Les pull requests ne sont pas vérifié correctement.
* Certains beugs arrivent sur la branche principal même avec une vérification.

## [Gestionnaire de tâches](https://www.notion.so/b136c8f5f7df42a0a1302adfe8803fe9?v=afea33f57bdb47b984ace76de48ecd6c)

_[Explication de comment vous avez organisé votre gestionnaire de tâches.  Si vous changez en cours de route, expliquez quoi et pourquoi]_

Nous avons décidé de suivre les conseils de M. Van Dormael et organiser de la manière suivante:

* À décrire

* À implémenter 

* Tâches techniques

* Doing 

* À review

* À tester

* Done

## [Gestionnaire de temps](https://app.clockify.me/dashboard)

Le groupe utilise Clockify pour gérer son temps et le diviser en différentes catégories comme les temps de développement, d'apprentissage,de coaching, de rédaction du wiki ou de réunion.

## Outils de communication et de partage

Nous utilisons principalement discord autant pour communiquer que pour le partage de fichiers.

## Outils de développement

### Bonheure Antoine
- VSCode
- Webstorm
- Postman
- Dbeaver

### Wone Alassane
- Webstrom
- Copilot

### Hespel Louis Justin
- Webstorm
- Postman
- Copilot
- Dbeaver

### Cockburn Euan
- Webstorm
- Postman
- Dbeaver

## Autres outils

AWS RDS a ete utilisé pour heberger dans le cloud une base de données. Ceci le rend accessible a tous les membres de l'equipe dans le même état sans devoir recréer ou modifier des bases de données locale à chaque nouveauté.

# Qualité du code
## Général

Les noms des fonctions sont écrits en Anglais et en camelcase.

## Backend
- Les Routes :
Les fichiers js contenant les routes sont nommer "r_ _nom de la route_ .js".

- Les controlleurs :
Les fichiers js contenant les controlleurs pour chaque routes sont nommer "cl_ _nom de la route_ .js"