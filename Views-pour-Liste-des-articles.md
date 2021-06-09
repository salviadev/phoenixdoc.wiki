Modèle

![](https://raw.github.com/salviadev/phoenixdoc/master/images/learning/ArticlesModelView.svg)


Fichier `/AccessionRV/schema/Views/Accession/article/liste-with-model/ArticlesModelView.json` 

```json
{
    "version": "1.0.0",
    "type": "object",
    "title": "ArticlesModelView",
    "name": "ArticlesModelView",
    "extends": "PaginatedListView",
    "primaryKey": "id",
    "theme": "article/list-with-model",
    "isTransient": true,
    "serializeDirectives": [
        "total",
        "articles",
        "models"
    ],
    "properties": {
        "id": {
            "type": "integer",
            "title": "Id."
        }
    },
    "relations": {
        "articles": {
            "instanceOptions": true,
            "findClass": "Article",
            "findOptions": {
                "select": [
                    "code",
                    "libelle",
                    "prix"
                ],
                "count": true,
                "optimizeCount": true,
                "limit": 20,
                "sort": [
                    "libelle"
                ]
            },
            "foreignEntity": "ArticlesItemModelView",
            "multiplicity": "many"
        },
        "total": {
            "type": "hasOne",
            "aggregationKind": "none",
            "model": "ArticlesModelTotalView"
        }
    }
}
```

`extends": "PaginatedListView"` et `"serializeDirectives"`.

Fichier `/AccessionRV/schema/Views/Accession/article/liste-with-model/ArticlesItemModelView.json` 

```json
{
    "version": "1.0.0",
    "type": "object",
    "title": "ArticlesItemModelView",
    "name": "ArticlesItemModelView",
    "primaryKey": "id",
    "theme": "article/list-with-model",
    "isTransient": true,
    "properties": {
        "id": {
            "type": "integer",
            "title": "Id."
        },
        "prix": {
            "type": "number",
            "format": "money"
        },
        "code": {
            "type": "string"
        },
        "libelle": {
            "type": "string"
        }
    }
}
```

Fichier `/AccessionRV/schema/Views/Accession/article/liste-with-model/ArticlesModelTotalView.json` 

```json
{
    "version": "1.0.0",
    "type": "object",
    "title": "ArticlesModelTotalView",
    "name": "ArticlesModelTotalView",
    "primaryKey": "id",
    "theme": "article/list-with-model",
    "isTransient": true,
    "properties": {
        "id": {
            "type": "integer",
            "title": "Id."
        },
        "prix": {
            "type": "number",
            "format": "money"
        }
    }
}
```

[Back to Formation](./Formation)