# Description de meta

## Structure 

```javascript

{
  "type": "object",
  "lookups": {}, // source de données lookup
  "properties": {}, // Propriété de l'objet
  "links": {}, // Les actions de l'objet
  "states": {}, // états de propriétés de l'objet
  "name": "formename" // nom du formulaire
}

```

#### properties

```javascript

{
  "properties": {
    "id": {
        "type": "integer"
    },
    "firstname": {
        "type": "string"
    },
    "lastname": {
        "type": "string",
        "enum": [
            "d", "k"
        ],
        "enumNames": [
            "DURANT",
            "KAMARA"
        ]
    },
    "datenaiss": {
        "type": "string",
        "format": "date"
    },
    "adresses": {
        "type": "array",
        "$reference": "ds",
        "items": {
            "type": "object",
            "primaryKey": "sheet,zip,city",
            "properties": {
                "sheet": {
                    "type": "string",
                    "capabilities": "sortable"
                },
                "zip": {
                    "type": "integer",
                    "capabilities": "sortable,filtrable",
                    "minimum": 7500
                },
                "city": {
                    "type": "string",
                    "enum": [
                        "fr"
                    ],
                    "enumNames": [
                        "France"
                    ]
                }
            }
        }
    }
  }
}


```

[(voir détail)](https://github.com/salviadev/phoenixdoc/wiki/JSON-Schema)

