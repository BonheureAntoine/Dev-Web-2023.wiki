# Architecture 

_[Schéma représentant l'architecture de l'application Web]_

_[Explication textuelle du schéma]_

_[ Toute information technique utile au projet.]_

[ Pour rappel :

- Le wiki contient un schéma de l'architecture du projet, représentant les différents éléments qui interagissent.  Le schéma est clair et légendé. 
- Le schéma d'architecture est accompagné d'un texte explicatif indiquant comment les éléments interagissent. 
- Sur base du schéma, le texte explique comment les demandes des clients sont traitées, depuis l'action de l'utilisateur jusqu'à l'effet de cette action sur la page web, en passant par les différents éléments du backend.  
]

# Backend

**Node Js/Express Js**

1. Justification du choix 

Nous avons choisit Node Js car son architecture événementielle et non bloquante de l'environnement d'exécution côté serveur permet de développer rapidement et efficacement des applications web performantes en temps réel. En utilisant le Framework Express, largement utilisé pour le développement d'applications web, il est possible de bénéficier de nombreuses fonctionnalités telles que la création de middlewares, la gestion des routes et des erreurs, ainsi que l'ajout d'extensions et de modules tiers. De plus, Express est un outil facile à maîtriser, ce qui permet de développer rapidement des applications. [1,2,3]

Alternatives:
* Django:
Un cadre web Python, Django suit la structure modèle vue contrôleur et fournit une variété d'outils et de bibliothèques pour aider à construire des applications web. Ce cadre est réputé pour sa vitesse et sa capacité à gérer des charges importantes. Toutefois, en comparaison avec Node.js/Express, il peut être considéré comme moins flexible et personnalisable. En outre, l'apprentissage de Django est généralement considéré comme plus difficile que celui de Node.js/Express.[4,5]

* Flask:
Flask est un framework Python pour créer des applications web légères et flexibles, souvent utilisé pour créer des API RESTful et des applications de traitement de données. Node.js est généralement plus rapide que Flask en raison de son modèle de programmation asynchrone et a un écosystème de modules plus développé que Flask. Tout comme pour Django, l'apprentissage de Flask est généralement considéré comme plus difficile que celui de Node.js/Express. [6]

2. Organisation du code
![Schema organisation du code](https://user-images.githubusercontent.com/93406828/223783643-1cd72c8c-fc94-4cc0-b313-5f879bf126c8.png)


3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

4. Fonctionnement

Ici nous alons ilustrer le fontionnement avec comme exemple une requete GET, ici ``http://localhost:3000/api/user/``

App:

Lors d'une requête, dans le fichier app.js la requête est renvoyée dans le router correspondant à l'adresse de la requête. Dans ce cas ci, le routeur qui gère les requêtes /api/user.

![image](https://user-images.githubusercontent.com/93406828/223803551-f0f31899-78d8-4c7e-8d66-187fe066b953.png)


Routeurs:

Ces fichiers permettent d'avoir une vue d'ensemble sur l'ensemble des requetés et appel la fonction correspondante à la requête dans le Controller correspondant.

![image](https://user-images.githubusercontent.com/93406828/223800890-4b32a964-b1fc-4243-8cae-0186e853dfab.png)

Controller:

Exécute la requête vers la base de données.

![image](https://user-images.githubusercontent.com/93406828/223801095-d0db2be2-d018-4a98-8666-bfdcfa149091.png)

# Base de données 

MariaDB

1. Justification du choix 

Pour notre projet nous avons chercher une base de donnee sql pour avoir la structure rigide qu'elle apporte au niveau du stockage de donnees ainsi que l'aspect relationnel.

Le choix de base de donnees est des lors entre mysql et mariadb. Il y a des avantages avec mariadb au niveau de la performance mais cela n'influe pas de trop sur notre projet etant donne qu'il est pour une entreprise de petite envergure. MariaDB etant open source le choix tombe avec parce que c'est une pratique que nous voulons encourager.

2. Diagrammes

![image](https://user-images.githubusercontent.com/116933854/223767888-01172242-40c0-4dd0-a2c6-4ee60ba6fa25.png)


Bibliographie

https://www.cherryservers.com/blog/how-to-install-and-start-using-mariadb-on-ubuntu-20-04+

[1] https://nodejs.org/en/docs/

[2] https://expressjs.com/fr/

[3] https://webvision360.com/blog/technologies-web-developpement/agence-node-js

[4] https://www.djangoproject.com/

[5] https://www.monterail.com/blog/django-vs-node.js-when-to-choose-which

[6] https://flask.palletsprojects.com/en/2.2.x/

