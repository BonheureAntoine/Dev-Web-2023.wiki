
# Frontend 

**React**

1. Justification du choix du framework JS

Nous avons hésité entre React, Angular et Vue notamment car ces frameworks ont été proposé en workshop.

Notre avis c'est porté sur React car ce framework est adapté à de petites équipe et la courbe de progression est relativement acceptable entre autre.

<img src="https://user-images.githubusercontent.com/93404848/225459647-ee69da8c-1b59-4c44-b718-91a494d6fac1.png" width=500) alt="angular-vs-react-comparison">

[Simform: Angular vs React](https://www.simform.com/blog/angular-vs-react/#:~:text=Angular%20is%20a%20Javascript%20framework,app%20with%20frequently%20variable%20data.)

2. Justification du choix pour la mise en œuvre du CSS (Framework?)

Nous avons décider de faire le css nous même car, au vu de ce que le client souhaite, il n'est pas nécessaire que le site soit esthétiquement compliqué. 

Le client n'ayant pas un avis très prononcé sur l'esthétique du site, nous avons décider de suive le design des maquettes car elles semblaient plaire au client.

3. Organisation du code

![file organisation](https://github.com/BonheureAntoine/Dev-Web-2023/assets/93404848/f8ecd34a-6666-454b-ad63-06c1d8b469a5)

L'organisation du code est fait en deux parties. Nous développons en jsx et par conséquence avons deux fichier, le fichier src dans lequel nous écrivons en jsx et le fichier public dans lequel le préprocesseur de code vient mettre la version traduite du code. Dans le fichier src il y aura un sous-fichier pour chaque route.

Cette structure viens de la commande npx create-react-app qui cree un debut de projet react.

4. Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

![homepage](https://github.com/BonheureAntoine/Dev-Web-2023/assets/93404848/4e32fd45-53d1-43a1-8424-44019f6b0f8d)

_Page d'accueil_

![calendrier](https://github.com/BonheureAntoine/Dev-Web-2023/assets/93404848/7ea335a8-ea02-41b6-8c66-67d69aee74a1)

_Calendrier des activités_

![liste de chevaux](https://github.com/BonheureAntoine/Dev-Web-2023/assets/93404848/cd67dbf6-b5f8-4a0a-a9e3-7dcc64f5261c)

_Liste des chevaux du manège_

![image](https://github.com/BonheureAntoine/Dev-Web-2023/assets/93404848/d278f29e-1ec5-4a73-b601-03a4e94a5334)

_Page d'authentification des utilisateurs_

5.  Fonctionnement

Le frontend se base principalement sur le routage vers les fichiers js pour update le site avec les bons éléments.

En arrivant sur le site, l'utilisateur à accès à certains boutons. Si l'utilisateur clique par exemple sur le bouton de navigation du calendrier, il sera redirigé grâce à une route vers le calendrier interactif. Ce calendrier fait des appels à la base de donnée pour aller chercher les différents évènements  
à afficher.

## Sources:

[Angular vs React vs Vue: Core Differences](https://www.browserstack.com/guide/angular-vs-react-vs-vue#:~:text=A%20simple%20difference%20between%20these,Vue%20with%2018.97%25%20of%20developers.): visité le 15 mars 2023

[Angular vs React 2023: Which Framework to Choose for Your Project?](https://www.simform.com/blog/angular-vs-react/#:~:text=Angular%20is%20a%20Javascript%20framework,app%20with%20frequently%20variable%20data.): visité le 15 mars 2023