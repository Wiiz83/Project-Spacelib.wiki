Utilisation du SGBD JavaDB, il est intégré à Netbeans avec une interface facile de manipulation, et est également manipulable par Glassfish par défaut.

## Création du modèle de données 
Pour créer le modèle de données et les beans entity correspondant 2 solutions sont possibles :
- Concevoir d’abord la BD et la créer en SQL (Cf cours BD) puis créer automatiquement les classe à partir du schéma SQL (Clic droit sur le paquetage où doivent être créer les entités -> « New » -> « Persistence » -> « Entity Classes from Database »)
- Concevoir d’abord les entités en Java puis générer la BD automatiquement (au déploiement de l’application sur le serveur). Pour cela on va créer des EJB de type Entity (Clic droit sur le paquetage où doivent être créer les entités -> « New » -> « Persistence » -> « Entity Class »), ajouter leurs attributs, les getter/setters et les liens entre entités.

## L'unité de persistance 
Elle permet de faire le lien avec la source de données configurée (**via l'adresse JNDI** du type « java:app/jdbc/miageBankDataSource ») et de configurer le comportement de l’application dans sa gestion de la persistance (ex. : utiliser ou non les transactions, ou (re)créer ou non les tables de la BD au déploiement de l’application).