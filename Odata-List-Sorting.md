To turn on the sorting functionality you must set `sorting` property to `true`.

```json
{
  "$bind": "documents",
  "$widget": "basicgrid",
  "options": {
	"sorting": true,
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
```

A column is sortable if the underlying field is sortable:

```json
{
    "properties": {
        "firstName": {
            "title": "First Name",
            "type": "string"
            "capabilities": "sortable,filtrable"
        }
    }
}



[Back to Odata List](./Odata-List)