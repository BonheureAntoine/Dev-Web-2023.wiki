# Déploiement
## Choix du type d'hébergement
### Type d'hébergement
* **Hébergement partagé:**   
Les hébergements partagés permettent un déploiement abordable et facile à mettre en place et convient généralement aux sites web de petite à moyenne taille avec un trafic modéré. Nous pouvons citer comme exemple Heroku, Hostinger ou Vercel.

* **Serveur dédié ou VPS:**  
Les serveurs dédiés ou serveur privé virtuel (VPS) permettent un contrôle complet et une personnalisation avancées, mais nécessitent une configuration et une maintenance plus compliquée. 
Nous pouvons citer comme exemple: AWS, Google Compute Engine et Microsoft Azure.

* **Plateformes d'hébergement cloud**:   
Les plateformes d'hébergement cloud permettent une évolutivité et une flexibilité supérieures, adaptées aux applications nécessitant une mise à l'échelle rapide et des fonctionnalités avancées. Nous pouvons citer comme exemple: AWS Elastic Beanstalk, La Google Cloud Platform et Microsoft Azure. Neanmoins, la plupart des Platformes cloud requièrent un Certain niveau de connaissance dans le domaine et ont un coût non négligeable.

## Choix du serveur d'hébergement

### solutions possibles

#### Heroku (backend):
Heroku un hébergeur fournissant un type d'hébergement partagé et permet donc un déploiement abordable et facile à mettre en place. Il permet de lier un repository git pour se mettre à jour. Il reste malheureusement payant et ne permet de faire que du backend.

#### AWS Elastic Beanstalk
AWS Elastic Beanstalk est plateforme d'hébergement cloud qui se concentre sur la mise en place de grosse infrastructure web, esperant acceuillir beacoup de trafic. Ce service est payant et destiné aux entreprises.

#### Microsoft Azure
Microsoft Azure est un hebergeur cloud mais fournis aussi un hébergement VPS. Ce service reste compliqué à utiliser et propose beacoup de fonctionnalités (suffisamment pour se sentir perdu si on a pas trop de connaissance de la plateforme)mais l'infrastructure se paye en fonction des service que l'on utilise et à donc un certain coût clairement non négligeable sur le loong terme.

#### Vercel
Vercel est une plateforme d'hébergement spécialisée dans l'hébergement de sites web statiques et d'applications web front-end. Cependant, elle ne se limite pas seulement au front-end.  Contrairement à d'autres hébergeurs, Vercel se concentre sur la simplicité et la performance, les déploiements sont gérés via des référentiels Git.Elle offre une infrastructure cloud optimisée qui permet un déploiement facile et rapide de sites web. Il existe une version gratuite de Vercel et des versions payantes sont disponible mais n'offre pas d'avantage pour des infrastructures plus petites.

#### Kamatera:
Kamatera est un fournisseur de plateforme de services cloud, fournissant des produits d'infrastructure cloud de niveau entreprise aux organisations de tous types. L'infrastructure se paye en fonction des service que l'on utilise et à donc un certain coût clairement non négligeable sur le loong terme.

#### AWS: 
Amazon Web Services fournit des plates-formes de cloud computing et des API aux particuliers, aux entreprises et aux gouvernements, sur une base de paiement à l'utilisation.

### Présentation du choix
Nous avons donc choisi Vercel comme serveur d'hébergement car il est très simple d’utilisation, implémentable via notre repository Git, mettant le site à jour en fonction de notre branche _main_, qu’il est compatible en frontend et en backend avec notre infrastructure (même si cet hébergeur est plus basé sur le frontend) et possède une version gratuite suffisamment complète pour notre utilisation (La fonctionnalité Git,  un HTTPS/SSL automatique, …).


## Technique de déploiement

### 1. On sélectionne un repository Git

![image](https://github.com/BonheureAntoine/Dev-Web-2023/assets/93406828/c714dc9a-ee75-49bc-9603-02bf7cf5a8bf)

### 2. Une fois le repo sélectionné on arrive sur la page de configuration de projet

![image](https://github.com/BonheureAntoine/Dev-Web-2023/assets/93406828/0b3b9c71-9527-4ad4-9224-a460a5edcac0)

## Déploiement du Frontend:

### 3. Pour le Frontend nous choisissons la root directory du Frontend

![image](https://github.com/BonheureAntoine/Dev-Web-2023/assets/93406828/cb1825b7-4409-441c-9060-c3c21e133a1f)

### 4. Déployer  

![image](https://github.com/BonheureAntoine/Dev-Web-2023/assets/93406828/5b2740e3-a12e-45ee-99fd-34d97543bc5d)


## Déploiement du Backend:

### 3. Pour le Backend nous choisissons la root directory du Backend
![image](https://github.com/BonheureAntoine/Dev-Web-2023/assets/93406828/879f7ffd-0c9c-433a-857a-eeef58eb2d0c)

### 4. Il faut rajouter nos variables d'environnement pour que le backend puisse se connecter à la Database  
![image](https://github.com/BonheureAntoine/Dev-Web-2023/assets/93406828/9d8a6e3b-25af-40d6-9540-4c94722fca57)

### 5. Déployer   
![image](https://github.com/BonheureAntoine/Dev-Web-2023/assets/93406828/5b2740e3-a12e-45ee-99fd-34d97543bc5d)

## Mise a jour du Déploiement:

Vercel vas automatiquement redéployer à chaque push sur le main du git  

Il y a une page on l'on voit tout les déploiement. Il leur attribue une url unique à chaque mais le dernier déploiement peut être appelé avec une url personnalisée. Pour notre projet l'url personnalisée du site est `https://equimanagement.vercel.app/`
![image](https://github.com/BonheureAntoine/Dev-Web-2023/assets/93406828/fee85511-0aaa-491f-9b2c-502ad9fcc6e9)



# Sécurisation 
## Analyse de la sécurité

### Biens à protéger

* Code Source:

1. Certains éléments dans le code source doivent rester confidentiel tel que les codes d'accès de la base de données.

2. Le code source en tant que tel doit rester intègre.

* Base de Données

1. Les informations personnelles par rapport au cavalier doivent rester condifentielle.

2. Certaines informations relative au chevaux doivent rester confidentiel.

3. L'intégriter des informations stocker dans la base de données.

4. L'application ne fonctionnerait plus sans accès à la base de données alors elle doit rester disponible.

* Site:

1. Le site doit rester disponible

2. La réputation du site doit être maintenue

3. Certaines parties du site ne doivent être accessible qu'à des utilisateurs privilégier.

### Menaces

* Code Source :

1. Leak d'information compromettante pour la base de données avec les accès dans le code.

2. Faille de sécurité dans librairie importer. Le risque est petit pour les librairies importantes à la sécurité tel que le sdk d'auth0 qui est utiliser par une grande communité professionel.

3. Modification du code source par un tier parti malfaisant pour introduire une backdoor par exemple.

* Base de Données :

1. Menaces interne: les personnes qui ont accès à la base de données peuvent être malveillante et peuvent apporter des riques que sécurité. Elles peuvent se faire avoir par un système de fishing.

2. Vulnérabilité de la base de données, via le logiciel de gestion de la base de données par un piratage à la force brute. Via des sgbd open-sources, les risques de vulnérabilité accroient et ceci peut données des portes ouvertes au piratage.

3. Vunérabilité au niveau des requêtes envoyés à la base de données, appelé " Attaques par injection SQL".

4. Attaques par DDos est utilisé pour bloqué toutes les demandes par l'envoi de requêtes pour que la base de données ne reponde plus au client qui demande une seule requête.

* Hébergement :

1. Accès non autorisé

2. Attaques DDoS

* Site:

1. Attaque par DDos au niveau du serveur hébergant le site

2. Indisponibilité  du site du à la maintenance des serveurs

3. Phishing/spoofing au niveau du site

4. Leak de compte/mdp privilégier

### Contre-mesures

* Code Source

1. Les informations sensibles tel que les accès a la db sont stocker dans un fichier d'environnement qui n'est pas présent dans le référentiel de code.

2. Le référentiel peut être passer en privé afin d'en limiter l'accès aux membres de l'équipe.

* Hébergement :

1. Mise en place de mots de passe forts et de double authentification

2. Solution anti DDoS déjà mis en place automatiquement chez l'hébergeur

3. La sécurité au niveau de l'infrastructure hébergeant le site est prise en charge par l'hébergeur qui utilise entre autre https pour empêcher le spoofing.

* Site
1. La gestion des comptes utilisateurs est faite avec Auth0 qui ont une très bonne [réputation ](https://www.capterra.fr/reviews/154900/auth0) ainsi que beaucoup d'expérience.

### Suivi de la sécurisation
#### Vercel

* Page principale
La page principale on peux voir notre frontend et notre backend. On a des tabs au dessus pour le monitoring et l'usage de la machine.
![Screenshot_10](https://github.com/BonheureAntoine/Dev-Web-2023/assets/93406828/8dc31ceb-0cca-4427-93cd-3cf0cef2585f)


* Sur la page d'un des "project"
La page de gestion du projet on a les tabs pour le monitorer comme les logs par exemple.
![Screenshot_11](https://github.com/BonheureAntoine/Dev-Web-2023/assets/93406828/48cbda68-6e84-430e-8643-cf2eb377aee1)

* Page Logs:
![Screenshot_12](https://github.com/BonheureAntoine/Dev-Web-2023/assets/93406828/cdd15bf6-ea5e-44bb-8b4d-3660f1557a29)


## Validation de la sécurité

Je n'ai pas pus faire de pentest avec des outils en ligne, ils n'autorisaient pas de faire un pentest sur un domaine ne m'appartennant pas.


## Cadre légal

### Contraintes légales

Dans le cadre de ce projet, il y a des contraintes légales à respecter :

1. La loi de la protection de données :

Les sites web collectent souvent des informations personnelles des utilisateurs, telles que les noms des utilisateurs, leurs adresses mails, etc. Il est essentiel de respecter les conformités des lois nationales et régionales sur la protection des données. Le RGPD (règlement général sur la protection des données) dans l'Union européenne est un très bon exemple. 

2. Droit d'auteur et propriété intellectuelle :

Il est important de respecter, lors de la création du site web, les droits d'auteur et la propriété intellectuelle. Pour toutes images, vidéos ou tous éléments protégés par des droits d'auteur, il faut avoir les droits ou les licences pour pouvoir les utiliser.

3. Droit des marques : 

Les droits sur les noms des marques ou sur les logos sont très pris à confusions avec d'autres marques. Donc le logos et le nom du site doit être vérifié pour ne par être pris par quelqu'un d'autres.


### Mise en œuvre de ces contraintes

La mise en place des différentes contraintes légales :

1. La loi sur la protection des données :

Auth0 informe et indique aux utilisateurs que cette application récolte des données et il demande leur consentement et met en place des mesures de sécurité.

2. Droit d'auteur et propriété intellectuelle :

Nous avons utilisé des éléments qui sont libres de droits donc qui n'ont aucun besoins d'être justifié par des droits ou licences.

Seulement, les photos données par notre client sont des photos vérifiées. Ce qui signifie qu'il a les droits sur ces photos ou que ce sont des photos prises par lui-même.

3. Droit des marques :

Le nom et le logo de notre site web est bien sûr protégé par notre client qui aura au préalable vérifier ces droits. Dans un souci de neutralité vis-à-vis des autres marques, nous avons vérifié que le nom et le logo ne soient pas utilisés par d'autres personnes.

Le nom étant `Le haras d'Hairiamont` est un nom super précis qui ne sort pas de nulle part vu que le nom vient de la rue du propriétaire.

Le logo est un logo dessiné par un artiste "Mathilde Bonheure". 

## Bilan de la sécurisation

Nous pensons que la mise en place de la sécurisation est suffisante. Nous utilisons Auth0 pour l'authentification des utilisateurs de la plateforme. Sur Vercel, nous avons une protection DDOS et un site avec un certificat ssl signé. 

## Sources :

https://www.capgemini.com/fr-fr/perspectives/blog/le-code-source-un-vecteur-de-risque-sous-estime/
https://www.ibm.com/fr-fr/topics/database-security
https://www.maxicours.com/se/cours/les-donnees-a-caractere-personnel-et-les-contraintes-d-utilisation/