[Demo](http://salviadev.github.io/ergo/ergo/index.html#!/demos/grid-totals?$inline=true)

## Schema
Total total property (Summary / SummaryObj) must be array or an object type  :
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

## Grids with multiple totals 

In grid options, set "total" property :
``` javascript
"options": {
	"height": "250px",
	"scrolling": {
		"vertical": true
	},
	"total": {
		"property": "Summary", // or  "SummaryObj"
                "firstTotal": "PV", 
		"field": "Name" // Title of total line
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


[Back to Grid](./Grid)