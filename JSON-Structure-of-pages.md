# Description de page

## Page

```javascript
   
{
    "name": "pagename",
    "$title": "Ma page",
    "$theme": "mapage",
    "$type": "block",
    "$style": "css-class1 css-class2", 
    "$menus": {
        "left": "menuname"
    },
    "$items": []
}

```

* name : nom de la page => name: "pagename"
* $title : Titre de la page => $title: "Ma page"
* $theme : Theme de la page pour définir de class css avec ce thème (.mapage .maclass {color: "red"}) => $theme: "mapage"
* $menus: déclarer les menus à intégrer dans la page (left : menu gauche) => $menus: { "left": "menuname"}
* $type : type de conteneur : block (simple) ou row (en colonne) => $type: "block"
* $items : contenu du type de conteneur choisi (block ou row) => $items: [{}, {}]
* $style : style de la page. Pour préciser que la page n'a pas de margine (`"$style": "$no-margin-x"`)

## Block dans une page

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/layouts/container-block.png)

```json
{
    "name": "pagename",
    "$title": "Ma page",
    "$theme": "mapage",
    "$type": "block",
    "$menus": {
        "left": "mapage"
    },
    "$items": [
        {
            "$type": "block",
            "$items": []
        },
        {
            "$type": "block"
        },
        {}
    ]
}

```

* $type : type de conteneur : block (simple) => $type: "block"
* $items : contenu du conteneur => $items: [{}, {}]
* $sticky: Figer un block pour l'empecher d'être caché suite à un scroll. Deux valeurs possibles "top" ou "bottom" => $sticky: "top"
* $style: Style du block (classes css) => "$style": "block-order". Pour préciser que la zone n'a pas de margine (`"$style": "$no-margin-x"`).

## Row (block de type colonne) dans une page

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/layouts/container-row.png)

```json

{
    "name": "pagename",
    "$title": "Ma page",
    "$theme": "mapage",
    "$type": "block",
    "$menus": {
        "left": "mapage"
    },
    "$items": [
        {
            "$type": "row",
            "$items": [
                {
                    "$items": [],
                    "$colSize": 12,
                    "$customColSize": "col-md-4 col-sm-6"
                },
                {
                    "$items": [],
                    "$colSize": 12,
                    "$customColSize": "col-md-4 col-sm-6"
                },
                {}
            ]
        }
    ]
}

```

* $type : type de conteneur : row (en colonne) => $type: "row"
* $items : contenu du conteneur => $items: [{}, {}]
* $colSize : largeur d'une colonne en 12 (voir grid de bootstrap) sans tenir compte de taille d'écran => "$colSize": 6
* $customColSize: largeur d'une colonne en fonction de différentes tailles d'écran col-lg-x col-md-x col-sm-x col-xs-x (voir grid de bootstrap). Pour aller plus loin que $colSize
* $style: Style du block (classes css) => "$style": "block-order". Pour préciser que la zone n'a pas de margine (`"$style": "$no-margin-x"`).

## Accordion ou onglet dans une page

```json

{
            "$type": "accordion",
            "$widget": "tabs",
            "$items": [
                {
                    "$type": "accordion-group",
                    "$title": {
                        "value": "Options"
                    },
                    "opened": true,
                    "$items": []
                },
                {
                    "$type": "accordion-group",
                    "$title": {
                        "value": "Filtre"
                    },
                    "$items": []
                },
                {
                    "$type": "accordion-group",
                    "$title": {
                        "value": "Choix de colonnes"
                    },
                    "$items": []
                }
            ]
}

```

* $type : type de conteneur accordion => $type: "accordion"
* $widget: défini à "tabs" si l'accordion est de type onglets => $widget: "tabs"
* $items: une liste d'objets (group ou onglet) où chaque objet a les propriétés suivantes :
       - $type : type du contenu d'un group (onglet) => $type: "accordion-group"
       - $title: même que le titre d'un block
       - $items: même que le contenu d'un block
       - opened: l'objet ouvert par défaut parmi la liste
* $style: Style du block (classes css) => "$style": "block-order". Pour préciser que la zone n'a pas de margine (`"$style": "$no-margin-x"`).


## Html dans une page

```json

{
	"$type": "html",
	"$html": "<h1>Bienvenue</h1>"
}

```

* $type : type de conteneur html => $type: "html"
* $html:  contenu html => $html: "<balise>Bienvenue</balise>"
* $style: Style du block (classes css) => "$style": "block-order". Pour préciser que la zone n'a pas de margine (`"$style": "$no-margin-x"`).

## [Widget dans une page](https://github.com/salviadev/phoenixdoc/wiki/Widget-definition)

```json
{
    "name": "pagename",
    "$title": "Ma page",
    "$theme": "mapage",
    "$type": "block",
    "$menus": {
        "left": "menuname"
    },
    "$items": [
        {
            "$type": "block",
            "$items": [
                {
                    "$config": {
                        "$type": "widget1"
                    }
                },
                {
                    "$config": {
                        "$type": "widget2"
                    }
                }
            ]
        },
        {
            "$type": "block",
            "$items": [
                {
                    "$config": {
                        "$type": "widget3"
                    }
                }
            ]
        },
        {
            "$type": "row",
            "$items": [
                {
                    "$items": [
                        {
                            "$config": {
                                "$type": "widget4"
                            }
                        }
                    ],
                    "$colSize": 6
                },
                {
                    "$items": [
                        {
                            "$config": {
                                "$type": "widget5"
                            }
                        }
                    ],
                    "$colSize": 6
                }
            ]
        }
    ]
}

```

* $config : configuration d'un widget => $config : {$type: "nomwidget"} [(voir définition de widget)](https://github.com/salviadev/phoenixdoc/wiki/Widget-definition)

## Inclure un sous layout

```json

{
    "name": "pagename",
    "$title": "Ma page",
    "$theme": "mapage",
    "$type": "block",
    "$menus": {
        "left": "menuname"
    },
    "$items": [
        {
            "$type": "block",
            "$ref": "detail"
        }
    ]
}

```

.... sous layout detail

```json

{
    "$type": "block",
    "$items": [
        
    ]
}

```

* $type : type de conteneur : block (simple) => $type: "block"
* $ref : nom du sous layout (le sous layout est une page simple)  => $ref: "detail" [?](https://github.com/salviadev/phoenixdoc/wiki/Nested-layouts)

## ******* Résumé ********

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/layouts/page.png)

```json
{
    "name": "pagename",
    "$title": "Ma page",
    "$theme": "mapage",
    "$type": "block",
    "$style": "mon_style",
    "$menus": {
        "left": "mapage"
    },
    "$items": [
        {
            "$type": "block",
            "$items": []
        },
        {
            "$type": "row",
            "$items": [
                {
                    "$items": [],
                    "$colSize": 12,
                    "$customColSize": "col-md-4 col-sm-6"
                },
                {
                    "$items": [],
                    "$colSize": 12,
                    "$customColSize": "col-md-4 col-sm-6"
                },
                {}
            ]
        },
        {
            "$type": "block"
        },
        {}
    ]
}
```

* name : nom de la page => name: "pagename"
* $title : Titre de la page => $title: "Ma page"
* $theme : Theme de la page pour définir de class css avec ce thème (.mapage .maclass {color: "red"}) => $theme: "mapage"
* $style : style de zone
* $menus: déclarer les menus à intégrer dans la page (left : menu gauche) => $menus: { "left": "menuname"}
* $type : type de conteneur : block (simple) ou row (en colonne) => $type: "block"
* $items : contenu du type de conteneur choisi (block ou row) => $items: [{}, {}]
* $colSize : largeur d'une colonne en 12 (voir grid de bootstrap) sans tenir compte de taille d'écran => "$colSize": 6
* $customColSize: largeur d'une colonne en fonction de différentes tailles d'écran col-lg-x col-md-x col-sm-x col-xs-x (voir grid de bootstrap). Pour aller plus loin que $colSize
* $ref : nom du sous layout (le sous layout est une page simple)  => $ref: "detail"
* $config : configuration d'un widget => $config : {$type: "nomwidget"}

[Back](./JSON-Structure-of-layouts)


