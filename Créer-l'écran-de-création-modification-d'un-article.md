* [Compilez et lancer AccessionUX](#compilez-et-lancer-accessionux)
* [Créez l'écran de modification / création d'un article](#créez-lécran-de-modification--création-dun-article) 
* [Modifiez les json de page/schema/form](#modifiez-les-json-de-pageschemaform)  

### Compilez et lancer AccessionUX

`grunt`

`node .`

### Créez l'écran de modification / création d'un article

Dans Chrome ouvrez: 
`http://localhost:9999/accession/debug.html#!/home-page`

![](https://raw.github.com/salviadev/phoenixdoc/master/images/learning/create-article-detail.png)

### Modifiez les json de page/schema/form

* Dans le menu ajoutez une entrée pour ouvrir l'écran d'article
`/AccessionUX/src/accession/ui/menus/detail-left.json`

```json
{
  "$title": "Orders",
  "$items": [
    {
      "$title": "Création d'un article",
      "$link": {
        "$page": "orders/articles/article-detail"
      }
    }
  ]
}
```

* Modifiez le json de la page
`/AccessionUX/src/accession/orders/articles/article-detail`

```json
{
  "name": "article-detail",
  "$menus": {
    "left": "detail"
  },
  "$items": [
    {
      "$config": {
        "$titleIsHidden": true,
        "form": {
          "name": "orders/articles/forms/article-detail",
          "meta": "orders/articles/metas/article-detail",
          "controller": "phoenix.empty.controller"
        },
        "$type": "form"
      }
    }
  ],
  "$type": "block"
}
```
* Modifiez le json de schéma
`/AccessionUX/src/accession/orders/articles/metas/article-detail`

```json
{
  "type": "object",
  "name": "ArticleDetailView",
  "properties": {
    "code": {
      "title": "Code",
      "type": "string"
    },
    "libelle": {
      "title": "Libelle",
      "type": "string"
    },
    "tabs": {
      "type": "string",
      "enum": [],
      "enumNames": []
    },
    "prix": {
      "title": "Prix",
      "type": "number",
      "format": "money"
    }
  },
  "states": {
    "libelle": {
      "isMandatory": true
    },
    "code": {
      "isMandatory": true
    }
  },
  "links": {
    "save": {
      "isSave": true
    }
  }
}
```
`"name": "ArticleDetailView"` - utilisé pour pouvoir enrichir le schéma

`"isSave": true` - Libellé standard et active / inactive en fonction de l'état de container  

* Modifiez le json de l'écran
`/AccessionUX/src/accession/orders/articles/forms/article-detail`

```json
{
  "name": "article-detail",
  "$type": "block",
  "datasets": {
    "main": {
      "name": "main",
      "$type": "sync",
      "$params": {
        "$entity": "ArticleDetailView",
        "$data": {
          "code": "$url.code"
        }
      }
    }
  },
  "$items": [
    {
      "$type": "block",
      "$items": []
    }
  ],
  "form": true
}
```

* Utilisez le mode authoring

[Back to Formation](./Formation)