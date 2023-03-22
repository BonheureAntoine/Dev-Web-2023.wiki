# Project: devWeb 2023
# 📁 Collection: User 


## End-point: get all users
Récupère tout les Users en format JSON
### Method: GET
>```
>localhost:3001/api/user/
>```
### Response: 200
```json
[
    {
        "id": 1,
        "name": "test",
        "familyName": "tester",
        "lessonCredits": 2
    },
    {
        "id": 2,
        "name": "toto",
        "familyName": "tata",
        "lessonCredits": 58
    },
    {
        "id": 3,
        "name": "justin",
        "familyName": "hespel",
        "lessonCredits": 0
    },
    {
        "id": 4,
        "name": "justin",
        "familyName": "hespel",
        "lessonCredits": 0
    },
    {
        "id": 6,
        "name": "test",
        "familyName": "dummy",
        "lessonCredits": 0
    },
    {
        "id": 7,
        "name": "test",
        "familyName": "dummy",
        "lessonCredits": 0
    }
]
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: get specific user
Récupère un User spécifique en format JSON
### Method: GET
>```
>localhost:3001/api/user/1
>```
### Response: 200
```json
[
    {
        "id": 1,
        "name": "test",
        "familyName": "tester",
        "lessonCredits": 2
    }
]
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: create user
Rajoute un User à la base de données
### Method: POST
>```
>localhost:3001/api/user/
>```
### Body (**raw**)

```json
{
    "name":"test",
    "fname":"dummy"
}
```

### Response: 201
```json
{
    "message": "User created"
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: delete user
Supprime un User spécifique de la base de données
### Method: DELETE
>```
>localhost:3001/api/user/5
>```
### Response: 200
```json
{
    "message": "User deleted"
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: update user
Modifie un User spécifique de la base de données
### Method: PUT
>```
>localhost:3001/api/user/
>```
### Body (**raw**)

```json
{
    "name":"test",
    "fname":"dummy",
    "lessCred":1
}
```

### Response: 200
```json
{
    "message": "User updated"
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃
# 📁 Collection: Payment 


## End-point: get payments for x user
Récupère en format JSON tout les Payments d'un User spécifique
### Method: GET
>```
>localhost:3001/api/payments/1
>```
### Response: 200
```json
[
    {
        "id": 1,
        "idRider": 1,
        "paymentDate": "2022-02-10T23:00:00.000Z",
        "sum": 69
    },
    {
        "id": 2,
        "idRider": 1,
        "paymentDate": "2022-03-11T23:00:00.000Z",
        "sum": 420
    }
]
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: delete x payment
Supprime dans la base de données un payment d'un User spécifique
### Method: DELETE
>```
>localhost:3001/api/payments/2
>```
### Response: 200
```json
{
    "message": "Payment deleted"
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃
_________________________________________________
Powered By: [postman-to-markdown](https://github.com/bautistaj/postman-to-markdown/)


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