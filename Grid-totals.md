[Demo](http://salviadev.github.io/ergo/ergo/index.html#!/demos/grid-totals?$inline=true)

## Schema
Total property (Summary / SummaryObj) must be array or an object type  :
```json
{
    "properties": {
        "Pokemons": {
            "type": "array",
            "items": {
                "$ref": "#/definitions/Pokemon"
            }
        },
        "Summary": {
            "type": "array",
            "items": {
                "$ref": "#/definitions/Pokemon"
            }
        },
        "SummaryObj": {
            "$ref": "#/definitions/Pokemon"
        }
    }
}
```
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
In many cases, schema grid = schema total.

## Controller
You have to know that "total" property isn't really binded to principal grid.
"total" property is a new grid, acting like a summary grid, with a different display : (footer of principal grid)

In this example, we update the summary grid like this :
``` javascript
if (action.property === "$links.upd") {
	data.Summary.get(0).Price = data.Summary.get(0).Price + 20;
	data.Summary.get(0).PV = data.Summary.get(0).PV + 32;
}
```

[Back to Grid](./Grid)