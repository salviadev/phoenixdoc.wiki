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

### properties

#### Propriété simple

```javascript

{
  "properties": {
    "nomPropriete": {
        "title": "Propriete",
        "type": "string", // string, number, boolean, integer
        "description": "Ma première propriété",
        "format": "date", // date, date-time, money, ...
        "enum": ["a", "b", "c"], // enum
        "enumNames": ["A", "B", "C"], // enum
        "$enumref": "Status.codif", // enum
        "symbol": "%",
        "decimals": 2,
        "minimum": 1,
        "maximum": 1000,
        "exclusiveMinimum": true,
        "exclusiveMaximum": true,
        "maxLength": 20, // string
        "minLength": 1, // string
        "default": "a", 
        "cababilities": "sortable,filtrable"
    }
}

```

#### Propriété objet

```javascript

{
  "properties": {
    "nomPropriete": {
        "title": "Propriete",
        "type": "object",
        "lookups": {}, // source de données lookup
        "properties": {}, // propriétés de l'objet
        "links": {}, // liens ou actions de l'objet
        "states": {} // états de propriétés de l'objet
    }
}

```

#### Propriete tableau

```javascript
// items de type simple
{
  "properties": {
    "nomPropriete": {
        "title": "Propriete",
        "type": "array",
        "$reference": "ds", // nom d'un datasource défini dans le form
        "items": {"type": "string"}
    }
}

// items de type object
{
  "properties": {
    "nomPropriete": {
        "title": "Propriete",
        "type": "array",
        "$reference": "ds",
        "items": {
            "type": "object",
            "properties": {},
            "links": {},
            "states": {},
            "lookups": {}
        }
    }
}

```


#### Exemple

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

