Nested layouts allow you to create a stack of layouts. Use **`$ref`** to link to nested resource.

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

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/nested/authoring_nested_layouts.png)

[Back to UX Home](./UX)