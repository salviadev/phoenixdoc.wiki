Modèle

![](https://raw.github.com/salviadev/phoenixdoc/master/images/learning/ArticleDetailView.svg)


Fichier `/AccessionRV/schema/Views/Accession/article/liste/ArticlesView.json` 

```json
{
    "version": "1.0.0",
    "type": "object",
    "title": "ArticlesView",
    "name": "ArticlesView",
    "primaryKey": "id",
    "theme": "article/list",
    "isTransient": true,
    "serializeDirectives": [
        "total",
        "articles"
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
            "foreignEntity": "ArticlesItemView",
            "multiplicity": "many"
        },
        "total": {
            "type": "hasOne",
            "aggregationKind": "none",
            "model": "ArticlesTotalView"
        }
    }
}
```
Fichier `/AccessionRV/schema/Views/Accession/article/liste/ArticlesItemView.json` 

```json
{
    "version": "1.0.0",
    "type": "object",
    "title": "ArticlesItemView",
    "name": "ArticlesItemView",
    "primaryKey": "id",
    "theme": "article/list",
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

Fichier `/AccessionRV/schema/Views/Accession/article/liste/ArticlesTotalView.json` 

```json
{
    "version": "1.0.0",
    "type": "object",
    "title": "ArticlesTotalView",
    "name": "ArticlesTotalView",
    "primaryKey": "id",
    "theme": "article/list",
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