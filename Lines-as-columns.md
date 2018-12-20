* [Model](#model)
* [Grid Options](#grid-options)
* [Demo](#demo)


## Model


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

```json
{
    "$bind": "Pokemon",
    "$widget": "basicgrid",
    "options": {
        "selecting": {
            "row": true
        },
        "border": true,
        "columns": [
            { "$bind": "$index", "options": { "width": 50 } },
            { "$bind": "Name", "options": { "width": 200 } },
            { "$bind": "Type", "options": { "width": 200 } },
            { "$bind": "DateOfBirth", "options": { "width": 200 } },
            { "$bind": "PV", "options": { "width": 200 } },
            { "$bind": "Price", "options": { "width": 200 } },
        ]
    }
}
```

Schema : 

```json
{
    "type": "object",
    "properties": {
        "Pokemon": {
            "type": "array",
            "items": {
                "type": "object",
                "properties": {
                    "Name": { "type": "string", "title": "Name" },
                    "Type": {
                        "type": "string", "title": "Type",
                        "enum": ["fire", "grass", "ground", "water"],
                        "enumNames": ["Fire", "Grass", "Ground", "Water"],
                        "default": "ground"
                    },
                    "DateOfBirth": { "type": "string", "title": "Date of birth", "format": "date" },
                    "PV": { "type": "integer", "title": "PV" },
                    "Price": { "type": "number", "format": "money", "title": "Price" }
                }
            }
        }
    }
}
```

## Demo
[Demo](http://salviadev.github.io/ergo/ergo/index.html#!/demos/grid-lines-as-cols?$inline=true)

[Back to Grid](./Grid)