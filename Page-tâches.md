**Objectif :**

Page de tâches, sur laquelle s’affichent les tâches d'un utilisateur et où les enseignants peuvent créer de nouvelles tâches pour leurs apprenants.

**Questions au client :**

* Quels informations contiennent les tâches ? (Priorité ? Tags ? Ressources ?)
* Quelles modifications possibles une fois crées ?
* Que se passe t'il quand la deadline est dépassée ?

**Composants à développer :**

* tâches
* tâches wrapper
* modale + formulaire création de tâche
* Sidebar (globale)

## User stories

### En tant qu'utilisateur, je veux lire toutes tâches :

Etant sur la page tâches

Alors toutes mes tâches s'affichent, avec leur description et la deadline

### En tant qu'utilisateur, je veux ouvrir le formulaire de création de tâche :

Etant sur la page tâches

Quand je clique sur le bouton "Nouvelle tâche"

Alors une modale s'ouvre avec le formulaire de création de tâche

### En tant qu'utilisateur, je veux créer une tâche pour moi :

Etant sur la modale formulaire de création de tâche

Quand je remplis le formulaire correctement, puis que je clique sur le bouton de confirmation

Alors la modale se ferme, et la nouvelle tâche apparait sur la page tâche

### En tant qu'enseignant, je veux créer une tâche pour des apprenants :

Etant sur la modale formulaire de création de tâche

Quand je remplis le formulaire correctement, j'ajoute les adresses mails / identifiants des étudiants à inviter dans le champ "Invitations", et que je clique sur le bouton de confirmation

Alors la modale se ferme, et la nouvelle tâche apparait sur la page tâche avec les invités

### En tant qu'utilisateur, je veux supprimer une tâche :

Etant sur la page tâches

Quand je clique sur l'icône poubelle d'une tâche et que je confirme

Alors je suis de retour sur la page de tâches, et la tâche a disparu

## Diagramme cas d'usage

![taches-usage drawio](https://user-images.githubusercontent.com/90103156/189531213-1c9aa2fe-558a-4192-81f8-4c17a13f0e89.png)