# Description de page

## Page

```json
   
{
    "name": "pagename",
    "$title": "Ma page",
    "$theme": "mapage",
    "$type": "block",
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

## Libellés
Pour des soucis de design et d'ergonomie, plusieurs solutions ont été implémentées afin de placer les libellés :
### labelCol
``` javascript
{
	"$bind": "toggleRemise",
	"$widget": "grpbtn",
	"options": {
		"columns": true,
		"labelCol": 4
	}
}
```
Par défaut, "labelCol" (le nombre de colonnes prévues pour le libellé) est de 3, mais il est possible de changer ce paramètre grâce à cette propriété.
### metaLabel
``` javascript
{
	"$type": "row",
	"$items": [
		{
			"$items": [
				{
					"$type": "block",
					"$items": [
						{
							"$bind": "$$meta-label",
							"options": {
								"columns": true,
								"$bind": "clients.$selected.quotite"
							}
						}
					]
				}
			],
			"$colSize": 2
		},
		{
			"$items": [
				{
					"$type": "block",
					"$items": [
						{
							"$bind": "clients.$selected.quotite",
							"options": {
								"maxWidth": "12em",
								"titleIsHidden": true
							}
						}
					]
				}
			],
			"$colSize": 10
		}
	]
}
```
Le bind "$$meta-label" permet de définir un libellé d'un champ qu'on référencera avec la propriété "$bind".
Il est d'usage, et plus pratique, d'expérience, de définir placer les différents champs d'un formulaire comme dans l'exemple ci-dessus.

## ******* Résumé ********

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/layouts/page.png)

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
* $menus: déclarer les menus à intégrer dans la page (left : menu gauche) => $menus: { "left": "menuname"}
* $type : type de conteneur : block (simple) ou row (en colonne) => $type: "block"
* $items : contenu du type de conteneur choisi (block ou row) => $items: [{}, {}]
* $colSize : largeur d'une colonne en 12 (voir grid de bootstrap) sans tenir compte de taille d'écran => "$colSize": 6
* $customColSize: largeur d'une colonne en fonction de différentes tailles d'écran col-lg-x col-md-x col-sm-x col-xs-x (voir grid de bootstrap). Pour aller plus loin que $colSize
* $ref : nom du sous layout (le sous layout est une page simple)  => $ref: "detail"
* $config : configuration d'un widget => $config : {$type: "nomwidget"}

[Back](./JSON-Structure-of-layouts)


