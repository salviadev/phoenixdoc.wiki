## Database Model

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/boc/paginated/model.png)

## Function

We want to show a paginated list of **OpSocieteExercice**: 

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/boc/paginated/result.png)

## View Model

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/boc/paginated/model-view.png)

Create files `ExercicesSocieteView.json` and `ExerciceItemView.json` in  the folder `/schema/views/Accession` and generate view's code using `npm run view`.

ExercicesSocieteView.json:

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
ExerciceItemView.json: 

```json
{
    "name": "ExerciceItemView",
    "theme": "exercices",
    "isTransient": true,
    "properties": {
        "code": {
            "type": "string",
            "format": "code"
        },
        "libelle": {
            "type": "string"
        },
        "refSociete": {
            "type": "string",
            "format": "code"
        },
        "dateDebut": {
            "type": "string",
            "format": "date"
        },
        "dateFin": {
            "type": "string",
            "format": "date"
        },
        "nbMois": {
            "type": "integer",
            "format": "int16"
        },
        "periode": {
            "type": "string",
            "format": "code"
        },
        "statut": {
            "type": "string",
            "format": "code"
        },
        "refExercice": {
            "type": "string",
            "format": "code"
        }
    },
    "relations": {
        "periodes": {
            "type": "hasMany",
            "aggregationKind": "composite",
            "model": "ExerciceItemView",
            "invRel": "parentObject",
            "localFields": [
                "code"
            ],
            "foreignFields": [
                "refExercice"
            ]
        },
        "parentObject": {
            "type": "belongsTo",
            "aggregationKind": "composite",
            "model": "ExerciceItemView",
            "invRel": "periodes",
            "localFields": [
                "refExercice"
            ],
            "foreignFields": [
                "code"
            ]
        }
    }
}
```

## Form (front-end side)

```json
{
    "$type": "block",
    "datasets": {
        "maindata": {
            "name": "maindata",
            "$type": "sync",
            "$params": {
                "$entity": "ExercicesSociete",
                "$data": {
                    "codeSociete": "$url.codeSociete"
                }
            }
        }
    },
    "$items": [
        {
            "$bind": "exercices",
            "$name": "exercices",
            "$widget": "basicgrid",
            "options": {
                "expandingProperty": "periodes",
                "columns": []
            }
        }
    ]
}
```

[Back to Boc](./Boc)