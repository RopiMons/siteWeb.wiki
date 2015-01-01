# La sécurité sur le site

Voici les aspects liés à la sécurité du site Internet

## Philosophie de la sécurité sur le site Internet

### Qui sont les utilisateurs du site Internet ?
Il existe 4 groupes d'utilisateurs : **Administrateur** (Authentifié - niveau **9**), **Commerçant** (Authentifié - niveau **3**), **Membre** (Authentifié - niveau **1**), et **Utilisateur non identifié** (Pas Authentifié - niveau **0**)

### Que peuvent faire ces utilisateurs ?
La philosophie est basée sur 4 types d'action chacune à deux niveaux d'autorisation (Groupe ou propriétaire de la **Ressource**). Les 4 actions possibles sont **View**, **Edit**, **Delete**, **Add**. 

### Une Ressource ?

Une classe générique vient rentre abstrait la notion de Ressource. En claire, une Ressource sera tout élément logique qui a un propriétaire (Par exemple : un commerce, une adresse, ...).

Pour connaître les éléments pris en charge par la classe Ressource, se référer à [includes/class.ressource.php](https://github.com/RopiMons/siteWeb/blob/master/includes/class.ressource.php)  

### Algorithmique
A chaque action, la fonction `VerifConnection()` définie dans _[includes/class.user.php](https://github.com/RopiMons/siteWeb/blob/master/includes/class.user.php)_ est sollicité et détermine si l'utilisateur courant ou son groupe peux accéder à la ressource désirée.

### Historique
A la livraison des sources du site Internet, ce n'est pas du tout cette philosophie qui a été choisie et pas mal d'issues ont étés ouvertes car les commerçants ne pouvaient accéder à la gestion de leurs commerce, ou changer leurs profil.

### Mesure transitoire
Un audit de chaque page est en cours pour décomposer les actions sur une Ressource selon les 4 actions définie en début de chapitre et que celles-ci fassent systématiquement appel à la vérification des droits avant n'importe quel changement en base de donnée.

* [[Audit de sécurité en cours|Audits]]