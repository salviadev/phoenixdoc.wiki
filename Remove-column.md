
Schema: 

```json
{
    "type": "object",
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
    "properties": {
        "documents": {
            "type": "array",
            "$reference": "users",
            "items": {
                "type": "object",
                "primaryKey": "id",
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
                },
                "links": {
                    "$remove": {
                        "confirm": "Are you sure you want to remove this user ?"
                    }
                }
            }
        }
    }
}
```

You must use the name `$remove` in order to have an confirmation message.

Form:

```javascript
{
    "type": "block",
    "$items": [
        {
            "$bind": "documents",
            "$widget": "basicgrid",
            "options": {
                "border": true,
                "align": "middle",
                "columns": [
                    {
                        "$bind": "firstName",
                        "options": {
                            "width": "100%"
                        }
                    },
                    {
                        "$bind": "$links.$remove",
                        "options": {
                            "width": "0%",
                            "icon": "trash",
                            "button": true,    
                            "type": "default"
                        }
                    }
                ]
            }
        }
    ]
}
```								
Code:

```javascript
function(action, model, form) {
    switch (action.property) {
        case "documents.$item.$links.$remove":
            model.documents.remove(action.actionParams);
            break;
    }
}
```
[Back to Grid](./Grid)