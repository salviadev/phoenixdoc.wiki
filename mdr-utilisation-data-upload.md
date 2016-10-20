# Import de données sur le MDR

Pour inter-agir avec le MDR, on utilise l'outil curl. Les données qu'on voudrait importer sur une entité doivent être compatible avec ce dernier. Les données sont dans des fichiers json.

**********************
#### Exemple :

* Schéma :
```json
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
    "primaryKey": "numero"
}
```
`Compte-schema.json`

* Données :
```json
[
    {
        "numero": 1001,
        "solde": 100000.00,
        "libelle": "Compte principal",
        "refUser": "aaa"
    },
    {
        "numero": 1002,
        "solde": 200000.00,
        "libelle": "Livret A",
        "refUser": "aaa"
    },
    {
        "numero": 1003,
        "solde": 300000.00,
        "libelle": "Compte principal",
        "refUser": "bbb"
    }
]
```
`compte-data.json`
********************
#### Import de données sur un MDR simple

`curl -v -F file=@compte-data.json -X POST "http://localhost:7000/data/mdr/banque/api/upload/Compte`

#### Import de données sur un MDR multitenant

`curl -v -F file=@compte-data.json -X POST "http://localhost:7000/data/mdr/banque/api/upload/Compte?tenantId=1`

Il faut mettre l'identifiant du tenant en paramètre

#### Paramètre truncate


### Import de données binaire

### Créer une entité (POST) :    
`curl  -H "Content-Type: application/json" --data @Users.json -X POST "http://localhost:7000/data/mdr/banque/odata/$entities"`

Avec curl, on fait une requête POST en passant le nom du fichier schéma de l'entité

Attention ! si l'entité existe, il est modifié

### Mettre à jour une entité (PUT) : 

`curl  -H "Content-Type: application/json" --data @Users.json -X PUT "http://localhost:7000/mdr/data/banque/odata/$entities('User')"`

Avec curl, on fait une requête PUT en passant le nom du fichier schéma mis à jour de l'entité

POST permet aussi de faire la même chose. Donc, on peut utiliser le POST pour cette tâche.

### Supprimer une entité :

`curl -X DELETE  "http://localhost:7000/data/mdr/banque/odata/$entities('User')"`

Avec curl, on fait une requête DELETE pour supprimer l'entité


**********************
### Paramètre manuelUpdate
Dans le requête POST et PUT, on peut aussi utiliser le paramètre manuelUpdate à true. Par défaut, il est à false.
Il permet de dire au MDR de ne pas mettre à jour la table physique de l'entité dans le SGBD mais seulement le modèle (schéma).
La mise à jour de la est fait par la suite sur le SGBD lui même.

`curl  -H "Content-Type: application/json" --data @Users.json -X POST "http://localhost:7000/data/mdr/banque/odata/$entities?manuelUpdate=true"`



Mode insert: 

`curl -v -F file=@SpoCommune.json -X POST "http://localhost:7000/sms/api/upload/SpoCommune?truncate=true&tenantId=1`

Mode insert/update: 

`curl -v -F file=@SpoCommune.json -X POST "http://localhost:7000/sms/api/upload/SpoCommune?tenantId=1`

## Upload binary property
`curl -v -F file=@john.smith.jpg -X POST "http://localhost:7000/data/sms/odata/SPO_IMAGES(img='john.smith.jpg')/photo?tenantId=1"`
 









[Back to Utilisation](./mdr-utilisation)