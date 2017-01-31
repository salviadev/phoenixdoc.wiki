# Installation et paramétrage
Dans la mise en place du bus, on fait une installation et un paramétrage (routes et service log)

## Installation du Bus
Pour installer le Bus, il faut récupérer d'abord ses sources : 
* Par git : 
```javascript
git clone https://salvia.visualstudio.com/DefaultCollection/PhenixAdmin/_git/PhenixBusServer
// En ligne de commandes
```
* Par répertoire partagé : [\\serpsalmilfile1\RDPRODUITS\Phenix\Livraison\SERVICES\Bus](). On décompresse la version choisie représentant le source.

Ensuite, il faut se positionner dans le répertoire de sources récupérés et installer les dépendances :

```javascript
cd PhenixBusServer
npm install
// En ligne de commandes
```


## Paramétrage
Le paramétrage consiste à définir des routes et à configurer le service de logs. Il y a un seul fichier de configuration nommé `rules.json` (un fichier json). Le fichier se trouve à la racine du bus.

```javascript
{
  "routes": [], // une liste de routes (une route = objet)
  "logService": {} // service du log
}
```
**PhenixBusServer/rules.json**

* Une route : c'est un objet qui peut avoir les propriétés ci-dessous. Toutes ou quelques unes.

```javascript

{
  "name": "nom_du_route",
  "routePattern": "*/sms/*", // Route prise si l'uri d'une requête au bus contient sms
  "regex": "^\/", // Premier / rencontré dans l'uri
  "replace": "/data/mdr/", // Remplace le résultat obtenu à partir de la propriété regex par /data/mdr/ dans l'uri
  "hostname": "http://xxxxxxxxxxx", // Machine sur laquelle il faut redirigé la requette (default = localhost)
  "needAuth": false, // Ne nécessite pas une authentification (default = true)
  "uriModuleAdmin": "/data/PhenixAdmin/odata/Authentif" // L'utiliser au lieu de regex et replace si on ne veut pas se contenter juste d'un seulement remplacement de l'uri.
}

```

**Autres options de routes :** des options pour une route de session

```javascript
{
  "name": "sessionService",
  "routePattern": "*/authentif/api/session", 
  "uriModuleAdmin": "/data/PhenixAdmin/odata/Authentif",
  "dureeSessionEnMin": "120", // Durée de session en minutes
  "simulateAuthentif": true // Pour simuler l'authentification
}
```

**Remarque :**
Si needAuth = true pour une route, il faut obligatoirement avoir une route pour le service d'authentification.


* service log : c'est un objet qui peut avoir les propriétés ci-dessous. Toutes ou quelques unes.

```javascript
{
  "logService": {
    "logInDB": true, // Activation du log
    "logProxy": true, // Logger tous les requêtes d'activités
    "logAuth": true, // Logger tous les requêtes d'authentification
    "logBodyReq": false, // Logger le body des requêtes
    "uriServiceLogProxy": "/data/mdr/appLogs/odata/Activites", // L'uri du service log d'activités
    "uriServiceLogAuth": "/data/mdr/appLogs/odata/Authentif", // L'uri du service log d'authentification
    "MaxTailleBodyToLog": 1000 // Logger le body de la requête si sa taille ne dépasse pas cette valeur
  }
}
```

**************************** EXEMPLES ************************************
```javascript
{
  "routes": [
    {
      "name": "routes",
      "routePattern": "*/*",
      "regex": "^\/",
      "replace": "/bus/",
      "hostname": "http://xxxxxxxxxxxx",
      "needAuth" :  false
    }
  ],
  "logService": {
    "logInDB": true,
    "logProxy": true,
    "logAuth": true,
    "logBodyReq": false,
    "uriServiceLogProxy": "/data/mdr/appLogs/odata/PFActivites",
    "uriServiceLogAuth": "/data/mdr/appLogs/odata/PFAuthentif"
  }
}
```

Exemple de bus qui sert uniquement de proxy pour un autre bus sur http://xxxxxxxxxx mais qui logue


```javascript
{
  "routes": [
    {
      "name": "Mediateur preferences",
      "routePattern": "*/perso/*",
      "regex": "^\/perso/",
      "replace": "/perso/"
    },
    {
      "name": "ChangePassword",
      "routePattern": "*/authentif/api/ChangePwd",
      "uriModuleAdmin": "/data/PhenixAdmin/api/ChangePwd"
    },
    {
      "name": "sessionService",
      "routePattern": "*/authentif/api/session",
      "dureeSessionEnMin": "120",
      "checkExpirationIntervalEnMin": "120",
      "uriModuleAdmin": "/data/PhenixAdmin/odata/Authentif"
    },
    {
      "name": "ResetPWD",
      "routePattern": "*/authentif/api/ResetPwd",
      "regex": ".*\/authentif/api/ResetPwd",
      "replace": "/data/OOBServer/api/ResetPwd",
      "needAuth": false
    },
    {
      "name": "metadata",
      "routePattern": "*/\\$metadata*",
      "regex": "^\/",
      "replace": "/data/mdr/",
      "needAuth": false
    },
    {
      "name": "metadata",
      "routePattern": "*/\\$metadata*",
      "regex": "^\/",
      "replace": "/data/mdr/",
      "needAuth": false
    },
    {
      "name": "sms",
      "routePattern": "*/sms/*",
      "regex": "^\/",
      "replace": "/data/mdr/"
    },
    {
      "name": "OOB",
      "routePattern": "*/OOB/*",
      "regex": "^\/OOB/",
      "replace": "/data/"
    },
    {
      "name": "SuperAdmin",
      "routePattern": "*/SuperAdmin/*",
      "regex": "^\/",
      "replace": "/data/PhenixAdmin/"
    },
    {
      "name": "FP1",
      "routePattern": "*/fp1/*",
      "regex": "^\/",
      "replace": "/data/mdr/"
    },
    {
      "name": "SData SDVersion",
      "routePattern": "*/SDVersion*",
      "regex": "^\/",
      "replace": "/data/"
    },
    {
      "name": "meta SData",
      "routePattern": "*/SData/meta/*",
      "regex": "^\/",
      "replace": "/data/"
    },
    {
      "name": "mediateur SData",
      "routePattern": "*/SData/mediateur/*",
      "regex": "^\/",
      "replace": "/data/"
    },
    {
      "name": "MDR SData",
      "routePattern": "*/SData/*",
      "regex": "^\/",
      "replace": "/data/mdr/"
    }
  ],
  "logService": {
    "logInDB": true,
    "logProxy": true,
    "logAuth": true,
    "logBodyReq": false,
    "uriServiceLogProxy": "/data/mdr/appLogs/odata/PFActivites",
    "uriServiceLogAuth": "/data/mdr/appLogs/odata/PFAuthentif"
  }
}
```
Exemple de bus qui gère plusieurs routes de plusieurs services et qui logue toutes les requêtes.


*******
[Back to BUS](./BUS)