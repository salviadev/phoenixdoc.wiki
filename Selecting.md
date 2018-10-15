* [Cell selecting](#cell-selecting)
* [Row selecting](#row-selecting)
* [Multi (row) selecting](#multi-row-selecting)

Schema: 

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
## Cell selecting

Options :

* options.selecting.cell = true
* options.columns[x].options.selectable = true

```json
{
    "$bind": "Pokemon",
    "$widget": "basicgrid",
    "options": {
        "height": "250px",
        "scrolling": {
            "vertical": true
        },
        "selecting": {
            "cell": true
        },
        "border": true,
        "columns": [
            { "$bind": "$index", "options": { "width": 50 } },
            { "$bind": "Name", "options": { "width": 200, "selectable": true } },
            { "$bind": "Type", "options": { "width": 200, "selectable": true } },
            { "$bind": "DateOfBirth", "options": { "width": 200, "selectable": true } },
            { "$bind": "PV", "options": { "width": 200, "selectable": true } },
            { "$bind": "Price", "options": { "width": 200, "selectable": true } },
        ]
    }
}
```

## Row selecting

Options :

* options.selecting.row = true

```json
{
    "$bind": "Pokemon",
    "$widget": "basicgrid",
    "options": {
        "height": "250px",
        "scrolling": {
            "vertical": true
        },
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

## Multi (row) selecting

Options: 

* options.selecting.row = true
* options.selecting.multiselect = true

```json
{
    "$bind": "Pokemon",
    "$widget": "basicgrid",
    "options": {
        "height": "250px",
        "scrolling": {
            "vertical": true
        },
        "selecting": {
            "row": true,
            "multiselect": true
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
## Demo
[Demo](http://salviadev.github.io/ergo/ergo/index.html#!/demos/grid-selecting?$inline=true)

[Back to Grid](./Grid)