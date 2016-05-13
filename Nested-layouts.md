Nested layouts allow you to create a stack of layouts. Use **`$ref`** link to nested resource.

Example: 
```javascript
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

Using authoring:


[Back to UX Home](./UX)