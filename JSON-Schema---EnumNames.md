### `enumNames`
This keyword would provide short, meaningful names for each enum entry.

```
{
    type: "object",
	properties: {
		FirstName: {
			title: "Prenom",
			type: "string"
		},
		LastName: { type: "string" },
		Gender: {
			type: "string",
			enum: ['M', 'F'],
			enumNames: ['Male', 'Female'] 
		}
	}
}

```
### Enums by reference

```
{
	type: "object",
	enums: {
		Gender: {
			type: "codif"
		}
	},
	properties: {
		FirstName: {
			title: "Prenom",
			type: "string"
		},
		LastName: { type: "string" },
		Gender: {
			type: "string",
			$enumref: "Gender"
		}
	}
}
```

[Back to JSON Schema](./JSON-Schema)