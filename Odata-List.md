*[Basic example](./Odata-List-Basic-Example)
*[Sorting](./Odata-List-Sorting)

[Back to UX Home](./UX)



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

[Back to UX Home](./UX)
