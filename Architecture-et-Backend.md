# Architecture 

![image](https://github.com/BonheureAntoine/Dev-Web-2023/assets/116933854/b8204b69-920f-428e-990f-d9f172d53999)

L'application web equimanagement est une application de type "single page application". Elle tire toute ses informations depuis un backend tournant dans l'environnement nodejs qui puisent ses données dans une base de données mariadb. Les comptes utilisateurs sont gérer par Auth0 qui permet aussi de gérer l'accès a certaine partie de l'application ainsi que de protéger certaine route de l'API.

Pour un scénario type ou par exemple le gérant du manège souhaite ajouter un cheval dans la base de données il se connecte tout d'abord a son compte, ce qui fait appel au service auth0. Cela lui donne dans un premier temps accès a la section d'ajout de cheval. Ensuite une fois qu'il remplit le formulaire elle est soumise au backend grace a une requete a l'API, cette requete est accompagnée d'une jwt pour l'authentifier. Nous utilisons dans le frontend des requete de type promesse ce qui renvoi donc une promesse de réponse l'hors de l'appel. Le frontend attend que cette promesse soit remplie. Une fois arriver au backend la requete est traitée, pour le formulaire cela entend une vérification de la validitée des informations transmises par rapport a des critères définies. Si ces informations ne sont pas validées le serveur nodejs répond a la requete avec un code d'erreur et le frontend réagi en conséquence. Dans le cas contraire ces informations sont insérer dans un appel a une procédure stocker dans la base de données et la réponse a cette appel est renvoyer au frontend sous format json, dans ce cas-ci la réponse n'est rien d'autre qu'une indication de la réussite de l'opération. La promesse étant remplie le frontend peut la traitée et affiche donc que le cheval a été ajouter avec succès.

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
                    |    ├── 📜cl_acceuil.js
                    |    ├── 📜cl_evenement.js
                    |    └── 📜cl_horse.js
                    ├── 📂routes
                    |    ├── 📜r_abonnements.js
                    |    ├── 📜r_acceuil.js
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

Diagramme conceptuel fait tôt dans la réalisation du projet

![image](https://user-images.githubusercontent.com/116933854/223767888-01172242-40c0-4dd0-a2c6-4ee60ba6fa25.png)

Diagramme Relationnel actuel

![image](https://github.com/BonheureAntoine/Dev-Web-2023/assets/116933854/f3438d3a-f41b-457d-a73f-74fa51834850)

Bibliographie

[1] https://nodejs.org/en/docs/

[2] https://expressjs.com/fr/

[3] https://webvision360.com/blog/technologies-web-developpement/agence-node-js

[4] https://www.djangoproject.com/

[5] https://www.monterail.com/blog/django-vs-node.js-when-to-choose-which

[6] https://flask.palletsprojects.com/en/2.2.x/

https://www.cherryservers.com/blog/how-to-install-and-start-using-mariadb-on-ubuntu-20-04+

[7]https://openclassrooms.com/fr/courses/6390246-passez-au-full-stack-avec-node-js-express-et-mongodb
