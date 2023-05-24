# Présentation globale des tests

[Méthodologie globale, liste des types de test (unitaire, intégration, ...), et pour chacun, quelle technologie de test a été utilisée + justification]

## Tests unitaires : Bilan

[A indiquer : 
- le nombre de test, 
- le code coverage
- la méthodologie pour le choix des valeurs d'input, 
- les tableaux input/output utilisés pour construire les tests 
- si possible la couverture des tests concernés.  
- Le lien vers le code des tests en question
- si cela est relevant, l'étudiant qui a mis en place le système permettant d'effectuer les tests.
]

## Tests d'intégration : Bilan 

[Idem]


## Tests end-to-end : Bilan 

[Idem] 

## Bilan général des tests

[Analyse de la qualité de la validation du projet]

# Tests individuels

## Etudiant 1

_[Bilan personnel de la réalisation des tests, ce que l'étudiant a testé.]_

_[Lien vers le code de test produit par l'étudiant]_

_[Nombre de tests réalisés, avec des Tableaux de valeurs input/output utilisés pour comprendre la philosophie des tests]_

## Etudiant 2 [Justin Hespel Louis]

#### Bilan tests:   
J'ai mis en place de multiples tests des requêtes api que j'utilise pour mon US perso. Ils testent que tout les messages d'erreur sont bien conformes par rapport à la mauvaise valeur envoyée. Je n'ai malheureusement pas eu le temps de mettre en place des tests de mon frontend, j'ai essayé d'en mettre en place mais je me suis confronté à beaucoup de problèmes et j'ai perdu beaucoup de temps pour au final n'avoir aucun résultat.

#### Lien vers le code de test:   


| Test                                                                               | Valeur invalide testée    | Code Status Attendu | Error attendue (si test erreur)                                                                                                               | 
|------------------------------------------------------------------------------------|---------------------------|---------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| Test de la récupération des options                                                |                           | 200                 | -                                                                                                                                             |
| Test de l'ajout d'un cheval valide                                                 |                           | 201                 | -                                                                                                                                             |
| Test de l'ajout d'un cheval - Photo invalide (format)                              | photo: 185                | 422                 | `{"errors":[{"field":"photo","message":"Le format de la photo est invalide"}]}`                                                               |
| Test de l'ajout d'un cheval - Photo invalide (taille)                              | photo: "Lorem ips..."     | 422                 | `{"errors":[{"field":"photo","message":"Photo invalide: Le nom du fichier ne peut pas dépasser 500 caractères"}]}`                            |
| Test de l'ajout d'un cheval - Date de naissance invalide (structure date invalide) | birthdate: "30-02-2023"   | 422                 | `{"errors":[{"field":"birthdate","message":"Le format de la date est invalide"}]}`                                                            |
| Test de l'ajout d'un cheval - Date de naissance invalide (futur)                   | birthdate: "2023-09-24"   | 422                 | `{"errors":[{"field":"birthdate","message":"Date invalide: La date de naissance du cheval ne peut pas être dans le futur"}]}`                 |
| Test de l'ajout d'un cheval - Date de naissance invalide (format invalide)         | birthdate: 125            | 422                 | `{"errors":[{"field":"birthdate","message":"Le format de la date est invalide"}]}`                                                            |
| Test de l'ajout d'un cheval - Nom invalide length < 1                              | hname: ""                 | 422                 | `{"errors":[{"field":"hname","message":"Nom invalide: Le nom du cheval doit contenir entre 1 et 100 caractères"}]}`                           |
| Test de l'ajout d'un cheval - Nom invalide (format invalide)                       | hname: 5                  | 422                 | `{"errors":[{"field":"hname","message":"Le format du nom est invalide"}]}`                                                                    |
| Test de l'ajout d'un cheval - Taille invalide (format invalide)                    | height: "abc"             | 422                 | `{"errors":[{"field":"hname","message":Le format de la taille est invalide'}]}`                                                               |
| Test de l'ajout d'un cheval - Taille invalide > 300cm                              | height: 600               | 422                 | `{"errors":[{"field":"height","message":"Taille invalide: La taille du cheval ne peut pas dépasser 300 cm ou être négative"}]}` |
| Test de l'ajout d'un cheval - Taille invalide <= 0cm                               | height: -1                | 422                 | `{"errors":[{"field":"height","message":"Taille invalide: La taille du cheval ne peut pas dépasser 300 cm ou être négative"}]}` |
| Test de l'ajout d'un cheval - Commentaire invalide (format invalide)               | comment: 12345            | 422                 | `{"errors":[{"field":"comment","message":"Le format du commentaire est invalide"}]}`                                                          |
| Test de l'ajout d'un cheval - Race invalide                                        | breed: "abc"              | 422                 | `{"errors":[{"field":"breed","message":"Le format de la race est invalide"}]}`                                                                |
| Test de l'ajout d'un cheval - Coat invalide                                        | coat: "abc"               | 422                 | `{"errors":[{"field":"coat","message":"Le format de la robe est invalide"}]}`                                                                 |
| Test de l'ajout d'un cheval - Éleveur invalide                                     | breeder: "John Doe"       | 422                 | `{"errors":[{"field":"breeder","message":"Le format de l'éleveur est invalide"}]}`                                                            |
| Test de l'ajout d'un cheval - Format de statut invalide                            | statut: "unknown"         | 422                 | `{"errors":[{"field":"statut","message":"La valeur/format du statut est invalide"}]}`                                                         |
| Test de l'ajout d'un cheval - Format de sexe invalide                              | gender: "unknown"         | 422                 | `{"errors":[{"field":"gender","message":"La valeur/format du sexe est invalide"}]}`                                                           |


#### Tests Postman
/api/horse/options:   

Je vérifie que j'ai bien un statut 200 et que je reçoit bien un array Json
```
pm.test("Request is successful with a status code of 200", function () {
  pm.response.to.have.status(201);
});

pm.test("Réponse JSON est 200", function () {
    pm.response.to.have.jsonBody(201);
});
```

/api/horse/addHorse:
Je vérifie que j'obtiens bien un statut 200 et que je reçoit bien en Json l'entier 200

```
pm.test("Request is successful with a status code of 200", function () {
  pm.response.to.have.status(201);
});

pm.test("Réponse JSON est 200", function () {
    pm.response.to.have.jsonBody(201);
});
```



## Etudiant 3

## Etudiant 4

