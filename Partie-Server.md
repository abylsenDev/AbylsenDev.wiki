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

![Architecture](https://drive.google.com/file/d/1yQ2_E7dHI68Lq61OF43Fr4qP3bc4jT-q/view?usp=sharing)
