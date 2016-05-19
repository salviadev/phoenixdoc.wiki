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

[Back to Odata List](./Odata-List)