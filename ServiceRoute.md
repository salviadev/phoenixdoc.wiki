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
### Importer et l'utiliser dans son services web (`server.js`)
L'interface de service route propose deux methodes :
* init(app, config) : c'est la methode par defaut à utiliser pour faire fonctionner service route dans son projet. Il crée les routes, génère la doc swagger et fournit l'interface intégrée.
* test(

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



* [Logs](./ServiceRoute-logs)

[Back to Home](./)