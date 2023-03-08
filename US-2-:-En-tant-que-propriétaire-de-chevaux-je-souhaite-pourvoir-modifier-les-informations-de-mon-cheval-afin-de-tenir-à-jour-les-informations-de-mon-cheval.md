# Description, intérêt et objectif
J'ai des informations sur le cheval, je veux pourvoir les introduire dans sa fiche d'identité qui a déjà été créer dans une autres users stories via un formulaire. Ce formulaire apparaitra par le biais d'un bouton modifier et sera sauvegarder par un bouton. Ce qui permettra de modifier la DB et les informations sur le cheval dans sa fiche.

# Critères d'acceptation
Les informations doivent être modifiées dans la DB et qui modifiera les informations de la fiche sur le cheval.

## Validations fonctionnelles spécifiques à la US
Lorsque le propriétaire du cheval cliquera sur le bouton, il est redirigé vers un formulaire.
Il encode les informations qu'il veut modifier.
lorsqu'il cliquera sur le bouton pour sauvegarder les informations, cela devra changer dans la DB et sur la fiche du cheval.

## Validations génériques

Nom | OK
--- | ------------- 
La US est couverte par plusieurs tests unitaires, et tous les tests passent|  
Le taux de couverture de test de la US est de min XX %|  
Le client a testé lui-même la US et l'a validée|  
Au moins un autre développeur a fait une "review de code"|  
Le code de la US est déployé sur la branche production|  
La documentation de la US est réalisée|  

# Apparence / Layout
## Emplacement
Le bouton "modifier" sera placer sur chaque fiche de cheval

### Maquettes
![Capture d’écran 2023-03-01 202452](https://user-images.githubusercontent.com/114523210/222244526-d4d51d26-ec35-4a91-8cf2-fb4b1955e105.png)
![bbd](https://user-images.githubusercontent.com/114523210/222245971-4eab8bc0-7712-49c6-b531-01a96a9fd0ac.png)


# Dépendances techniques
## Prérequis
- User storie n°....
- User storie n°....
- User storie n°....

## Impact sur la DB
Impact de la DB en lecture et en écriture sur la table des chevaux
Nom de la Table:?

# Découpage en tâches
1. Le bouton modifier renvoie a un formulaire
2. Avoir tous les choix et possibilités d'écrire et de modifier les informations
Par écriture, choix déroulant
3. Sauvegarder les informations
4. modifier la DB
5. Vérifier que les informations de modifie bien dans la fiche du cheval