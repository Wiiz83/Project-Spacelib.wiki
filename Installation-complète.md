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
