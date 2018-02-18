Pour permettre à notre application d’entreprise de communiquer à la base de données via le serveur d’application, 2 ressources sont nécessaires à mettre en place dans **MIAGEBank-ear**.

## DataSource
Une DataSource (package javax.sql) est une interface représentant une « source de données ». Cette « source de données » est en fait une simple fabrique de connexions vers la source de données physique. Ce mécanisme, apparu avec JDBC 3.0, est désormais préféré au DriverManager. En général, une DataSource est utilisée (appelée) via JNDI (Java Naming and Directory Interface). Mais, ce n'est pas une obligation, c'est simplement ce qui est le plus couramment rencontré.

Il existe trois grands types d'implémentations pour une DataSource :
- Basiques : ces implémentations produisent des instances de Connection normales, telles que l'on pourrait les obtenir avec DriverManager ;
- **Pool de connexions** : ces implémentations produisent des instances de Connection qui appartiennent à un pool.
- Transactions distribuées : ces implémentations produisent des instances de Connection, qui peuvent être utilisées pour des transactions distribuées. En général, ce type de DataSource utilise aussi les pools de connexions.

Grâce au concept de DataSource : 
- les drivers ne sont plus obligés de s'enregistrer eux-mêmes, comme ils le faisaient avec DriverManager
- les implémentations de DataSource permettent de facilement changer les propriétés des sources de données. Par exemple, il n'est plus nécessaire de modifier du code applicatif lors de changements concernant la base de données, son emplacement physique ou encore un driver
- les instances de Connection fournies par les DataSouce ont des capacités étendues (pool de connexion, transactions distribuées, etc.)

## Le pool de connexions
Un pool de connexions est un mécanisme permettant de **réutiliser les connexions créées**. En effet, la création systématique de nouvelles instances de Connection peut parfois devenir très lourd en consommation de ressources. Pour éviter cela, un pool de connexions ne ferme pas les connexions lors de l'appel à la méthode close(). Au lieu de fermer directement la connexion, celle-ci est « retournée » au pool et peut être utilisée ultérieurement.

De plus, un pool de connexions **décrit comment instancier des connexions** à une BD particulière (host, port, user, mot de passe, driver JDBC, ...) et qui **définit le comportement du pool** (nombre de connexions minimum et maximum...).

La gestion du pool se fait en général de manière **transparente pour l'utilisateur**.

```
//récupération d'une DataSource, via JNDI d'habitude 
DataSource source = (DataSource) ctx.lookup("jdbc/MaDataSource"); 
//récupération d'une connexion du pool 
Connection connection = source.getConnection("user", "password"); 
//utilisation de la Connection 
...   
//on "retourne" la connexion au pool, en la "fermant" 
connection.close();
```

## La ressource JDBC
Permet d’enregistrer un pool de connexions au sein de l’annuaire JNDI du serveur d’application, et donc de le rendre disponible à notre application.

Il est possible de définir ces ressources au sein même du serveur d’application. Dans ce cas, elles sont utilisables par n’importe quelle application déployée sur ce serveur. Toutefois, il est aussi possible de fournir un fichier de configuration dans notre application qui permet au serveur de créer ces éléments à la volée, au déploiement de l’application, et dont la portée sera restreinte à notre application. Nous proposons ici d’employer cette dernière solution.

## JDBC
Fournit une API de **connexion à des SGBDR**, indépendante des SGBD

## JNDI 
Fournit uen API générique de **connexion à des annuaires**, pour rechercher des objets ou des données distants

## Architecture JEE
![](https://www.developpez.net/forums/attachments/p82011d1314429495/java/developpement-web-java/architecture-d-application-jee/j2ee-images-architecture-j2ee.png/)