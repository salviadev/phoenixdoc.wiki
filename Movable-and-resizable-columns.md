* [Movable columns](#movable-columns)
* [Resizable columns](#resizable-columns)
* [Demo](#demo)

## Movable columns
 
You can drag a column and drop it between two others.

Here, two possible display :

* Drop a column in "normal" area :
![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/grid/movable-columns.png)

* Drop a column in frozen area :
![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/grid/movable-columns-frozen.png)

For making the basicgrid widget movable, you have to add the property `"allowColumnMove"` to `true` (default to true)
```json
{
	"$bind": "Courbes",
	"$widget": "basicgrid",
	"options": {
		"allowColumnMove": true,
		"...": {}
}
```

## Resizable columns

For making the basicgrid widget resizable, you have to add the property `"allowColumnResize"` to `true` (default to false)
```json
{
	"$bind": "Courbes",
	"$widget": "basicgrid",
	"options": {
		"allowColumnResize": true,
		"...": {}
}
```

## Demo :
[Demo](http://salviadev.github.io/demos/grid-drag-resize.html)

[Back to Grid](./Grid)