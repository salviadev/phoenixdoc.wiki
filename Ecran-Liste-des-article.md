* Page `/AccessionUX/src/accession/orders/articles/article-list-model.json`

```json
{
  "name": "article-list-model",
  "$menus": {
    "left": "detail"
  },
  "$items": [
    {
      "$config": {
        "$titleIsHidden": true,
        "form": {
          "name": "orders/articles/forms/article-list-model",
          "meta": "orders/articles/metas/article-list-model",
          "controller": "accession.sync.articles-model.controller"
        },
        "$type": "form"
      }
    }
  ],
  "$type": "block"
}
```
* Schema `/AccessionUX/src/accession/orders/articles/metas/article-list-model.json`

```json
{
  "type": "object",
  "allOf": [
    {
      "$ref": "#/definitions/paginated-list"
    }
  ],
  "properties": {
    "id": {
      "type": "integer"
    },
    "total": {
      "type": "object",
      "$ref": "#/definitions/articleDef"
    },
    "articles": {
      "type": "array",
      "items": {
        "$ref": "#/definitions/articleDef"
      },
      "links": {
        "add": {
          "title": "Article",
          "isNew": true,
          "description": "Créer un article",
          "ux": true
        },
        "refresh": {},
        "$columns": {},
        "remove": {
          "isRemove": true,
          "confirm": true,
          "select": {
            "multiselect": false
          }
        }
      }
    }
  },
  "definitions": {
    "paginated-list": "tools/metas/paginated-list",
    "articleDef": {
      "type": "object",
      "primaryKey": "id",
      "properties": {
        "id": {
          "type": "integer"
        },
        "code": {
          "title": "Code",
          "type": "string"
        },
        "libelle": {
          "title": "Libelle",
          "type": "string"
        },
        "prix": {
          "title": "Prix",
          "type": "number",
          "format": "money"
        }
      },
      "links": {
        "modify": {
          "ux": true,
          "noRights": true
        }
      }
    }
  }
}
```

* Form `/AccessionUX/src/accession/orders/articles/forms/article-list.json`

```json
{
  "name": "article-list",
  "$type": "block",
  "datasets": {
    "main": {
      "name": "main",
      "$type": "sync",
      "$params": {
        "$entity": "Articles"
      }
    }
  },
  "$items": [
    {
      "$title": {
        "value": "Articles",
        "$style": "$spo-h2",
        "size": 4
      },
      "$type": "block",
      "$items": [
        {
          "$bind": "articles",
          "$widget": "array-actions",
          "options": {
            "options": {
              "icon": "bars",
              "titleIsHidden": false
            },
            "right": false,
            "links": [
              {
                "name": "add",
                "important": true
              },
              {
                "name": "remove",
                "important": true
              }
            ]
          }
        }
      ]
    },
    {
      "$type": "block",
      "$items": [
        {
          "$bind": "articles",
          "$widget": "basicgrid",
          "options": {
            "autofocus": true,
            "allowColumnMove": true,
            "allowColumnResize": true,
            "align": "middle",
            "border": true,
            "striped": true,
            "selecting": {
              "row": true,
              "cell": false
            },
            "total": {
              "property": "total"
            },
            "headerIsHidden": false,
            "editing": false,
            "columns": [
              {
                "$bind": "code"
              },
              {
                "$bind": "libelle",
                "options": {
                  "actionName": "modify"
                }
              },
              {
                "$bind": "prix"
              }
            ]
          }
        }
      ]
    },
    {
      "$type": "block",
      "$items": []
    }
  ],
  "form": true
}
```


* Controller `/AccessionUX/src/accession/orders/articles/controllers/articles.ts`
```typescript
/// <reference types="@phoenix/phoenix-cli" />
namespace Accession {
    let _p = Phoenix,
        _ui = _p.ui,
        _dom = _p.dom,
        _utils = _p.utils,
        _link = _p.link,
        _customData = _p.customData,
        _data = _p.data;
    export class ArticleController extends Phoenix.ui.FormController {
        public onModelChanged(action, model, form) {
            const that = this;
            super.onModelChanged(action, model, form);
            switch (action.property) {
                case 'articles.$links.add':
                    form.navigate('orders/articles/article-detail', {
                        canGoBack: true,
                        checkForChanges: true,
                        urlSearch: {}
                    });
                    break;
                case 'articles.$item.$links.modify':
                    form.navigate('orders/articles/article-detail', {
                        canGoBack: true,
                        checkForChanges: true,
                        urlSearch: { code: action.actionParams.code }
                    });
                    break;

            }
        }

    }
    _customData.register('accession.sync.articles.controller', new ArticleController());
}

```

[Back to Formation](./Formation)