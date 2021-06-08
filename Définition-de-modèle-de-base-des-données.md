* Dans le répertoire `AccessionRV/schema/Models/Accession` créez  les fichiers schéma  correspondants  à la structure des données désiré 

Exemple:

![](https://raw.github.com/salviadev/phoenixdoc/master/images/learning/Orders.svg)

Les fichiers schéma: 

article.json: 
```json
{
    "$schema": "http://phenix.salviadeveloppement.com/json-schema/mdr-schema.json",
    "type": "object",
    "name": "Article",
    "description": "Article",
    "primaryKey": "code",
    "properties": {
        "code": {
            "type": "string",
            "format": "code"
        },
        "libelle": {
            "type": "string"
        },
        "prix": {
            "type": "number",
            "format": "money"
        }
    }
}
```
facture.json: 
```json
{
    "$schema": "http://phenix.salviadeveloppement.com/json-schema/mdr-schema.json",
    "type": "object",
    "name": "Facture",
    "description": "Facture Client",
    "primaryKey": "code",
    "properties": {
        "code": {
            "type": "string",
            "format": "code"
        },
        "libelle": {
            "type": "string"
        },
        "refTiers": {
            "type": "string",
            "format": "code"
        },
        "dtFact": {
            "type": "string",
            "format": "date"
        },
        "details": {
            "type": "array",
            "items": {
                "$ref": "#/definitions/FactureDetailDef"
            }
        }
    },
    "indexes": [
        {
            "fields": "refTiers"
        }
    ],
    "relations": {
        "tiers": {
            "foreignEntity": "Tiers",
            "foreignKey": "code",
            "key": "refTiers",
            "multiplicity": "one"
        }
    },
    "definitions": {
        "FactureDetailDef": {
            "type": "object",
            "name": "FactureDetail",
            "primaryKey": "code",
            "properties": {
                "code": {
                    "type": "string",
                    "format": "code"
                },
                "libelle": {
                    "type": "string"
                },
                "montant": {
                    "type": "number",
                    "format": "money"
                },
                "refArticle": {
                    "type": "string",
                    "format": "code"
                }
            },
            "relations": {
                "article": {
                    "foreignEntity": "Article",
                    "foreignKey": "code",
                    "key": "refArticle",
                    "multiplicity": "one"
                }
            },
            "indexes": [
                {
                    "fields": "refArticle"
                }
            ]
        }
    }
}
```

tiers.json: 
```json
{
    "$schema": "http://phenix.salviadeveloppement.com/json-schema/mdr-schema.json",
    "type": "object",
    "name": "Tiers",
    "description": "Tiers",
    "primaryKey": "code",
    "properties": {
        "code": {
            "type": "string",
            "format": "code"
        },
        "libelle": {
            "type": "string"
        }
    }
}
```
* Générez les classes TypeScript 
`yarn entity`
* Regardez les fichiers `Article.ts, Facture.ts, FactureDetail.ts et Tiers.ts` dans le répertoire `AccessionRV/src/lib/models`
* Pour générer la diagramme uml de classe consultez [ce lien](./Generate-Class-Diagrams). 
* Après la compilation vous pouvez synchroniser la base des données: 
`yarn update-database`
 
 [Back to Formation](./Formation)