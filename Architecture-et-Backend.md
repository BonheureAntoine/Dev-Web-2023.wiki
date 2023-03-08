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

**[Technologie choisie]**

1. Justification du choix 

[Cette justification (et toutes celles qui suivent) doit être argumentée avec indication des sources utilisées (par ex. lien vers la biblio spécifiant le n° de la ressource). Elle doit mentionner les technologies concurrentes et indiquer en quoi celle choisie se démarque des autres.  Le choix effectué ne doit pas être trivial.  

Exemples de ce qu'il ne faut pas faire : 
"Nous avons choisi Django" 
- "parce que nous avons fait du Python en Q1 "
- "parce que nous avions envie d'apprendre cette technologique "
- "parce que c'est une technologie très utilisée sur Internet ]

2. Organisation du code
![Schema organisation du code](https://user-images.githubusercontent.com/93406828/223783643-1cd72c8c-fc94-4cc0-b313-5f879bf126c8.png)


3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

4. Fonctionnement

[Explication du fonctionnement du backend.  Par exemple : Explication du "voyage" d'une requête entre la réception de la requête sur une route donnée et l'envoi d'une réponse]

# Base de données 

MariaDB

1. Justification du choix 

Pour notre projet nous avons chercher une base de donnee sql pour avoir la structure rigide qu'elle apporte au niveau du stockage de donnees ainsi que l'aspect relationnel.

Le choix de base de donnees est des lors entre mysql et mariadb. Il y a des avantages avec mariadb au niveau de la performance mais cela n'influe pas de trop sur notre projet etant donne qu'il est pour une entreprise de petite envergure. MariaDB etant open source le choix tombe avec parce que c'est une pratique que nous voulons encourager.

2. Diagrammes

![image](https://user-images.githubusercontent.com/116933854/223767888-01172242-40c0-4dd0-a2c6-4ee60ba6fa25.png)


Bibliographie

https://www.cherryservers.com/blog/how-to-install-and-start-using-mariadb-on-ubuntu-20-04
