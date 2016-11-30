Schema: 


Form
```javascript
{
    "$type": "block",
    "datasets": {
        //Dataset odata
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
			"$bind": "firstName"
		  },
		  {
			"$bind": "lastName"
		  }
		]
	  }
	}
  ]
}

```

Meta (schema) :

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


[Back to Odata List](./Odata-List)