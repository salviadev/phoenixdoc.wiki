Grid Options:

```json
{
	"$bind": "Courbes",
	"$widget": "basicgrid",
	"options": {
		"scrolling": {
			"horizontal": false,
			"vertical": false
		},
		"height": "auto",
		"width": "auto",
		"sorting": false,
		"border": false,
		"selecting": {
			"cell": false,
			"row": false
		},
                "pager": {
                        "boundaryLinks": true
                },
		"headerIsHidden": false,
		"align": "middle",
		"columns": []
	}
}
```
Remarques :
   - Option "pager" : l'option pager est appliquée quand le grid est paginé

[Back to Grid](./Grid)