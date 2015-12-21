* UML Model
![](https://raw.github.com/salviadev/phoenixdoc/master/images/OneToOneComposition.png)


* JSON Schema

```json
{
	"type": "object",
	"properties": {
		"FirstName": {
			"title": "Prenom",
			"type": "string"
		},
		"LastName": { "type": "string" },
		"Gender": {
			"type": "string",
			"enum": ["M", "F"],
			"enumNames": ["Male", "Female"]
		},
		"Address": {
			"type": "object",
			"lookups": {
				"Country": {
					"data": {
						"$type": "odata",
						"$params": {
							"$entity": "Country",
						}
					},
					"primaryKey": "Code", 
					"mapping": {
						"countryCode": "Code",
						"countryTitle": "Title",
						"codePostal": "",
						"codeCountry": ""
					}
				},
				"City": {
					"data": {
						"$type": "odata",
						"$params": {
							"$entity": "City",
							"$filter": {
								"op": "=",
								"left": "countryCode",
								"right": "{{countryCode}}"
							}

						}

					},

					"primaryKey": "countryCode,Code,PostalCode",
					"mapping": {
						"cityCode": "Code",
						"postalCode": "PostalCode"
					}
				}

			},
			"properties": {
				"countryCode": { "type": "string", },
				"countryTitle": { "type": "string" },
				"cityCode": { "type": "string" },
				"postalCode": { "type": "string" }
			}

		}
	}
}

```

* Data example

```json
{
	"type": "object",
	"properties": {
		"Code": {
			"type": "string"
		},
		"Title": {
			"type": "string"
		}
	}
}


```

[Back to JSON Schema](./JSON-Schema)