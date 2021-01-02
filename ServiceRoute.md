# Introduction
Service route est un module nodejs qui permet de faciliter le développement de services web : 
* il permet la définition de routes par configuration,
* il permet la génération de la documentation swagger,
* il offre une interface graphique de test intégré.

Ce Wiki est un document permettant de montrer comment l'utiliser.

# Intégration du module dans un projet services web

## Ajout du module aux dépendances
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
* init(app, config) : c'est la méthode par défaut à utiliser pour faire fonctionner le service route dans son projet. Il vérifie (fichiers, controllers, models, doc swagger), crée les routes, génère la doc swagger et fournit l'interface intégrée. Il attend un objet supportant les verbes http (get, post, put, patch, delete) et la configuration (routes, ...).
* test(config, opts?) : Cette méthode sert juste à la vérification (fichiers, contrôleurs, modèles, doc swagger). Il pourrait être utilisé notamment à la compilation. Mais cette partie est intégrée par la méthode init. Il attend la configuration (routes, ...) et des options (baseDir => default cwd()).


`server.js`
```javascript

import * as express from 'express'
import * as fs from 'fs'
import * as serviceRoute from 'ServiceRoute'

let app = express();
let config: any = JSON.parse(fs.readFileSync("./config.json", 'utf8'));
let port = process.env.port || config.server.port || 1337;

// config.serviceRoute.appContext = {};
serviceRoute.init(app, config.serviceRoute);

app.listen(port, function () {
    console.log("Server started at port %d", port);
});

```

### 2. Fichier de configuration (`config.json`)

```javascript

{
    ...
    "serviceRoute": {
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
                    "get": "exportGET", // "get" (Méthode http) et "exportGET" (fonction)
                    "post": "exportPOST"
                },
                "file": ["exportGetFile", "exportPostFile"] // Contrôleurs séparés dans deux fichiers différents 
            },
            {
                "path": "/odata/User",
                "controller": "User", // Contrôleur de Class
                "model": "User", // Model
                "file": "userFile" // Si file du contrôleur pas défini, file = User.js
            },
            {
                "path": "/api/{entity}", // {} permet de déclarer une variable dans le path
                "controller": "Entity",
                "model": "Entity" // Model
            },
            {
                "path": "/api/fichier/\\$rename",
                "controller": {
                    "put": "Fichier/rename" // "put" (méthode http), "Fichier" (classe) et "rename" (méthode de la classe "Fichier")
                },
                "file": "fichierFile" // Fichier où est défini la classe Fichier
            },
            {
                "path": "/*",
                "controller": {
                    "put": "Proxy/get"
                },
                "proxy": true,
                "file": "Proxy"
            }
        ]
    },
    ...
}

```

* Une route est composé d'une uri (`path`), d'un contrôleur (`controller`) et d'un ou plusieurs fichiers de contrôleurs (`file`). Éventuellement, d'un model (`model`) et/ou d'un proxy (`proxy`).

* Dans une path, on peut avoir des variables (`{entity}`). Attention ! à l'utilisation de mot clé de pattern d'expression régulière (ex : $). La solution est de faire précédé le mot clé par deux backslash (une pour le mot clé et une autre pour le deuxième backslash car le format json considère un backslash comme mot clé).

* Un contrôleur : il peut être une classe, une ou plusieurs méthodes, une ou plusieurs fonctions ou un mélange. Un contrôleur défini comme une chaîne correspond à un contrôleur de type classe (`controller: "User"`). Un contrôleur défini comme un objet correspond aux définitions de soit des contrôleurs de type méthode (`controller: { "put": "Classe/methode" }`) ou soit des contrôleurs de type fonction (`controller: { "delete": "fonction" }`) ou les deux (`controller: { "delete": "fonction", "put": "Classe/methode"}`). On précisera à la définition d'un contrôleur de type méthode ou fonction la méthode http utilisée (GET, POST, PUT, PATCH, DELETE).

* Un file : un fichier (`file: "filename"`) ou plusieurs fichiers (`file: ["filename1", "filename2"]`) dans le cas de fonctions séparées dans différents fichiers. Dans le cas d'un contrôleur de type class où file n'est pas défini, le nom du contrôleur sera considéré (`controller: "User"` => `file: "User"`). 

* Un model: nom d'un model (`model: "ModelName"`). Ce dernier correspond aussi au nom du fichier d'un model dans le cas de la réutilisation d'un model existant se trouvant dans le répertoire indiqué dans `modelsBaseDir`. Ce Model sert à la documentation et correspond au type de retour ou de body d'une requête : dans le cas d'une requête GET (model de la réponse) et dans le cas d'une requête POST, PUT ou PATCH (model du body).

* Un proxy: c'est une booléenne, à true permette de préciser que tout le traitement sur une requête est fait à l’intérieur de son contrôleur comme si le module ServiceRoute fonctionnait comme un proxy. Ainsi, le body de la requête n'est pas formaté (text/plain, application/json, ...). C'est le cas notamment d'un contrôleur qui se comporte comme un proxy.

* Si `"controllersBaseDir": "controllers"` et/ou `"modelsBaseDir": "models"` ne sont pas définis, c'est la racine qui est considérée.

### 3. Contrôleur
Pour un contrôleur, il faut à la fois son implémentation et sa documentation. La documentation est possible dans le même fichier `ts` (ou `js`) que le contrôleur ou dans un fichier `yaml` (fichier d'extension .yml). La documentation se base sur la spécification swagger version 2.0 avec deux formats de représentation ("yaml" ou "json").


#### a. Contrôleur de type fonction : 
Les paramètres de la signature d'une fonction correspondent successivement l'objet de la requête, l'objet de la réponse et la configuration de la route (functionName(req: any, res: any, route: any)). Une fonction est documentée avec le format de représentation `yaml`. Soit directement dans le code (ts ou js) en commentaire ou soit dans un fichier yaml. `operationId` est une chaîne représentant le nom de la fonction et il est `obligatoire` de le préciser.


**Exemple :** 

code et documentation d'un contrôleur de type fonction

```javascript
/**
* @swagger
* operationId: exportGET
* summary: get export json
* description: Return file exported
* tags:
*   - Export
*/
export function exportGET(req: any, res: any, route?: any){
       res.setHeader('Content-Type', 'application/json');
       res.end('{"x": 2, "y": 5}');
}
```

```javascript
/**
* @swagger
* operationId: exportPOST
* summary: post export json
* description: Return file exported
* tags:
*   - Export
*/
export function exportPOST(req: any, res: any, route?: any){
       res.setHeader('Content-Type', 'application/json');
       res.end('{"x": 2, "y": 5}');
}
```

ou

```yaml

paths:
  - operationId: exportGET
    summary: get export json
    description: Return file exported
    tags:
      - Export
  - operationId: exportPOST
    summary: post export json
    description: Return file exported
    tags:
      - Export

```

#### b. Contrôleur de type classe ou de type méthode :
Un contrôleur de type classe ou de type méthode respecte la même forme. Une classe avec une ou plusieurs méthodes documentées. En effet, comme une méthode d'un contrôleur de type classe, un contrôleur de type méthode doit aussi se trouver dans une classe.

Il y a une différence de fond qui réside seulement aux noms donnés aux méthodes d'une classe. 
   * contrôleur de type classe : Les noms des méthodes dans la classe doivent correspondre aux noms suivants "get", "getOne", "post", "put", "patch", "delete", "getProperty",  "postProperty" ou "putProperty". Une méthode qui ne respecte pas ces noms n'est pas prise en compte.
   * contrôleur de type méthode : aucune limite de nom sauf celles du langage.

La documentation est fait au niveau méthode. Chaque méthode doit être documentée car, en pratique, elle constitue un contrôleur d'une route (`get => Entity/getOne` ou `post => Fichier/rename`). La documentation peut être fait par le format de représentation `yaml` ou par annotation (représentation json). Comme les fonctions, la documentation par `yaml` peut être faite directement dans le code ou dans un fichier yaml. La documentation par annotation est faite directement dans le code.


**Exemple 1 :**

Code et documentation par yaml d'un contrôleur de type class. Une méthode doit avoir les mêmes paramètres et du même ordre que sa documentation. `operationId` est une chaîne représentant {ClassName}/{MethodName} et il est obligatoire de le préciser.

```javascript
export class User {
    private context: any;

    /**
    * @swagger
    * operationId: User/get
    * summary: get users
    * description: retourne users
    */
    public get(){
        this.context.res.setHeader('Content-Type', 'application/json');
        this.context.res.end('{"data": "get all users"}');
    }

    /**
    * @swagger
    * operationId: User/getOne
    * summary: get user
    * description: returne user
    * parameters:
    *    - name: key
    *      description: primaryKey
    *      in: path
    *      required: true
    *      type: string
    */
    public getOne(key: string){
        this.context.res.setHeader('Content-Type', 'application/json');
        this.context.res.end('{"data": "get user"}');
    }

    /**
    * @swagger
    * operationId: User/post
    * summary: post user
    * description: crée un user
    * parameters:
    *    - name: body
    *      description: Corps de la requette
    *      in: body
    *      required: true
    */
    public post(body: Object) {
        this.context.res.setHeader('Content-Type', 'application/json');
        this.context.res.end('{"data": "post user"}');
    }

    /**
    * @swagger
    * operationId: User/put
    * summary: put user
    * description: modifie un user
    * parameters:
    *    - name: key
    *      description: primaryKey
    *      in: path
    *      required: true
    *      type: string
    *    - name: body
    *      description: Corps de la requette
    *      in: body
    *      required: true
    */
    public put(key: string, body: Object){
        this.context.res.setHeader('Content-Type', 'application/json');
        this.context.res.end('{"data": "put user"}');
    }

    /**
    * @swagger
    * operationId: User/patch
    * summary: patch user
    * description: modifie un user
    * parameters:
    *    - name: key
    *      description: primaryKey
    *      in: path
    *      required: true
    *      type: string
    *    - name: body
    *      description: Corps de la requette
    *      in: body
    *      required: true
    */
    public patch(key: string, body: Object){
        this.context.res.setHeader('Content-Type', 'application/json');
        this.context.res.end('{"data": "patch user"}');
    }

    /**
    * @swagger
    * operationId: User/delete
    * summary: delete user
    * description: supprime un user
    * parameters:
    *    - name: key
    *      description: primaryKey
    *      in: path
    *      required: true
    *      type: string
    */
    public delete(key: string){
        this.context.res.setHeader('Content-Type', 'application/json');
        this.context.res.end('{"data": "delete user"}');
    }

    /**
    * @swagger
    * operationId: User/getProperty
    * summary: get property of user
    * description: returne property
    * responses :
    *   200:
    *      schema:
    *          type: string
    * parameters:
    *    - name: key
    *      description: primaryKey
    *      in: path
    *      required: true
    *      type: string
    *    - name: property
    *      description: property
    *      in: path
    *      required: true
    *      type: string
    */
    public getProperty(key: string, property: string){
        this.context.res.setHeader('Content-Type', 'application/json');
        this.context.res.end('{"data": "get property of user"}');
    }

    /**
    * @swagger
    * operationId: User/postProperty
    * summary: post property of user
    * description: crée une propriété
    * parameters:
    *    - name: key
    *      description: primaryKey
    *      in: path
    *      required: true
    *      type: string
    *    - name: property
    *      description: property
    *      in: path
    *      required: true
    *      type: string
    *    - name: body
    *      description: Corps de la requette
    *      in: body
    *      required: true
    *      type: string
    */
    public postProperty(key: string, property: string, body: string){
        this.context.res.setHeader('Content-Type', 'application/json');
        this.context.res.end('{"data": "post property of user"}');
    }

    /**
    * @swagger
    * operationId: User/putProperty
    * summary: put property of user
    * description: modifie une propriété
    * parameters:
    *    - name: key
    *      description: primaryKey
    *      in: path
    *      required: true
    *      type: string
    *    - name: property
    *      description: property
    *      in: path
    *      required: true
    *      type: string
    *    - name: body
    *      description: Corps de la requette
    *      in: body
    *      required: true
    *      type: string
    */
    public putProperty(key: string, property: string, body: string){
        this.context.res.setHeader('Content-Type', 'application/json');
        this.context.res.end('{"data": "put property of user"}');
    }
}


/**
* @swagger
* definitions:
*   User:
*     type: object
*     properties:
*       username:
*         type: String
*       password:
*         type: String    
*/
```

**Exemple 2 :**

Code et documentation par annotation des contrôleurs de type méthode. Il y a trois éléments d'annotation à importer du module `ServiceRoute` : c (annotation d'une classe), p (annotation d'une propriété) et m (annotation d'une méthode).

```javascript
import {c, p, m} from 'ServiceRoute'

@c
export class Adres {
    @p rue: string;
    @p codePostal: number;
}

@c
export class Utilisateur {
    @p 
    username: string;
    @p({format: "password"}) 
    password: string;
    @p 
    address: Adres;
}

export class Fichier {
    private context: any;

    @m({
        summary: "post file",
        description: "Crée un fichier"
    })
    public create(filname: string){
        /* crée juste un fichier */
        this.context.res.setHeader('Content-Type', 'application/json');
        this.context.res.end(`{}`);
    }

    @m
    public append(filename: string, data: Utilisateur){
        /* ajout de données dans un fichier */
        this.context.res.setHeader('Content-Type', 'application/json');
        this.context.res.end("{}");
    }

    @m({
        summary: "rename file",
        description: "Renomme un fichier",
        parameters: [
            {name: "oldName", description: "Ancien nom", required: true},
            {name: "newName", description: "Nouveau nom", required: true}
        ]
    })
    public rename(oldName: string,  newName: string) {
        this.context.res.setHeader('Content-Type', 'application/json');
        this.context.res.end(`{get rename ${oldName} => ${newName}}`);
    }

    @m
    public delete(filename: string){
        /* supprime un fichier */
        this.context.res.setHeader('Content-Type', 'application/json');
        this.context.res.end("redirect");
    }
}
```

**Remarques :**
* documentation par annotation génère : 
    * l'`operationId`
    * paramètres ([{name: "paramName", in: "query", type: "xxx"}, {}]). On peut les modifier voir l'exemple
* propriété `context` dans une classe est la propriété par la quelle le module "ServiceRoute" communique avec un objet de la classe. Le module injecte le contexte de la requête qui est un objet : 

    ```javascript
    context = {
        req: any, // l'objet requête générée par express
        res: any, // l'objet réponse générée par express
        config: any // configuration de la route 
    }
    ```


### 4 Modèle

#### a. Un model peut être défini avec le format de représentation `yaml` :
* Dans le code javascript : 

```javascript 
...
/**
* @swagger
* definitions:
*   User:
*     type: object
*     properties:
*       username:
*         type: String
*       password:
*         type: String    
*/
...
```
* Dans un fichier yaml

```yaml
...
definitions:
   User:
     type: object
     properties:
       username:
         type: String
       password:
         type: String    
...
```

#### b. Un model peut être réutilisé à partir d'un schéma

```javascript

{
    "name": "Contact",
    "type": "object",
    "title": "Contact", 
    "properties": {
        "code" : { "type": "string", "title": "Identifiant", "format": "code"},
        "phone" : { "type": "string", "title": "Phone"},
        "email" : { "type": "string", "title": "E-mail" },
        "address": {"$ref": "#/definitions/Address"}
    },
    "primaryKey": "tel",
    "definitions": {
        "Address": {
            "type": "object",
            "properties":{
                "rue": {"type": "string"}
            }
        }
    }
}

```

#### c. Un model peut être défini par annotation

```javascript
@c
export class Adres {
    @p rue: string;
    @p codePostal: number;
}

@c
export class Utilisateur {
    @p 
    username: string;
    @p({format: "password"}) 
    password: string;
    @p 
    address: Adres;
}
```

### 5. Résultat produit

#### a. Contrôleur

* Route créé pour un contrôleur de type fonction

```javascript
app.get('/api/export', (req, res) => {  
    exportGET(req, res, route) 
});
```

* Route créé pour un contrôleur de type méthode

```javascript
app.post('/api/fichier/\$rename', (req, res) => { 
   let ctr = new Fichier(); 
   ctr.context = {req: req, res: res, config: route};
   ctr.post(arg1, arg2, arg3); // ordre défini par la doc
});
```

* Routes créés pour un contrôleur de type classe

```javascript
app.post('/odata/User', (req, res) => { 
   let ctr = new User(); 
   ctr.context = {req: req, res: res, config: route};
   ctr.post(arg1, arg2, arg3); // ordre défini par la doc
});
app.get('/odata/User', (req, res) => { 
   let ctr = new User(); 
   ctr.context = {req: req, res: res, config: route};
   ctr.get(arg1, arg2, arg3); // ordre défini par la doc
});
app.get('/odata/User(:key)', (req, res) => { 
   let ctr = new User(); 
   ctr.context = {req: req, res: res, config: route};
   ctr.getOne(arg1, arg2, arg3); // ordre défini par la doc
});
app.put('/odata/User(:key)', (req, res) => { });
app.patch('/odata/User(:key)', (req, res) => { });
app.delete('/odata/User(:key)', (req, res) => { });
app.get('/odata/User(:key)/property', (req, res) => { });
app.put('/odata/User(:key)/:property', (req, res) => { });
app.post('/odata/User(:key)/property', (req, res) => { });
```

#### b. Interface intégré de test
L'interface pour tester est accessible à partir de 

`http://localhost:3000/swagger`

#### c. Doc swagger
La doc est accessible par :

`http://localhost:3000/swagger.json` : doc complet

`http://localhost:3000/swagger.json/User` : Une partie du doc (Doc par tag)

# Exemple
Un model a été fait qui servira d'exemple pour le développeur. L'exemple contient :
* Un fichier de configuration,
* un fichier package json contenant la dépendance du module "ServiceRoute",
* un fichier server.js et index.js (utilisation du module),
* des exemples de contrôleur, un exemple de modèle et un fichier yml,
* un fichier gulpfile.js pour la compilation.

```javascript
// config.json

{
    "server": {
        "port": 3000
    },
    "serviceRoute": {
        "name": "Mon server",
        "description": "Mon server xxxxxxx",
        "version": "1.0.0",
        "licence": "Salvia developpement",
        "controllersBaseDir": "resources",
        "modelsBaseDir": "resources",
        "routes": [
            {
                "path": "/odata/User",
                "controller": "User"
                "model": "User"
            },
            {
                "path": "/odata/Contact",
                "controller": "Contact",
                "model": "Contact"
            },
            {
                "path": "/odata/entity/\\$count",
                "controller": {
                    "get": "count"
                },
                "file": "funcs1.js"
            },
            {
                "path": "/odata/entity/rename",
                "controller": {
                    "get": "Other/renameget",
                    "post": "Other/renamepost"
                },
                "file": "funcs2"
            },
            {
                "path": "/api/export",
                "controller": {
                    "get": "exportGET",
                    "post": "exportPOST"
                },
                "file": "funcs1"
            },
            {
                "path": "/odata/{entity}",
                "controller": "Entity"
            },
            {
                "path": "/api/{entity}",
                "controller": {
                    "class": "Entity"
                }
            },
            {
                "path": "/api/hello",
                "controller": {
                    "get": "hello"
                }
            }
        ]
    }
}
```

```javascript
// server.ts

import * as express from 'express'
import * as fs from 'fs'
import myapp from './index'

let app = express();
let config: any = JSON.parse(fs.readFileSync(__dirname +"/config.json", 'utf8'));
let port = process.env.port || config.server.port || 1337;

myapp(app, config);

app.listen(port, function () {
    console.log("Server started at port %d", port);
});

```

```javascript

// index.ts

import * as fs from 'fs'
import * as serviceRoute from 'ServiceRoute'

export default function init(app: any, config?: any): void {
    if (!config) {
        config = JSON.parse(fs.readFileSync(__dirname +"/config.json", 'utf8'));
    }
    if (!config.serviceRoute) {
        console.log("error : cannot find service route config");
        return;
    }
    serviceRoute.init(app, config.serviceRoute);
}

export function test(config: any, opts?: any) {
    if (!config.serviceRoute) {
        console.log("error : cannot find service route config");
        return;
    }
    serviceRoute.test(config.serviceRoute, opts);
}

export {init}

```

### Récupération de source du modèle
On peut récupérer l'exemple de cette manière :

```javascript

git clone https://salvia.visualstudio.com/DefaultCollection/PhenixAdmin/_git/ServiceRoute

```

Et ensuite, on récupère le répertoire `seeds` correspondant au modèle.

### Commandes utiles
Voici les commandes à partir du répertoire de base `seeds`:

`gulp` : pour compiler (le résultat de la compilation est mis dans le répertoire dist). Il fait aussi le test.

`gulp test`: pour simplement tester après compilation.

`node dist/server`: pour démarrer le serveur

Le test constitue la vérification de l’existence de contrôleurs, de la documentation de chaque contrôleur et des modèles (s'ils sont en double).

### Test avec interface intégré
Sur un navigateur, on peut tester les services avec l'interface intégré.

`http://localhost:3000/swagger`


# Liens utiles

* [Spécification swagger](http://swagger.io/specification/)

*******

* [Logs](./ServiceRoute-logs)

[Back to Home](./)