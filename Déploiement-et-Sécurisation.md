# Déploiement
## Choix du serveur d'hébergement

### solutions possibles

#### Kamatera:

Kamatera est un fournisseur de plateforme de services cloud, fournissant des produits d'infrastructure cloud de niveau entreprise aux organisations de tous types. L'infrastructure se paye en fonction des service que l'on utilise.

#### AWS: 

Amazon Web Services fournit des plates-formes de cloud computing et des API aux particuliers, aux entreprises et aux gouvernements, sur une base de paiement à l'utilisation.


#### Vercel:

Vercel est une plateforme cloud gratuite. Les déploiements de Vercel sont gérés via des référentiels Git. La sécurité est intégrée.

Des versions payantes sont disponible mais n'offre pas d'avantage pour des infrastructures plus petites.

### Présentation du choix

Nous avons donc choisi Vercel comme serveur d'hébergement car il est très simple d’utilisation, implémentable via notre repository Git, qu’il est compatible en frontend et en backend avec notre infrastructure (même si cet hébergeur est plus basé sur le frontend) et possède une version gratuite suffisamment complète pour notre utilisation (La fonctionnalité Git,  un HTTPS/SSL automatique, …).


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

* Base de Données:

1. Les informations personnelles par rapport au cavalier doivent rester condifentielle.

2. Certaines informations relative au chevaux doivent rester confidentiel.

3. L'intégriter des informations stocker dans la base de données.

4. L'application ne fonctionnerait plus sans accès à la base de données alors elle doit rester disponible.

* Site:

1. Le site doit rester disponible

2. La réputation du site doit être maintenue

3. Certaines parties du site ne doivent être accessible qu'à des utilisateurs privilégier.

### Menaces

* Code Source:

1. Leak d'information compromettante pour la base de données avec les accès dans le code.

2. Faille de sécurité dans librairie importer. Le risque est petit pour les librairies importantes à la sécurité tel que le sdk d'auth0 qui est utiliser par une grande communité professionel.

3. Modification du code source par un tier parti malfaisant pour introduire une backdoor par exemple.

* Base de Données:

1. Menaces interne: les personnes qui ont accès à la base de données peuvent être malveillante et peuvent apporter des riques que sécurité. Elles peuvent se faire avoir par un système de fishing.

2. Vulnérabilité de la base de données, via le logiciel de gestion de la base de données par un piratage à la force brute. Via des sgbd open-sources, les risques de vulnérabilité accroient et ceci peut données des portes ouvertes au piratage.

3. Vunérabilité au niveau des requêtes envoyés à la base de données, appelé " Attaques par injection SQL".

4. Attaques par DDos est utilisé pour bloqué toutes les demandes par l'envoi de requêtes pour que la base de données ne reponde plus au client qui demande une seule requête.

* Site:

1. Attaque par DDos au niveau du serveur hébergant le site

2. Indisponibilité  du site du à la maintenance des serveurs

3. Phishing/spoofing au niveau du site

4. Leak de compte/mdp privilégier

### Contre-mesures

* Code Source

1. Les informations sensibles tel que les accès a la db sont stocker dans un fichier d'environnement qui n'est pas présent dans le référentiel de code.

2. Le référentiel peut être passer en privé afin d'en limiter l'accès aux membres de l'équipe.

* Site

1. La sécurité au niveau de l'infrastructure hébergeant le site est prise en charge par l'hébergeur qui utilise entre autre https pour empêcher le spoofing.

2. La gestion des comptes utilisateurs est faite avec Auth0 qui ont une très bonne [réputation ](https://www.capterra.fr/reviews/154900/auth0) ainsi que beaucoup d'expérience.

### Suivi de la sécurisation

Le gérant du manège utiliserais le site de façon hebdomadaire et serait donc en mesure de vérifier l'intégrité du site.

## Cadre légal

### Contraintes légales

Dans le cadre de notre projet nous stockons des informations personnelles relative au cavalier. Ces informations comprennent leur prénom, nom de famille, informations de contact et adresse.
Nous devons donc respecter les régulations mise en place par l'union européenne par rapport au stocke d'informations personnelles. (RGPD)

### Mise en oeuvre de ces contraintes

Il y a des US pour la modification ainsi que la supression de toutes les informations personnelles relative au cavalier. L'hors de la supression des informations par rapport a un cavalier nous ne voulons pas perdre d'information utile tel que le suivi des sorties d'un cheval ou les abonnements. Au lieu d'effacer toute cette donnée nous les anonymisons en remplacent toute référence a l'utilisateur par un 'null'.

## Bilan de la sécurisation



## Sources :

https://www.capgemini.com/fr-fr/perspectives/blog/le-code-source-un-vecteur-de-risque-sous-estime/
https://www.ibm.com/fr-fr/topics/database-security
https://www.maxicours.com/se/cours/les-donnees-a-caractere-personnel-et-les-contraintes-d-utilisation/


















































