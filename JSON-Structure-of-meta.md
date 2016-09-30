# Description de meta

## Structure 

```javascript

{
  "type": "object",
  "lookups": {}, // source de données lookup
  "properties": {}, // propriété de l'objet
  "links": {}, // actions de l'objet
  "states": {}, // états de propriétés de l'objet
  "definitions": {}, // définir des structures réutilisables, on peut y mettre n'importe quel type
  "allOf": [], // intégration de plusieurs parties définies séparément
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
        "format": "date", // date, date-time, money, int16, int64, code, memo, stream, ...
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
        "default": "a", // valeur par défaut
        "cababilities": "sortable,filtrable"
    }
}

```

#### Propriété object

```javascript

{
  "properties": {
    "nomPropriete": {
        "title": "Propriete",
        "type": "object",
        "lookups": {}, // source de données lookup
        "properties": {}, // propriétés de l'objet
        "links": {}, // liens ou actions de l'objet
        "states": {} // états de propriétés de l'objet,
        "allOf": [], // intégration de plusieurs parties définies séparément
    }
}

```

#### Propriete array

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

[(voir propriétés)](https://github.com/salviadev/phoenixdoc/wiki/JSON-Schema)

### links

```javascript

{
    "links": {
        "nomPropriete": {
            "title": "Valider",
            "isHidden": true, // action nom visible
            "isDisabled": true, // action désactivée"
            "confirm": "message de confirmation"
        }
    }
}

```

[(voir links)](https://github.com/salviadev/phoenixdoc/wiki/JSON-Schema-Links)

### States

```javascript

{
    "states": {
        "nomPropriete": {
            "isReadOnly": true,
            "isHidden": true,
            "isMandatory": true,
            "isDisabled": true
        }
    }
}

```
[(voir states)](https://github.com/salviadev/phoenixdoc/wiki/JSON-Schema---States)

### Lookups

```javascript

{
    "lookups": {
        "ds": {
            "data": {}, // source de données
            "primaryKey": "id",
            "mapping": {} // Mapping entre les proprietes de la source et les propriétés du meta
        }
    }
}

```

[(voir lookups)](https://github.com/salviadev/phoenixdoc/wiki/JSON-Schema---Lookups)



#### Exemple

```javascript

{
    "type": "object",
    "lookups": {
        "ds": {
            "data": {
                "$type": "odata",
                "$params": {
                    "$entity": "MaTable",
                    "$module": "Monmodule"
                }
            },
            "primaryKey": "id",
            "mapping": {
                "code": "id",
                "lib": "firstname"
            }
        },
        "enum": {
            "data": {
                "$type": "enum",
                "$enumref": "Etat.codif"
            },
            "primaryKey": "code",
            "mapping": {
                "id": "code",
                "firstname": "lib"
            }
        }
    },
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
                "d",
                "k"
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
    },
    "links": {
        "valider": {
            "title": "Valider"
        }
    },
    "states": {
        "id": {
            "isReadOnly": true
        },
        "firstname": {
            "isMandatory": true
        }
    },
    "name": "formename"
}


```

[(voir détail)](https://github.com/salviadev/phoenixdoc/wiki/JSON-Schema)

