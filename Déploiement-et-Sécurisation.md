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

[Quels sont les éléments importants qu'il faut absolument sécuriser? Pourquoi? Réfléchissez chaque fois en termes de disponibilité/confidentialité/intégrité.  Vous devriez au minimum aborder : 
- Le code, 
- la DB
- et le serveur. ]

### Risques

[Pour chaque élément, indiquez : 
  - quelles menaces risquent de l'impacter, 
  - avec quelle probabilité 
  - et quel impact de l'attaque qui résulterait de cette menace.  

Classez ces menaces en fonction du risque.]

### Contre-mesures

[Pour chaque menace identifiée plus haut, quelle(s) contre-mesure(s) pourrait-on mettre en place?  Indiquez si vous l'avez implémentée ou non, et si oui : comment?  Décrivez brièvement les configurations mises en place.]

### Suivi de la sécurisation

[Au quotidien, comment s'assurer que l'application n'est pas compromise?  Où trouver des informations (logs, monitoring, ...) Qui s'occuperait potentiellement de la surveillance et de la maintenance? ]

## Validation de la sécurité

[Avez-vous utilisé des outils de vérification de la sécurité de votre application?  Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ] 

## Cadre légal

### Contraintes légales

[Présentation des contraintes légales s'appliquant à votre application]

### Mise en oeuvre de ces contraintes

[Explication de ce qui a été mis en place pour respecter le cadre légal dans le cadre de ce projet]

## Bilan de la sécurisation

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi?]



















































