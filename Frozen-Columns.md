* [Description of widget example](#description-of-widget-example)
* [Demo](#demo)

In the widget description, you need to :

1. Specify the option `allowFrozenColumns` to `true`

2. Specify for each column frozen the option `frozen` to `true`

## Description of widget example

Here the columns $index, Name and Type are frozen (always visible)
```json
{
	"$bind": "Pokemon",
	"$widget": "basicgrid",
	"options": {
		"height": 250,
		"scrolling": {
			"vertical": true
		},
		"selecting": {
			"row": true,
		},
		"border": true,
		"allowFrozenColumns": true,
		"columns": [
			{ "$bind": "$index", "options": { "frozen": true, "width": 50 } },
			{ "$bind": "title", "options": { "frozen": true, "width": 200 } },
			{ "$bind": "Type", "options": { "frozen": true, "width": 200 } },
			{ "$bind": "Date", "options": { "width": 300 } },
			{ "$bind": "PriceHT", "options": { "width": 450 } },
			{ "$bind": "PriceTTC", "options": { "width": 800 } },
		]
	}
}
```

## Demo
[Demo](http://salviadev.github.io/ergo/ergo/index.html#!/demos/grid-frozen-columns?$inline=true)

[Back to Grid](./Grid)