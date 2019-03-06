* [Model](#model)
* [Grid Options](#grid-options)
* [Demo](#demo)


## Model

![](https://raw.github.com/salviadev/phoenixdoc/master/images/grid/lines-as-columns-model.png)

Sample data: 
"typeLigne" (from Size) is used  to control the content of column "Area".

```json
{
  "sizesCols": [
    { 
      "name": [
        { "name": "sizes[code='area'].value", "type": "number"},
        { "name": "descriptions[code='area'].value", "type": "string"}
      ], 
      "title": "Area",
      "type": "typeLigne",
      "editing": false 
    },
    { "name": "sizes[code='population'].value",  "title": "Population" }
  ],
  "documents": [
    {
      "id": 1,
      "Name": "United States of America",
      "Description": "United States of America",
      "typeLigne": "string",
      "descriptions": [
        {
          "id": 1,
          "code": "area",
          "value": "Under construction"
        }
       ],
      "sizes": [
        {
          "id": 1,
          "code": "area",
          "value": 9826675
        },
        {
          "id": 2,
          "code": "population",
          "value": 318212000
        }
      ]
    },
    {
      "id": 15,
      "Name": "France",
      "Description": "France",
      "typeLigne": "number",
      "sizes": [
        {
          "id": 1,
          "code": "area",
          "value": 675000
        },
        {
          "id": 2,
          "code": "population",
          "value": 67314000
        }
      ]
    }
  ],
  "totals": []
}
```
Schema: 

```json
{
  "type": "object",
  "name": "View",
  "properties": {
    "documents": {
      "children": "children",
      "type": "array",
      "items": {
        "$ref": "#/definitions/State"
      }
    },
    "totals": {
      "type": "array",
      "items": {
        "$ref": "#/definitions/State"
      }
    },
    "sizesCols": {
      "type": "array",
      "items": {
        "$ref": "#/definitions/ColumnsDesc"
      }
    }
  },
  "definitions": {
    "ColumnsDesc": {
      "name": "ColumnsDesc",
      "type": "object",
      "primaryKey": "name",
      "properties": {
        "name": {
          "type": "string",
          "title": "Column defintition (sizes[code='area'].value) "
        },
        "title": {
          "type": "string",
          "title": "Column Title"
        }
      }
    },
    "Size": {
      "name": "Size",
      "type": "object",
      "primaryKey": "id",
      "properties": {
        "id": {
          "type": "integer",
          "title": "Id"
        },
        "code": {
          "type": "string",
          "title": "Code"
        },
        "value": {
          "type": "number",
          "decimals": 2,
          "title": "Value"
        }
      }
    },
    "State": {
      "name": "State",
      "type": "object",
      "primaryKey": "id",
      "properties": {
        "id": {
          "type": "integer",
          "title": "Id"
        },
        "Name": {
          "type": "string",
          "title": "Name"
        },
        "Description": {
          "type": "string",
          "title": "Description"
        },
        "sizes": {
          "type": "array",
          "items": {
            "$ref": "#/definitions/Size"
          }
        },
        "children": {
          "type": "array",
          "children": "children",
          "items": {
            "$ref": "#/definitions/State"
          }
        }
      },
      "links": {
        "$remove": {
        }
      }
    }
  }
}
```

## Grid Options


*  `linesAsColumns` - The property that contains column's definition  
*  `linesAsColumnsInsertAfter` - Insert columns described in `linesAsColumns` after tis column

Form: 

```json
{
  "$bind": "documents",
  "$widget": "basicgrid",
  "options": {
    "height": 300,
    "scrolling": {
      "vertical": true
    },
    "selecting": {
      "row": true,
      "cell": true
    },
    "total": {
      "property": "totals"
    },
    "expandingProperty": "children",
    "sorting": true,
    "editing": true,
    "expanding": {
      "selectChildren": true
    },
    "border": true,
    "allowColumnResize": true,
    "allowFrozenColumns": true,
    "linesAsColumns": "sizesCols",
    "linesAsColumnsInsertAfter": "Description",
    "columns": [
      {
        "$bind": "$expand",
        "options": {
          "editing": false,
          "width": 250,
          "display": "Name",
          "frozen": true
        }
      },
      {
        "$bind": "Description",
        "options": {
          "editing": false,
          "width": 200
        }
      },
      {
        "$bind": "$links.$remove",
        "options": {
          "width": 50,
          "outline": true,
          "icon": "trash",
          "button": true,
          "type": "default"
        }
      }
    ]
  }
}
```

## Demo
[Demo](https://salviadev.github.io/ergo/ergo/index.html#!/demos/grid-lines-as-cols?$inline=true)

[Back to Grid](./Grid)