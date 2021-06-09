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

* Form `/AccessionUX/src/accession/orders/articles/forms/article-list-model.json`

```json
{
  "name": "article-list-model",
  "$type": "block",
  "datasets": {
    "main": {
      "name": "main",
      "$type": "sync",
      "$params": {
        "$persistent": true,
        "$entity": "ArticlesModel"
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
          "$bind": "search",
          "$widget": "search",
          "options": {
            "after": {
              "$bind": "$links.search"
            }
          }
        },
        {
          "$bind": "modelCode",
          "$lookup": "model",
          "$widget": "select-relation",
          "options": {
            "titleIsHidden": true,
            "code": "code",
            "title": "libelle"
          }
        },
        {
          "$bind": "articles",
          "$widget": "array-actions",
          "options": {
            "gridName": "articles-grid",
            "options": {
              "icon": "bars",
              "titleIsHidden": false
            },
            "right": false,
            "links": [
              {
                "name": "$filter",
                "important": true
              },
              {
                "name": "add",
                "important": true
              },
              {
                "name": "remove",
                "important": true
              },
              {
                "name": "$columns",
                "important": true
              }
            ]
          }
        },
        {
          "$bind": "models",
          "$widget": "array-actions",
          "options": {
            "gridName": "articles-grid",
            "options": {
              "icon": "bars",
              "titleIsHidden": false
            },
            "links": [
              {
                "name": "saveModel"
              },
              {
                "name": "manageModels"
              }
            ]
          }
        }
      ],
      "$inline": true
    },
    {
      "$type": "block",
      "$items": [
        {
          "$bind": "articles",
          "$widget": "filter-summary"
        }
      ]
    },
    {
      "$type": "block",
      "$items": [
        {
          "$bind": "articles",
          "$widget": "basicgrid",
          "$name": "articles-grid",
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


* Controller `/AccessionUX/src/accession/orders/articles/controllers/articles-model.ts`
```typescript
/// <reference types="@phoenix/phoenix-cli" />
/// <reference path="../../../tools/controllers/paginated-list.ts" />
namespace Accession {
    let _p = Phoenix,
        _customData = _p.customData;
    export class ArticleModelController extends PaginatedListController {
        public onModelChanged(action, model, form) {
            const that = this;
            super.onModelChanged(action, model, form);
            switch (action.property) {
                case 'articles.$links.add':
                    const selected = model.articles.$selected;
                    form.execAction('$links.saveSelected', {
                        code: selected ? selected.code : null,
                        $after: () => {
                            form.navigate('orders/articles/article-detail', {
                                canGoBack: true,
                                checkForChanges: true,
                                urlSearch: {}
                            });
                        }
                    });
                    break;
                case 'articles.$item.$links.modify':
                    form.execAction('$links.saveSelected', {
                        code: action.actionParams.code,
                        $after: () => {
                            form.navigate('orders/articles/article-detail', {
                                canGoBack: true,
                                checkForChanges: true,
                                urlSearch: { code: action.actionParams.code }
                            });
                        }
                    });
                    break;

            }
        }

    }
    _customData.register('accession.sync.articles-model.controller', new ArticleModelController());

}

```

[Back to Formation](./Formation)