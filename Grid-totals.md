[Demo] (http://salviadev.github.io/demos/grid-totals.html)

## Form
In grid options, set "total" property :
``` javascript
"options": {
	"height": "250px",
	"scrolling": {
		"vertical": true
	},
	"total": {
		"property": "Summary"
	},
	"selecting": {
		"row": true
	},
	"border": true,
	"columns": [
		{ "$bind": "$index", "options": { "width": 50 } },
		{ "$bind": "Name", "options": { "width": 200 } },
		{ "$bind": "Type", "options": { "width": 200 } },
		{ "$bind": "DateOfBirth", "options": { "width": 200 } },
		{ "$bind": "PV", "options": { "width": 200 } },
		{ "$bind": "Price", "options": { "width": 200 } },
	]
}
```

## Schema
Summary property must be array type :
``` javascript
"properties": {
	"Pokemons": {
		"type": "array",
		"items": { "$ref": "#/definitions/Pokemon" }
	},
	"Summary": {
		"type": "array",
		"items": { "$ref": "#/definitions/Pokemon" }
	}
}
```