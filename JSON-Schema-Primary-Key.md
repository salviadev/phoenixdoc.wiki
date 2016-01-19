



```json
{
	type: "object",
        
"primaryKey": "countryCode,Code,PostalCode"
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