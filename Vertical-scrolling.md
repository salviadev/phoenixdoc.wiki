* height
* scrolling.vertical =true
* example

Schema: 

```json
{
    "type": "object",
    "properties": {
        "Schema": {
            "type": "array",
            "items": {
                "type": "object",
                "properties": {
                    "Name": { "type": "string", title: "Name" },
                    "Type": { "type": "string", title: "Type", "enum": ['fire', 'grass', 'ground', 'water'], "enumNames": ['Fire', 'Grass', 'Ground', 'Water'], "default": "ground" },
                    "DateOfBirth": { "type": "string", title: "Date of birth", format: "date" },
                    "PV": { "type": "integer", title: "PV" },
                    "Price": { "type": "number", format: "money", title: "Price" }
                }
            }
        }
    },
    "states": {},
    "links": {}
}
```


Form:

```json
{
    "type": "block",
    "datasources": {
        "users": {
            "$main": true,
            "$type": "odata",
            "$method": "GET",
            "$params": {
                "$entity": "Users",
                "$module": "admin",
                "$top": 10,
                "$orderby": "firstName,lastName"
            }
        }
    },

    "$items": [
        {
            "$bind": "documents",
            "$widget": "basicgrid",
            "options": {
                "border": true,
                "columns": [
                    {
                        "$bind": "firstName",
                        "options": {
                            "$link": {
                                "$page": "edit-user",
                                "$module": "admin",
                                "$search": [
                                    {
                                        "left": "id",
                                        "right": "$item.id"
                                    }
                                ]
                            }
                        }
                    }
                ]
            }
        }
    ]
}
```

Generated link:  ``<a data-phoenix-href="link://$link>John</a>``.


[Back to Grid](./Grid)


[Back to Grid](./Grid)