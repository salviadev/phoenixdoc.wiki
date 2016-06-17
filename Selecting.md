***Capabilities :***
* Row selecting
* Cell selecting
* Multi (row) selecting

**Schéma :**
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

**For cell selecting :**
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

**For row selecting :**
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

**For multi (row) selecting :**
* options.selecting.row = true
* options.selection.multiselect = true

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

http://salviadev.github.io/demos/grid-selecting.html

[Back to Grid](./Grid)