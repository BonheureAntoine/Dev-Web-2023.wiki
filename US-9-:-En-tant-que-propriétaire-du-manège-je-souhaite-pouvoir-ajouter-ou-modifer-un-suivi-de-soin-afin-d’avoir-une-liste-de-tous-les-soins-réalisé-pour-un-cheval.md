# Description, intérêt et objectif
Lorsque le cheval a subi une intervention médicale, un vaccin, ou tout autre événement relatif à sa santé, le propriétaire souhaite pouvoir l'ajouter à une liste de suivi de santé. Il veut aussi par la suite être capable de les modifier

L'objectif est de permette au propriétaire d'avoir un suivi plus simple de la santé des chevaux qu'il doit gérer

# Critères d'acceptation
* L'utilisateur est redirigé vers un formulaire lorsque qu'il appuie sur le bouton "+" se trouvant en dessous de la liste des antécédents médicaux du cheval ou lorsqu'il clique sur un antécédent particulier. 
* S'il s'agit d'une modification, le formulaire est déjà prérempli avec les données précédentes.
* Lorsque l'on return le formulaire, l'antécédent médical est ajouté à la base de données. S'il s'agissait d'une modification d'une d'un des antécédent, l'antécédent est modifié dans la base de données.

# Apparence / Layout
## Emplacement
[Expliquer comment atteindre cette fonctionnalité en termes de navigation, de connexion, ...]

### Maquettes
![Maquette Basique (paint) - Copie](https://user-images.githubusercontent.com/93406828/222247305-ac51ac3c-ac76-4619-99b5-3a4186924f72.png)

# Dépendances techniques
## Prérequis
US3: Affichage de la page du cheval

## Impact sur la DB
Ecriture sur la DB pour l'ajout d'un des antécédent médical

Lecture et écriture sur la DB pour une modification d'un des antécédent médical

# Découpage en tâches
Tâche 1 Création du formulaire

Tâche 2 Requête vers la base de données

Estimation du temps de réalisation 3-4h