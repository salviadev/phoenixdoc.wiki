# Introduction
Service route est un module nodejs qui permet de faciliter le développement de services web : 
* il permet la définition de routes par configuration,
* il permet la génération de la documentation swagger,
* il offre une interface graphique de test intégré.

Ce Wiki est un document permettant de montrer comment l'utiliser.

# Intégration du module dans un projet services web

## Installation du module
Dans le fichier (`package.json`) de dépendances de module, il faut ajouter le module service route :

```javascript

{
 …
 "dependencies": {
    …
    "ServiceRoute": "git+https://salvia.visualstudio.com/DefaultCollection/PhenixAdmin/_git/ServiceRoute#master",
    …
 },
 ...
}

```

Puis l'installer avec la commande `npm install`

## Utilisation du module
### 1. Importer et l'utiliser dans son services web (`server.js`)
L'interface de service route propose deux methodes :
* init(app, config) : c'est la méthode par défaut à utiliser pour faire fonctionner le service route dans son projet. Il vérifie (fichiers, controllers, models, doc swagger), crée les routes, génère la doc swagger et fournit l'interface intégrée.
* test(config, opts?) : Cette méthode sert juste à la vérification (fichiers, contrôleurs, modèles, doc swagger). Il pourrait être utilisé notamment à la compilation. Mais cette partie est déjà fait par la méthode init.


`server.js`
```javascript

import * as express from 'express'
import * as fs from 'fs'
import * as serviceRoute from 'ServiceRoute'

let app = express();
let config: any = JSON.parse(fs.readFileSync("./config.json", 'utf8'));
let port = process.env.port || config.server.port || 1337;

serviceRoute.init(app, config);

app.listen(port, function () {
    console.log("Server started at port %d", port);
});

```

### 2. Fichier de configuration (`config.json`)

```javascript

{
    "name": "Mon server",
    "description": "Mon server xxxxxxx",
    "version": "1.0.0",
    "licence": "Salvia developpement",
    "controllersBaseDir": "resources",
    "modelsBaseDir": "resources",
    "routes": [
        {
            "path": "/api/export", // Uri
            "controller": { // contrôleur de Fonctions
                "get": "exportGET", // Méthode (get) et fonction (exportGET)
                "post": "exportPOST"
            },
            "file": "fichier_controllers_export" // Fichier où sont définies les fonctions exportGET ET exportPOST
        },
        {
            "path": "/odata/User",
            "controller": "User", // Contrôleur de Class
            "file": "user_ctr" // Si file du contrôleur pas défini, file = User.js
        },
        {
            "path": "/api/{entity}", // {} permet de déclarer une variable dans le path
            "controller": "Entity"
        },
        {
            "path": "/api/fichier/rename",
            "controller": {
                "get": "renameGET",
                "post": "renamePost"
            },
            "file": ["renameGET", "renamePOST"] // Dans le cas où les contrôleurs sont séparés
        }
    ],
    "models": ["User"] // Réutilisation de modèles existants
}

```

Une route est composé d'une uri (`path`), d'un contrôleur (`controller`) et d'un ou plusieurs fichiers de contrôleurs (`file`). Dans une path, on peut avoir des variables (`{entity}`). Un controleur : c'est soit une class (`controller: "User"`) ou soit une ou plusieurs fonctions accompagnées de leur methode (GET, POST, PUT, PATCH, DELETE).

* [Logs](./ServiceRoute-logs)

[Back to Home](./)