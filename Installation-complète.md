### A. Création du projet partagé SpacelibShared

1. Dans Netbeans, créez un nouveau projet Maven « Java Application » dont l’artefact sera SpacelibShared. Ce projet contiendra par la suite les différentes interfaces communes aux clients lourds et aux back office.

![](https://image.noelshack.com/fichiers/2018/17/6/1524948063-1.png)
![](https://image.noelshack.com/fichiers/2018/17/6/1524948063-1-5.png)

### B. Création du projet d’entreprise Spacelib

1. Dans Netbeans, créez un nouveau projet Maven d’application d’entreprise Spacelib : Menu « file » -> « New project » -> « Maven » -> « Enterprise Application ».
![](https://image.noelshack.com/fichiers/2018/17/6/1524948063-2.png)

2. Demandez à Netbeans la création des modules (projets) EJB (Back Office) et Web (Servlets), ainsi que du module d’assemblage (ear)
![](https://image.noelshack.com/fichiers/2018/17/6/1524948063-3.png)

![prout](https://image.noelshack.com/fichiers/2018/17/6/1524948063-4.png)

![](https://image.noelshack.com/fichiers/2018/17/6/1524948063-5.png)


3. Ajoutez l’artefact SpacelibShared comme dépendance du projet Spacelib : par héritage de projets maven, les projets Spacelib-web et Spacelib-ejb auront accès à cette dépendance (n’oubliez pas de compiler une première fois SpacelibShared pour pouvoir l’ajouter comme dépendance). 

4. Supprimez le cas échéant la classe d’exemple « NewSessionBean » de votre projet Spacelib-ejb.