### A. Création du projet partagé SpacelibShared

1. Dans Netbeans, créez un nouveau projet Maven « Java Application » dont l’artefact sera SpacelibShared. Ce projet contiendra par la suite les différentes interfaces communes aux clients lourds et aux back office.

![](https://image.noelshack.com/fichiers/2018/17/6/1524948063-1.png)
![](https://image.noelshack.com/fichiers/2018/17/6/1524948063-1-5.png)

### B. Création du projet d’entreprise Spacelib

1. Dans Netbeans, créez un nouveau projet Maven d’application d’entreprise Spacelib : Menu « file » -> « New project » -> « Maven » -> « Enterprise Application ».
![](https://image.noelshack.com/fichiers/2018/17/6/1524948063-2.png)
![](https://image.noelshack.com/fichiers/2018/17/6/1524948063-3.png)

2. Demandez à Netbeans la création des modules (projets) EJB (Back Office) et Web (Servlets), ainsi que du module d’assemblage (ear)
![prout](https://image.noelshack.com/fichiers/2018/17/6/1524948063-4.png)

3. Ajoutez l’artefact SpacelibShared comme dépendance du projet Spacelib : par héritage de projets maven, les projets Spacelib-web et Spacelib-ejb auront accès à cette dépendance (n’oubliez pas de compiler une première fois SpacelibShared pour pouvoir l’ajouter comme dépendance). 
![](https://image.noelshack.com/fichiers/2018/17/6/1524948063-5.png)

4. Supprimez le cas échéant la classe d’exemple « NewSessionBean » de votre projet Spacelib-ejb.

### B. Création d’une base de données pour le back office

1. Pour créer une base de données dans ce SGBD JavaDB intégré à NetBeans, Allez dans l’onglet « Services » de Netbeans, déroulez le menu « Databases » puis créez une nouvelle base de données dans le SGBD JavaDB (Clic droit sur « Java DB » -> « Create Database ».
![](https://image.noelshack.com/fichiers/2018/17/6/1524948515-1.png)

2. Choisissez un nom pour votre base de données ainsi qu’un couple user/password pour vous y connecter.

### C. Création du fichier de configuration Glassfish

1. Dans le projet Spacelib-ear, créez une nouvelle source de données (Clic droit sur le projet -> « New... » -> « Glassfish » -> « JDBC Resource »).

2. Demandez à créer un nouveau pool de connexions JDBC.

3. Choisissez le nom JNDI de votre source de données (donc le nom dans l’annuaire du serveur d’application par lequel votre source sera disponible) à votre convenance (le nom doit débuter par « jdbc/ » par respect des standards) puis cliquez sur "Next".
![](https://image.noelshack.com/fichiers/2018/17/6/1524949478-2.png)

4. Il n’est pas nécessaire d’ajouter des propriétés additionnelles à votre source de données (proposées par l’interface suivante dans l’assistant de création de Netbeans).

5. Concernant votre pool de connexions, donnez-lui également un nom explicite. Choisissez de configurer ce pool automatiquement, d’après la connexion existante par défaut dans Netbeans au SGBD JavaDB.
![](https://image.noelshack.com/fichiers/2018/17/6/1524949478-3.png)

6. Vérifiez dans l’interface suivante que les informations soient correctes. Pour cette interface comme pour la suivante, il n’est normalement pas nécessaire de changer les informations fournies par l’assistant.

7. Un fichier glassfish-resources.xml doit avoir été créé dans le dossier META-INF de votre projet Spacelib-ear (accessible dans le projet sous Netbeans via « Other Sources » -> « application » -> « META-INF »). N’hésitez-pas à consulter (SANS MODIFIER) ce fichier pour votre culture personnelle...

### D. Création des packages de Spacelib 

1. Créer le package "entities" qui contiendra l’ensemble de nos EJB Entity, représentant notre modèle de données persistant

2. Créer le package "repositories" qui contiendra l’ensemble de nos EJB Facade d’entités, responsables de la manipulation du modèle de données persistant

3. Créer le package "business" qui contiendra nos EJB Session métiers, responsables des traitements métiers de notre application (EJB qui manipulent les EJB Facade)

4. Créer le package "services" qui contiendra nos EJB Session exposant nos services métiers selon le rôle des utilisateurs (EJB qui manipulent nos EJB Session métiers)

### E. Création des entités et modèle de données en BD

2 possibilités : 
* Concevoir d’abord la BD et la créer en SQL (Cf cours BD) puis créer automatiquement les classe à partir du schéma SQL (Clic droit sur le paquetage où doivent être créer les entités -> « New » -> « Persistence » -> « Entity Classes from Database »)
* Concevoir d’abord les entités en Java puis générer la BD automatiquement (au déploiement de l’application sur le serveur). Pour cela on va créer des EJB de type Entity (Clic droit sur le paquetage où doivent être créer les entités -> « New » -> « Persistence » -> « Entity Class »), ajouter leurs attributs, les getter/setters et les liens entre entités.

**Nous choisirons la deuxième possibilité pour notre projet**

![](https://image.noelshack.com/fichiers/2018/17/7/1524990370-4.png)

1. Saisissez le nom de l'entité puis cliquez sur "Next"

![](https://image.noelshack.com/fichiers/2018/17/7/1524990370-5.png)

2. L’assistant vous propose de lui donner un nom à votre convenance, et vous invite à saisir la source de données définie précédement via son adresse JNDI. Si l’assistant ne vous la propose pas, saisissez-la sous la forme « java:app/{votreNomJNDI} » (ex. : « java:app/jdbc/miageBankDataSource ») **directement dans le champ** !

![](https://image.noelshack.com/fichiers/2018/17/7/1524990370-6.png)

3. À ce terme, vous devriez au moins avoir créé l’ensemble de vos EJB entity dans votre projet MIAGEBankejb.

![](https://image.noelshack.com/fichiers/2018/17/7/1524990370-7.png)

### F. Création des façades des entités

Nous allons créer automatiquement nos squelettes de façades pour chaque entité. Netbeans peut générer les squelettes des façades pour chaque entité.

1. Pour cela : clic droit sur le package où doivent être créés les fichiers -> « New » -> « Session Beans For Entity Classes... ».

2. Via l’assistant, choisissez l’ensemble des entités pour lesquelles générer des façades.
![](https://image.noelshack.com/fichiers/2018/17/7/1524991052-8.png)

3. Puis choisissez de créer également des interfaces locales pour injecter nos façades dans d’autre EJB du même projet
![](https://image.noelshack.com/fichiers/2018/17/7/1524991052-9.png)
![](https://image.noelshack.com/fichiers/2018/17/7/1524991052-10.png)

4. Complétez les classes façades générées afin de supporter vos besoins dans vos traitements métiers (getters/setters, méthodes créditer/débiter sur un compte...). Il ne s’agit pas de réaliser ici les traitements métiers, mais uniquement le support à la persistance.

### G. Création des services métiers

Chaque objet métier sera représenté par un Session Bean (muni de son interface Locale uniquement).

1. Faire un clic droit sur le package "business" de Spacelib-ejb, puis "New" -> "Session Bean" puis cliquez sur "Next"

![](https://image.noelshack.com/fichiers/2018/17/7/1524991664-11.png)

2. Attention, il y a deux possibilités en fonction du type de client qui va utiliser ce service métier : 

* Si l'objet métier est destiné à être utilisé par un client lourd (via RMI) alors l'interface doit être **Remote** et placée dans SpacelibShared :  

![](https://image.noelshack.com/fichiers/2018/17/7/1524991664-13.png)

* Si l'objet métier est destiné à être utilisé par un client web (via SOAP ou REST) alors l'interface doit être **Local** et placée dans Spacelib-ejb :   

![](https://image.noelshack.com/fichiers/2018/17/7/1524991664-12.png)

### H. Création de l'exposition des services

Nous allons maintenant développer les classes représentant les services offerts aux consommateurs de service.

**Cas d'une exposition pour une application lourde distante**

Dans ce cas, nous allons utiliser (de façon transparente) RMI pour faire communiquer nos clients avec le serveur d’application hébergeant notre backoffice. Pour ce faire, nous devons exposer notre interface de service comme « Remote ». Cette contrainte impose de partager des éléments entre les projets Client et Serveur, via le projet SpacelibShared.

Sur le même principe que les Session Beans de type « Local », créez les Sessions Bean correspondant aux services exposés au collaborateur et au DAB, en choisissant, pour chacun d’entre eux, la création d’une interface « Remote », à générer dans votre projet SpacelibShared.

![](https://image.noelshack.com/fichiers/2018/17/7/1524992604-14remote.png)

Cette opération, créera l’interface ServicesAdmin dans le package services du projet SpacelibShared mais son implantation dans le package services du projet Spacelib-ejb.

**Cas d'une exposition pour une application légère (web)**

Les applications légère (utilisation via les Servlets ou Web Services) vont être hébergées dans le projet Spacelib-web, assemblé avec Spacelib-ejb dans Spacelib-ear, et donc déployées sur le même serveur d’applications (même JVM). Il n’est donc pas nécessaire d’utiliser des interfaces « Remote » pour vos EJB de services utilisées par ces applications.

Ainsi, créez et codez l’EJB Session de service muni de son interface locale pour les clients finaux.

![](https://image.noelshack.com/fichiers/2018/17/7/1524992604-14local.png)

### I. Création de l'application web 

1. Ajoutez l’artefact Spacelib-ejb comme une dépendance de votre projet Spacelib-web avec un scope « provided ».

2. Dans "Spacelib-web", créer le webservice souhaité. Pour cela, clic droit sur le dossier "Web Services" -> New -> Web Service. Donnez lui un nom puis cliquez sur "Create Web Service From Existing Session Bean" et sélectionnez le Session Bean métier destiné à exposer les services du futur utilisateur (exemple : "ServicesMecanicienLocal"). Puis cocher l'option "Implement Web Service as Stateless Session Bean".

ATTENTION: Si les méthodes de votre classe de services web peuvent retourner des instances de classes que vous avez vous-même définies (ex. : Position), seuls les attributs possédant un setter seront exposés au client !

![](https://image.noelshack.com/fichiers/2018/17/7/1525006127-1.png)

3. Création d'une application web pour les futurs utilisateurs : New Project -> Maven -> Web Application. Donnez lui un nom et laissez le reste par défaut. Ensuite, créer 2 packages "controller" et "model".

4. Dans cette application web, créer web service client. Pour cela, clic droit sur le projet, New -> "Web Service Client". Cliquez sur "Browse" au niveau de "Project" puis sélectionnez le web service créé à l'étape 2. Créer ce web service client dans le package "model".

5. Toujours dans l'application web, créer une nouvelle JSP "index.jsp" à la place de "index.html". Pour cela, clic droit sur le dossier "Web Pages" -> New -> JSP.

6. Toujours dans l'application web, création d'une servlet. Clic droit sur le package "controller" -> New -> "Servlet". Donnez lui un nom et laissez le reste par défaut. Cette servlet sera appelé par une JSP et appelera à son tour un ou plusieurs méthode du web service. Ceci aura pour conséquence la manipulation des entités de notre SI.

7. Dans la JSP, il est possible d'appeler soit directement des méthodes du webservice soit des méthodes de la servlet :
```java 
<%
// méthode de la servlet
out.println(DebutRevision.getStuff());

// méthode du web service
WebServicesMecanicien_Service service = new WebServicesMecanicien_Service();
WebServicesMecanicien port = service.getWebServicesMecanicienPort();
out.println(port.toto());
%>
```
