![](https://raw.github.com/salviadev/phoenixdoc/master/images/address.png)


### Json schema for User

```json
{
    "type": "object",
    "properties": {
        "FirstName": {
            "title": "Prenom",
            "type": "string"
        },
        "LastName": { "type": "string" },
        "Gender": {
            "type": "string",
            "enum": ["M", "F"],
            "enumNames": ["Male", "Female"]
        },
        "Address": {
            "type": "object",
            "lookups": {
                "Country": {
                    "data": {
                        "$type": "odata",
                        "$params": {
                            "$entity": "Country",
                        }
                    },
                    "schema": "CountryQuery",
                    "primaryKey": "Code",
                    "mapping": {
                        "countryCode": "Code",
                        "countryTitle": "Title",
                        "codePostal": "",
                        "codeCountry": ""
                    }
                },
                "City": {
                    "data": {
                        "$type": "odata",
                        "$params": {
                            "$entity": "City",
                            "$filter": {
                                "$op": "=",
                                "$left": "countryCode",
                                "$right": "$context.countryCode"
                            }

                        }

                    },
                    "schema": {
                        "type": "object",
                        "name": "CityQuery",
                        "properties": {
                            "documents": {
                                "type": "array",
                                "items": {
                                    "type": "object",
                                    "properties": {
                                        "Code": {
                                            "type": "string"
                                        },
                                        "PostalCode": {
                                            "type": "string"
                                        },
                                        "countryCode": {
                                            "type": "string"
                                        }
                                    }
                                }
                            }
                        }
                    },

                    "primaryKey": "countryCode,Code,PostalCode",
                    "mapping": {
                        "cityCode": "Code",
                        "postalCode": "PostalCode"
                    }
                }

            },
            "properties": {
                "countryCode": { "type": "string", },
                "countryTitle": { "type": "string" },
                "cityCode": { "type": "string" },
                "postalCode": { "type": "string" }
            }

        }
    }
}

```

### Json schema for Country (CountryQuery)

```json
{
    "type": "object",
    "name": "CountryQuery",
    "properties": {
        "documents": {
            "type": "array",
            "items": {
                "type": "object",
                "properties": {
                    "Code": {
                        "type": "string"
                    },
                    "Title": {
                        "type": "string"
                    }
                }
            }
        }
    }
}


```

### Json schema for City

```json
{
    "type": "object",
    "name": "City",
    "lookups": {
        "Country": {
            "data": {
                "$type": "odata",
                "$params": {
                    "$entity": "Country",
                }
            },
            "schema": "CountryQuery",
            "primaryKey": "Code",
            "mapping": {
                "countryCode": "Code"
            }
        }
    },
    "properties": {
        "Code": {
            "type": "string"
        },
        "PostalCode": {
            "type": "string"
        },
        "countryCode": {
            "type": "string"
        }
    }
}

```

### Lookups using enums
```json
{
  "type": "object",
  "enums": {
    "Marche": { "type": "codif" },
    "Strate": { "type": "codif" },
    "TypeOrga": { "type": "codif" }
  },
  "lookups": {
    "typeOrga": {
      "data": {
        "$type": "enum",
        "$enumref": "TypeOrga",
        "$params": {
          "$filter": {
            "$left": "parent",
            "$op": "eq",
            "$right": {
              "type": "string",
              "value": "$context.marche"
            }
          }
        }
      },
      "primaryKey": "code",
      "mapping": {
        "typeOrga": "code"
      }
    }
  },
  "properties": {
    "marche": {
      "title": "Type",
      "type": "string",
      "$enumref": "Marche"
    },
    "typeOrga": {
      "title": "Organisation",
      "type": "string"
    }
  }

}
```



[Back to JSON Schema](./JSON-Schema)