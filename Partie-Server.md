# INTRODUCTION

Pour l'application Abylsen, il faut un serveur. Grâce à Java et le framework Spring, créer un web service est devenu facile.

Cette application comporte les différentes logiques métier et l'interface avec la base de données. 

Le server communiquera les informations grâce à JSON.

# TECHNOLOGIES UTILISES

Voici les différentes technologies que nous avons intégrées à la solution : 

- [Spring Boot](https://o7planning.org/fr/11267/le-tutoriel-de-spring-boot-pour-les-debutants#a5292673) (MVC) : ce framework permet de créer un serveur avec des controllers, des interceptors... Pourquoi cette technologie ? Connaissant l'ASP.net en C# et devant apprendre le Java, j'ai décidé d'intégrer Spring Boot en MCV car l'architecture de l'application ASP et Spring Boot se ressemblent.

- [Hibernate (ORM)](http://hibernate.org/) : ce framework permet de gérer la couche Base de données - application objet. Pour faciliter la communication entre notre application et la base de données, et pour ne pas écrire de requête SQL dans notre code, l'utilisation d'un ORM est obligatoire. Toute la couche DB est implicite.

- [Jackson](https://github.com/FasterXML/jackson) : cet outil va nous permettre de convertir nos objets en JSON.

# ARCHITECTURE

![Architecture](https://github.com/abylsenDev/AbylsenDev/blob/master/Wiki/Graphs/Server-achitecture.png)

C'est un projet Maven, 
Le GroupId du projet est "AbylsenGroup" et l'artifactId est "AbylsenAp"

L'utilitaire Log4J permet à l'application de gérer l’écriture dans des fichiers "Logs". Ils se trouvent dans ce dossier : C:/AbylsenLog/
Aujourd'hui il n'existe qu'un seul fichier log. Mais le but est de dispatcher les logs dans le bon fichiers. Par exemple tout les logs que les Interceptors écriront, devraient se trouver dans un fichiers "Interceptors.logs". De plus il n'y a pas de gestion de date de logs.

Pour faciliter la programmation, nous avons mis tous les objets qui seront transmis aux clients dans un projet à part. Comme cela nous pourrons alors récupérer tous les objets dans l'applications clients. et les deux partis seront aux courants des changements. 