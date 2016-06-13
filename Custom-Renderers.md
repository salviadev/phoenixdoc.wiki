* Custom transformation: 
You can register an function to generate inner HTML of table cell.  

Example: Customizing enum column: 

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/grid/custom-enum.png)

Table options, for the column status we use the function `stock_status`  to generate html content.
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
 
[Back to Grid](./Grid)