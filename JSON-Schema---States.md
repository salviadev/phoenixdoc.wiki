States attributes allow to control the UI appearance.

### ` States` in schema (static)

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
		}
	},
	"states": {
		"FirstName": {
			"isMandatory": true,
			"isHidden": false,
			"isReadOnly": false,
			"idDisabled": false
		},
		"LastName": {
			"isMandatory": true,
			"isReadOnly": false,
			"isHidden": false,
			"idDisabled": false

		}
	}

}

```
### ` States` in payload (dynamic)

```json
{
	"FirstName": "John",
	"LastName": "Doe",
	"Gender": "M",
	"Address": {
		"Country": "US",
		"CountryTitle": "United States of America",
		"$states": {
			"CountryTitle": { "isReadOnly": true }
		}
	},
	"$states": {
		"FirstName": {
			"isMandatory": true
		},
		"LastName": {
			"isMandatory": true
		}

	}
}

```
[Back to JSON Schema](./JSON-Schema)
