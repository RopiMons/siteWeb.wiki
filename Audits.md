# Audits de sécurité en cours

## Sommaire
* Pages terminées
    * [[manuels.php|Audits#manuelsphp]]
    * [[mon-compte.php|Audits#mon-comptephp]]
    * [[commerce.php|Audits#commercephp]]
* Pages en cours d'audit
    * [[commerce-ajouter.php|Audits#commerce-ajouterphp]]

## commerce-ajouter.php

[Lien vers la page](https://github.com/RopiMons/siteWeb/blob/master/admin/commerce-ajouter.php)

Cette page présente le formulaire pour créer un nouveau commerce et gère également le stockage en base de donnée de ces informations.

Cette page gère également la page de validation pour les administrateurs des nouveaux commerces.

**Niveau d'accès à la page minimale** : 3 (Commerçant ou administrateur). Cependant en fonction du niveau (3) et >=9 le contenu visible n'est pas le même.

## mon-compte.php

[Lien vers la page](https://github.com/RopiMons/siteWeb/blob/master/admin/mon-compte.php)

Cette page permet de gérer ses informations personnelles utilisées par les administrateurs du site Internet. Cette page gère le traîtement et l'affichage des données.

**Niveau d'accès minimale** : 3 (Commerçant ou administrateur)
Il n'y a pas de différence entre un administrateur ou un commerçant.

**Modifications suites à l'Audit**

* Les requêtes suivantes ont été restreintes à condition de répondre à l'un de de ces deux conditions : Soit être un administrateur soit être logué sous le nom de la personne qui est modifiée.
    * Enregistrement des modifications entrées dans le formulaire
    * Modification du mot de passe
    * Voir les informations personnels via les champs du formulaire

* Toutes les requêtes passent par le [gestionnaire de requêtes](https://github.com/RopiMons/siteWeb/blob/master/includes/class.editeurRequette.php) et par l’[exécution sûre en base de donnée](https://github.com/RopiMons/siteWeb/blob/master/includes/class.saveDB.php)

* Adaptation de la sémantique en vue d'une meilleures lisibilité du code source

## manuels.php

[Lien vers la page](https://github.com/RopiMons/siteWeb/blob/master/admin/manuels.php)

Cette page permet de télécharger les manuels d'utilisations réalisés par McDeb.Com

**Niveau d'accès minimale** : 3 (Commerçant ou administrateur)

**Modifications suites à l'Audit**
/

## commerce.php

[Lien vers la page](https://github.com/RopiMons/siteWeb/blob/master/admin/commerce.php)

Cette page permet d'afficher les commerces propres à l'utilisateur. Les Administrateurs ne peuvent voir que leurs commerces personnels.

**Niveau d'accès minimale** : 3 (Commerçant ou administrateur)

**Modifications suites à l'Audit**

* Les requêtes suivantes ont été restreintes à condition de répondre à l'un de de ces deux conditions : Soit être un administrateur soit être logué sous le nom de la personne qui est modifiée.
    * Vision des commerces liés à une [Ressource](https://github.com/RopiMons/siteWeb/blob/master/includes/class.ressource.php) Personne

* Toutes les requêtes passent par le [gestionnaire de requêtes](https://github.com/RopiMons/siteWeb/blob/master/includes/class.editeurRequette.php) et par l’[exécution sûre en base de donnée](https://github.com/RopiMons/siteWeb/blob/master/includes/class.saveDB.php)

* Adaptation de la sémantique en vue d'une meilleures lisibilité du code source