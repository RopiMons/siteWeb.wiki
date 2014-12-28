# La sécurité sur le site

Voici les aspects liés à la sécurité du site Internet

## Philosophie de la sécurité sur le site Internet

La philosophie est basée sur 4 types d'action chacune à deux niveaux d'autorisation (Groupe ou propriétaire). Les 4 actions possibles sont **View**, **Edit**, **Delete**, **Add**. 

Il existe 4 groupes d'utilisateurs : **Administrateur** (niveau **9**), **Commerçant** (niveau **6**), **Membre** (niveau **3**), et **Utilisateur non identifié** (niveau **0**)

A chaque action, la fonction **(`VerifConnection())** définie dans _[[includes/class.user.php||https://github.com/RopiMons/siteWeb/blob/master/includes/class.user.php]]_ est sollicité et détermine si l'utilisateur courant ou son groupe peux accéder à la ressource désirée.

A la livraison des sources du site Internet, ce n'est pas du tout cette philosophie qui a été choisie et pas mal d'issues ont étés ouvertes car les commerçants ne pouvaient accéder à la gestion de leurs commerce, ou changer leurs profil.

Un audit de chaque page est en cours pour décomposer les actions sur une Ressource selon les 4 actions définie en début de chapitre et que celles-ci fassent systématiquement appel à la vérification des droits avant n'importe quel changement en base de donnée.