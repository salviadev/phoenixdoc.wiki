**Requirements :**
* height fixed
* scrolling.vertical = true

***Grid:***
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
        "columns": [
            { "$bind": "$index", "options": { "width": 50, "frozen": true } },
            { "$bind": "Name", "options": { "width": "200px", "selectable": true } },
            { "$bind": "Type", "options": { "width": "200px", "selectable": true } },
            { "$bind": "DateOfBirth", "options": { "width": "200px", "selectable": true } },
            { "$bind": "PV", "options": { "width": "200px", "selectable": true, "editable": true } },
            { "$bind": "Price", "options": { "width": "200px", "selectable": true, "editable": true } },
        ]
    }
}
```

***Schema*** : 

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
    },
    "states": {},
    "links": {}
}
```

***Example*** : 
[Demo](http://salviadev.github.io/demos/grid-scroll-y.html)
[xx](http://www.google.com)

[Back to Grid](./Grid)