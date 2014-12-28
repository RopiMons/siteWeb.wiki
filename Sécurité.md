# La sécurité sur le site

Voici les aspects liés à la sécurité du site Internet

## Philosophie de la sécurité sur le site Internet

La philosophie est basée sur 4 types d'action chacune à deux niveaux d'autorisation (Groupe ou propriétaire). Les 4 actions possibles sont **View**, **Edit**, **Delete**, **Add**. 

Il existe 4 groupes d'utilisateurs : **Administrateur** (niveau **9**), **Commerçant** (niveau **6**), **Membre** (niveau **3**), et **Utilisateur non identifié** (niveau **0**)

A chaque action, la fonction VerifConnection() définie dans incluces/class.user.php est sollicité et détermine si l'utilisateur courant ou son groupe peux accéder à la ressource désirée.