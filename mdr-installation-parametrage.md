# Installation et paramétrage
La mise en place d'un serveur MDR nécessite d'avoir installé au minimun MongoDB et éventuellement un autre SGBD pour stocker des bases de modèles (schémas) et des bases de données.
* MongoDB : pour stocker des bases de modèles et éventuellement des bases de données;
* Autre SGBD : éventuellement pour stocker des bases de données.

**Attension ! pour les modèles (schémas), on utilise toujours une base mongoDB**

## Installation du MDR

Pour installer le MDR, on récupère d'abord le source ... On se positionne dans le répertoire de source dans une invite de commandes. En suite, on lance les commandes qui suivent : 
* `npm install`

## Paramétrage
### Création d'une base pour les modèles (schémas)
Dans `mongoDB`, on crée une base pour accueillir nos modèles (schémas) et un utilisateur pour utiliser la base.
* Aide pour créer une base et un utilisateur dans MongoDB : 

```
use banquedb
// Créer une base banquedb dans mongoDB
```

```
db.createUser(
   {
     user: "modeluser",
     pwd: "modeluser",
     roles: [ {role:"dbAdmin", db:"banquedb"} ]
   }
)
// Créer un utilisateur dans mongoDB qui utilise la base "banquedb" avec le rôle "dbAdmin"
```

```
Les rôles :
Database User Roles: read|readWrite
Database Admin Roles: dbAdmin|dbOwner|userAdmin
```

    



 






[Back to MDR](./MDR)