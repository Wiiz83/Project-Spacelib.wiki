* RMI = Remote Method Invocation (appel de méthodes à distance)
* RMI est basé sur IP, TCP, JRMP (pour Java Sun), RMI-IIOP (interopérabilité CORBA)

## Présentation 
Le but de RMI est de permettre l'appel, l'exécution et le renvoi du résultat d'une méthode exécutée dans une machine virtuelle différente de celle de l'objet l'appelant. Cette machine virtuelle peut être sur une machine différente pourvu qu'elle soit accessible par le réseau.

La machine sur laquelle s'exécute la méthode distante est appelée serveur.

L'appel coté client d'une telle méthode est un peu plus compliqué que l'appel d'une méthode d'un objet local mais il reste simple. Il consiste à obtenir une référence sur l'objet distant puis à simplement appeler la méthode à partir de cette référence.

La technologie RMI se charge de rendre transparente la localisation de l'objet distant, son appel et le renvoi du résultat.

En fait, elle utilise deux classes particulières, le stub et le skeleton, qui doivent être générées avec l'outil rmic fourni avec le JDK.

Le stub est une classe qui se situe côté client et le skeleton est son homologue coté serveur. Ces deux classes se chargent d'assurer tous les mécanismes d'appel, de communication, d'exécution, de renvoi et de réception du résultat.

## Fonctionnement 
Le développement coté serveur se compose de :
* La définition d'une interface qui contient les méthodes qui peuvent être appelées à distance
* L'écriture d'une classe qui implémente cette interface 
* L'écriture d'une classe qui instanciera l'objet et l'enregistrera en lui affectant un nom dans le registre de noms RMI (RMI Registry)

Le développement côté client se compose de :
* L'obtention d'une référence sur l'objet distant à partir de son nom
* L'appel à la méthode à partir de cette référence
* Enfin, il faut générer les classes stub et skeleton en exécutant le programme rmic avec le fichier source de l'objet distant.

Pour l'échange de données, RMI utilise le procédé de sérialisation (voir partie "Sérialisation").

## Objectifs
- Simple (les aspects réseau sont transparents),
- Développement d'une couche métier,
- Architecture n-tiers,
- Mise en place de bus logiciels,

## Inconvénients
- Technologie supportée uniquement par Java aussi bien du côté client que serveur. Elle ne peut donc pas être utilisée pour réaliser un serveur métier multi-plateforme. Les différents ponts logiciels vers CORBA ou DCOM réduisent un peu cet inconvénient. De plus, il faut il faut vérifier que tous les clients et tous les serveurs possèdent la même version.
- Lenteur relative de cette technologie due notamment à la sérialisation des paramètres

## Sérialisation
La sérialisation d'un objet permet d'envoyer dans un flux les informations sur la classe et l'état d'un objet pour permettre de le récréer ultérieurement. Ces informations permettent de restaurer l'état de l'objet même dans une classe différente qui dans ce cas doit être compatible. Elle permet donc de transformer l'état d'un objet pour permettre sa persistance en dehors de la JVM ou de l'échanger en utilisant le réseau.

![](https://www.jmdoudoux.fr/java/dej/images/serialisation001.png)
