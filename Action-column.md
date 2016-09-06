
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
                    "edit": {
                        "title": "Edit"
                    }
                }
            }
        }
    }
}
```


Form:

```javascript
{
    "type": "block",
    "datasets": {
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
                "align": "middle",
                "columns": [
                    {
                        "$bind": "$links.edit",
                        "options": {
                            "icon": "pencil",
                            "button": true,    
                            "type": "default", //default/danger/info/important/primary/warning
                            "size": "lg"       //sm/normal/lg default sm
                        }
                    },
                    {
                        "$bind": "firstName",
                        "options": {
                            "actionName": "edit",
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
        case "documents.$item.$links.edit":
            let item = action.actionParams;
            console.log(item.firstName); 
            break;
    }
}
```
[Back to Grid](./Grid)