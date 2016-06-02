# Configuration de widget dans une page

## Structure

```javascript

{
    "$config": {
        "$type": "monwidget1",  /* nom du widget */
        "$title": "Mon premier widget", 
        "$resources": "traduction1",  /* nom du fichier ressource de type json (traduction libellés, ...) */
        "links": {}, /* liens liés au widget */
        "icons": [{"link": "link1"},{"link": "link2"}], /* liens fixés sur le header de widget */
        "datasets": {},  /* sources de données du widget */
        "data": {}, /* on peut mettre n'importe quoi pour s'en servir dans le widget */
        "form": {}, /* définir les paramètres du widget form */
        "$height": 200
    }
}

```

* [links](https://github.com/salviadev/phoenixdoc/wiki/Links)
* [datasets](https://github.com/salviadev/phoenixdoc/wiki/Dataset-definition)
* [form](https://github.com/salviadev/phoenixdoc/wiki/Widget-Form)

## Exemples

```json

{
    "$config": {
        "$type": "monwidget1",
        "$title": "Mon premier widget",
        "$resources": "traduction1",
        "links": {
            "link1": {
                "$page": "page1",
                "$pageMobile": "page1-mobile",
                "$icon": "plus-sign",
                "$search": [
                    {
                        "left": "id",
                        "right": "2"
                    }
                ]
            },
            "link2": {
                "$page": "page1"
            }
        },
        "icons": [
            {
                "link": "link1"
            }
        ],
        "datasets": {
            "ds1": {
                "$type": "odata",
                "$params": {
                    "$entity": "Matable",
                    "$module": "MonModule"
                }
            },
            "ds2": {
                "$type": "basic",
                "$output": {
                    "id": 1,
                    "firstname": "Alex",
                    "lastname": "Durand"
                }
            }
        },
        "data": {
            "defaultConfig": {
                "abs": 2
            }
        },
        "$height": 200
    }
}

```

[Back UX](./UX)

