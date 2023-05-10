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
Pour la réalisation de mon US j'ai mis en place des tests pour vérifier les champs de mon formulaire avant de faire la requête POST à la base de données. J'ai aussi mis des test mineurs dans Postman pour vérifier que je reçoit bien les informations qu'il me faut lors de mes requetes

#### Lien vers le code de test:   
Lignes 25 à 75, fonction dataVerification [lien du fichier](https://github.com/BonheureAntoine/Dev-Web-2023/blob/main/backend/controllers/cl_horse.js#L25-L75)

| Data               | Tests                                                                           |
|--------------------|---------------------------------------------------------------------------------| 
| Photo du cheval    | == null ou == string < 500 caractères                                           |
| Nom                | == string 1 à 100 caractères                                                    |
| Sexe               | == string "male" ou "female"                                                    |
| Date de naissance  | == string format date et == date dans le passée                                 |
| Race               | == int                                                                          |
| Eleveur            | == int ou == null                                                               |
| Robe               | == int                                                                          |
| Hauteur            | == int < 300                                                                    |
| Statut             | == string faisant partie de la liste <br> (élevage, compétition, manège, autre) |
| Commentaire        | == string de 0 à 500.000 caractères                                             |

#### Tests Postman
/api/horse/options:   

Je vérifie que j'ai bien un statut 200 et que je reçoit bien un array Json
```
pm.test("Request is successful with a status code of 200", function () {
  pm.response.to.have.status(200);
});

pm.test("Check that it returns an array", function () {
  var jsonData = pm.response.json();
  pm.expect(jsonData).to.be.an("array");
});
```

/api/horse/addHorse:
Je vérifie que j'obtiens bien un statut 200 et que je reçoit bien en Json l'entier 200

```
pm.test("Request is successful with a status code of 200", function () {
  pm.response.to.have.status(200);
});

pm.test("Réponse JSON est 200", function () {
    pm.response.to.have.jsonBody(200);
});
```



## Etudiant 3

## Etudiant 4

