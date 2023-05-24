# Description, intérêt et objectif
Le gérant du manège souhaite pouvoir ajouter des chevaux à la liste de chevaux afin de garder la liste à jour.
L'objectif est de créer un bouton d'ajout sur la page affichant la liste de chevaux et de rediriger l'utilisateur vers un formulaire lui permettant d'insérer les information du cheval qu'il souhaite ajouter.

Cette US est importante pour le client car il a besoin de pouvoir ajouter des chevaux à la base de données pour ajouter les chevaux qui arrivent à son manège et pour pouvoir par la suite ajouter ces cheveux à des évènements. 

Les informations pour chaque cheval sont:
* Photo du cheval
* Nom*
* Sexe*
* Date de naissance*
* Race*
* Eleveur
* Robe*
* Hauteur*   (cm)
* Statut*   (élevage, compétition, manège, etc.)
* Besoins médicaux  
*Required

# Critères d'acceptation
* Un bouton d'ajout est présent sur la page affichant la liste de chevaux.
* Le bouton redirige l'utilisateur vers une page "ajout de cheval".
* La page ajout de cheval possède un formulaire et et un bouton retour pour revenir à la liste de chevaux.
* Le formulaire vérifie que les valeurs encodées sont bonnes.
* Lorsque l'on envoie le formulaire, le cheval est créé et est ajouté à la base de donnée.
* Un message indique à l'utilisateur que le cheval a bien été ajouté à la base de données.

## Valeurs attendues pour les champs du formulaire:
* Photo du cheval: type File - Si pas précisé mis à null (renvoie à la base de donnée le nom de l'image dans une string < 500 caractères)
* Nom: type string 1 à 100 caractères
* Sexe: type string "male" ou "female"
* Date de naissance: type string format date (date passée)
* Race: type int (id de la race)
* Eleveur: type int (id de l'eleveur) - Si pas précisé mis à null
* Robe: type int (id de la robe)
* Hauteur: type int plus petit que 300 et pas négatif
* Statut: type string faisant partie de la liste (élevage, compétition, manège, autre)
* Commentaire: type string de 0 à 500.000 caractères

Lorsqu'une donnée invalide est envoyée comme une date de naissance dans le futur le backend renvoie les erreurs et le frontend les affiche a l'user pour qu'il puisse voir quelles informations sont incorrectes et pourquoi elles sont incorrectes.

Note: Cette US ne comprends pas le stockage des images dans la base de données. Voir US26 pour le stockage des images dans la base de données.

## Validations fonctionnelles spécifiques à la US
Lorsque l'utilisateur clique sur le bouton d'ajout de cheval présent dans la page affichant la liste de chevaux, il est redirigé vers la page d'ajout de cheval.  
Lorsque l'utilisateur encode les informations du cheval et soumet le formulaire:  
* Si les informations respectent le format demandé et ne constituent pas un doublon avec la DB la fiche de cheval est ajouté dans la DB, l'utilisateur voit un message lui affichant que le cheval a bien été ajouté à la base de données.  
* Si les informations ne sont pas conformes, une popup d'erreur s'affiche et invite le propriétaire à corriger les informations en mettant en rouge les informations qui ne sont pas correctes.   


# Apparence / Layout
## Emplacement
Lorsque le propriétaire se trouve sur la page listant tout les chevaux, un bouton se trouve en bas à droite de la page avec un symbole "+" permettant de rediriger l'utilisateur sur la page pour ajouter une nouvelle fiche de cheval.

### Maquettes
![image](https://user-images.githubusercontent.com/93406828/226920216-10e4aa3d-b6ec-49dd-97b5-30f045e65611.png)



# Dépendances techniques
## Prérequis
* US12: Page de la liste des chevaux déjà créée
* DataBase table chevaux et table user (pour sélectionner éleveurs/robes/races)

## Utilisation de l'APIn
Requète GET:  
* /api/horse/options  Permet de récupérer la liste des races, éleveurs et robes de chevaux     
 
Requète Post:  
* /api/horse/addHorse  Permet d'ajouter un cheval à la DB   


## Impact sur la DB
Utilisation de la DB en lecture GET pour avoir la liste d'éleveurs de races et de robe.

Utilisation de la DB en écriture avec POST pour ajouter le cheval à la DB




# Découpage en tâches
* Un bouton d'ajout sur page de liste de chevaux
* Redirection de l'utilisateur vers page d'ajout de cheval
* Création de la page d'ajout de cheval avec un formulaire et un bouton retour
* Vérification des valeurs encodées dans le formulaire
* Message d'erreur si mauvais encodage des valeurs
* Cheval est ajouté à la DB si le formulaire est bien remplis
* Message affiche à l'utilisateur que le cheval a bien été ajouté


Estimation du temps de réalisation: 8h