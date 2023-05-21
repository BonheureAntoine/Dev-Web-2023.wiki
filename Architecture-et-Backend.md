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

Nous avons choisi d'utiliser Node.js et Express.js pour notre projet, car ces technologies offrent de nombreux avantages pour le développement rapide et efficace d'applications web performantes en temps réel. Grâce à Express, qui est un framework largement adopté dans le développement web, nous pouvons tirer parti de nombreuses fonctionnalités telles que la création de middlewares, la gestion des routes et des erreurs. De plus, Express est relativement facile à maîtriser, ce qui nous a permis de développer rapidement notre application. 
Bien que nous reconnaissions qu'il existe d'autres alternatives viables, comme Django et Flask, nous avons dû prendre une décision rapidement pour notre projet en raison de contraintes de temps. Pour l'échelle et la portée actuelles de notre projet, nous estimons que Node.js et Express.js sont des choix adaptés.

Alternatives:
* Django:
Django est un framework web Python complet et convivial. Il propose de nombreuses fonctionnalités intégrées qui facilitent le développement d'applications web. Django suit une approche de conception "batteries incluses" et offre des fonctionnalités prêtes à l'emploi telles que l'authentification utilisateur, la gestion des bases de données et la création de formulaires. Il utilise le modèle de conception MVC pour organiser le code de manière claire et maintenable.

* Flask:
Flask est un framework web léger en Python. Contrairement à Django, il adopte une approche plus minimaliste. Flask offre une grande liberté aux développeurs, leur permettant de choisir les fonctionnalités et les extensions spécifiques dont ils ont besoin pour leur application. Il est apprécié pour sa simplicité et sa flexibilité, ce qui le rend adapté aux petites applications ou aux prototypes.

2. Organisation du code

```
Dev-Web-2023/backend/
                    ├── 📂controllers
                    |    ├── 📜cl_abonnements.js
                    |    ├── 📜cl_evenement.js
                    |    └── 📜cl_horse.js
                    ├── 📂routes
                    |    ├── 📜r_abonnements.js
                    |    ├── 📜r_evenement.js
                    |    └── 📜r_horse.js                                      
                    ├── 📜app.js
                    ├── 📜db.js
                    └── 📜server.js
```

Pour la structure des fichiers nous nous sommes basés sur la formation OpenClassroom[7] que nous avons utilisés afin d'apprendre le nodejs/expressjs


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

[1] https://nodejs.org/en/docs/

[2] https://expressjs.com/fr/

[3] https://webvision360.com/blog/technologies-web-developpement/agence-node-js

[4] https://www.djangoproject.com/

[5] https://www.monterail.com/blog/django-vs-node.js-when-to-choose-which

[6] https://flask.palletsprojects.com/en/2.2.x/

https://www.cherryservers.com/blog/how-to-install-and-start-using-mariadb-on-ubuntu-20-04+

[7]https://openclassrooms.com/fr/courses/6390246-passez-au-full-stack-avec-node-js-express-et-mongodb
