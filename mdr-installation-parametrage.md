# Installation et paramétrage
La mise en place d'un serveur MDR nécessite d'avoir installé au minimun MongoDB pour stocker des bases de modèles (schémas) et éventuellement des bases de données. A la place de mongoDB, on peut éventuellement avoir un autre SGBD pour stocker des bases de données.

**Attension ! pour les modèles (schémas), on utilise uniquement une base mongoDB**

## Installation du MDR

Pour installer le MDR, on récupère d'abord le source par un répertoire partagé : [\\serpsalmilfile1\RDPRODUITS\Phenix\Livraison\SERVICES\MDR](). Puis, on décompresse la version choisie représentant le source. Puis, on se positionne dans le répertoire de source et on lance la commande suivante pour installer les dépendances : 
```
npm install
// En ligne de commandes
```

## Paramétrage
### 1. Base de données
Le MDR supporte les bases de données MongoDB, SQL Server ou PostgreSQL. Quand on utilise une base de données sur n'importe quel SGBD, il faut un utilisateur également pour l'utiliser.

Aide pour créer une base et un utilisateur dans MongoDB : 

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
- Database User Roles: read|readWrite
- Database Admin Roles: dbAdmin|dbOwner|userAdmin
- Cluster Admin Roles: clusterAdmin|clusterManager|clusterMonitor|hostManager
- Backup and Restoration Roles: backup|restore
- All-Database Roles: readAnyDatabase|readWriteAnyDatabase|userAdminAnyDatabase|dbAdminAnyDatabase
- Superuser Roles: root
```

### 2. Création d'une base pour les modèles (schémas)
On a besoin d'une base de données et un utilisateur pour stocker les modèles (schémas). La base va servir de stocker tous `les modèles (schémas) de tous les namespaces du MDR`. On peut utiliser une base de données de n'importe quel SGBD supporté par le MDR (voir ci-dessus).


### 3. Création d'une base pour les données
Pour stocker les données, on peut utiliser n'importe quels SGBD supportés par le MDR. L'importance pour ce cas aussi, c'est de créer une base de données et un utilisateur pour l'utiliser. `Une base de données pour chaque namespace`.


### 4. Configuration du MDR
Dans la racine de src récupéré du MDR, il y a un fichier de paramétrage au format json nommé `config` à modifier. Dans ce fichier, on y configure le port de connexion du MDR et les bases de données des namespaces. 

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

* Le namespace `$admin` est un namespace particulié. C'est le namespace où on paramètre le stockage de modèles (schémas) de tous les namespaces. On y paramètre la base de stockage :
     * type (mongodb) : type de base MongoDB,
     * database (modelsdb): nom de base,
     * user (modeluser) : login de l'utilisateur,
     * password (modeluser) : mot de passe de l'utilisateur

* Ensuite, vient le paramétrage des namespaces ordinaires.
     * multiTenant (shared) : base de données de type multi-tenants,
     * type (mssql) : type de base Microsoft SQL Server,
     * database (banquedb): nom de base,
     * user (salvia) : login de l'utilisateur,
     * password (salvia) : mot de passe de l'utilisateur.

## Démarrage du serveur MDR

Pour démarrer un serveur MDR, on reste positionner dans la racine du MDR dans une invite de commandes et on lance la commande `node server`.

Si tout se passe bien, on aura le message `MDR server started at port 7000`
 
********
## Autres possibilités sur la configuration de données d'une namespace 

```javascript
{
    "multiTenant": "shared", // ou isolated ou "none" (isolated => chaque tenant a sa propre base)
    "blobStorage": "disk", // Stocker les blobs sur disk. Par défaut, il sont enregistrés dans la base de données.
    "storage": {
          "type": "mongodb", // ou "mssql" (SQL Server) ou "postgresql" (PostgreSQL)
          "connect": {
               "database": "banquedb",
               "user": "salvia",
               "password": "salvia",
               "server": "http://monserveur.com", // nom du serveur dans le cas d'une base de type SQL Server ou PostgreSQL, default (localhost)
               "host": "http://monserveur.com", // nom du serveur dans le cas d'une base de type MongoDB, default (localhost)
               "port": 9000, // port du serveur, default (port par défaut du type de base)
               "verbose": true, // Activer le log du serveur
               "prefix": "xxx" // Dans le cas multiTenant isolated
          }
    }
}
```

**Remarques** : 
* Dans une base multi-tenants (multiTenant à shared), pour dire qu'une table en particulier n'est pas multi-tenants, il faut rajouter, à la création du schéma, le propriété _multiTenant à "none".

```javascript
{
    "$schema" : "http://phenix.salviadeveloppement.com/json-schema/mdr-schema.json",
    "name": "Compte",
    "type": "object",
    "title": "Compte",
    "properties": {
        "numero" : { "type": "integer", "title" : "Numéro" },
        "solde": { "type": "number", "format": "money",  "title": "Solde"},
        "libelle" : { "type": "string", "title": "Libellé" },
        "refUser": { "type": "string", "format": "code"}
    },
    "primaryKey": "numero",
    "_multiTenant": "none"
}
```

* Dans le cas d'un namespace avec `blobStorage: "disk"`, les fichiers seront stockés dans le répertoire uploads qui est à la racine du serveur MDR. Un fichier sera stocké sous le nom : `{namespace}/{tenantId}/{entity}_{property}_{id}.{extension}` (ex: banque/1/Image_img_3.png).
* `multiTenant` à `isolated` avec une base de type `postgresql`, `database` est obligatoire. Les différentes base sont nommées par  `{prefix}_{tenantId}`. Si prefix n'est pas défini alors prefix est égal à `TENANT`.



 





*******
[Back to MDR](./MDR)