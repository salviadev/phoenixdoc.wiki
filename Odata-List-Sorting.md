To turn on the sorting functionality you must set `sorting` property to `true`.

```json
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
```

[Back to Odata List](./Odata-List)