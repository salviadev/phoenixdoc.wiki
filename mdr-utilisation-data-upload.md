# Import de données sur le MDR

Pour inter-agir avec le MDR, on utilise l'outil curl. Les données qu'on voudrait importer sur une entité doivent être compatible avec ce dernier (propriétés et type et format des propriétés identiques). Les données sont dans des fichiers json.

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
        "refUser": { "type": "string", "format": "code"},
        "img": {"type": "string", "title": "Titre de l'image"},
        "photo": {"type": "string", "format": "stream"}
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
        "refUser": "aaa",
        "img": "john.smith.jpg",
        "photo": null
    },
    {
        "numero": 1002,
        "solde": 200000.00,
        "libelle": "Livret A",
        "refUser": "aaa",
        "img": "add.ddd.jpg",
        "photo": null
    },
    {
        "numero": 1003,
        "solde": 300000.00,
        "libelle": "Compte principal",
        "refUser": "bbb",
        "img": "ass.sss.jpg",
        "photo": null
    }
]
```
`compte-data.json`
********************
#### Import de données sur un MDR

`curl -v -F file=@compte-data.json -X POST "http://localhost:7000/data/mdr/banque/api/upload/Compte`

#### Import de données sur un MDR multi-tenants

`curl -v -F file=@compte-data.json -X POST "http://localhost:7000/data/mdr/banque/api/upload/Compte?tenantId=1`

Il faut mettre l'identifiant du tenant en paramètre (exemple : tenant 1)

#### Paramètre truncate

`curl -v -F file=@compte-data.json -X POST "http://localhost:7000/data/mdr/banque/api/upload/Compte?truncate=true`

Le paramètre truncate à true, permet de vider la table avant de mettre les nouvelles données. Dans le cas contraire, il fait un merge entre les anciennes et les nouvelles données. Par défaut, il est à false.

#### Paramètre format

`curl -v -F file=@compte-data.json -X POST "http://localhost:7000/data/mdr/banque/api/upload/Compte?format=odata`

Le paramètre format à odata permet d'importer de données sous format odata sur le MDR. Par défaut, les données sont importés sous format json c'est-à-dire un tableau de données.

```json
{
    "@odata.context": "http://localhost:7000/data/mdr/banque/odata/$metadata#Compte",
    "value": [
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
}
```
`format odata de données précédentes`

#### Import de données binaires

`curl -v -F file=@john.smith.jpg -X POST "http://localhost:7000/data/mdr/odata/Compte(img='john.smith.jpg')/photo?tenantId=1"`

L'image dont le fichier à le nom "john.smith.jpg" (file=@john.smith.jpg) est sauvegardé dans la propriété "photo" de la ressource dont la propriété "img" est égal à "john.smith.jpg" (img='john.smith.jpg').
 
#### Fichiers
* Uploader un fichier (POST)
```json
  POST http://localhost:7000/data/mdr/banque/api/$file
```
* Dowlodader un fichier (GET)
```json
  GET http://localhost:7000/data/mdr/banque/api/$file/{filename}
```
* Supprimer un fichier (DELETE)
```json
  DELETE http://localhost:7000/data/mdr/banque/api/$file/{filename}
```
`filename`: nom du fichier









[Back to Utilisation](./mdr-utilisation)