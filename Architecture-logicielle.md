### SpaceLib (Gestion centralisée du SI) : Application d'entreprise
* Spacelib-ejb : Définition des classes d'entités, implémentation des services
  * C'est le back office de la banque
  * Contient les différents beans d’entité et de service = **composants métiers**
  * La structure des paquetages (packages java) est la suivante :
    * entities : contiendra l’ensemble de nos EJB Entity, représentant notre modèle de données persistant
    * repositories : contiendra l’ensemble de nos EJB Facade d’entités, responsables de la manipulation du modèle de données persistant
    * business : contiendra nos EJB Session métiers, responsables des traitements métiers de notre application (EJB qui manipulent les EJB Facade)
    * services : contiendra nos EJB Session exposant nos services métiers selon le rôle des utilisateurs (EJB qui manipulent nos EJB Session métiers)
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