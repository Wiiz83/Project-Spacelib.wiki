## Nommer les EJB
### Exceptions : 
* "Cannot resolve reference because there are multiple ejbs in the application with the same interface"
* "Cannot resolve reference local ejb-ref"
### Résolution : 
* @EJB(beanName = "NomDeClasse") 
### Sources : 
* https://stackoverflow.com/questions/41007692/ejb-cannot-resolve-reference-because-there-are-multiple-ejbs-in-the-application
* https://stackoverflow.com/questions/40318924/cannot-resolve-reference-local-ejb-ref