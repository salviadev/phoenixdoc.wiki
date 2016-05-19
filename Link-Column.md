Schema: 

```json
{
    "type": "object",
    "properties": {
        "documents": {
            "type": "array",
            "$reference": "users",
            "items": {
                "type": "object",
                "properties": {
                    "id": {
                        "title": "Id (Primary key)",
                        "type": "number"
                    },
                    "firstName": {
                        "title": "First Name",
                        "type": "string"
                    },
                    "lastName": {
                        "title": "Last Name",
                        "type": "string"
                    }
                }
            }
        }
    }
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