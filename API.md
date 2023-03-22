# API
https://documenter.getpostman.com/view/26186518/2s93RL2bxc


* Pour /api/payments:

Get: /api/payments/:userid 		Get all payments of a user 		(getUserPayments)

Post: /api/payments/:userid 		Create a new payment for a user 	(createUserPayment)

					body: 	-sum

Put: /api/payments/:userid 		Update a payment of a user		(updateUserPayment)

					body: 	-userid
						-sum
						-payid

Delete: /api/payments/:payid 		Delete a payment			(deleteUserPayment)




* Pour /api/user:

Get /api/user/				Get all users				(getAllUsers)

Get /api/user/:id			Get a user				(getInfoUser)

Post /api/user/				Create a user				(createUser)

					body:	-name
						-fname

Put /api/user/:id			Update the informations of a user	(updateUser)

					body: 	-name
						-fname
						-lessCred

Delete /api/user/:id			Delete a user				(deleteUser)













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