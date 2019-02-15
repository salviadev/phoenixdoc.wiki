## Model

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/boc/paginated/model.png)

## Function

We want to show a paginated list of **OpExercice**: 

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/boc/paginated/result.png)

## View Model

ExercicesSocieteView

```json
{
    "name": "ExercicesSocieteView",
    "primaryKey": "id",
    "theme": "exercices",
    "isTransient": true,
    "serializeDirectives": [
        "exercices"
    ],
    "properties": {
        "codeSociete": {
            "type": "string",
            "format": "code"
        },
        "libelleSociete": {
            "type": "string"
        }
    },
    "relations": {
        "exercices": {
            "findClass": "OPSocieteExercice",
            "findOptions": {
                "count": true,
                "limit": 5,
                "filter": {
                    "refExercice": null
                },
                "select": [
                    "code", "libelle",
                    "refSociete", "dateDebut",
                    "dateFin", "nbMois",
                    "periode", "statut",
                    "periodes.code", "periodes.libelle",
                    "periodes.refSociete", "periodes.dateDebut",
                    "periodes.dateFin", "periodes.nbMois",
                    "periodes.periode", "periodes.statut"
                ],
                "join": [
                    {
                        "entity": "periodes",
                        "type": "expand"
                    }
                ],
                "sort": "dateDebut desc, periodes.dateDebut"
            },
            "foreignEntity": "ExerciceItemView",
            "multiplicity": "many"
        }
    }
}
```
ExerciceItemView: 

```json

```


## Generated Code
## Form (front-end side)

[Back to Boc](./Boc)