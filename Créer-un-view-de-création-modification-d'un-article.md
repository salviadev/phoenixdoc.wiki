Dans le répertoire  `/AccessionRV/schema/Views/Accession/article/detail` créez le fichier ` ArticleDetailView.json`

```json
{
    "version": "1.0.0",
    "type": "object",
    "title": "ArticleDetailView",
    "name": "ArticleDetailView",
    "primaryKey": "id",
    "theme": "article/detail",
    "isTransient": true,
    "model": "Article",
    "mappingDef": [
        {
            "from": "#model",
            "mappings": [
                "code",
                "libelle",
                "prix"
            ]
        }
    ],
    "properties": {
        "id": {
            "type": "integer",
            "title": "Id."
        },
        "tabs": {
            "type": "string",
            "enum": ["I", "P"],
            "enumNames": ["Identification", "Prix"]
        }
    }
}
```

Générez la classe du view:
`yarn view`

Regardez la classe généré: 
`/AccessionRV/src/lib/views/article/detail/ArticleDatailView.ts`

Attention pour générer le fichier dans le répertoire `article/detail` dans le schéma on a spécifié `"theme": "article/detail"`.  

 

[Back to Formation](./Formation)