### SpaceLib (Gestion centralisée du SI) : Application d'entreprise
* Spacelib-ejb : 
  * C'est le back office de la banque
  * Contient les différents beans d’entité et de service = **composants métiers**
  * Définition des classes d'entités, implémentation des services 
  * La structure des paquetages (packages java) est la suivante :
    * entities : contiendra l’ensemble de nos EJB Entity, représentant notre modèle de données persistant
    * repositories : contiendra l’ensemble de nos EJB Facade d’entités, responsables de la manipulation du modèle de données persistant
    * business : contiendra nos EJB Session métiers, responsables des traitements métiers de notre application (EJB qui manipulent les EJB Facade)
    * services : contiendra nos EJB Session exposant nos services métiers selon le rôle des utilisateurs (EJB qui manipulent nos EJB Session métiers)
* Spacelib-ear : 
  * Configurations pour la génération
  * Sert d'assembleur, permet de générer un fichier .ear contenant à la fois MIAGEBank-ejb et MIAGEBank-web
  * C’est ce fichier qui sera déployé sur le serveur d’application Glassfish
  * Permet également de décrire des ressources disponibles pour notre application d’entreprise
* Spacelib-web : 
  * Contient l’exposition de services web avec une API REST (et optionnellement d’une appli. Web) aux clients finaux
  * Contient l'application web, à savoir nos services web, nos servlets ou encore nos ressources web (site internet par exemple)

### SpaceLibShared : Communs à tous les projets
* Comprend les éléments partagés entre les projets clients lourds et le projet d’entreprise (interfaces Remote par exemple)
* Ce projet est à inclure comme dépendance aux projets qui en ont l’utilité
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