# Erreurs
Dans l'utilisation du MDR, des erreurs peuvent se produire. Notamment, dans les paramètres de requêtes qu'on envoie à ce dernier, dans la demande des ressources inexistantes, des erreurs serveurs, ... Pour chaque erreur, le MDR retourne (en réponse à la requête) un objet contenant des informations sur l'erreur en format json :

```javascript
{
    "error" : {
         "status": /* entier */,
         "message": /* chaine de caractères */,
         "details": [
             {
                  "message": /* chaine de caractères */,
                  "target": /* chaine de caractères */
             }
             ...
         ],
         "innererror": {
             "trace": /* chaine de caractères */
         } 
    }
}
```

* `status` : code d’erreur en entier (voir le protocole http),
* `message` : un message
* `details` : éventuellement les détails de l'erreur. Par exemple, dans le cas de la création de ressource
* `innererror` : éventuellement la pile d’exécution de la requête sur le MDR

#### Exemples :

```javascript
{
     "error": {
         "status": 400,
         "message": "les fichiers autorisés sont : .json , .png , .jpeg , .jpg , .gz"
     }
}
// Création d'un fichier
```

```javascript
{
     "error": {
         "status": 400,
         "message": "les données du fichier uploadé ne sont pas correctes",
         "details": [
             {
                "message": "doublons detectés",
                "target": "Compte.[5] et Compte.[numero]"
             }
         ]
     }
}

// Upload de comptes
```

```javascript
{

    "error": {
        "status": 400,
        "message": "Invalid entityId.",
        "innererror": {
            "trace": "Error: Invalid entityId.\n    at HttpError (E:\\wwwroot\\data\\Mdr\\node_modules\\mdr\\node_modules\\node-utils\\lib\\utils\\http.js:44:14)\n    at throwInvalidEntityId (E:\\wwwroot\\data\\Mdr\\node_modules\\mdr\\node_modules\\node-utils\\lib\\odata\\odata\\odata.js:6:11)\n    at Object.checkAndParseEntityId (E:\\wwwroot\\data\\Mdr\\node_modules\\mdr\\node_modules\\node-utils\\lib\\odata\\odata\\odata.js:52:13)\n    at Object.<anonymous> (E:\\wwwroot\\data\\Mdr\\node_modules\\mdr\\lib\\routes\\odata\\odata-verbs.js:22:56)\n    at next (native)\n    at E:\\wwwroot\\data\\Mdr\\node_modules\\mdr\\lib\\routes\\odata\\odata-verbs.js:7:65\n    at __awaiter (E:\\wwwroot\\data\\Mdr\\node_modules\\mdr\\lib\\routes\\odata\\odata-verbs.js:3:12)\n    at Object.doGet (E:\\wwwroot\\data\\Mdr\\node_modules\\mdr\\lib\\routes\\odata\\odata-verbs.js:13:12)\n    at E:\\wwwroot\\data\\Mdr\\node_modules\\mdr\\lib\\routes\\odata\\odata-admin-routes.js:65:15\n    at Layer.handle [as handle_request] (E:\\wwwroot\\data\\Mdr\\node_modules\\express\\lib\\router\\layer.js:95:5)"
        }
    }
}
// Visualisation du compte (11)
```

```javascript
{
    "error" : { 
          "message": "Exception Transformation Type entier To SQL Type", 
          "status": 500 
    }
}
```


[Back to MDR](./MDR)