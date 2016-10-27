# Installation et paramétrage
La mise en place d'un serveur MDR nécessite d'avoir installé au minimun MongoDB et éventuellement un autre SGBD pour stocker des bases de modèles (schémas) et des bases de données.
* MongoDB : pour stocker des bases de modèles et éventuellement des bases de données;
* Autre SGBD : éventuellement pour stocker des bases de données.

**Attension ! pour les modèles (schémas), on utilise toujours une base mongoDB**

## Installation du MDR

Pour installer le MDR, on récupère d'abord le source ... On se positionne dans le répertoire de source dans une invite de commandes. En suite, on lance les commandes qui suivent : 
* `npm install`

## Paramétrage
### 1. Création d'une base pour les modèles (schémas)
Dans `mongoDB`, on crée une base de données pour stocker nos modèles (schémas) et un utilisateur pour utiliser la base. `Une bases de données pour stocker tous les modèles (schémas) de tous les namespaces du MDR`.

* Aide pour créer une base et un utilisateur dans MongoDB : 

```
use modelsdb
// Créer une base modelsdb dans mongoDB
```

```
db.createUser(
   {
     user: "modeluser",
     pwd: "modeluser",
     roles: [ {role:"dbAdmin", db:"modelsdb"} ]
   }
)
// Créer un utilisateur dans mongoDB qui utilise la base "modelsdb" avec le rôle "dbAdmin"
```

```
Les rôles :
Database User Roles: read|readWrite
Database Admin Roles: dbAdmin|dbOwner|userAdmin
```

### 2. Création d'une base pour les données
Pour stocker les données, on peut soit utilisé MongoDB ou soit utilisé un autre SGBD (SQL Server ou PostgreSQL). L'importance pour ce cas aussi, c'est de créer une base de données et un utilisateur pour l'utiliser. `Une base de données pour chaque namespace`.


### 2. Configuration du MDR
Dans la racine de src récupéré du MDR, il y a un fichier de paramétrage au format json nommé `config` à modifier. Dans ce fichier, on y configure le port de connexion du MDR et les namespaces. 

```
{
    "http": {
        "port": 7000
    },
    "namespaces": {
        "$admin": {
            "storage": {
                "type": "mongodb",
                "connect": {
                    "database": "modelsdb",
                    "user": "modeluser",
                    "password": "modeluser"
                }
            }
        },
        "banque": {
            "multiTenant": "shared",
            "storage": {
                "type": "mssql",
                "connect": {
                    "database": "banquedb",
                    "user": "salvia",
                    "password": "salvia",
                    "server": "localhost"
                }
            }
        }
    }
}

// Exemple de fichier de config.json
```

* Le namespace `$admin` est un namespace particulié. C'est le namespace où on paramètre le stockage de modèles (schémas) de tous les namespaces. On y paramètre la base de stockage (type et nom de base et login et mot de passe de l'utilisateur)
     * type (mongodb) : type de base MongoDB,
     * database (modelsdb): nom de base,
     * user (modeluser) : login de l'utilisateur,
     * password (modeluser) : mot de passe de l'utilisateur

* Ensuite, vient le paramétrage des namespaces.
     * multiTenant : une base multitenant (pour utiliser le données, on doit connaitre l'identifiant du tenant)
     * type (mssql) : type de base Microsoft SQL Server,
     * database (banquedb): nom de base,
     * user (salvia) : login de l'utilisateur,
     * password (salvia) : mot de passe de l'utilisateur
********



 





*******
[Back to MDR](./MDR)