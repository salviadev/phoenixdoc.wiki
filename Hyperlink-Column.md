A hyperlink column allows you to display hyperlinks in the Grid.

* [Grid Options](#grid-options)
* [Schema](#schema)

## Grid Options


*  `linesAsColumns` - The property that contains column's definition  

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


* [Demo](#demo)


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
[Demo](https://salviadev.github.io/ergo/ergo/index.html#!/demos/grid-column-link?$inline=true)

[Back to Grid](./Grid)