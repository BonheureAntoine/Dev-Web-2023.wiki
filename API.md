# Project: devWeb 2023

## Documentation Postman avec exemples

https://documenter.getpostman.com/view/26186518/2s93RL2bxc


## Choix de conception de l'api 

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

Pour l'api nous utilisons un système de routes contrôleurs.

/api pour aller vers l'api

/nom_du_contrôleur

/nom_de_la_requete

App.js renvoie les requêtes vers les routes
![image](https://github.com/BonheureAntoine/Dev-Web-2023/assets/93406828/77994c26-5533-409e-9d9d-14fb0c802728)

Exemple de route  
![image](https://github.com/BonheureAntoine/Dev-Web-2023/assets/93406828/4bf9f51c-1efe-4d42-b309-c1c8146f6358)

Exemple de Contrôleur:
![image](https://github.com/BonheureAntoine/Dev-Web-2023/assets/93406828/d6fad242-4233-42bf-8fda-57d2cb5a3dc5)








[Explication des choix de conception de l'API : Principes de nommage, technologie utilisée, outils,...]

[Lien vers la liste des endpoints documentés](https://github.com/EphecLLN/Dev-Web-2023/wiki/Documentation-de-l'API)

[ Pour rappel : 



- Les choix de conception de l'API sont expliqués sur le Wiki : Ressources exposées, choix de nommage, technologie utilisée… Les noms et conventions utilisés sont cohérents.
- La documentation de l'API est accessible depuis le Wiki.  Elle est claire et bien organisée. 
- "Pour chaque ressource, une section détaille : 
  - la description de la ressource
  - les endpoints associés et les méthodes pour y accéder
  - les éventuels paramètres disponibles
  - un exemple de requête
  - un exemple de réponse"
- L'API respecte globalement les principes REST
- Le groupe peut présenter un exemple fonctionnel de endpoint de l'API (par ex. avec curl).  Tous les étudiants peuvent en expliquer le fonctionnement.  
- Le groupe utilise un outil adéquat dédié pour tester son API lors du développement]