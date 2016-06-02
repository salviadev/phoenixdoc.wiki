# Configuration de widget dans une page

## Structure

```json

{
    "$config": {
        "$type": "monwidget1",  /* nom du widget */
        "$title": "Mon premier widget", 
        "$resources": "traduction1",  /* nom du fichier ressource de type json (traduction libellés, ...) */
        "links": {}, /* liens liés au widget */
        "icons": [{"link": "link1"},{"link": "link2"}], /* liens fixés sur le header de widget */
        "datasets": {},  /* sources de données du widget */
        "data": {}, /* on peut mettre n'importe quoi pour s'en servir dans le widget */
        "form": {}, /*
        "$height": 200
    }
}

```