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
    "controllersBaseDir": "controllers",
    "modelsBaseDir": "models",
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
            "path": "/api/fichier/\\$rename",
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

* Une route est composé d'une uri (`path`), d'un contrôleur (`controller`) et d'un ou plusieurs fichiers de contrôleurs (`file`). 

* Dans une path, on peut avoir des variables (`{entity}`). Attention ! à l'utilisation de mot clé de pattern d'expression régulière (ex : $). La solution est de faire précédé le mot clé par deux backslash (une pour le mot clé et une autre pour le deuxième backslash car le format json considère un backslash comme mot clé).

* Un contrôleur : c'est soit une class (`controller: "User"`) ou soit une ou plusieurs fonctions accompagnées de leur méthode (GET, POST, PUT, PATCH, DELETE).

* Un file : un fichier (`file: "filename"`) ou plusieurs fichiers (`file: ["filename1", "filename2"]`) dans le cas de fonctions séparées dans différents fichiers. Dans le cas d'un contrôleur de type class où file n'est pas défini, son nom sera considéré (`controller: "User"` => `file: "User"`). 

* Un tableau de modèles (`models: ["User"]`) correspondant aux noms de fichiers modèle.

* Si `"controllersBaseDir": "controllers"` et/ou `"modelsBaseDir": "models"` ne sont pas définis les chemins de fichier seront relatives à la racine.

### 3. Contrôleur
Pour un contrôleur, il faut à la fois son implémentation et sa documentation. La documentation est possible dans le même fichier `ts` (ou `js`) que le contrôleur ou dans un fichier `yaml`. Exemples :

* Contrôleur de type fonction :

```javascript

/**
* @swagger
* resourcePath: /export
* description: All export apis
*/

/**
* @swagger
* path: exportGET
* operations:
*      summary: get export json
*      notes: Returns result export
*/
export function exportGET(req: any, res: any){
       res.setHeader('Content-Type', 'application/json');
       res.end('{"x": 2, "y": 5}');
}

```

ou

```yaml

resourcePath: /export
description: All export apis

apis:
- path: exportGET
  operations:
     summary: get export json
     notes: Returns result export

```

* contrôleur de type class

* [Logs](./ServiceRoute-logs)

[Back to Home](./)