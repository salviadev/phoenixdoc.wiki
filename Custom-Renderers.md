* [Custom transformation](#custom-transformation)
* [Enums or booleans as icons](#enums-or-booleans-as-icons)

## Custom transformation
 
You can register an function to generate inner HTML of table cell.  

Example: Customizing enum column: 

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/grid/custom-enum.png)

For the column `status` we use the function `stock_status`  to generate html content: 
```json
{
	"$bind": "documents",
	"$widget": "basicgrid",
	"options": {
		"align": "middle",
		"border": true,
		"editing": false,
		"headerIsHidden": false,
		"columns": [
			{ "$bind": "id", "options": { "width": 100 } },
			{ "$bind": "lotplace", "options": { "width": 50 } },
			{ "$bind": "status", "options": { "width": 200, "transform": "stock_status" } },
			{ "$bind": "date_status", "options": { "width": 200 } }
		]

	}
}

```

Code of function `stock_status`: 
  
```javascript

function showStockStatus(value, displayValue) {
	var html = ['<center class="'], css = ['bs-image-center', 'stock_' + value];
	html.push(css.join(' '));
	html.push('">');
	html.push(displayValue);
	html.push('</center>');
	return html.join('');
};
customData.register('ui.html.stock_status', showStockStatus);

```

### Enums or booleans as icons

You can map enum values  to icons.

Example: boolean and enums  columns as icons: 

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/grid/icon-enum.png)

```json
{
	"$bind": "documents",
	"$widget": "basicgrid",
	"options": {
		"align": "middle",
		"border": true,
		"editing": false,
		"headerIsHidden": false,
		"columns": [
			{ "$bind": "id", "options": { "width": 100 } },
			{
				"$bind": "lotplace",
				"options": {
					"html": true,
					"width": 50,
					"icons": {
						"true": "map-marker",
						"false": ""
					}
				}
			},
			{ "$bind": "status", "options": { "width": 150, "transform": "stock_status" } },
			{ "$bind": "date_status", "options": { "width": 80 } },
			{
				"$bind": "currency",
				"options": {
					"width": 50,
					"icons": {
						"EUR": "euro",
						"GBP": "gbp",
						"USD": "usd"
					}
				}
			}
		]

	}
}

```
[Back to Grid](./Grid)