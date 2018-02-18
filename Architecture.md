![](https://image.ibb.co/n6rv1S/Sans_titre.png)

### SpaceLib (Gestion centralisée du SI) : Application d'entreprise
Définition des classes d'entités, implémentation des services et exposition d'une API REST

### SpaceLibShared : 
Définition des interfaces des services, exceptions, DTO (data transfer objects) qui sont communs à tous les projets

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