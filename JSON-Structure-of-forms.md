# Description de form

## Form

```json

{
    "name": "formname",
    "$type": "block",
    "$items": [],
    "form": true
}

```
* name : nom du form => name: "formname"
* $type : type de conteneur : block (simple) ou row (en colonne) => $type: "block"
* $items : contenu du type de conteneur choisi (block ou row) => $items: [{}, {}]
* form : la structure est la même qu'une page, à true précise que c'est une form pas une page => "form": true

## Block dans une form

```json

{
    "name": "formname",
    "$type": "block",
    "$items": [
        {
            "$type": "block",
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

```json



```



```json



```



```json



```



```json



```



[Back](./JSON-Structure-of-layouts)