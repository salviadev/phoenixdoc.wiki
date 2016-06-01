# Description de page

## Une page sans contenu

* name : nom de la page => name: "pagename"
* $title : Titre de la page => $title: "Ma page"
* $theme : Theme de la page pour définir de class css avec ce thème (.mapage .maclass {color: "red"}) => $theme: "mapage"
* $menus: déclarer les menus à intégrer dans la page (left : menu gauche) => $menus: { "left": "menuname"}
* $type : type de conteneur : block (simple) ou row (en colonne) => $type: "block"
* $items : contenu du type de conteneur choisi (block ou row) => $items: [{}, {}]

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
                
            ]
   }

```
## Block dans une page

* $type : type de conteneur : block (simple) => $type: "block"
* $items : contenu du conteneur => $items: [{}, {}]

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
                {
                    
                }
            ]
        }

```

## Row (block de type colonne) dans une page

* $type : type de conteneur : row (en colonne) => $type: "row"
* $items : contenu du conteneur => $items: [{}, {}]
* $colSize : largeur d'une colonne en 12 (voir grid de bootstrap) sans tenir compte de taille d'écran => "$colSize": 6
* $customColSize: largeur d'une colonne en fonction de différentes tailles d'écran col-lg-x col-md-x col-sm-x col-xs-x (voir grid de bootstrap). Pour aller plus loin que $colSize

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
                    "$type":"row",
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
                        {
                            
                        }
                     ]
                }
            ]
        }

```

## ******* Résumé ********

* name : nom de la page => name: "pagename"
* $title : Titre de la page => $title: "Ma page"
* $theme : Theme de la page pour définir de class css avec ce thème (.mapage .maclass {color: "red"}) => $theme: "mapage"
* $menus: déclarer les menus à intégrer dans la page (left : menu gauche) => $menus: { "left": "menuname"}
* $type : type de conteneur : block (simple) ou row (en colonne) => $type: "block"
* $items : contenu du type de conteneur choisi (block ou row) => $items: [{}, {}]
* $colSize : largeur d'une colonne en 12 (voir grid de bootstrap) sans tenir compte de taille d'écran => "$colSize": 6
* $customColSize: largeur d'une colonne en fonction de différentes tailles d'écran col-lg-x col-md-x col-sm-x col-xs-x (voir grid de bootstrap). Pour aller plus loin que $colSize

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
                    "$type":"row",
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
                        {
                            
                        }
                ]
                },
                {
                    "$type": "block" 
                },
                {
                    
                }
            ]
        }
```


