# Erreurs
Dans l'utilisation du MDR, des erreurs peuvent se produire. Notamment, dans les paramètres de requêtes qu'on envoie à ce dernier, dans la demande des ressources inexistantes, des erreurs serveurs, ... Pour chaque erreur, le MDR retourne (en réponse à la requête) un objet contenant des informations sur l'erreur en format json :

```json
{
    "error" : {
         "status": {/* entier */},
         "message": {/* chaine de caractères */},
         "details": {/* chaine de caractères */}, // eventuellement détails
         "innererror": { // eventuellement la pile d'exécution
            "trace": {/* chaine de caractères */}
         } 
    }
}
```

* `status` : code d’erreur en entier (voir le protocole http),
* `message` : un message
* `details` : éventuellement un message détaillé pour appuyer le message
* `innererror` : éventuellement la pile d’exécution de la requête sur le MDR

#### Exemple :
```json
{
     "error": {
         "status": 400,
         "message": "les fichiers autorisés sont : .json , .png , .jpeg , .jpg , .gz"
     }
}
```





[Back to MDR](./MDR)