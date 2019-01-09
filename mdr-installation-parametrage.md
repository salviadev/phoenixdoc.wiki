# Installation et paramétrage
La mise en place d'un serveur MDR nécessite d'avoir installé au minimun un SGBD pour stocker des bases de modèles (schémas) et éventuellement des bases de données. 

* **Base de données supportés** : Le MDR supporte les bases de données des SGBD tels que MongoDB, SQL Server et PostgreSQL. On utilise toujours une base de données avec un utilisateur.

* **Création d'une base pour les modèles (schémas)** : On a besoin d'une base de données et un utilisateur pour stocker les modèles (schémas). La base va servir de stocker tous `les modèles (schémas) de tous les namespaces du MDR`. On peut utiliser n'importe quelle base supportée par le MDR.


* **Création d'une base pour les données** : Pour stocker les données, on peut utiliser n'importe quelle base supportée par le MDR. L'importance pour ce cas aussi, c'est de créer une base de données et un utilisateur pour l'utiliser. `Une base de données pour chaque namespace`.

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

## 1. Installation du MDR

Pour installer le MDR, on récupère d'abord le source par un répertoire partagé : [\\\serpsalmilfile1\RDPRODUITS\Phenix\Livraison\SERVICES\MDR](). Puis, on décompresse la version choisie représentant le source.


## 2. Paramétrage
Dans la racine de src récupéré du MDR, il y a un fichier de paramétrage au format json nommé `config` à modifier. Dans ce fichier, on y configure le port de connexion du MDR et les bases de données des namespaces. 

```javascript
{
    "http": {
        "port": 7000
    },
    "namespaces": {
        "$admin": {
            "storage": {
                "type": "mongodb", // Type de base MongoDB, par défaut sur disque ("disk")
                "connect": {
                    "database": "modelsdb", // Nom de base
                    "user": "modeluser", // Login de l'utilisateur
                    "password": "modeluser" // Mot de passe de l'utilisateur
                }
            }
        },
        "banque": {
            "multiTenant": "shared", // Base de données de type multi-tenants
            "storage": {
                "type": "mssql", // Base Microsoft SQL Server
                "connect": {
                    "database": "banquedb",
                    "user": "salvia",
                    "password": "salvia",
                    "host": "localhost"
                }
            }
        }
    }
}

// Exemple de fichier de config.json
```

* Le namespace `$admin` est un namespace particulié où on paramètre le stockage de modèles (schémas) de tous les namespaces. On y paramètre la base de stockage de modèles.
* Ensuite, vient le paramétrage des namespaces ordinaires. les namespaces peuvent être  sauvegardés en dur dans le 
  fichier config ou bien gérer dynamiquement dans la table mdr_namespaces via l'api --/odata/$namespaces.
  l'api gère la création , la suppression, la modification et le renommage des namespaces .
   
      -- Pour la suppression ou la modification l'url est --/odata/$namespaces('_nameSpace')
      
      -- Pour la création il faut faire un POST --/odata/$namespaces avec l'objet suivant : 
      ```
         {
            "_nameSpace" : "", // string le nom du nameSpace
             "config": {} // objet qui décrit la configuration 
          }
      ```
 
      
  

##### Autres possibilités sur la configuration de données d'une namespace 

```javascript
{
    "multiTenant": "shared", // ou "isolated" ou "none" (isolated => chaque tenant a sa propre base)
    "blobStorage": { type: "disk", path: "./documents" }, // Stocker les blobs sur disk. Par défaut, il sont enregistrés dans la base de données.
    "storage": {
          "type": "mongodb", // ou "mssql" (SQL Server) ou "postgresql" (PostgreSQL). A définir obligatoirement.
          "connect": {
               "database": "banquedb",
               "user": "salvia",
               "password": "salvia",
               "host": "monserveur.com", // ou "server": "monserveur.com" => nom du serveur, par défaut "localhost"
               "port": 9000, // port du serveur, par défaut le port du type de base est prise
               "verbose": true, // Activer l'affichage de log sur le console pour le développeur
               "prefix": "xxx", // Dans le cas multiTenant isolated (préfixe des différentes bases)
               "max": 2000, // type => "postgresql"
               "idleTimeoutMillis": 10000, // type => "postgresql"
               "requestTimeout": 15000, // Délai de demande en ms, type => "mssql"
               "pool": { // type => "mssql"
                    "min": 0, // Nombre minimum de connexions peut y avoir dans la pool
                    "max": 1000, // Nombre maximum de connexions peut y avoir dans la pool
                    "idleTimeoutMillis": 30000 // Temps d'attente avant la fermeture d'une connexion inutilisée
               }
          }
    }
}
```

**Remarques** : 

* Dans le cas d'un namespace avec `blobStorage: "disk"`, les fichiers seront stockés dans le répertoire uploads qui est à la racine du serveur MDR. Un fichier sera stocké sous le nom : `{namespace}/{tenantId}/{entity}_{property}_{id}.{extension}` (ex: banque/1/Image_img_3.png).
* `multiTenant` à `isolated` avec une base de type `postgresql`, `database` est obligatoire donc il faut donner un nom de base qui existe. Les différentes base sont nommées par  `{prefix}_{tenantId}`. Si prefix n'est pas défini alors prefix est égal à `TENANT`.
* Dans `host` (nom du serveur), on peut mettre 'localhost\\SqlExpress' pour se connecter au serveur qui porte le nom "SqlExpress" (dans le cas de plusieurs serveurs sur la machine). Mais aussi, on peut ajouter dans host directement le port ainsi `localhost,8080`.
* Dans une base multi-tenants (multiTenant à shared), pour dire qu'une table en particulier n'est pas multi-tenants, il faut rajouter, à la création du schéma, le propriété multiTenant à "none".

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
    "multiTenant": "none"
}
```
* Valeurs par défaut des paramètres : 
    * MSSQL
       * host : "localhost",
       * port : 1433,
       * requestTimeout: 15000,
       * pool.min : 0,
       * pool.max : 10,
       * pool.idleTimeoutMillis : 30000
    * Postgresql
       * host : "localhost",
       * port : 5432,
       * max : 10,
       * idleTimeoutMillis : 30000
    * MongoDB
       * host : "localhost",
       * port : 27017



## 3. Démarrage du serveur MDR

Pour démarrer un serveur MDR, dans le cas de IIS, il n'y a rien à faire sinon on reste positionner dans la racine du MDR dans une invite de commandes et on lance la commande `node server`.

Avec `node server` si tout se passe bien, on aura le message `MDR server started at port 7000`

## 4. Liens utiles

* [Options de MSSQL](https://www.npmjs.com/package/mssql)
* [Options de PostgreSQL](https://www.npmjs.com/package/pg)
* [Options de MongoDB](https://www.npmjs.com/package/mongodb)



*******
[Back to MDR](./MDR)