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
                },
                {
                    "$type": "block" 
                },
                {
                    
                }
            ]
        }

```
