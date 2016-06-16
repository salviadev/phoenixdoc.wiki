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
		"allowFrozenColumns": false,
		"allowColumnResize": false,
		"allowColumnMove": true,
		"editing": false,
		"height": "auto",
		"width": "auto",
		"sorting": false,
		"border": false,
		"selecting": {
			"cell": false,
			"row": false,
			"multiselect": false 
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

Selecting :
 - `selecting.multiselect` can be true only if `selecting.row` is true.


Columns Options:

```javascript
{
	"$bind": "Courbes",
	"$widget": "basicgrid",
	"columns": [
            { 
               "$bind": "name",
               "options": {
                    "title": "name", // default value schema.title,
                    "width" : "30%", // default undefined  
                    "minWidth": "10px", // default undefined
                    "frozen": false, // default undefined
                    "align": "center" //left/right/center -  default left
                } 
            }
        ]
}
```
[Back to Grid](./Grid)