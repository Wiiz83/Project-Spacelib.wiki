![](https://image.ibb.co/n6rv1S/Sans_titre.png)

### SpaceLib (Gestion centralisée du SI) : Application d'entreprise
* Spacelib-ejb : Définition des classes d'entités, implémentation des services
* Spacelib-ear : Configurations pour la génération
* Spacelib-web : Exposition d'une API REST

### SpaceLibShared : Communs à tous les projets
* Définition des interfaces des services
* Exceptions
* DTO (data transfer objects)

### SpaceLibAdmin (CLI - RMI)
* Type : Client lourd 
* Utilisateur : Administrateur de Spacelib
* Fonctionnalités : Création des stations et navettes 

### SpaceLibBornes (CLI - RMI)
* Type : Client lourd 
* Utilisateur : Usagers / Clients
* Fonctionnalités : Réservations instantanées et finalisation des voyages

### SpaceLibMeca (Angular - REST)
* Type : Client web en Angular 
* Utilisateur : Mécaniciens
* Fonctionnalités : Gestion des révisions de navettes

### V2 + V4 : SpaceLibReservations  (Angular - REST)
* Type : Client web en Angular 
* Utilisateur : Usagers / Clients
* Fonctionnalités : Gestion des réservations anticipées

### V3 : SpaceLibTransferts  (Angular - REST)
* Type : Client web en Angular 
* Utilisateur : Conducteurs 
* Fonctionnalités : Gestion des transferts