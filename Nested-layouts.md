Nested layouts allow you to create a stack of layouts. 

Example: 
```
{
	"name": "master",
	"$type": "block",
	"$items": [
		{
			"$type": "block",
			"$ref": "detail_grid"
		},
		{
			"$type": "block",
			"$ref": "detail_charts"
		}
        
    ]
}
```

[Back to UX Home](./UX)