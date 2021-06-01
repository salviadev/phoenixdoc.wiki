* Dans le répertoire `AccessionRV/schema/Models/Accession` créez  les fichiers schéma  correspondants  à la structure des données désiré 

Exemple:

![](https://raw.github.com/salviadev/phoenixdoc/master/images/learning/Orders.png)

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


