# Description, intérêt et objectif
J'ai des informations sur le cheval, je veux pourvoir les introduire dans sa fiche d'identité qui a déjà été créer dans une autres users stories via un formulaire. Ce formulaire apparaitra par le biais d'un bouton modifier et sera sauvegarder par un bouton. Ce qui permettra de modifier la DB et les informations sur le cheval dans sa fiche.

# Critères d'acceptation
Les informations doivent être modifier dans la DB et qui modifiera les informations de la fiche sur le cheval.

## Validations fonctionnelles spécifiques à la US
Lorsque le propriétaire du cheval cliquera sur le bouton, il est redirigé vers un formulaire.
Il encode les informations qu'il veut modifier.
lorsqu'il cliquera sur le bouton pour sauvegarder les informations, cela devra changer dans la DB et sur la fiche du cheval.

## Validations génériques

Nom | Pseudo Github | US personnelle décrite | US personelle implémentée 
--- | ------------- | ---------- | -------------- 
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
[Mock-ups, dessins, schémas permettant de comprendre l'apparence et l'agencement des pages web implémentant la fonctionnalité]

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