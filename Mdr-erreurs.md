# Erreurs
Dans l'utilisation du MDR, des erreurs peuvent se produire. Notamment, dans les paramètres de requêtes qu'on envoie à ce dernier, dans la demande des ressources inexistantes, des erreurs serveurs, ... Pour chaque erreur, le MDR retourne (en réponse à la requête) un objet contenant des informations sur l'erreur en format json :

```json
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
* `details` : éventuellement les détails de l'erreur. Par exemple, dans le cas de la création d'une ressource
* `innererror` : éventuellement la pile d’exécution de la requête sur le MDR

#### Exemples :

```json
{
     "error": {
         "status": 400,
         "message": "les fichiers autorisés sont : .json , .png , .jpeg , .jpg , .gz"
     }
}
// Création d'un fichier
```

```json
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


[Back to MDR](./MDR)