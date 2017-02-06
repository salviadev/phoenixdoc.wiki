# Description de form

## Form

```javascript

{
    "name": "formname",
    "$type": "block",
    "datasets": {},
    "data": {},
    "$style": "",
    "$items": [],
    "form": true
}

```
* name : nom du form => name: "formname"
* $type : type de conteneur : block (simple), row (en colonne), html ou accordion => $type: "block"
* $style : style de zone. Pour préciser qu'une zone n'a pas de margine (`"$style": "$no-margin-x"`)
* $items : contenu du type de conteneur choisi (block ou row) => $items: [{}, {}]
* data: définir n'importe quelle donnée ici pour s'en servir après => data: {datasets: {}, user: {firstname: "Jean"}}
* datasets: objet contenant de sources de données => datasets: {}
* form : la structure est la même qu'une page, à true précise que c'est une form pas une page => "form": true

## Block dans une form

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/forms/container-block.PNG)

```json

{
    "name": "formname",
    "$type": "block",
    "$items": [
        {
            "$type": "block",
            "$sticky": "top"
            "$items": []
        },
        {
            "$type": "block",
            "$inline": true,
            "$items": [],
            "$title": {
                "value": "Titre du block 2",
                "size": 4,
                "style": ""
            },
            "$fieldsOptions": {}
        }
    ],
    "form": true
}

```

* $type : type de conteneur : block (simple) => $type: "block"
* $items : contenu du conteneur => $items: [{}, {}]
* $title : Titre d'une block => $title: {value: "Le titre", size: 4, style: "maclass"}
      - value : le titre => value: "Mon titre"
      - size : niveau du titre de 1 à 6 => size: 4
      - style : le style appliqué sur un titre (class css) => style: "maclass"
* $fieldsOptions: les options appliqués sur les noeuds (controles ou widget) contenu dans une block
* $inline: correspond au css display positionné en inline, appliqué sur le contenu => $inline : true
* $bindState: nom de l'objet (défini dans le meta) définissant l'état du conteneur (par exemple pour rendre le conteneur invisible)
* $sticky: Figer un block pour l'empecher d'être caché suite à un scroll. Deux valeurs possibles "top" ou "bottom" => $sticky: "top"
* $style: Style du block (classes css) => "$style": "block-order". Pour préciser qu'une zone n'a pas de margine (`"$style": "$no-margin-x"`)

## Row (block de type colonne) dans une form

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/forms/container-row.PNG)

```json

{
    "name": "formname",
    "$type": "block",
    "$items": [
        {
            "$type": "row",
            "$items": [
                {
                    "$inline": true,
                    "$items": [],
                    "$customColSize": "col-sm-6"
                },
                {
                    "$items": [],
                    "$customColSize": "col-sm-6",
                    "$fieldsOptions": {}
                }
            ]
        }
    ],
    "form": true
}

```

* $type : type de conteneur : row (en colonne) => $type: "row"
* $items : contenu du conteneur => $items: [{}, {}]
* $colSize : largeur d'une colonne en 12 (voir grid de bootstrap) sans tenir compte de taille d'écran => "$colSize": 6
* $customColSize: largeur d'une colonne en fonction de différentes tailles d'écran col-lg-x col-md-x col-sm-x col-xs-x (voir grid de bootstrap). Pour aller plus loin que $colSize
* $fieldsOptions: les options appliqués sur les noeuds (controles ou widget) contenu dans une row
* $inline: correspond au css display positionné en inline dans une colonne, appliqué sur le contenu => $inline : true
* $bindState: nom de l'objet (défini dans le meta) définissant l'état du conteneur (par exemple pour rendre le conteneur invisible)
* $style: Style du block (classes css) => "$style": "block-order". Pour préciser qu'une zone n'a pas de margine (`"$style": "$no-margin-x"`)

## Accordion ou onglets dans une form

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
* $style: Style du block (classes css) => "$style": "block-order"


## Html dans une form

```json

{
				"$type": "html",
				"$html": "<h1>Name</h1> : <span id='first'></span> <span id='last'></span>",
				"$items": [
					{
						"$htmlParent": "first",
						"$bind": "firstname",
						"$readOnly": true
					},
					{
						"$htmlParent": "last",
						"$bind": "lastname",
						"$readOnly": true
					}
				]
			}

```

* $type : type de conteneur html => $type: "html"
* $html:  contenu html => $html: "<balise>Bienvenue</balise>"
* $bindState: nom de l'objet (défini dans le meta) définissant l'état du conteneur (par exemple pour rendre le conteneur invisible)
* $items: liste des contrôles bindé avec le contenu html : 
    - $htmlParent: l'id d'une balise html dans le contenu
    - $bind: nom du contrôle
    - $readOnly: contrôle en lecture seul
* $style: Style du block (classes css) => "$style": "block-order"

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


## Contrôles ou widgets dans une form

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/forms/controls.png)

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/forms/controls-x.png)

```json

{
    "name": "formname",
    "$type": "block",
    "$items": [
        {
            "$type": "block",
            "$items": [
                {
                    "$bind": "firstName"
                },
                {
                    "$bind": "lastName"
                }
            ]
        },
        {
            "$type": "block",
            "$items": [
                {
                    "$bind": "genre"
                },
                {
                    "$bind": "genre",
                    "$widget": "radio"
                },
                {
                    "$bind": "genre",
                    "$widget": "radio",
                    "options": {
                        "horizontal": true
                    }
                }
            ]
        }
    ],
    "form": true
}

```

* $bind : binder avec une propriété défini dans le model (meta) => $bind: "firstName"
* $widget: composant visuel utilisé, (si pas défini, un par défaut est utilisé selon le type de la propriété) => $widget: "radio"
* options: définir des options appliquées au composant utilisé (il y a des options générales ou spécifiques aux composants) => options: {horizontal: true}
* $lookup : nom de lookup définit dans le meta
* $display : nom du propriété dont la valeur est à afficher si différente de la valeur du propriété associé au $bind exemple lookup ($bind: code et $display: lib)
* $readOnly : rendre un contrôle éditable en lecture seul => $readOnly: true

### [Sources de données](https://github.com/salviadev/phoenixdoc/wiki/Dataset-definition)
**Attention ! uniquement ces mots clés**
* $type
* $output
* $transform
* $main : datasource chargé au chargement de la page => $main : true
* $method
* $params
* link: "path_ds" : link vers une source de données définie dans le répertoire datasets. Possibilité de mettre de sous répertoire (`link: "sous_rep/sous_rep/ds"`).

[(voir dataset définition)](https://github.com/salviadev/phoenixdoc/wiki/Dataset-definition)

### [Inclure un sous formulaire](https://github.com/salviadev/phoenixdoc/wiki/Nested-Forms)

* $ref
* $refProperty
* $refController

[(Voir detail)](https://github.com/salviadev/phoenixdoc/wiki/Nested-Forms)

## ******* Résumé ********

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/forms/form.png)

```json

{
    "name": "formname",
    "$type": "block",
    "$items": [
        {
            "$type": "row",
            "$items": [
                {
                    "$items": [
                        {
                            "$bind": "firstName"
                        }
                    ],
                    "$customColSize": "col-sm-6"
                },
                {
                    "$items": [
                        {
                            "$bind": "lastName"
                        }
                    ],
                    "$customColSize": "col-sm-6"
                }
            ]
        },
        {
            "$type": "block",
            "$items": [
                {
                    "$bind": "genre",
                    "$widget": "radio",
                    "options": {
                        "horizontal": true
                    }
                },
                {
                    "$bind": "dtNaissance"
                }
            ],
            "$title": {
                "value": "Block name - 2",
                "size": 4,
                "style": ""
            },
            "$fieldsOptions": {
                "columns": true
            }
        },
        {
            "$type": "block",
            "$inline": true,
            "$items": [
                {
                    "$bind": "$links.valider",
                    "options": {
                        "right": true
                    }
                }
            ],
            "$title": {
                "value": "",
                "size": 4,
                "style": ""
            }
        }
    ],
    "form": true
}

```

* name : nom du form => name: "formname"
* $type : type de conteneur : block (simple) ou row (en colonne) => $type: "block"
* $items : contenu du type de conteneur choisi (block ou row) => $items: [{}, {}]
* $style: style de zone. Pour préciser qu'une zone n'a pas de margine (`"$style": "$no-margin-x"`)
* $colSize : largeur d'une colonne en 12 (voir grid de bootstrap) sans tenir compte de taille d'écran => "$colSize": 6
* $customColSize: largeur d'une colonne en fonction de différentes tailles d'écran col-lg-x col-md-x
* form : la structure est la même qu'une page, à true précise que c'est une form pas une page => "form": true
* $title : Titre d'une block => $title: {value: "Le titre", size: 4, style: "maclass"}
     - value : le titre => value: "Mon titre"
     - size : niveau du titre de 1 à 6 => size: 4
     - style : le style appliqué sur un titre (class css) => style: "maclass"
* $fieldsOptions: les options appliqués sur les noeuds (controles ou widget) contenu dans une block
* $inline: correspond au css display positionné en inline, appliqué sur le contenu => $inline : true
* $bindState: nom de l'objet (défini dans le meta) définissant l'état du conteneur (par exemple pour rendre le conteneur invisible)
* $bind : binder avec une propriété défini dans le model (meta) => $bind: "firstName"
* $widget: composant visuel utilisé, (si pas défini, un par défaut est utilisé selon le type de la propriété) => $widget: "radio"
* options: définir des options appliquées au composant utilisé (il y a des options générales ou spécifiques aux composants) => options: {right: true}
* datasets: objet contenant de sources de données => datasets: {}
* $ref: nom du sous formulaire
* $refProperty: nom du propriété sous lequel est bindé le sous formulaire
* $lookup : nom de lookup définit dans le meta
* $display : nom du propriété dont la valeur est à afficher si différente de la valeur du propriété associé au $bind exemple lookup ($bind: code et $display: lib)
* $readOnly : rendre un contrôle éditable en lecture seul => $readOnly: true


[Back](./JSON-Structure-of-layouts)