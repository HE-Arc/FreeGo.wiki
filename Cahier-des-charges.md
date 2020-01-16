# Cahier des charges - FreeGo
## Descriptif
Le but du projet est de créer une application pour l'association [FreeGo](https://www.association-freego.ch/). Elle permettra de voir les aliments disponibles, l'emplacement des FreeGo et leurs horaires d'ouverture sur une carte interactive.

L'application a aussi pour but d'expliquer le fonctionnement de FreeGo.

L'application doit être simple d'utilisation et utilisable sur mobile.

## Demandes du mandant
* Basé sur l'app "Too Good To Go"
* Carte interactive
    * Emplacement des freegos
    * Horaires des freegos
    * Contenus des freegos
* Notifications
* Montrer le fonctionnement de l'association
* Pouvoir ajouter facilement des freegos grâce à un login admin

## Objectifs principaux
* Design responsive
* Carte interactive
    * Emplacement, Horaire et contenu
* Création de comptes utilisateurs
* Gestion des droits utilisateurs
    * Administrateur
    * Propriétaire de freego
    * Consommateur
* Gestion des frigos
    * CRUD contenu d'un Freego
    * CRUD Freego
* Notifications
    * Abonnement à un freego
    * Abonnement à un type de contenu

## Objectifs secondaires
* Vérifier l'intégrité de l'inventaire
* Réservation de contenu
* Signalement de contenu non-conforme aux règles d'hygiène
* Progressive Web App

## Éclaircissements nécessaires
* Est-ce que le retrait de contenu d'un freego est fait par son propriétaire ? Ou est-ce par le consommateur ?
* Même question pour l'ajout de contenu.
* Qui remplit les feuilles d'inventaires ? Le consommateur, le propriétaire ou un membre du comité ?
* Est-ce à la confiance, quelqu'un vérifie ou autre ?
* Est-ce que les notifications concernent un freego particulier ou un type de nourriture ?
* Est-ce que vous attendez une synchronisation entre votre site internet actuel et notre application ?